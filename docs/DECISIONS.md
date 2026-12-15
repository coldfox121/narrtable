# 叙桌 NarrTable · 立项决策记录

> 状态：**定稿，尚未开工**。需用户明确下达「开始开发」指令后才动代码。
> 日期：2026-12-10
> 来源：对《叙桌 NarrTable · 产品与技术 PRD v1.1》的三轮交互式评审（共 12 问）
> 配套文档：`PRD.md`（原文存档）、`BASELINE-COMPARE.md`（底座差异对比）
> 仓库：`coldfox121/narrtable`（私有），线上域名 `narrtable.pages.dev`（待部署）

---

## 1. 一句话结论

在既有 Playbook 技术栈（原生 HTML/CSS/JS + Cloudflare Pages Functions + D1 + Git 集成）上，做一个**独立新项目**「叙桌」——在线实时文字跑团平台。首版只做 M1+M2 核心体验；把 PRD 里为 Durable Objects / WebSocket / React 写的整块技术规格换成 0 元、零构建、push 即部署的可落地方案，产品层的权限模型与隐私红线原样保留。

## 2. 三轮定稿决策

### 第一轮 · 总体路线

| # | 决策项 | 结论 | 放弃的 PRD 方案 |
|---|---|---|---|
| 1 | 技术路线 | **Playbook 全栈替代**：原生 HTML/CSS/JS 无构建 + Pages Functions + D1 + Git 集成自动部署 | React 18 + Vite + TS + Tailwind、Hono Worker、Durable Objects、原生 WebSocket、R2、KV、Turnstile、Resend、`wrangler deploy` / `wrangler.toml` / GitHub Actions 双部署 |
| 2 | 首版范围 | **M1+M2 核心体验**：账号 · 建房 · 实时消息 · 骰子规则引擎 · 角色卡 · 权限裁剪 | 10 周 M1–M4 全量；PDF 逐页转图、共享标记图、历史检索导出、归档推后 |
| 3 | 登录 | **账号密码**，复制已验证的账号系统 | 邮箱验证码 + Resend 自有域名 + Turnstile 防刷 |
| 4 | 项目归属 | **独立新项目**，但抽共享层沿用 boardforge 的联机会话与按座位裁剪经验 | 并入 boardforge 作为新游戏模式 |

### 第二轮 · 技术细化

| # | 决策项 | 结论 |
|---|---|---|
| 5 | 规则引擎 | **COC7 + 通用两模板**，常用骰式：`XdY±K`、比较判定、`@属性`、`kh/kl`、括号。`N#` 连投、`adv/dis`、KP 私有自定义模板推后 |
| 6 | 审计 | **建最小审计表**：暗骰、KP 改卡、撤回、私发四类，只写不改、无删除入口、KP 可查；不做审计面板 UI |
| — | 底座来源 | （本轮要求先看代码差异对比，见 `BASELINE-COMPARE.md`） |
| — | 实时通道 | （本轮要求先讲清区别，见下节与 `BASELINE-COMPARE.md`） |

### 第三轮 · 落地细节

| # | 决策项 | 结论 |
|---|---|---|
| 7 | 实时通道 | **2s 短轮询 + 发送即拉**：拉 `?afterSeq=`，自己发完 POST 立刻回拉并乐观上屏 |
| 8 | 底座复用 | **账号 + 房间码 + 成员**：拷 `_shared.js` / auth 接口 / `users`+`sessions` / `randomRoomCode` / `rooms`+`room_members` 概念，`seat` → `role`；联机层按 `messages` 增量模型从零写，不搬 `room_states` 整状态覆盖与 version 乐观锁 |
| 9 | 功能细化 | **标准版**（详见 §5） |
| 10 | 项目命名 | `narrtable`：仓库 `coldfox121/narrtable`、Pages `narrtable.pages.dev`、D1 `narrtable-db`；中文名「叙桌」只用于 UI |

## 3. 与 PRD 的差异

### 3.1 作废（架构换掉后不再适用）

