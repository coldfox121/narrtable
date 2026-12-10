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
| 广播前算接收集合逐个 `send` | **每个拉取请求按 `userId + role` 在 SQL 层过滤** `visibility` / `visible_to` / `kp_only_keys`；客户端天然拿不到无权内容，不需要 `mergeState` 补回 |
| `room_states` 单条 JSON 整状态 + version 乐观锁 | `messages` 表按 `seq` **增量追加**，索引 `(room_id, seq)` 分页 |
| 客户端跑规则引擎、上传完整 state | **服务端掷骰、服务端权威**（PRD §4 F4 本就要求） |
| HttpOnly Cookie + JWT（30 天、含 `session_ver`）、校验 `Origin` | `Authorization: Bearer` + localStorage，沿用已验证实现，不处理 CSRF |
| 300 ms 消息端到端 P95（§1.3 / §7） | **本人消息 < 300 ms（乐观上屏）/ 他人消息 ≤ 2 s** |
| 定时归档、180 天到期提醒、失败落库重试（Cron Triggers） | 请求时顺带清理；不自动删房间数据、不做到期邮件 |

### 3.3 原样保留（产品底线）

- §6 权限矩阵四类角色 `owner` / `co_kp` / `player` / `spectator`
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
