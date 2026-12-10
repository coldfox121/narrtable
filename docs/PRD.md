# 叙桌 NarrTable · 产品与技术 PRD v1.1

> 在线实时文字跑团平台 · 产品需求说明 + 技术实现说明 · 第一版（含 PDF 模组）
> 原文：https://4mp6vkegj9u2v.doubao.link/app/app_17kqa73gqnq
> 归档：2026-12-10，由分享页 `<main>` 语义化 HTML 还原为 Markdown（含完整 DDL 与代码块）
>
> **本文为 PRD 原文存档，不代表本项目最终实现方案。**
> 实际技术路线、范围与验收口径以 [DECISIONS.md](DECISIONS.md) 为准；
> 底座复用与重写边界见 [BASELINE-COMPARE.md](BASELINE-COMPARE.md)。

---

- 文档版本：v1.1（已定稿）
- 面向读者：产品、前端、后端、测试
- 交付形态：响应式 Web（PWA 可选）
- 部署环境：Cloudflare 全栈
- 第一版周期：10 周（M1–M4）
- 单桌规模：2–12 人

本文档是一份可以直接开工的说明书：产品部分定义第一版做什么、做成什么样、怎么判断做完；技术部分定义数据怎么存、消息怎么传、权限怎么拦、代码怎么放。技术人员不需要额外会议即可按此产出可运行的产品。

## 01 产品概述

### 1 .1 一句话定义

叙桌是一个给桌游玩家用的**在线实时文字跑团工作台**：KP 在里面备团、发场景、暗投骰子，玩家在里面扮演、说话、看线索，一桌人靠一个房间页把整场团跑完，结束后留下完整可回看、可导出的记录。

### 1 .2 要解决的问题

现在的中文文字团基本靠「QQ 群 / 微信群 + 骰子机器人 + Excel 角色卡 + PDF 模组」拼起来，四个高频痛点：

- **信息管不住**：暗投、私聊线索、KP 独有内容全靠人肉私聊，漏发一次就剧透，KP 也没法确认玩家到底看到没有。
- **角色卡是散的**：Excel 各自保管，改一次数值就要群里喊一遍，SAN 掉了没人知道。
- **模组是断的**：模组在 PDF 里，发一段就要切一次文件，场景推进到哪一步全凭记忆。
- **记录留不住**：群聊被刷走之后，想复盘、想写战报、想续团，都得翻几百页聊天记录。

叙桌把这四件事收进一个房间：权限由服务端强制、角色卡实时同步、模组按场景一键发放、全过程按序落库可导出。

### 1 .3 第一版要达成的目标

≤5 分钟从建桌到开团

10 人单桌稳定同玩

300 ms消息端到端 P95

0 泄漏私密内容越权下发

1 万条单房可回看历史

### 1 .4 不做什么

第一版明确不包含：语音 / 视频通话、公开招募大厅与好友关系、付费订阅、模组商城与版权内容分发、战术网格战斗图、原生 App、对外开放 API。这些能力已经在架构上留了位置（见 §9.4），但不进入本次开发范围。

## 02 用户与核心场景

### 2 .1 三类人

| 角色 | 他要做的事 | 他最怕什么 |
| --- | --- | --- |
| KP（主持） | 备团、控节奏、发线索、暗投、裁决、收场 | 剧透、漏发、玩家看不到自己该看的东西 |
| 玩家 | 扮演角色、描述行动、投骰、私聊 KP、看线索 | 角色卡对不上、骰子被质疑、断线丢剧情 |
| 旁观者 | 只看不说话，学习带团 | 看到不该看的内容 |

### 2 .2 一场团的完整路径

- **备团**：KP 在模组库里新建或导入模组，按章 / 场景 / 小节整理内容。
- **建桌**：选规则模板（COC7 / DND5e / 自定义）、定人数上限、绑定模组，拿到房间码与邀请链接。
- **入桌**：玩家用链接进入，选一个角色卡（新建或导入），进入准备区闲聊。
- **开团**：KP 点「开始」，房间进入进行中，发放第一场景底图与开场白。
- **推进**：KP 翻剧本面板 → 点发放 → 公开或私发；玩家投骰，KP 暗投；地图上拖动标记示意位置。
- **收场**：KP 点「结束」，房间转只读，全员可导出战报。

### 2 .3 三条高频操作路径

**KP 发一条私密线索**：剧本面板选中场景 → 点「私发」→ 勾选 2 名玩家 → 弹窗可加一句提示语 → 确认。消息流出现一张仅这 2 人与全体 KP 可见的卡片。

**玩家做一次技能检定**：点角色卡上的「侦查 65」→ 发送，自动生成 `1d100<=65` 检定，服务端算出「困难成功」，全桌看到骰子卡，结果与分级一并展示。

**KP 暗投一次**：骰子输入框勾选「暗投」→ 发送，只有 KP 与投骰人可见，玩家侧只看到「KP 进行了一次暗投」的占位提示。

## 03 版本范围

| 模块 | 第一版包含 | 留给后续 |
| --- | --- | --- |
| 账号 | 邮箱验证码登录、昵称、全局身份 | 第三方登录、好友、关注 |
| 房间 | 建房、房间码 / 邀请链接、准备区、开始、结束、归档 | 公开招募、报名审核、排期 |
| 实时消息 | 剧情、场外、私聊、KP 频道、系统事件、撤回、在线状态 | 语音、表情包商店、贴纸 |
| 骰子 | 完整骰式、明骰暗骰、规则模板自动分级、角色卡快捷投 | 骰子特效、连投、宏命令 |
| 角色卡 | 模板驱动字段、实时同步、KP 可改、JSON 导入导出 | 多卡同时上场、自动战斗结算 |
| 共享标记图 | 底图上传、多场景切换、标记增删改拖、与角色绑定 | 网格、测距、视野遮罩、战争迷雾 |
| 模组 | Markdown / JSON / PDF 导入（PDF 逐页转图）、章场景树、一键发放、多桌复用 | 版本对比、协作编辑、模组市场、扫描件 OCR |
| 历史 | 分页回看、关键词检索、Markdown / 文本导出 | AI 战报生成、时间轴动画回放 |

## 04 功能需求

每条需求给出目标、规则、边界与验收判据。F 编号在后续迭代与测试用例中直接引用。

### F1账号与身份

用最少的门槛拿到一个稳定身份，让角色卡、模组、历史都能归属到人。

- 邮箱验证码登录：6 位数字，10 分钟有效，同邮箱 60 秒内不可重发，连续 5 次输错锁定 15 分钟。
- 首次登录自动建号，昵称默认取邮箱前缀，可在设置页修改（2–16 字，同房内重名自动加序号）。
- 登录态有效期 30 天，可主动「退出所有设备」。
- 进入房间必须登录；旁观者同样需要登录，仅权限更低。
- 头像不开放上传，用昵称首字生成纯色圆形头像（颜色由用户 ID 哈希决定，保证同桌可区分）。

**验收判据**

- 新用户从点登录到进入房间 ≤ 60 秒，只输入邮箱和验证码两项。
- 重发冷却、错误锁定在客户端有明确倒计时提示。

### F2房间（桌）

建房一次、入桌一次，把一桌人凑齐并明确谁说了算。

- **建房向导**：桌名（2–30 字）、规则模板（必选）、人数上限（2–12，默认 6）、是否允许旁观、房间密码（可选，4–12 位）、绑定模组（可选）。
- **房间码**：6 位，字符集 `23456789ABCDEFGHJKLMNPQRSTUVWXYZ`（去掉 0/O/1/I），全局唯一，有效期内不复用。
- **邀请链接**：`/join/{token}`，永久有效，KP 可「重新生成」使旧链接立即失效。
- **四类成员角色**：房主（owner，唯一）、助理 KP（co_kp，由房主授予，除删房外拥有全部 KP 权限）、玩家（player）、旁观者（spectator）。
- **房间状态机**：准备中 → 进行中 → 已结束 → 已归档。结束后全员只读，仅 KP 可继续发放收尾内容与导出；归档后不可再进入实时房间，只能查看历史。
- **容量**：入座人数达到上限后，新来的只能以旁观者进入（若开启旁观），否则提示「桌已满」。
- **权限动作**：踢人（可设禁言 10 分钟 / 本次团）、移交房主、结束房间、删房（仅 owner，需二次确认）。

**验收判据**

- 第二个用户拿到房间码后 3 步内进入准备区。
- 人数上限、密码、旁观开关在服务端生效，绕过前端直接调用接口同样被拒。
- 结束房间后玩家发送任意消息均返回只读错误，页面输入框置灰。

### F3实时消息

一桌人的主要体感就在这里：发出去马上到，该看的能看到，不该看的看不到。

#### 频道