- §9 架构总览（Worker + DO + WebSocket 分层）、§9.2「一桌一个对象」、§9.3 请求路径
- §10 技术选型表、全栈 TypeScript + `packages/shared` 共享类型
- §12 实时协议全部：`/ticket` 一次性票据、`hello`/`welcome`、帧格式 `{v,e,id,seq,ts,d}`、上下行事件表、错误码
- §15 权限实现里的 `recipients()` 广播收口与 `acceptWebSocket` 身份固化
- §16 一致性 / 重连 / 幂等（先广播后落库、环形缓冲、DO alarm 退避重试、退避重连策略）
- §17.3 DO 处理路径 <5ms、单实例 ≥100 条/秒的性能预算
- §20.1 目录结构（`apps/web` + `apps/api` + `packages/shared`）、§20.2 `wrangler.toml` 绑定配置、§20.3 CI 双部署与 DO 类升级
- 所有依赖 KV / R2 / Cron Triggers / Resend / Turnstile 的条目

### 3.2 改写

| PRD 原方案 | 本版方案 |
|---|---|
| 广播前算接收集合逐个 `send` | **每个拉取请求按 `userId + role` 在 SQL 层过滤** `visibility` / `visible_to`；`kp_only_keys` 是 JSON 数组，只能在 `serializeCharacter()` **序列化阶段**剔除（PRD §15 本就如此），不进 SQL WHERE。客户端天然拿不到无权内容，不需要 `mergeState` 补回 |
| `room_states` 单条 JSON 整状态 + version 乐观锁 | `messages` 表按 `seq` **增量追加**，索引 `(room_id, seq)` 分页 |
| 客户端跑规则引擎、上传完整 state | **服务端掷骰、服务端权威**（PRD §4 F4 本就要求） |
| HttpOnly Cookie + JWT（30 天、含 `session_ver`）、校验 `Origin` | `Authorization: Bearer` + localStorage，沿用已验证实现，不处理 CSRF |
| 300 ms 消息端到端 P95（§1.3 / §7） | **本人消息 < 300 ms（乐观上屏）/ 他人消息 ≤ 2 s** |
| 定时归档、180 天到期提醒、失败落库重试（Cron Triggers） | 请求时顺带清理；不自动删房间数据、不做到期邮件 |

### 3.3 原样保留（产品底线）

- §6 权限矩阵四类角色 `owner` / `co_kp` / `player` / `spectator`（矩阵本身按本文 §9 补全动作行与状态例外，暗骰栏改写）
- §21 四条隐私断言，作为**发布硬门槛**：
  1. 暗投帧不出现在玩家连接 / 拉取结果上
  2. 私发内容不出现在第三人历史接口
  3. KP-only 字段不出现在玩家角色卡 JSON
  4. 玩家导出不含 `kp` 频道与暗骰
- §11 里 `visibility` / `visible_to` / `kp_only_keys` / `client_msg_id` 等字段设计（schema 必留）
- F1–F9 的功能定义本身

## 4. 默认口径（未逐条交互确认，无异议即生效）

1. 鉴权用 `Bearer` token + localStorage；不做 Cookie / JWT / CSRF。
2. Pages Functions 不支持 cron（boardforge `_shared.js` 注释原话：「改为在有房间相关请求时顺带清理」）→ 请求时顺带清理、**不自动删任何房间数据**（只标 `ended`）、不做 180 天到期邮件提醒。若要硬删除需另找通道并提出。
3. 昵称、首字头像、退出所有设备（`session_ver`）、移动端 <900px 三 Tab 折叠、暗色主题，按 Playbook 默认处理。
4. 静态资源 `?v=N` 全站统一递增（含 CSS 内 `url()` 与模板图片 `src`）。
5. 改任何表结构必须纯加法迁移 + 旧档先测；禁止 DROP TABLE / 清空 / 不兼容字段改名。
6. 全程 0 元，不引入第三方付费服务；凭据不入库、用完即轮换。

