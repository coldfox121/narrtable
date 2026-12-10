# 底座差异对比：boardforge / test1 → 叙桌

> 目的：落实「独立项目但复用经验」——精确到哪些文件可直接拷、哪些必须重写
> 勘察日期：2026-12-10，勘察对象为 `D:\TREA_project\boardforge` 实际代码
> 对应 `DECISIONS.md` 第 8 项决策

---

## 1. 结论速览

叙桌与 boardforge 的**同步内核是相反的两套**：

- boardforge：客户端跑规则引擎 → 上传**整份对局 state** → 服务端覆盖式存一条 JSON（`room_states`）+ version 乐观锁 → 其他人轮询拉全量。
- 叙桌：**服务端掷骰、服务端权威** → `messages` 按 `seq` **增量追加** → 客户端按 `afterSeq` 拉增量。

因此：**账号、房间码、成员心跳可复用代码；联机层必须重写**。只借鉴 `online-game.js` 的「轮询节拍 + 串行请求」形状，不搬它的状态模型。

## 2. 逐模块对比

| 模块 | boardforge 现状 | 叙桌需要 | 结论 |
|---|---|---|---|
| 账号 | `functions/_shared.js`：前端 PBKDF2 → 后端 `sha256(clientHash)`（v2）、token 只存 SHA-256 散列、30 天会话、`Authorization: Bearer`；`register/login/logout/load/save/health` 六个接口齐全 | 账号密码 + 昵称 + 30 天会话 | **几乎原样可搬**，补 `nickname` 字段即可 |
| 表结构 | `users(id, username, pass_hash, salt, save, last_seen, created_at)` / `sessions(token_hash, user_id, expires_at)` | 同上 + `nickname`；业务表另建 | **可搬**（`d1/schema.sql` 前两表） |
| 房间码 | `randomRoomCode()` 6 位、字符集去掉易混淆的 `O/0/1/I/L`；建房靠 `room_code UNIQUE` 冲突重试；`cleanupStaleRooms()` 清理 2h 无活动的等待房 | F2 房间码 + 邀请链接 | **可搬**，邀请链接补 `invite_token` 字段 |
| 成员 / 在线 | `room_members(room_id, user_id, username, seat, joined_at, last_seen)`；15s 心跳算在线、60s 无心跳移出；开局时 `reseatMembers()` 压缩座位 | 四类角色 + 在线状态 + 禁言 / 踢人 | **概念可搬、表要改**：`seat` → `role`，补 `muted_until` / `kicked_at`；**座位压缩不要**（叙桌无座位概念） |
| 同步内核 | `room_states(room_id PRIMARY KEY, version, state)` 单条 JSON 整状态；`push` 用 `baseVersion` 乐观锁，`UPDATE ... WHERE version = ?` | `messages` 按 `seq` 增量追加 + 复合索引 `(room_id, seq)` | **不能搬，必须重写**：一个是覆盖式全量，一个是只追加日志 |
| 联机基类 | `js/online-game.js`：`OnlineGameBase` / `OnlineSession`，`queuePush()` 串行合并、`syncState()` 按 version 比对、AI 代跑、`dispose()` 防旧局回写 | 无 AI / 无棋盘 / 无回合 / 无「再来一局」 | **只保留「轮询节拍 + 串行请求」的形状**，其余删 |
| 隐藏信息裁剪 | `functions/api/_project.js`：`projectState(gameId, state, seat)` 按座位裁剪 + `mergeState()` 客户端上传时用库内真值补回 | SQL 层按 `visibility` / `visible_to` / `kp_only_keys` 过滤 | **思路可搬、代码更简**：叙桌只读下发，客户端不上传完整 state，**不需要 merge 补回** |
| 鉴权 | `getAuthUser()` 解析 `Bearer` + `sha256Hex(token)` 查 `sessions`，过期即删 | 同 | **原样沿用**，不做 HttpOnly Cookie / JWT / CSRF |
| 后台 / 图片 | `game_configs`、`card_images`（base64 存 D1）、`js/admin-*.js` 可视化编辑器 | 首版无 | **不搬** |
| 部署 | Cloudflare Pages Git 集成 + D1 绑定 | 同 | **按 PLAYBOOK §3 SOP 复用** |

## 3. 建议直接复制的文件（精确到路径）

| 来源 | 目标 | 改动 |
|---|---|---|
| `boardforge/functions/_shared.js` | `narrtable/functions/_shared.js` | 保留 `json` / `randomHex` / `sha256Hex` / `hashClientResult` / `isValidUsername` / `getAuthUser` / `createSession` / `randomRoomCode`；删 `isAdmin` / `cleanupStaleRooms`（或改成清 `ended` 房）、`ROOM_STALE_MS` 按新语义调整 |
| `boardforge/functions/api/register.js` `login.js` `logout.js` `health.js` | `narrtable/functions/api/` | 基本不动；`register.js` 补 `nickname` 字段 |
| `boardforge/d1/schema.sql` 的 `users` / `sessions` 两表 | `narrtable/d1/schema.sql` | 加 `nickname TEXT`；业务表全新设计 |
| `boardforge/js/app.js` 里的轮询骨架（`setInterval(tick, 2000)` 附近） | `narrtable/js/session.js` | 抽成「定时拉增量 + 发送后立刻回拉 + 串行请求合并」，不搬 `syncState(state, version)` 的全量覆盖 |