| 频道 | 可见范围 | 用途 |
| --- | --- | --- |
| main | 全桌（含旁观） | 剧情叙述、角色台词、行动描述 |
| ooc | 全桌（含旁观） | 场外闲聊、规则讨论，与剧情分开 |
| whisper | 发送者 + 指定收信人 + 全体 KP | 玩家私聊 KP 或玩家之间 |
| kp | 全体 KP 与助理 KP | KP 内部讨论、控场备注 |
| system | 按事件各自定义 | 加入离开、投骰、发放、状态变更 |

#### 规则

- **消息类型**：文本、骰子、角色卡变更、地图事件、发放卡片、系统提示。前端按类型渲染不同卡片样式。
- **内容格式**：纯文本，支持四种行内标记：`*斜体*`、`**加粗**`、``等宽``、`> 引用`；不解析 HTML，不渲染外链图片（图片走上传后生成附件卡片）。单条上限 4000 字符。
- **@提及**：输入 `@` 弹出同桌成员列表，被提及者消息条目高亮，未读计数 +1。
- **撤回**：发送后 5 分钟内可撤回，消息位置保留「已撤回」占位；编辑仅限 KP 与自己，留痕写入审计。
- **顺序**：全部消息携带服务端单调递增的 `seq`，客户端按 seq 排序渲染，不依赖本地时间。
- **在线状态**：成员列表显示在线 / 离线 / 输入中（输入中 3 秒节流上报，8 秒无更新自动消失）。
- **禁言与锁场**：被禁言玩家发送被拒并提示剩余时长；KP 可开启「锁场」，此时仅 KP 可发 main 频道，用于剧情关键节点防止刷屏。
- **未读**：切换频道或离开页面时记录已读到某个 seq，回来显示「有 N 条新消息」分隔线。

**验收判据**

- 同区域两客户端互发，P95 端到端 ≤ 300 ms，无乱序。
- whisper 消息在第三名玩家的连接上不出现（抓包验证，不依赖前端隐藏）。
- 撤回后刷新页面，消息仍显示为已撤回状态，原文只出现在审计里。

### F4骰子与规则引擎

骰子必须由服务端掷，并且能按 KP 选的规则模板直接给出「这是什么结果」，而不是让人再心算一遍。

#### 支持的骰式

| 写法 | 含义 | 示例 |
| --- | --- | --- |
| `XdY` | X 颗 Y 面骰 | `3d6` |
| `XdY±K` | 加修正值 | `1d20+5` |
| `N#expr` | 重复 N 次并列出全部结果 | `3#1d6` |
| `kh / kl` | 保留最高 / 最低若干颗 | `4d6kh3` |
| `<= / >= / < / > / =` | 目标值判定 | `1d100<=65` |
| `adv / dis` | 优势 / 劣势（规则模板映射为具体骰法） | `adv 1d20+3` |
| `@属性` | 引用角色卡属性值 | `1d100<=@侦查` |
| `( )` | 分组与优先级 | `(2d6+1)*2` |

#### 明骰与暗骰

- **明骰**：全桌可见，含骰面明细、总和、判定分级。
- **KP 暗骰**：仅全体 KP 可见；玩家侧只看到「KP 暗投了一次」不含量纲的占位。
- **玩家暗骰**：仅投骰人与全体 KP 可见，用于玩家不想公开的检定。
- 所有暗骰完整结果写入审计日志，KP 可在审计面板回查，不可删除。

#### 规则模板驱动的自动分级

- 建房时选定模板，模板决定：角色卡字段结构、检定的骰型与目标值来源、结果分级阈值、派生属性公式、奖励 / 惩罚骰规则。
- 内置 **COC7**（技能检定输出大成功 / 极难 / 困难 / 常规 / 失败 / 大失败，支持奖励骰与惩罚骰、SAN 检定、成长标记）、**DND5e**（d20 + 修正对抗 DC，优势劣势、暴击提示、伤害骰）、**通用**（只算总值与成功 / 失败）。
- KP 可复制内置模板后改阈值与字段，保存为私有自定义模板。
- 房间可在进行中切换模板，切换只影响之后的判定，历史消息保留当时的模板与结果快照。
- 检定结果可携带「应用到角色卡」的后续操作（如 SAN 扣减建议值），由骰者或 KP 一键确认，不自动改卡。

**验收判据**

- 骰式解析覆盖上表全部写法，非法表达式返回明确报错而非静默失败。
- COC7 下技能 65、掷出 13，判定为「困难成功」；掷出 96 且技能 65，判定为「大失败」。
- 同一房间 10 人同时投骰，结果 seq 不重复、不丢失，广播给全部有权查看者。
- 暗骰结果不出现在非 KP 客户端的任何响应体或 WebSocket 帧中。

### F5角色卡

让「我的角色现在是什么状态」只有一个版本，全桌随时看到同一个数。

- **字段驱动**：字段由规则模板定义，支持数值、文本、长文本、列表、勾选、计算字段（只读派生）。COC7 默认给出九大属性、技能表、SAN/HP/MP/DB/幸运；DND5e 给出六维、豁免、技能、AC、HP、法术位。
- **一卡一人**：玩家在桌内可拥有多张卡，但同一时刻只有一个「当前扮演角色」，切换会广播一条系统事件。
- **编辑权限**：卡主可改自己的常规字段；KP 可改全桌任何字段，改动在审计里记一条「KP 修改 X 的 Y 从 a 到 b」。
- **敏感字段**：字段可标记为「仅 KP 可见」（如秘密、真实身份、暗线动机），这类字段不下发给非 KP 客户端。
- **实时同步**：任何字段变更在 300 ms 内同步到全桌对应视图，KP 侧有「全桌角色卡」总览。
- **派生与联动**：模板公式自动算派生值（如 HP = ⌊(CON+SIZ)/10⌋）；SAN 变动超阈值时提示「临时疯狂检定」。
- **导入导出**：JSON 结构导出与导入；导入时字段不匹配给出映射提示，多余字段存为「自定义扩展」不丢数据。

**验收判据**

- KP 修改 SAN 后，玩家侧 300 ms 内看到新值且提示条出现。
- 标记为 KP-only 的字段不出现在玩家客户端响应中。
- 导出 JSON 再导入到同模板房间，字段值完全一致。

### F6共享标记图

用一张可拖动的底图把「谁在哪」说清楚，替代在聊天里描述方位。

- **底图**：房间内每个场景可绑定一张底图（PNG / JPG / WebP，≤10 MB，长边 ≤4096 px），支持多场景各一张，切换场景时换图。
- **标记种类**：圆点、方块、箭头、文字标签；可设颜色与大小；每个标记可绑定一张角色卡，随后者名字显示。
- **操作**：KP 默认可增删改任意标记；玩家默认只能移动自己绑定角色的标记；KP 可一键放开「玩家自由放置」。
- **同步**：拖动过程中以 20 次 / 秒节流上报，服务端 25 ms 合并窗口取最新位置后广播，松手强制广播终态。
- **视图**：缩放、平移默认各自独立；KP 可开「同步视图」，全桌锁定到 KP 的画面，用于战斗布局讲解。
- **快照**：切换场景时保存该场景全部标记位置，切回来恢复。

**验收判据**

- 两人同时拖动不同标记，互相看到对方移动，无回弹卡顿。
- 玩家尝试拖动他人标记被服务端拒绝并提示。
- 切走场景再切回，标记位置与切换前一致。

### F7模组管理

让 KP 的备团内容留在平台里，发一段不用切文件，还能反复开团；PDF 模组也能直接进桌。

- **模组结构**：模组 → 章 → 场景 → 小节，三层树。小节有两种类型：**文本节**（Markdown 正文 + 附件）与**页面节**（PDF 的某一页，以图片呈现）。
- **导入 Markdown**：上传 `.md`，按标题层级自动切树（`#` 章、`##` 场景、`###` 小节），正文原样保留；也可粘贴纯文本后手工切分。
- **导入 JSON**：完整结构往返，含节点顺序、附件引用与页面引用。
- **导入 PDF**：上传后由浏览器逐页渲染成图片并逐页上传，服务端只做校验与登记。每一页成为一个「页面节」，按 PDF 原书签 / 大纲自动归章；没有大纲时每 10 页归一章，KP 可手工调。链路见 §9.5。
- **文字层**：PDF 自带内嵌文本层时一并提取保存，仅用于 KP 侧检索；扫描件没有文本层，该页按标题索引，v1 不做 OCR。
- **KP 剧本面板**：双栏视图，左树右内容（文本节显示 Markdown，页面节显示整页图），每节三个按钮：公开、私发、仅 KP 预演；当前场景有「进行中」标记，可一键切到下一节。
- **发放（handout）**：把某节内容作为卡片送入消息流，可附加一句提示语。文本节发正文；页面节发**图片卡**（先缩略图、点击加载原图），一次最多合并 8 页。三种可见性：公开（全桌）、私发（勾选指定玩家）、仅 KP（自己预演确认）。
- **快照**：发放时冻结当次文本与图片引用，之后改模组不影响已发放内容。
- **复用与版本**：同一模组可绑定多个房间，各房间独立记录推进到哪一节；内容编辑后版本号 +1，房间内显示「本桌使用 v3」。