## 5. 首版范围：M1+M2 标准版

**做**

- 5 个频道：`main` / `ooc` / `whisper` / `kp` / `system`
- 角色卡：字段驱动、实时同步、KP 可改、KP-only 字段裁剪
- 房间：房间码、邀请链接、四类角色、状态机（`lobby`/`active`/`ended`）、密码、旁观、踢人、禁言、锁场
- 消息：行内标记、`@提及`、撤回、未读、在线状态（基础版）
- 规则引擎：COC7 + 通用两模板、常用骰式、服务端掷骰
- 审计：最小审计表（四类事件）

**推后**

- PDF 模组逐页转图、共享标记图、历史检索与导出、归档
- 角色卡多卡切换 / 导入导出 / 派生公式
- `N#` 连投、`adv/dis`、KP 私有自定义模板、DND5e 模板
- 审计面板 UI、公开招募大厅、语音、战术网格

## 6. 验收口径变更

| 项 | PRD | 本版 |
|---|---|---|
| 消息延迟 | 端到端 P95 ≤ 300 ms | 本人 < 300 ms / 他人 ≤ 2 s |
| 单桌规模 | 2–12 人 | 2–12 人（不变） |
| 私密内容越权下发 | 0 泄漏 | 0 泄漏（四条隐私断言自动化，不变） |
| 单房可回看历史 | 1 万条 | 首版不设上限，按 `seq` 分页；1 万条上限待后续 |
| 从建桌到开团 | ≤ 5 分钟 | 沿用 |

## 7. 开工前待办

1. 向用户索要 Cloudflare API Token（权限：Pages Edit + D1 Edit）；GitHub 侧 `gh` 已登录，无需 Token。
2. 按 PLAYBOOK §3 SOP：新建 `D:\TREA_project\narrtable` → 复制账号骨架 → 建 D1 `narrtable-db` 并执行 schema → 建 Pages（**Git 集成**，`build_command` / `destination_dir` / `root_dir` 全为空、仓库禁 `wrangler.toml`）→ 绑定 D1 → 触发部署 → 端到端验证。
3. 仓库建好后把 `docs/` 三份文档一并纳入版本管理。
4. 正式建库前重拉一次 PRD 原文，核对 §11 `characters` 表完整 DDL。

## 8. PRD 本身的疑点（建议定稿时修）

| # | 问题 |
|---|---|
| 1 | 标题写「PRD v1.0」，正文写「文档版本 v1.1（已定稿）」，版本号不一致 |
| 2 | §8 写「§21 验收清单全绿」，但 F1–F9 的验收判据实际在 §4，§21 是测试与验收 |
| 3 | 房间码「有效期内不复用」未定义有效期与回收规则 |
| 4 | F2 状态机含「已归档」，但 §14 REST 接口里没有归档接口（推测由 Cron 自动，本版做不到） |
| 5 | §1.3「10 人单桌稳定同玩」与 §1「2–12 人」、§17.1「单桌连接 12」口径不一（不矛盾，但需统一表述） |
| 6 | §23「可安装 PWA」与「不做离线完整离线可用」措辞略冲突 |
| 7 | §19「DO 请求约 250 万次 $1 以内」的成本估算偏乐观 |
| 8 | §11 `characters` 表 DDL 在在线抓取的转换结果里被截断，已用原始 HTML 还原核对 |
| 9 | §14 `/rooms/:id/start` 用途写「KPL 开始团」（typo，应为「KP 开始团」） |
| 10 | §9.4「**付费：房间与模组已有 owner 归属…」缺起始 `**`，Markdown 渲染会坏 |
| 11 | §6 玩家暗骰栏与 F4 矛盾、§6 自称唯一权威却漏动作行、channel 与 visibility 双维度未绑定、`self` 无落点、ended 态规则冲突 —— 详见 §9 |
| 12 | 房间码「有效期内不复用」未定义有效期：本版因「不自动删房间数据」而实际永不复用，疑点自动消解 |

---

## 9. §6 复查定稿（2026-12-15）