> Pages Functions 路由文件名不能含连字符（PLAYBOOK §8.5），用下划线或单文件多 method。例：`rooms.js`（GET 列表 / POST 建房）、`room.js`（GET 快照 / POST 动作）、`messages.js`（GET 增量 / POST 发送）。

## 4. 必须重写的部分及原因

1. **消息模型**：`messages` 表按 `seq` 自增追加，客户端带 `afterSeq` 拉增量；不用 `room_states` 整状态，也不用 version 乐观锁（追加写不会冲突，用 `client_msg_id` 唯一索引做幂等即可）。
2. **可见性裁剪**：在 `GET /api/messages` 与 `GET /api/search` 的 **SQL WHERE** 里按 `userId + role` 过滤，服务端物理不下发；不做「先发全部再由前端过滤」，也不做 `mergeState` 补回。
3. **掷骰**：服务端用 `crypto.getRandomValues` 生成并落库，客户端只展示结果（PRD §4 F4 / §13.1）。这与 boardforge「客户端跑引擎上传 state」正好相反。
4. **协议**：无 WebSocket / 无 ticket / 无帧格式；改成普通 REST JSON + `?afterSeq=` 增量轮询。
5. **角色 / 成员**：`seat` 语义换成 `role`（`owner` / `co_kp` / `player` / `spectator`），权限判定以 `room_members.role` 为唯一依据。

## 5. 代码勘察发现（跨会话有价值，勿重复踩）

1. **`test1` 目录实际已不在工作区**。根目录列表里只剩 `storyweb` / `pokequiz` / `boardforge` / `couple-list` / `fish-cat-idle` / `poke-rent` / `badminton-growth` 等。但 `boardforge/d1/schema.sql` 首行明写「复制自 test1，新增 rooms 表」，且 `_shared.js` 已是更安全的 v2 散列版 —— 所以「复制 test1」实际就是复制 boardforge 里这份演进版，反而更好。
2. **boardforge 的轮询是 2 秒**：`js/app.js:869` `state.roomTimer = setInterval(tick, 2000)`，`:887` 调 `syncState(data.state, data.version)`。
3. **`GAME-GUIDE.md` 第 13 行原话**：「实时动作类玩法不适合 2 秒 D1 轮询，需要重新评估通信方案」。反过来印证：文字跑团不是实时动作类，2 秒轮询够用；PRD §22 也自认「文字团对 100–300 ms 不敏感」。
4. **Pages Functions 不支持 cron**：`_shared.js` 注释原话「Pages Functions 不支持 cron，改为在有房间相关请求时顺带清理」。PRD §20 的 Cron Triggers（180 天到期邮件提醒、自动归档、失败落库重试）在本路线下**无法实现**，只能请求时顺带清理。
5. **boardforge 的规则引擎跑在客户端**：`_project.js` 注释明写「客户端执行动作时必须读取的数据（如抽牌堆）不能裁剪，否则盲抽会拿到占位符」。叙桌反过来，服务端权威，不留这条约束。
6. **鉴权是 `Bearer` + localStorage**，不是 HttpOnly Cookie；沿用后无需处理 CSRF / `Origin` 校验。

## 6. 建议目录结构

```
narrtable/
├─ index.html
├─ style.css
├─ js/
│  ├─ app.js           # 大厅 / 桌内主界面
│  ├─ session.js       # 2s 增量轮询 + 发送即拉 + 串行请求（借鉴 online-game.js 形状）
│  ├─ dice.js          # 前端骰式预览（与服务端同文法）
│  ├─ characters.js    # 角色卡渲染
│  └─ shared.js        # 常量、频道/角色枚举、协议字段
├─ functions/
│  ├─ _shared.js
│  └─ api/
│     ├─ health.js  register.js  login.js  logout.js
│     ├─ rooms.js    room.js      members.js
│     ├─ messages.js  dice.js
│     ├─ characters.js  audit.js
│     └─ _visibility.js  # 统一 SQL 裁剪条件，避免散落
├─ d1/schema.sql
├─ docs/               # 本仓库三份立项文档
└─ tools/              # 离线测试 + e2e 脚本
```

## 7. 沿用经验时不要一起搬过来的东西

- AI 代跑、座位压缩、再来一局、棋盘 / 回合 / 阶段状态机
- 「客户端跑引擎 + 上传整份 state」的架构假设
- `projectState` / `mergeState` 里的 merge 补回（叙桌只读下发）
- `game_configs` / `card_images` / `admin-*.js` 后台编辑器骨架
- `durable_object_id` 字段（boardforge `rooms` 表里残留，与叙桌无关）