#### PDF 与图片的体积约束

| 项目 | 上限 | 说明 |
| --- | --- | --- |
| 原始 PDF | ≤80 MB，≤500 页 | 超限拦截并提示按分册拆分模组 |
| 整页渲染图 | 长边 2048 px，单张 ≤1.2 MB | WebP 质量 75；纯文字页可降到 1600 px |
| 单页缩略图 | 长边 320 px，≤60 KB | 树预览与消息卡先用缩略图 |
| 单次发放 | ≤8 页 | 超过拆成多次发放，避免一条消息过重 |
| 单模组占用 | ≤300 MB | 接近上限时提示清理未使用页图 |
| 单账号模组存储 | ≤2 GB | 超额后禁止新增导入，不影响已有模组 |
| 上传并发 | 2 页同时 | 逐页上传、单页失败可单独重试，支持续传已完成的页 |

**验收判据**

- 导入 100 页、40 MB 的 PDF，全部页图生成成功，树结构正确，失败页可单独重试且不影响其他页。
- 发放 3 页作为一次图片卡，玩家侧先出缩略图，点开后原图加载 ≤1 s（同区域）。
- 超过 80 MB 或 500 页的文件被拦下，提示明确说明原因与拆分建议。
- 为新人玩家私发某页，其他玩家在消息流与历史检索中都查不到。

### F8历史、检索与导出

散场之后还能用的东西，才是这一桌真正的产出。

- **回看**：消息流按 seq 分页，默认每页 50 条，向上滚动加载更早内容；可输入 seq 或时间跳转。
- **筛选**：按频道、类型（文本 / 骰子 / 发放 / 地图 / 系统）、发言人、时间区间组合过滤。
- **检索**：本房关键词搜索，只返回请求者有权查看的消息；KP 还可检索模组内文本节与 PDF 内嵌文本层，定位到具体页。
- **导出**：Markdown 与纯文本两种；KP 导出含暗骰与 KP 频道，玩家导出自动剔除无权内容；导出文件带桌名、模组名、规则模板、起止时间、参与者列表。
- **容量**：单房保留 10000 条消息（超出后新消息照常发送，进入归档分段，历史仍可全量查看）。
- **保留期**：房间结束后数据保留 180 天，到期前 7 天邮件提醒 KP 导出。

**验收判据**

- 1 万条消息的房间里，翻到最早一条耗时可接受（每页请求 < 300 ms）。
- 玩家导出的文件不含任何 whisper、暗骰与他人私发内容。
- 导出 Markdown 在常见编辑器中打开排版正常，骰子以代码块呈现。

### F9审计与控场

KP 需要能证明「我发过、他看过、谁改了什么」。

- **审计范围**：加入 / 离开、角色变更、暗骰、私发、角色卡被他人修改、撤回、禁言、踢人、模板切换、房间结束。
- **可见性**：全体 KP 可查；玩家只能看到与自己相关的条目。
- **不可篡改**：审计条目只写不改，无删除入口。
- **控场工具**：锁场（仅 KP 发言）、禁言、静默推送（暂停所有非 KP 消息推送，用于 KP 长段叙述）、一键收尾（结束前发布结语卡片）。

**验收判据**

- KP 暗投后，审计面板出现该条目，玩家侧无任何可见痕迹。
- 锁场期间玩家发送被拒且提示原因，解除后立即恢复。

## 05 页面与交互

### 5 .1 页面清单

| 页面 | 核心内容 |
| --- | --- |
| 登录页 | 邮箱输入 + 验证码，一行说明产品是什么，底部隐私与条款 |
| 我的桌面 | 三块：我的房间（进行中 / 准备中 / 已结束）、我的角色卡库、我的模组库 |
| 建房向导 | 三步：基本信息 → 规则与人数 → 选模组，最后给房间码与邀请链接 |
| 桌内主界面 | 三栏：左成员与角色卡、中消息流、右场景图与发放面板 |
| 剧本面板 | 仅 KP：章节树 + 内容阅读 + 发放操作 + 当前进度 |
| 模组编辑器 | 树结构编辑 + Markdown 编辑 + PDF 导入进度与页图预览 + 失败页重试 + 附件管理 + 版本信息 |
| 历史与导出 | 筛选条 + 时间线 + 导出按钮 |
| 设置 | 昵称、通知偏好、退出所有设备、数据导出与删除 |

### 5 .2 桌内主界面布局

- **左栏（220 px）**：成员列表（在线状态、角色标识、KP 徽标）+ 我的角色卡折叠面板 + 「全桌角色卡」入口（仅 KP）。
- **中栏（自适应）**：消息流，顶部频道切换（剧情 / 场外 / 私聊 / KP），底部输入区含格式条、可见性选择器、骰子按钮。
- **右栏（360 px）**：当前场景底图与标记图、发放卡片历史、当前场景名与进度；可折叠。
- **移动端（< 900 px）**：三栏收为三个 Tab（桌上 / 人物 / 场景），输入区固定底部，键盘弹出时消息流自动滚到底。
- **输入区可见性选择器**：默认「公开」，可切「仅 KP」「私聊（选人）」「暗投」；选择器状态直观显示当前发送范围，避免误发。

### 5 .3 关键交互约定

| 交互 | 行为 |
| --- | --- |
| 发送 | Enter 发送、Shift+Enter 换行；发送后输入框立即清空，消息先以「发送中」淡色呈现，收到服务端回执后转正常态 |
| 发送失败 | 消息条标红并提供「重试」与「删除」，不被静默丢弃 |
| 骰子卡 | 展示表达式、每颗骰面、总和、判定分级；点开可看计算过程；可一键「应用到角色卡」 |
| 发放卡 | 文本节：标题为场景名，正文折叠，点击展开全文。页面节：缩略图铺排，点击单页进全屏查看器（可缩放、左右翻页）。私发卡右上角标注可见人数 |
| 断线 | 顶部黄条「连接中断，正在重连（第 N 次）」，输入框禁用；恢复后自动补发未送达消息并拉到断线后的消息 |
| 空态 | 准备区展示「等待 KP 开团」与当前成员；房间无消息时给出三步引导 |

## 06 权限与可见性规则

这张表是服务端的唯一权威，前端只用来决定按钮显不显示。任何一条「✗」在后端都要真的拒绝，不能只靠隐藏。

| 动作 | 房主 | 助理 KP | 玩家 | 旁观者 |
| --- | --- | --- | --- | --- |
| 发 main / ooc | ✓ | ✓ | ✓ | ✗ |
| 发 whisper | ✓ | ✓ | ✓ | ✗ |
| 查看 kp 频道 | ✓ | ✓ | ✗ | ✗ |
| 投明骰 / 暗骰 | ✓ | ✓ | ✓（暗骰仅 KP 可见） | ✗ |
| 改自己角色卡 | ✓ | ✓ | ✓ | ✗ |
| 改他人角色卡 | ✓ | ✓ | ✗ | ✗ |
| 看 KP-only 字段 | ✓ | ✓ | ✗ | ✗ |
| 发放：公开 | ✓ | ✓ | ✗ | ✗ |
| 发放：私发 / 仅 KP | ✓ | ✓ | ✗ | ✗ |
| 编辑标记 | ✓ | ✓ | 仅自己绑定角色 | ✗ |
| 切换场景 / 底图 | ✓ | ✓ | ✗ | ✗ |
| 禁言 / 踢人 | ✓ | ✓ | ✗ | ✗ |
| 锁场 | ✓ | ✓ | ✗ | ✗ |
| 开始 / 结束房间 | ✓ | ✓ | ✗ | ✗ |
| 导出全量（含暗骰） | ✓ | ✓ | ✗（仅自己可见部分） | ✗ |
| 删除房间 | ✓ | ✗ | ✗ | ✗ |
| 查看审计 | ✓ | ✓ | 仅自己相关 | ✗ |

可见性只有四种取值：`all`（全桌）、`kp`（全体 KP）、`whisper`（指定用户集合）、`self`（仅自己）。一条消息在写入时确定可见性，之后不可修改；撤回不改变可见性，只改变内容展示。

## 07 非功能要求

| 维度 | 要求 |
| --- | --- |
| 实时延迟 | 同城 P95 ≤ 300 ms，跨区 P95 ≤ 800 ms，从按下发送到同桌收到 |
| 并发 | 单桌 12 个连接，峰值 5 条消息 / 秒持续 10 分钟不掉线、不丢消息 |
| 首屏 | 弱网 4G 下桌内首屏可见 ≤ 2 s；进入房间先拉快照再开 WebSocket |
| 可用性 | 月度可用性目标 99.5%，部署更新导致的连接中断需在 5 s 内自动恢复 |
| 兼容 | Chrome / Edge / Safari 最新两个版本；iOS 15+ 与 Android 10+ 浏览器可用 |
| 无障碍 | 全站键盘可达、焦点可见、对比度满足 WCAG AA 正文标准 |
| 数据 | 房间数据隔离，跨房不可见；用户可导出与申请删除自己的数据 |