> 用户以 `#s6` 锚点要求复查全文后新增的一轮确认（4 问）。以下为定稿结论，**优先级高于本文前面章节与 PRD 原文**；本轮仍未动任何代码。

### 9.1 四项拍板

| # | 疑问 | 定稿 |
|---|---|---|
| 13 | 玩家暗骰可见性（§6 与 F4 冲突） | **按 F4：投骰人 + 全体 KP 可见**。§6 矩阵该栏改写为「✓（暗骰仅本人与 KP 可见）」；§15 `case 'kp'` 不含骰者的写法按本版 SQL 谓词重做 |
| 14 | §6 矩阵补全程度 | **补全动作行 + 状态例外**：补撤回/编辑、授予 co_kp、移交房主、已读上报、查看类默认放行规则，并写明「提权仅 owner」；ended 态例外一并补齐 |
| 15 | ended 态 KP 能否发消息 | **KP 可发、玩家只读**。照 F2 正文：ended 后仅 owner/co_kp 可发 main 与发放收尾、可导出；玩家与旁观者全只读、输入框置灰。F2 验收判据改述为「玩家发送返回只读错误」，`room.readonly` 对非 KP 生效 |
| 16 | 短轮询免费额度 | **按本人试用规模，先不改**。首版实际只有本人试用，请求量远低于 10 万次/天；2s 固定轮询照做。额度账作为放量前必须复核的风险项记录 |

### 9.2 生效的权限矩阵补全（在 §6 原 17 行之后追加）

| 动作 | 房主 | 助理 KP | 玩家 | 旁观者 |
| --- | --- | --- | --- | --- |
| 撤回自己的消息（5 分钟内） | ✓ | ✓ | ✓ | ✗ |
| 撤回他人消息 | ✓ | ✓ | ✗ | ✗ |
| 编辑消息 | ✓ | ✓ | 仅自己 | ✗ |
| 授予 / 撤销助理 KP | ✓ | ✗ | ✗ | ✗ |
| 移交房主 | ✓ | ✗ | ✗ | ✗ |
| 上报已读位置 `read{seq}` | ✓ | ✓ | ✓ | ✓ |
| 查看成员 / 角色卡 / 标记图 / 场景 | ✓ | ✓ | ✓（KP-only 字段剔除） | ✓ |
| ended 态发 main / 发放收尾 | ✓ | ✓ | ✗ | ✗ |

**完备性规则**：未列出的查看类动作默认全员可读（含旁观者）；未列出的写入类动作默认 ✗。「提权仅 owner」为硬规则，co_kp 不得授予 co_kp、不得移交房主。撤回与编辑不改变 `visibility` / `visible_to` / `payload`，只改 `content` 展示并写审计（沿用 §6「可见性写入时确定、之后不可修改」）。

### 9.3 channel × visibility 强绑定（隐私红线）

`channel` 与 `visibility` 是 PRD 里重复的两个维度，本版规定**只允许以下组合，其余组合服务端直接拒绝**，杜绝 `channel=kp` 误写 `visibility=all` 导致的泄漏（§15 `case 'all': return all; // 含旁观` 正是隐患来源）：

| channel | 允许的 visibility | 可见集合 |
| --- | --- | --- |
| `main` / `ooc` | `all` | 全桌含旁观 |
| `whisper` | `whisper` | `visible_to` 收信人 + 发送者 + 全体 KP |
| `kp` | `kp` | owner + co_kp |
| `system` | 按事件预设固定值 | 不允许客户端指定；每个 system 事件登记一个预设 visibility |