## 08 版本节奏

| 阶段 | 周期 | 交付 | 可演示内容 |
| --- | --- | --- | --- |
| M1 | 2 周 | 账号、房间、WebSocket 骨架、消息落库 | 两人建房互发消息 |
| M2 | 3 周 | 骰子与规则引擎、角色卡、权限矩阵 | COC7 检定跑通，暗投不泄漏 |
| M3 | 3 周 | 模组导入与剧本面板、共享标记图 | KP 用真实模组带一场 |
| M4 | 2 周 | 历史检索导出、审计、断线重连打磨、压测 | 完整一场团从建桌到导出 |

M4 结束的发布判据：§21 验收清单全绿；单桌 10 人压测 10 分钟 P95 达标；隐私断言（暗投 / 私发 / KP-only 字段）在自动化测试中全部通过。

## 09 架构总览

### 9 .1 分层

```text
浏览器（React SPA，Pages 静态托管）
   │  HTTPS /api/*            WSS /ws/:roomId?ticket=
   ▼                              ▼
Workers（API + 鉴权 + 路由，Hono）
   │  Stub 调用 env.TABLE_ROOM.idFromName(roomId)
   ▼
Durable Object  TableRoom（每桌一实例）
   ├─ 在线连接表（WebSocket，含 userId / role / 角色卡绑定）
   ├─ 权威房间状态（状态机、锁场、当前场景、seq 计数）
   ├─ 最近 300 条消息环形缓冲（用于断线补齐）
   ├─ 地图标记最新位姿缓存
   └─ 异步写库队列（失败重试）
   │
   ├──▶ D1（用户、房间、成员、消息、角色卡、模组、发放、审计）
   ├──▶ R2（底图、模组附件、导出文件）
   └──▶ KV（验证码节流、房间码映射缓存、会话版本号）
```

### 9 .2 为什么是「一桌一个对象」

- 一桌的全部可变状态（谁在线、当前 seq、当前场景、谁被禁言）天然收敛到一个单线程执行体，不需要分布式锁，也不会出现两个节点各执一份棋盘。
- 广播范围就是一个集合遍历：拿到本房间的全部 WebSocket，按可见性过滤后逐个 send，不存在跨房间误发。
- 水平扩展是「房间数变多就实例变多」，不需要做分片设计；房间结束即释放。

### 9 .3 请求路径

| 场景 | 路径 |
| --- | --- |
| 登录 / 拉房间列表 | Worker → D1，不碰 DO |
| 进入房间首屏 | Worker 读 D1 得房间快照（成员、当前场景、最近 50 条）→ 返回 → 前端再开 WebSocket |
| 发消息 / 投骰 / 拖标记 | WebSocket → DO → 校验 → 广播 → 异步落库 |
| 翻历史 / 搜索 | Worker → D1（分页 + FTS5），不经过 DO，避免历史请求挤占实时通道 |
| 上传底图 / 附件 | Worker 校验类型与大小 → R2 直传 → 写 D1 记录（DO 只存引用） |

### 9 .4 给后续版本留的位置

- **公开大厅**：新增 `rooms.is_public` 与列表查询即可，DO 结构不变。
- **语音**：独立接入第三方 RTC，房间内只传房间 ID 与 token，不污染消息层。
- **战术网格**：标记模型已含坐标与 z 序，加网格参数与测距函数即可。
- **付费：房间与模组已有 owner 归属，加配额表即可限流免费用户。

### 9 .5 PDF 模组的逐页转图链路

Workers 运行时里没有可用的 PDF 渲染库，把整本 PDF 丢给服务端渲染既慢又受 CPU 与内存限制。v1 把渲染放在浏览器：KP 上传 PDF 时现场逐页转图，服务端只负责校验、登记、存图。好处是不产生服务端 CPU 成本，页图分辨率与 KP 本机看到的一致；代价是导入时间取决于 KP 的设备与网络。

```text
1. 前端选文件 → 校验类型与大小（≤80 MB，≤500 页）
2. pdf.js 在 Web Worker 里解析，读大纲生成章节映射
3. 逐页渲染：canvas → WebP（长边 2048，质量 75）
   同页生成缩略图（长边 320）
4. 逐页上传：POST /upload/page（并发 2）
   → Worker 校验 content-type 与体积 → 写入 R2
   → 返回 imageKey / thumbKey / 尺寸
5. 每完成一页，前端回报进度；跳过失败的页继续下一页
6. 全部完成（或 KP 中止）后 POST /modules/:id/pdf
   提交页清单 + 章节映射，服务端据此生成 module_nodes 树
7. 原始 PDF 单独上传一次存 R2，供后续换分辨率重渲染
8. 失败页在模组编辑器里列出，可点「重试此页」单独补传
```

- **内存控制**：一次只渲染 1 页，渲染完立即释放 canvas；超过 300 页的文档提示分册，避免低端设备内存溢出。
- **可恢复**：页清单落库，中断后重进可从那页继续，不必从头渲染。
- **兜底**：若某页连续三次渲染失败（字体或图层异常），该页标记为失败并在树中留空位，保证结构完整、不影响其他页。
- **R2 键规范**：`mod/{moduleId}/pdf/{hash}.pdf`、`mod/{moduleId}/page/{pageNo}.webp`、`mod/{moduleId}/thumb/{pageNo}.webp`。
- **播放端不下发原 PDF**：玩家只看页图，签名 URL 5 分钟有效，避免整本模组被一次性下载。

## 10 技术选型

| 层 | 选型 | 理由 |
| --- | --- | --- |
| 前端 | Vite + React 18 + TypeScript + Tailwind CSS | 组件化便于三栏布局与消息卡片复用；类型定义与后端共享，减少协议错位 |
| 状态 | Zustand + 手写 WebSocket 客户端 | 消息流需要细粒度局部更新；WebSocket 客户端要完全掌控重连、补发、序号校验 |
| 后端框架 | Hono on Workers | 轻量、类型友好、中间件写法贴合 Workers 运行时 |
| 实时 | 原生 WebSocket + Durable Object | DO 原生支持 WebSocketPair 与 Hibernation，协议层不需要额外抽象 |
| 关系存储 | D1（SQLite） | 消息、角色卡、模组都是强结构数据，需要索引、分页、FTS 全文检索 |
| 对象存储 | R2 | 底图与附件，私有桶 + 短期签名 URL |
| 缓存 / 计数 | KV | 验证码频控、房间码索引、会话版本号 |
| 邮件 | Resend（自有域名发信） | API 简单、送达率可观测 |
| 人机校验 | Cloudflare Turnstile | 登录与建房防刷，无感验证 |
| 定时任务 | Workers Cron Triggers | 归档清理、到期提醒、失败落库重试兜底 |

全栈 TypeScript，前后端共享 `packages/shared` 里的协议类型与规则模板类型定义，任何协议变更先改类型再改实现。

## 11 数据模型

所有表在 D1，除 DDL 注明的唯一索引外，另建 `room_id + seq` 复合索引支撑分页。时间统一存 UTC 毫秒整数。

```sql
CREATE TABLE users (
  id            TEXT PRIMARY KEY,          -- usr_ 前缀
  email         TEXT NOT NULL UNIQUE,
  nickname      TEXT NOT NULL,
  avatar_seed   INTEGER NOT NULL,
  session_ver   INTEGER NOT NULL DEFAULT 1, -- 递增即踢掉所有旧会话
  created_at    INTEGER NOT NULL,
  last_seen_at  INTEGER NOT NULL
);

CREATE TABLE rooms (
  id             TEXT PRIMARY KEY,         -- rm_ 前缀
  code           TEXT NOT NULL UNIQUE,     -- 6 位房间码
  name           TEXT NOT NULL,
  owner_id       TEXT NOT NULL REFERENCES users(id),
  template_id    TEXT NOT NULL,
  module_id      TEXT,                     -- 可空
  module_version INTEGER,
  status         TEXT NOT NULL,            -- lobby|active|ended|archived
  max_players    INTEGER NOT NULL,
  allow_spectator INTEGER NOT NULL DEFAULT 0,
  password_hash  TEXT,
  invite_token   TEXT NOT NULL UNIQUE,
  current_scene  TEXT,
  locked         INTEGER NOT NULL DEFAULT 0, -- 锁场
  seq_counter    INTEGER NOT NULL DEFAULT 0, -- 由 DO 维护，落库冗余
  created_at     INTEGER NOT NULL,
  started_at     INTEGER,
  ended_at       INTEGER,
  purge_at       INTEGER
);

CREATE TABLE room_members (
  room_id     TEXT NOT NULL REFERENCES rooms(id),
  user_id     TEXT NOT NULL REFERENCES users(id),
  role        TEXT NOT NULL,               -- owner|co_kp|player|spectator
  joined_at   INTEGER NOT NULL,
  muted_until INTEGER,                     -- NULL 或时间戳
  kicked_at   INTEGER,
  PRIMARY KEY (room_id, user_id)
);

CREATE TABLE messages (
  id           TEXT PRIMARY KEY,
  room_id      TEXT NOT NULL,
  seq          INTEGER NOT NULL,
  channel      TEXT NOT NULL,              -- main|ooc|whisper|kp|system
  type         TEXT NOT NULL,              -- text|dice|char|marker|handout|system
  sender_id    TEXT,
  sender_role  TEXT,
  content      TEXT,                       -- 文本原文，纯文本
  payload      TEXT,                       -- JSON：骰子结果 / 变更差异 / 发放引用
  visibility   TEXT NOT NULL,              -- all|kp|whisper|self
  visible_to   TEXT,                       -- JSON 数组，whisper 时的收信人
  client_msg_id TEXT,                      -- 幂等键
  edited_at    INTEGER,
  deleted_at   INTEGER,
  created_at   INTEGER NOT NULL
);
CREATE UNIQUE INDEX ux_msg_room_seq ON messages(room_id, seq);
CREATE UNIQUE INDEX ux_msg_room_client ON messages(room_id, client_msg_id);

CREATE VIRTUAL TABLE messages_fts USING fts5(
  content, room_id UNINDEXED, msg_id UNINDEXED, tokenize='trigram'
);

CREATE TABLE characters (
  id           TEXT PRIMARY KEY,
  room_id      TEXT NOT NULL,
  owner_id     TEXT NOT NULL,
  template_id  TEXT NOT NULL,
  name         TEXT NOT NULL,
  data         TEXT NOT NULL,   -- JSON，含全部字段
  kp_only_keys TEXT,            -- JSON 数组，哪些 key 不下发给玩家
  is_active    INTEGER NOT NULL DEFAULT 0,
  updated_at   INTEGER NOT NULL
);

CREATE TABLE modules (
  id        TEXT PRIMARY KEY,
  owner_id  TEXT NOT NULL,
  title     TEXT NOT NULL,
  summary   TEXT,
  template_id TEXT,
  version   INTEGER NOT NULL DEFAULT 1,
  created_at INTEGER, updated_at INTEGER
);

CREATE TABLE module_nodes (
  id         TEXT PRIMARY KEY,
  module_id  TEXT NOT NULL,
  parent_id  TEXT,
  depth      INTEGER NOT NULL,     -- 1 章 2 场景 3 小节
  ord        INTEGER NOT NULL,
  title      TEXT NOT NULL,
  kind       TEXT NOT NULL,        -- text | page
  body_md    TEXT,                 -- text 节点正文
  page_id    TEXT,                 -- page 节点指向 pdf_pages
  attachments TEXT,                -- JSON：[{r2_key,name,size,type}]
  version    INTEGER NOT NULL
);
CREATE INDEX ix_node_module ON module_nodes(module_id, depth, ord);

CREATE TABLE pdf_pages (
  id          TEXT PRIMARY KEY,
  module_id   TEXT NOT NULL,
  source_key  TEXT NOT NULL,       -- R2：原始 PDF
  page_no     INTEGER NOT NULL,    -- 从 1 开始
  image_key   TEXT NOT NULL,       -- R2：整页渲染图
  thumb_key   TEXT NOT NULL,       -- R2：缩略图
  width       INTEGER NOT NULL,
  height      INTEGER NOT NULL,
  bytes       INTEGER NOT NULL,
  text_layer  TEXT,                -- 可空，内嵌文本层，仅 KP 检索
  status      TEXT NOT NULL,       -- ready | failed
  created_at  INTEGER NOT NULL
);
CREATE UNIQUE INDEX ux_page_module_no ON pdf_pages(module_id, page_no);

CREATE TABLE room_scenes (
  id          TEXT PRIMARY KEY,
  room_id     TEXT NOT NULL,
  node_id     TEXT,                -- 对应模组场景，可为空（自建场景）
  title       TEXT NOT NULL,
  background_key TEXT,             -- R2 key
  ord         INTEGER NOT NULL,
  is_active   INTEGER NOT NULL DEFAULT 0,
  created_at  INTEGER
);

CREATE TABLE markers (
  id           TEXT PRIMARY KEY,
  room_id      TEXT NOT NULL,
  scene_id     TEXT NOT NULL,
  kind         TEXT NOT NULL,      -- dot|square|arrow|label
  label        TEXT,
  x REAL NOT NULL, y REAL NOT NULL,
  z INTEGER NOT NULL DEFAULT 0,
  color        TEXT,
  bound_char   TEXT,
  updated_at   INTEGER
);
CREATE INDEX ix_marker_scene ON markers(scene_id);

CREATE TABLE handouts (
  id            TEXT PRIMARY KEY,
  room_id       TEXT NOT NULL,
  node_id       TEXT,
  title         TEXT NOT NULL,
  kind          TEXT NOT NULL,     -- text | page
  body_snapshot TEXT,              -- 页面卡为空
  pages_snapshot TEXT,             -- JSON：[{imageKey,thumbKey,w,h}]，最多 8 项
  attachment_snapshot TEXT,
  visibility    TEXT NOT NULL,     -- all|whisper|kp
  target_users  TEXT,
  issued_by     TEXT NOT NULL,
  msg_id        TEXT,
  created_at    INTEGER
);

CREATE TABLE rule_templates (
  id         TEXT PRIMARY KEY,     -- coc7|dnd5e|generic|tpl_xxx
  owner_id   TEXT,                 -- 空表示内置
  name       TEXT NOT NULL,
  definition TEXT NOT NULL,        -- JSON，见 §13.2
  is_builtin INTEGER NOT NULL DEFAULT 0,
  version    INTEGER NOT NULL DEFAULT 1
);

CREATE TABLE audit_logs (
  id         TEXT PRIMARY KEY,
  room_id    TEXT NOT NULL,
  actor_id   TEXT,
  action     TEXT NOT NULL,
  target_id  TEXT,
  detail     TEXT,                 -- JSON
  seq        INTEGER,
  created_at INTEGER NOT NULL
);
CREATE INDEX ix_audit_room ON audit_logs(room_id);
```

### 11 .1 数据放置规则

- **D1 只存持久事实**：谁是谁、说过什么、模组内容、审计。任何「瞬时状态」（谁正在输入、光标在哪、临时拖动位置）不进库。
- **DO 只存热状态**：连接表、seq 计数、最近 300 条环形缓冲、标记最新位姿、限流计数。DO 内存丢了能用 D1 重建，不产生数据丢失。
- **R2 只存二进制**：底图、附件、导出包。数据库里只放 key、尺寸、类型。
- **messages.payload 只放展示所需的结构化结果**，不放原始大文本；正文在 content。

## 12 实时协议

### 12 .1 建连

- 前端先 `POST /api/rooms/:id/ticket`（带 cookie 会话），服务端校验成员身份后签发一次性 ticket：64 字节随机串，存 KV 60 秒，绑定 userId + roomId。
- 前端连 `wss://host/ws/:roomId?ticket=...`。Worker 校验 ticket 后把请求转给对应 DO 的 `fetch`。
- DO 调 `acceptWebSocket(server, [userId, role])` 把身份写进 tag 与 attachment，Hibernation 唤醒后可直接读回。
- 客户端首帧发 `hello`，携带 `lastSeq`（本地最后收到的 seq）与客户端版本号。
- 服务端回 `welcome`，带房间快照与补齐消息。

> 用 ticket 而不是在 WebSocket URL 上直接带 cookie：浏览器 WebSocket 无法自定义请求头，把长期凭证放进 URL 容易被日志与代理记录；一次性 ticket 只活 60 秒，泄漏窗口极小。

### 12 .2 帧格式

```json
{ "v": 1, "e": "msg", "id": "evt_xxx", "seq": 1024, "ts": 1765331200000, "d": { ... } }
```

| 字段 | 说明 |
| --- | --- |
| v | 协议版本，v1 固定 1；不匹配时服务端回 `error.version` 并提示刷新 |
| e | 事件名，小写下划线 |
| id | 事件 ID；客户端上行时作为幂等键，下行时用于回执关联 |
| seq | 仅与消息相关的事件带，服务端分配 |
| ts | 服务端时间戳（毫秒） |
| d | 事件负载 |

### 12 .3 上行事件（客户端 → 服务端）