- **玩家暗骰**：结果消息 `visibility=whisper`、`visible_to=[投骰人本人]`、`channel=system`；另发一条 `visibility=all` 的占位消息「某人进行了一次暗投」，**占位消息 payload 不含骰面与结果**。
- **KP 暗骰**：结果消息 `visibility=kp`；玩家侧只有占位消息。
- **`self` 取值**：本版**保留枚举但不启用**——F7「仅 KP 预演（自己预演确认）」与 §11 `handouts.visibility` 注释 `all|whisper|kp` 的歧义，随 PDF 模组/发放整体推后而消解；首版不写 `self` 分支。
- 下发收口从 `recipients()` 换成 `functions/api/_visibility.js` 的 `visiblePredicate(userId, role)`：所有读取（增量消息、房间快照、角色卡、审计、将来的导出）统一走它；`kp_only_keys` 在 `serializeCharacter()` 剔除。**「单点收口」仍是代码评审硬规则**，只是收口点变了。

### 9.4 本版生效的默认取值表（替代 PRD §23）

§23 写着「开发直接按此实现」，但其中多项已被推翻。以下为**本版唯一生效**的取值，开工按此表，不再回看 §23：

| 事项 | 本版取值 |
| --- | --- |
| 平台名 | 叙桌 NarrTable（中文仅用于 UI；`narrtable` 用于域名与代码） |
| 单桌人数 | 默认 6、上限 12（服务端常量，前端只读） |
| 登录 | 账号密码（boardforge 演进版）：`Bearer` + localStorage、30 天会话；**无邮箱验证码 / Resend / Turnstile** |
| 实时 | 2s 短轮询 + 发送即拉；本人 < 300 ms / 他人 ≤ 2 s |
| 频道 | `main` / `ooc` / `whisper` / `kp` / `system` 五个 |
| 规则引擎 | COC7 + 通用两模板、常用骰式、服务端掷骰；DND5e / `N#` / adv-dis / 私有模板推后 |
| 模组 / PDF / 标记图 | 首版不做（PDF 体积与渲染位置等参数随之作废） |
| 移动端 | < 900 px 三 Tab 折叠；**不做 PWA 安装**（消解 §23 措辞冲突） |
| 发信 | 无（不做 Resend、不做 180 天到期邮件） |
| 配额 | 首版按 §17.2 做简单频控，不做独立配额表与配额 UI |
| 历史保留 | 不自动删房间数据（只标 `ended`）；无 180 天提醒、无 `purge_at` 到期逻辑；归档推后 |
| 审计 | 最小审计表四类事件、只写不改、KP 可查；不做面板 UI |
| 状态机 | `lobby` / `active` / `ended`（`archived` 推后） |

### 9.5 架构空白的实现约定（我按默认处理，有异义请纠偏）

PRD 靠 DO 单线程掩盖、换 D1 后必须补的四件事，均为**建库/写代码时落实**，不另占确认轮次：

1. **seq 分配**：无 DO 后，在 D1 事务内用 `UPDATE rooms SET seq_counter = seq_counter + 1 ... RETURNING seq_counter`（或等价乐观锁重试）分配，再 `INSERT messages`；保证同房不重号。具体写法开工时用 D1 实测确认，不预设。
2. **已读游标**：PRD §11 无此表，但首版要做「未读」，**纯加法新增** `read_cursors(room_id, user_id, channel, last_read_seq, updated_at)`。
3. **幂等覆盖**：`ux_msg_room_client` 唯一索引保留并**扩展到所有写事件**（`dice.roll` / `char.update` / `handout.issue` 等均带 `client_msg_id`）；`messages_fts` 首版不建（检索已推后）。
4. **账号密码连锁**：`users` 用 boardforge 的 `username / pass_hash / salt` 并**加 `nickname TEXT`**；注册时昵称默认取 `username`、可在设置页改；「退出所有设备」用 `DELETE FROM sessions WHERE user_id = ?`（boardforge 无 `session_ver`，不加该列以免引入未验证机制）；**不建 `email` 列**，F1「昵称默认取邮箱前缀」作废，§18 中依赖邮件/举报的条目随发信推后。
5. **额度复核**：若将来达到 PRD §19 内测规模（约 28.9 万次/天、免费额度 2.9 倍），必须先复核并启用自适应降频（页面隐藏暂停、无新消息拉长间隔、在线状态合并进轮询响应），再放量。