| e | 负载 | 说明 |
| --- | --- | --- |
| hello | {lastSeq, clientVer} | 建连首帧，触发补齐 |
| msg.send | {channel, text, visibility, targets[], clientMsgId} | 文本消息，visibility=whisper 时 targets 必填 |
| dice.roll | {expr, secret, label, characterId} | secret=true 为暗投；characterId 用于解析 @属性 |
| char.update | {characterId, patch{}} | 字段增量更新 |
| char.create | {templateId, name, data{}} | 新建角色卡 |
| char.activate | {characterId} | 切换当前扮演角色 |
| marker.upsert | {sceneId, marker{id,kind,x,y,label,color,boundChar}} | 新增或更新标记 |
| marker.move | {sceneId, moves[{id,x,y}]} | 拖动中高频上报，服务端合并 |
| marker.delete | {sceneId, id} | 删除标记 |
| scene.activate | {sceneId} | KP 切换当前场景 |
| handout.issue | {nodeId, kind, title, body, pages[], visibility, targets[]} | KP 发放内容；kind=page 时 pages 为页图引用，最多 8 项 |
| typing | {channel} | 输入中，服务端 3 秒节流 |
| read | {seq} | 已读位置上报 |
| ping | {} | 25 秒一次心跳 |

### 12 .4 下行事件（服务端 → 客户端）

| e | 负载要点 | 说明 |
| --- | --- | --- |
| welcome | {room, me, members[], seq, backlog[], scene, characters[]} | 建连成功，backlog 已按可见性过滤 |
| msg | {msg{...}} | 新消息，含 seq |
| dice.result | {msgId, seq, expr, rolls[], total, outcome, secret} | 暗投只投递给骰者与 KP |
| char.patch | {characterId, patch, updatedAt} | 角色卡增量，KP-only 字段已剔除 |
| marker.patch | {sceneId, upserts[], deletes[]} | 合并后的标记位姿 |
| scene.changed | {sceneId, title, backgroundUrl, markers[]} | 切场景，backgroundUrl 为 5 分钟签名 |
| handout.card | {msgId, seq, kind, title, body, pages[{thumbUrl,w,h}]} | 发放卡片；页面卡给缩略图 URL，原图按需换签名 |
| presence | {userId, state, typing} | state: online\|offline\|typing |
| ack | {id, seq, ts} | 幂等回执，客户端据此把「发送中」转正常态 |
| error | {id, code, message} | code 见 §12.5 |
| pong | {} | 心跳回 |
| kicked | {reason} | 被踢，客户端展示并断开 |
| room.state | {status, locked, mutedUntil} | 房间状态变更（开始 / 结束 / 锁场） |

### 12 .5 错误码

| code | 含义 | 客户端处理 |
| --- | --- | --- |
| auth.expired | ticket 失效或会话过期 | 回登录页 |
| perm.denied | 越权（发 kp 频道、改他人卡等） | 提示并回滚本地乐观更新 |
| room.readonly | 房间已结束 | 输入框置灰 |
| room.full | 人数已满 | 提示转旁观 |
| muted | 被禁言 | 显示剩余时长 |
| locked | 锁场中非 KP 发言 | 提示原因 |
| rate.limited | 超出速率 | 提示稍后再发 |
| msg.too_long | 超过 4000 字符 | 提示精简 |
| dice.parse | 骰式非法 | 输入框标红并给正确示例 |
| version.mismatch | 协议版本不一致 | 提示刷新页面 |

## 13 规则引擎

### 13 .1 骰式解析

手写词法 + 递归下降，不引第三方骰子库，保证服务端与前端（预览）行为一致。文法：

```text
expr    := term (('+'|'-') term)*
term    := factor (('*'|'/') factor)*
factor  := NUMBER | 'd' | dice | '(' expr ')' | '@' IDENT | 'adv' factor | 'dis' factor
dice    := NUMBER 'd' NUMBER suffix?
suffix  := ('kh'|'kl') NUMBER
repeat  := NUMBER '#' expr
compare := expr ('<='|'>='|'<'|'>'|'=') expr
```

随机数用 `crypto.getRandomValues` 配合拒绝采样消除取模偏差，在 DO 内生成，客户端无法干预。解析结果先产出 AST，再求值为：

```json
{
  "expr": "1d100<=65",
  "rolls": [ { "faces": [34], "kept": [34], "sum": 34 } ],
  "total": 34,
  "target": 65,
  "success": true,
  "outcome": { "level": 3, "label": "困难成功" },
  "detail": "1d100 = 34；目标 65 → 困难成功"
}
```

### 13 .2 规则模板定义

模板是一份 JSON，声明属性、检定、分级与派生。检定分级按顺序匹配，第一个满足的生效；`@skill` 表示本次检定使用的目标值。

```json
{
  "id": "coc7",
  "name": "克苏鲁的呼唤 第七版",
  "attributes": [
    { "key": "STR", "label": "力量", "type": "number", "min": 1, "max": 99 },
    { "key": "CON", "label": "体质", "type": "number", "min": 1, "max": 99 },
    { "key": "SIZ", "label": "体型", "type": "number", "min": 1, "max": 99 },
    { "key": "HP",  "label": "生命", "type": "derived" },
    { "key": "SAN", "label": "理智", "type": "number", "max": 99 },
    { "key": "侦查", "label": "侦查", "type": "skill" }
  ],
  "derived": [
    { "key": "HP", "formula": "floor((CON + SIZ) / 10)" },
    { "key": "DB", "formula": "STR + SIZ <= 64 ? '-2' : STR + SIZ <= 84 ? '-1' : '0'" }
  ],
  "check": {
    "dice": "1d100",
    "target": "@skill",
    "levels": [
      { "max": 1, "label": "大成功", "rank": 5 },
      { "max": "floor(@skill / 5)", "label": "极难成功", "rank": 4 },
      { "max": "floor(@skill / 2)", "label": "困难成功", "rank": 3 },
      { "max": "@skill", "label": "常规成功", "rank": 2 },
      { "max": 999, "label": "失败", "rank": 1 }
    ],
    "fumble": { "expr": "@skill < 50 ? roll >= 96 : roll == 100", "label": "大失败", "rank": 0 }
  },
  "bonus": { "kind": "tens", "perLevel": 1 }
}
```

DND5e 模板同结构，检定 `dice` 为 `1d20 + @mod`，`levels` 只保留成功 / 失败两级，`adv` 映射为 `2d20kh1`，`dis` 为 `2d20kl1`。内置模板存在 `rule_templates` 表且 `is_builtin=1`，KP 复制后改阈值保存为私有模板。

### 13 .3 求值与「应用到角色卡」

- 检定返回的 `outcome.rank` 驱动 UI 颜色与文案，不输出业务动作。
- 模板可声明 `effects`，例如 SAN 检定失败扣 `1d6`，引擎只生成「建议值」，需骰者或 KP 点确认才写入角色卡，避免自动改卡引发争议。
- 所有掷骰结果连同当时模板版本写入 `payload`，模板日后被改不影响历史结果呈现。

## 14 REST 接口

统一前缀 `/api`，JSON，鉴权用 HttpOnly Cookie 中的 JWT（30 天，含 `session_ver`），写操作校验 `Origin`。错误体统一 `{error:{code,message}}`。

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| POST | /auth/code | 发验证码，需 Turnstile token，同邮箱 60s 冷却 |
| POST | /auth/verify | 校验验证码，下发会话 Cookie，返回用户与房间列表 |
| POST | /auth/logout | 退出当前设备 |
| POST | /auth/logout-all | session_ver +1，踢掉全部会话 |
| GET/PATCH | /me | 读取 / 修改昵称与通知偏好 |
| GET | /rooms | 我的房间列表（进行中 / 准备中 / 已结束分桶） |
| POST | /rooms | 建房，返回 id、code、inviteUrl |
| GET | /rooms/:id | 房间快照（成员、场景、最近 50 条可见消息、角色卡） |
| PATCH | /rooms/:id | 改名、人数、旁观开关、密码、当前模板 |
| POST | /rooms/:id/join | 凭 code 或 invite token 加入 |
| POST | /rooms/:id/leave | 离开 |
| POST | /rooms/:id/start | KPL 开始团（lobby → active） |
| POST | /rooms/:id/end | KP 结束（→ ended，全员只读） |
| POST | /rooms/:id/regen-invite | 作废旧邀请链接 |
| POST | /rooms/:id/ticket | 签发 WebSocket 一次性 ticket |
| GET/POST/DELETE | /rooms/:id/members | 成员列表、踢人、设禁言、授予助理 KP |
| GET | /rooms/:id/messages | 分页历史，参数 `beforeSeq` / `limit` / `channel` / `type` |
| GET | /rooms/:id/search | 关键词检索，返回片段与 seq，按请求者权限过滤 |
| POST/PATCH | /rooms/:id/characters | 新建 / 修改角色卡（HTTP 兜底，正常走 WebSocket） |
| GET/POST | /characters/:id/export | 导出 / 导入 JSON |
| GET/POST | /modules | 模组列表、新建 |
| POST | /modules/:id/import | 上传 .md 或 JSON，返回切分后的节点树预览（PDF 走 /modules/:id/pdf） |
| PATCH/DELETE | /modules/:id/nodes/:nodeId | 编辑节点内容与顺序 |
| POST | /rooms/:id/scenes | 建场景、绑定底图、激活切换 |
| POST | /upload | 底图与附件上传，校验类型大小后写 R2 并签名返回 |
| POST | /upload/page | PDF 单页图与缩略图上传，校验尺寸与体积，返回 imageKey / thumbKey |
| GET | /modules/:id/pages | 页清单与状态（ready / failed），供断点续传和失败页重试 |
| POST | /modules/:id/pdf | 提交页清单与章节映射，生成模组树；可重复提交补页 |
| GET | /rooms/:id/export | 导出 Markdown / txt，按权限裁剪 |
| GET | /rooms/:id/audit | 审计列表（KP 全量，玩家仅自己） |
| GET | /templates | 内置与私有规则模板 |

## 15 权限实现

权限判断全部在 DO 内完成，ROLE 与 room 状态是唯一依据，客户端传上来的 `sender_role` 一律忽略。

```
// 连接建立时把身份固化到 WebSocket 上
this.ctx.acceptWebSocket(server, [`u:${userId}`, `r:${role}`]);

// 广播前先算接收集合，再逐个发
private recipients(msg: Message): WebSocket[] {
  const all = this.ctx.getWebSockets();
  switch (msg.visibility) {
    case 'all':
      return all;                                   // 含旁观，只读场景下不再校验
    case 'kp':
      return all.filter(ws => roleOf(ws) === 'owner' || roleOf(ws) === 'co_kp');
    case 'whisper': {
      const set = new Set(msg.visibleTo);           // 收信人
      set.add(msg.senderId);                        // 发送者自己
      return all.filter(ws =>
        set.has(userOf(ws)) || roleOf(ws) === 'owner' || roleOf(ws) === 'co_kp');
    }
    case 'self':
      return all.filter(ws => userOf(ws) === msg.senderId);
  }
}
```

- **单点收口**：所有下发都经过 `recipients()`，代码里不出现第二处 `send`；代码评审把这条当硬规则。
- **不加「先发给所有人再由前端过滤」的分支**：那是泄漏的源头。
- **角色卡字段过滤在序列化阶段完成**：`serializeCharacter(c, viewerRole)` 直接剔除 `kp_only_keys`，玩家拿到的 JSON 里根本没有这些键。
- **历史接口二次校验**：`/messages` 与 `/search` 在 SQL 层用 `visibility` 与 `visible_to` 过滤，不只是靠 seq 范围。
- **导出同理**：按请求者角色生成不同的裁剪规则，玩家导出永远不含 `kp` 频道与暗骰。
- **R2 签名 URL 5 分钟有效**，且只在通过权限校验后才签发；附件不设公开读权限。

## 16 一致性、重连与幂等

### 16 .1 一条消息的生命周期

- 客户端生成 `clientMsgId`（UUID），本地先插入「发送中」条目。
- DO 收到 → 校验权限 / 状态 / 限流 / 长度 → 查 `clientMsgId` 是否已存在（DO 内最近 500 条 Map + D1 唯一索引双保险）。
- 分配 `seq = ++seqCounter`，立即广播，同时把消息推进 DO 环形缓冲。
- 异步写 D1：`INSERT messages`，必要时补 FTS 行。写失败进 pending 队列，alarm 退避重试（1s / 5s / 30s / 5min，最多 24 小时）。
- 广播里带 `ack`（id = clientMsgId，seq），客户端把条目转正常态。

> 顺序是「先广播、后落库」：文字团对延迟敏感，写库 30–100 ms 的等待会直接体现在体感上。代价是极端情况下（DO 在落库前崩溃）存在极小概率丢库，因此客户端保留 `lastSeq`，重连时可发现 seq 空洞并向服务端请求核验；服务端对空洞返回 `backlog.gap`，前端如实提示「第 N 条可能未能保存」，而不是静默跳过。

### 16 .2 重连

- 断开检测：客户端 25 s 发 `ping`，10 s 未收到 `pong` 判定断线；服务端在 `webSocketClose` 时更新在线状态。
- 退避：1s → 2s → 4s → 8s → 15s → 30s 封顶，带 ±20% 抖动；页面可见性恢复（`visibilitychange`）时立即重试一次。
- 重连首帧 `hello{lastSeq}`：DO 从环形缓冲取 `lastSeq+1` 起的可见消息，最多 300 条；不足则回 `gap=true`，前端走 REST 补齐。
- 重连期间本地待发消息不丢：连接恢复后按原 `clientMsgId` 重投；服务端按幂等键判重，不会产生重复条目。
- 断线超过 10 分钟未恢复，客户端转「离线模式」：只读已加载内容，顶部说明原因。

### 16 .3 并发与顺序

- DO 单线程执行，`seq` 自增与广播在同一事件回调内完成，天然不重号。
- 标记拖动：`marker.move` 每 25 ms 合并一次，取每标记的最后位置广播，松手时补一帧强制终态。
- 角色卡并发写：客户端 `patch` 带 `updatedAt`，服务端按字段级合并，同字段冲突以服务端到达顺序为准并回推最终值，避免两人同时改 SAN 出现回跳。
- 模组发放与消息共用 seq 流，保证「先发的话在前、后发的线索在后」在时间线上不打乱。

## 17 容量、限流与性能

### 17 .1 容量参数

| 项目 | 取值 | 依据 |
| --- | --- | --- |
| 单房间消息上限 | 10000 条 | 常见长团单场 200–600 条，按 20 场累积估算 |
| DO 环形缓冲 | 300 条 | 覆盖 10 分钟断线与一次部署重启 |
| 单帧上限 | 32 KB | 4000 字符文本 + 结构化 payload 有余量 |
| 单条文本 | 4000 字符 | 长段剧情叙述够用，避免一次推倒整个消息流 |
| 底图 | ≤10 MB，长边 ≤4096 | 浏览器解码与内存可控 |
| 单桌连接 | 12 | 产品定义的上限 |
| 分页 | 50 条 / 页 | 10000 条需 200 次请求理论最坏，实际靠 seq 跳转 |
| 原始 PDF | ≤80 MB，≤500 页 | 单册模组的物理上限 |
| 单页图 | 长边 2048，≤1.2 MB | 100 页约 60–120 MB |
| 单账号模组存储 | ≤2 GB | 约 15–30 本百页模组 |

### 17 .2 限流规则

| 维度 | 阈值 | 超限行为 |
| --- | --- | --- |
| 单连接发消息 | 10 条 / 10 秒，突发 5 | 返回 `rate.limited`，不落库不广播 |
| 单连接投骰 | 8 次 / 10 秒 | 同上 |
| 标记上报 | 30 次 / 秒 | 服务端静默丢弃多余帧，保留最新 |
| 验证码发送 | 同邮箱 60 s 一次；同 IP 20 次 / 小时 | 返回冷却剩余秒数 |
| 建房 | 每账号 10 间 / 天，同时进行中 5 间 | 返回提示 |
| 上传 | 每账号 50 次 / 小时 | 返回提示 |

### 17 .3 性能预算

- 单条消息的 DO 处理路径（校验 + seq + 广播 12 连接）目标 < 5 ms。
- DO 单实例吞吐目标 ≥ 100 条消息 / 秒，远高于单桌实际峰值（5 条 / 秒），留 20 倍余量。
- 首屏快照查询走 `room_members` + `messages(room_id, seq desc limit 50)` 两个索引，目标 < 80 ms。
- 1 万条历史的分页查询按 `seq` 倒序索引命中，单页 < 50 ms。
- Hibernation 场景下，休眠连接的唤醒由事件触发，无需常驻心跳开销；前端心跳只在页面可见时发送。

## 18 安全与合规

| 风险 | 措施 |
| --- | --- |
| 会话窃取 | JWT 放 HttpOnly + Secure + SameSite=Lax；CSP 限制脚本来源；`session_ver` 支持一键失效 |
| 验证码滥用 | Turnstile + 邮箱/IP 双维频控 + 错误次数锁定 + 验证码只存 KV 且 10 分钟过期 |
| XSS | 全站文本节点渲染；行内标记由自研解析器转成受控标签白名单，禁用 `dangerouslySetInnerHTML`；用户内容不拼进属性 |
| CSRF | 写接口校验 Origin 与 Referer；Cookie 用 SameSite=Lax；WebSocket 用一次性 ticket |
| 越权 | 所有事件在 DO 内按 `room_members.role` 判定；历史与搜索在 SQL 层过滤；无「前端已隐藏」假设 |
| 隐私泄漏 | 暗投、私聊、私发、KP-only 字段四类内容物理不下发；日志中不打印消息正文 |
| 恶意附件 | 类型白名单（png/jpg/webp/pdf/md/txt）、大小限制、R2 私有桶、签名 URL 短期有效 |
| 刷房与垃圾内容 | 建房频控、单房成员需授权准入（房间码或邀请链接）、KP 可踢人与禁言、举报入口 |
| 合规 | 用户内容由用户自备；提供举报与内容隐藏；隐私政策说明数据用途与保留期；支持导出与删除账号数据 |

## 19 成本估算

以内测规模估算：200 桌次 / 月，每桌 8 人 3 小时，每桌 800 条消息与 100 次投骰。

| 项目 | 用量（月） | 量级 |
| --- | --- | --- |
| DO 请求 | 约 250 万次（含广播与心跳） | $1 以内 |
| DO 时长 | 200 桌 × 3 小时活跃 | $1–3 |
| D1 写入 | 约 16 万行 | $1 以内 |
| D1 读取 | 约 200 万行（含历史翻页） | $1 以内 |
| R2 存储 | 约 40 GB（含 PDF 页图与缩略图） | $0.6 左右 |
| Workers / Pages | 请求量低，多在免费额度内 | $0–5（视套餐） |

结论：内测阶段总成本在每月个位数美元量级，主要变量是 D1 读写与 DO 请求；真正放量后需要盯的是历史读取（用户翻旧账）与广播扇出（大房间）。定价以 Cloudflare 官方为准，此处仅为容量测算。

## 20 工程与部署

### 20 .1 目录结构

```text
narrtable/
├─ apps/web/                 # Vite + React SPA
│  ├─ src/pages/             # 登录、我的桌面、建房、桌内、剧本、模组、历史
│  ├─ src/features/chat/     # 消息流、输入区、可见性选择
│  ├─ src/features/dice/     # 骰子输入与结果卡
│  ├─ src/features/canvas/   # 底图与标记
│  ├─ src/features/pdf/      # PDF 解析、逐页渲染、分片上传
│  ├─ src/lib/ws.ts          # WebSocket 客户端：重连、补发、seq 校验
│  └─ src/lib/api.ts         # REST 封装
├─ apps/api/                 # Hono on Workers
│  ├─ src/routes/            # auth rooms modules upload export
│  ├─ src/durable/table-room.ts   # Durable Object 实现
│  ├─ src/db/                # D1 查询与迁移
│  └─ src/mail/              # 验证码模板与发送
├─ packages/shared/          # 协议类型、规则模板类型、常量
├─ migrations/               # D1 schema 迁移文件
├─ wrangler.toml
└─ .github/workflows/deploy.yml
```

### 20 .2 绑定配置

```toml
name = "narrtable"
pages_build_output_dir = "apps/web/dist"
compatibility_date = "2026-11-01"

[[d1_databases]]
binding = "DB"
database_name = "narrtable"
database_id = "<prod-id>"

[[r2_buckets]]
binding = "BLOB"
bucket_name = "narrtable-blob"

[[kv_namespaces]]
binding = "KV"
id = "<kv-id>"

[[durable_objects.bindings]]
name = "TABLE_ROOM"
class_name = "TableRoom"

[[migrations]]
tag = "v1"
new_sqlite_classes = ["TableRoom"]

[vars]
ENV = "production"
MAIL_FROM = "no-reply@your-domain.com"
```

密钥（Resend key、JWT secret、Turnstile secret）走 `wrangler secret put`，不入库不入仓。三套环境 dev / staging / prod 各自独立 D1 与 R2 桶，迁移脚本按 `migrations/` 顺序执行。

### 20 .3 部署与发布

- CI：推送 main → 跑类型检查与单测 → `wrangler pages deploy`（前端）+ `wrangler deploy`（Worker 与 DO）。
- DO 类升级：`migrations` 中新增 tag，旧实例在下次唤醒时切到新类，正在连接的用户由客户端重连兜底。
- D1 迁移：只做加法（加列加表），破坏性变更拆成两步发布。
- 回滚：前端回滚上一版静态产物；Worker 回滚上一条版本记录；数据层靠迁移前备份。
- 发布窗口建议避开晚 8–11 点（跑团高峰），发布会触发一次全员重连，客户端已有重连提示。

## 21 测试与验收

### 21 .1 必测项

| 类型 | 用例 |
| --- | --- |
| 单元 | 骰式解析（含非法表达式）、COC7 分级边界（1 / ⌊skill/5⌋ / ⌊skill/2⌋ / skill / 96 / 100）、DND5e 对抗 DC、可见性接收集合计算、角色卡字段裁剪 |
| 集成 | 两客户端互发顺序一致；10 客户端同时投骰 seq 不重不漏；断线 30 s 后重连补齐且不重复；重复 clientMsgId 只落一条 |
| 隐私断言 | 暗投帧不出现在玩家连接上；私发内容不出现在第三人历史接口；KP-only 字段不出现在玩家角色卡 JSON；玩家导出不含 kp 频道 |
| 压测 | 单桌 12 连接、5 条 / 秒、持续 10 分钟，P95 < 300 ms，无错误帧 |
| 兼容 | iOS Safari、Android Chrome、桌面 Edge 各跑一遍建房—开团—发放—导出 |
| 异常 | 断网重连、部署中重连、被踢、禁言、锁场、房间已结束、房间已满、验证码错误 5 次 |

### 21 .2 发布判据

- F1–F9 的验收判据逐条通过，形成签字清单。
- 隐私断言 4 条全部自动化，CI 中失败即阻断发布。
- 用一份真实模组（≥15 节）完整带一场 6 人团，全程无阻塞问题。
- 导出文件能在外部编辑器中正常阅读，骰子与发放卡片可辨认。

## 22 风险与应对

| 风险 | 影响 | 应对 |
| --- | --- | --- |
| DO 实例固定在某一边缘节点 | 跨区玩家体感延迟偏高 | 首屏提示当前节点区域；必要时用 `locationHint` 尽量靠近房主；文字团对 100–300 ms 不敏感 |
| 部署更新踢连接 | 团中途掉线 | 客户端自动重连 + 快照恢复；发布避开高峰；重连提示明确 |
| 先广播后落库 | 极端情况丢库 | 环形缓冲兜底、pending 队列重试、seq 空洞检测并如实提示 |
| D1 写入热点 | 单桌高频时写延迟上升 | 异步落库不阻塞广播；必要时按房间批量写（D1 batch） |
| 历史量增长 | 存储与查询变慢 | 1 万条上限 + 180 天保留期 + 到期提醒导出 + 归档分段 |
| 规则模板复杂度失控 | 自定义模板后逻辑难以验证 | 模板限定为声明式 JSON，不支持脚本；分级只做阈值与表达式 |
| 邮箱送达率 | 登录受阻 | 自有域名 + SPF/DKIM/DMARC；失败时可换服务商，接口已抽象 |
| PDF 渲染依赖客户端 | 低端手机导入大 PDF 慢或失败 | 逐页渲染、单页内存释放、失败页单独重试；后续可加服务端预渲染兜底 |
| 页图存储增长 | R2 与签名请求量上升 | 缩略图优先、原图按需签名、单账号 2 GB 配额、模组删除即清 R2 前缀 |
| 内容合规 | 举报与下架压力 | 举报入口、房间级内容隐藏、留存审计日志 |
| 模组版权 | 内容纠纷 | 模组为 KP 私有资产，不提供公开分发；服务条款明确责任归属 |

## 23 已确认事项与默认取值

以下为本版已定稿的参数，开发直接按此实现；后续如需调整，改数值不改结构。

| 事项 | 定稿取值 | 说明 |
| --- | --- | --- |
| 平台名 | 叙桌 NarrTable | 中文名对外，英文名用于域名与代码标识 |
| 单桌人数 | 默认 6，上限 12 | 上限写死在服务端常量，前端只读 |
| 模组格式 | Markdown、JSON、PDF | PDF 逐页转图；不做 PDF / Word 的版式还原式排版 |
| PDF 展示方式 | 一页一张图，先缩略图后原图 | 单次发放最多 8 页，超出拆分 |
| PDF 体积限制 | ≤80 MB / ≤500 页；单页长边 2048、≤1.2 MB；单模组 ≤300 MB；单账号 ≤2 GB | 超限拦截并提示分册 |
| PDF 渲染位置 | 浏览器端逐页渲染，服务端只存图 | 不占 Workers CPU；失败页可单页重试 |
| 规则引擎 | 内置 COC7、DND5e、通用；支持复制改造成私有模板 | 声明式 JSON，不支持脚本 |
| 移动端 | 响应式三栏折叠 + 可安装 PWA | 不做离线完整离线可用，仅缓存壳与静态资源 |
| 发信 | 自有域名 + Resend；域名就绪前用共享发信域 | 接口已抽象，可换服务商 |
| 免费额度 | 同时进行中 5 间，每日建房 10 间，模组存储 2 GB | 上限写在配额表，便于日后调整 |
| 历史保留 | 结束后 180 天，到期前 7 天提醒导出 | 保留 `purge_at` 字段，为永久保留留位 |

> 本文档即开发依据：产品部分用于排期与验收，技术部分用于建库、写协议、定接口。开工顺序按 §8 的 M1–M4 推进，每阶段结束对照 §21 的验收清单核对。
