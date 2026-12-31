[根目录](./AGENTS.md) > **dsh_compact_queue**

# AGENTS.md

给在这个仓库里干活的 agent 看的：架构地图、硬约束、改动连带项。面向用户的用法、装法坑、回执原文
对照、排错与已知边界在 [README.md](README.md)，本文件不重复那些内容。与代码冲突时以代码为准。

**单模块仓**：源码只有一个文件 [index.js](index.js)，没有子目录模块，因此没有下级 `AGENTS.md`；
下文「模块索引」只是把文件级职责摊开，不构成可独立拆分的模块。

## 项目愿景

给每个 DSH 会话一组**能排队**的压缩命令（`/compact_queue` 及其三个无参兄弟命令）：

- 会话空闲 → 立刻压缩，回执规格与核心 `/compact` 一致（成功时带 `sourceEventSeq` 指向摘要事件）；
- 会话正忙 → 把请求排进**本会话**内存队列，等这个会话下一次 idle 自动补跑（默认最长等 24 小时；`/compact_queue_unlimited` 不设超时、无限等待）；
- `/compact_queue_auto` → 切换本会话自动压缩：开启后每次 AI 轮次结束（回 idle）压一次，**不递归**，只在本会话内存里（重启即关）；
- `/compact_queue_cancel` → 排队中撤销、执行中 `abort()`；auto 开着时连带关闭。

**命令必须无参**：DSH 的斜杠命令输入 UX 只认命令名，带空格的 `/compact_queue auto` 会被整段当成普通消息发给模型（`parseCommand` 虽解析 `rawInput`，但前端不送参数）。四种动作各占一个命令名；handler 保留对旧参数写法的兼容，但那不是主路径。

**最少 10 条才压**：三条触发路径（手动命令、排队补跑、auto）在调用 `compactNow` 前都先数一遍 `agent.session.surface.nodes.length`，不足 `MIN_MESSAGES`（10）就跳过并回执提示，不发摘要请求。核心本身 2 条就肯压（首条是 system 消息时 3 条），这里主动抬高门槛省 token；门槛只在插件侧，核心没改。

三条设计红线：

1. **不改核心**。核心 `/compact`（`@deepseek-ai/dsh-command-compact`）在非严格 idle 时只回一句
   busy 就丢请求，这是它的口径；本插件另注册一条命令，不碰它。
2. **作用域必须落在 agent**。`compactNow` 要求严格 idle 的 agent，排队要盯的是**这一个 agent**
   的状态翻转，不是全局某个会话。
3. **回执不伪装成用户消息，也不唤醒模型**。后台完成后用 `form: 'notice'` 注入，UI 折叠成一行
   summary，不额外烧 token。**但「开始压缩」提示例外**：inject 在空闲会话里会滞留 inbox 到下一次
   唤醒，所以排队补跑 / auto 的开始提示直接 `session.append(..., { surfaceOp: 'append' })` 落
   surface，保证压缩一开始就可见（见 `index.js` 文件头「七」）。

## 架构总览

```
cordis.patch.yml  (宿主层 insert 一行)
        │
        ▼
apply(ctx)                            ← 宿主 ctx，拿得到 agents / agentPresets / commands
  ├─ ctx.agents.list()  ──┐
  └─ on('agent/created') ─┴─► maybeAttach(agent)   (WeakSet 去重 + isLive 复核)
                                 │
                                 ▼
                        attach(ctx, agent)          ← 每个 agent 一份状态机，监听/定时器挂在 agent.ctx
                          ├─ 状态机 state: none | queued | running（+ running 布尔锁）
                          ├─ autoEnabled 布尔（auto 开关，重启即关，只在本会话内存）
                          ├─ MIN_MESSAGES 门槛：三路径共用 messageCount()，不足 10 条跳过并提示
                          ├─ 返回该 agent 的 runCommand(mode)，四条无参命令共用，按 mode + invocation.agent 分派
                          ├─ agent.ctx.on('agent/status') → idle 翻转时 attempt(true) 或 autoCompact()
                          ├─ setInterval(2s).unref()      → attempt(false)   ← 兜底 tick（auto 不启动）
                          ├─ performCompact() → ctx.agentPresets.serviceFor(agent,'compaction')
                          │                     .compactNow(agent, signal)   ← 跨 realm 取服务
                          ├─ notify() → agent.inject(createUserMessage({ source: { form:'notice' } }))
                          └─ publishNotice() → session.append('user/message', …, { surfaceOp:'append' })
                                                ← 开始提示：直接落 surface，空闲也立即可见
```

三条官方接缝（对应 `index.js` 文件头注释的「一」）：

| 接缝 | 用法 | 为什么 |
|---|---|---|
| 全局命令注册 | `ctx.commands.register()`（宿主 ctx，四条无参命令各注册一次，共用 handler） | **不能**用 `agent.ctx.commands`：agent scope 的 backing fiber 无 `inject`，`commands` 不在其 fiber 祖先链上，取属性直接抛 `cannot get property "commands" without inject`。命令全局注册，agent 维度由 handler 收到的 `invocation.agent` 决定 |
| 跨 realm 取服务 | `ctx.agentPresets.serviceFor(agent, 'compaction')` | compaction 挂在 preset 的 isolate realm，宿主层 `inject` 不到（注入发生在任何会话存在之前）。取不到就如实报错，不猜 |
| notice 注入 | `agent.inject(createUserMessage({ source: { kind:'compact-queue', form:'notice' } }))` | 与 `dsh-tool-jobs` 的完成通知同形制；不冒充 `kind:'user'`，不唤醒模型 |
| 开始提示落 surface | `agent.session.append('user/message', createUserMessage(...), { surfaceOp: 'append' })` | inject 是「排给下一次 pre-step」的：空闲会话里它滞留 inbox，用户在整个摘要生成期间看不到反馈。append 是 agent-loop 落盘上下文消息的同一形制，UI 立即显示；它是 surface 最后一个节点，核心 `selectCompactableRange(retainTokens=0)` 会保留它，不会被本次压缩吃掉 |

**双通道触发**（缺一不可）：`agent/status` 只在 `idle ⇄ running` 字符串翻转时发射，而
`compactNow` 内部的 maintenance（idle→maintenance→idle）全程都是 idle、**不发事件**，所以除了
status 监听还要挂一个 2s 的 `unref()` tick 兜底；tick 同时承担默认 24 小时超时判定（`/compact_queue_unlimited`
排队置 `unlimited` 后跳过）。两条通道都汇进同一个 `attempt()`，靠 `running` 布尔 + state 机保证不重叠。

**auto 只吃 status 通道**（见 `index.js` 文件头「五」）：`autoCompact()` 只由 idle 翻转调用，
**不启动 tick、不排队**。正因为 maintenance 不发 idle 事件、notice 用 `wakeup=false` 注入，
压缩自身不会触发下一次压缩——这是「不递归」的硬依据，别给 auto 补 tick 兜底，那会变递归。
busy 时只跳过本次，不排队重试。autoEnabled 与排队状态共用 `running` 锁，二者不会重叠。

## 模块结构图

```mermaid
graph TD
    A["(根) dsh_compact_queue<br/>@dongasai/dsh-compact-queue 0.9.0"] --> B["index.js<br/>宿主插件（唯一源码）"]
    A --> C["cordis.patch.yml<br/>bundle 补丁：宿主层一行 insert"]
    A --> D["package.json<br/>exports / files / dsh.bundle"]
    A --> E["README.md<br/>用法·状态机·失败映射"]
    A --> F["AGENTS.md<br/>本文件（架构与约束）"]
    B --> B1["apply(ctx)<br/>遍历已有 agent + 监听新建"]
    B --> B2["attach(ctx, agent)<br/>每个 agent 一份状态机"]
    B2 --> B3["四条无参命令 handler<br/>/compact_queue · _unlimited · _auto · _cancel"]
    B2 --> B4["attempt()<br/>status 事件 + 2s tick 双通道"]
    B2 --> B7["autoCompact()<br/>只吃 status idle 翻转，不递归"]
    B2 --> B5["notify()<br/>notice 注入回执"]
    B2 --> B8["publishNotice()<br/>开始提示落 surface"]
    B4 --> B6["performCompact()<br/>serviceFor(agent,'compaction')"]
    B7 --> B6
    B4 --> B8
    B7 --> B8

    click A "./AGENTS.md" "架构与约束"
    click B "./index.js" "唯一源码"
    click C "./cordis.patch.yml" "bundle 补丁"
    click D "./package.json" "包元数据"
    click E "./README.md" "用户文档"
```

## 模块索引

| 模块 | 路径 | 职责 | 入口 | 生命周期 |
|---|---|---|---|---|
| 宿主插件 | [index.js](index.js) | 在宿主层注册四条无参全局命令（共用 handler），为每个 agent 维护独立的排队状态机，压缩完成/失败以 notice 回执，开始提示直接落 surface | `apply(ctx)` → `attach(ctx, agent)` | 宿主层加载；attach 出的监听器/定时器随 agent scope 卸载 |
| bundle 补丁 | [cordis.patch.yml](cordis.patch.yml) | `- insert:` 一行 `id: dsh-compact-queue`，把插件挂到宿主层 | — | profile 装载时读取 |
| 包元数据 | [package.json](package.json) | `name` / `exports` / `files` / `dsh.bundle.patch`；已设 `publishConfig.public`（尚未发 npm） | — | — |
| 用户文档 | [README.md](README.md) | 安装（Web / git 源 / `link:` 三种装法 + 装完确认 + 卸）、命令与回执原文对照表、结构/扩展点占用、排错、两层验证、已知边界 | — | — |

`locale/` 是空目录（git 不跟踪），当前没有 i18n 资源。

## 运行与开发

| 目的 | 做法 |
|---|---|
| 装进 profile | 三条通路：Web 插件页「添加插件」→ 点「立即启用」；`dsh plugin --profile web add github:dongasai/dsh_compact_queue#0.9`；`link:<仓库绝对路径>`。`dsh plugin` 走 `@deepseek-ai/dsh-plugin-manager/operations`，装完由 `reconcile()` 把声明了 `dsh.bundle` 的包自动选进 `dsh.profile.bundles`，**不需要手写注册行**。当前 web profile 是 `"@dongasai/dsh-compact-queue": "link:/data/ai/dsh/dsh_compact_queue"`（2026-11-22 由 `#0.2` 副本切过来）。**`link:` 坑**：DSH 按真身目录解析裸导入 `@deepseek-ai/*`，仓库里要放 `node_modules/@deepseek-ai` 符号链接指向 npx 安装内同名目录（本机已建，并用 `.git/info/exclude` 排除，不进版本库），否则启动报 `ERR_MODULE_NOT_FOUND`、bundle 激活失败；git 源 / tarball 装出来的是真实目录，没有这个坑 |
| 每日兼容巡检 | DSH 定时任务「检查 DSH next 兼容并发布维护插件版本」每天 12:00 和 22:00（Asia/Shanghai）投递到当前会话：查 `@deepseek-ai/dsh` 的 next/latest → 不在 `engines.dsh` 内就按目标版本升级指南与导入/模拟测试做兼容 → 升一个插件版本并发新版（无需改代码时只改 `engines.dsh` 与版本文案，发空版本）→ tag 并推送；测试失败只报告、不发版 |
| 卸载 | `dsh plugin --profile web remove @dongasai/dsh-compact-queue`；`reconcile()` 会把它从 `dsh.profile.bundles` 一并摘掉，重启后命令消失 |
| 让改动生效 | **重启 `dsh web`**。命令在 `apply()` 里注册四条；模块按已解析 URL 进 ESM 缓存，`plugin_manager` 关→开**不会**重新 import，热改一律不生效。没有浏览器半边，不需要 `pnpm run dev:web` 之类的重建。验证装对了：`dsh --profile web --no-open --port 0` 起一个临时实例，看它能否加载该行，再杀掉，别动正在跑的服务 |
| 手工冒烟 | 在 dsh web 会话里敲 `/compact_queue` 看回执；忙时再敲一次应回「已排队」并在下一次 idle 自动补跑（摘要以折叠 notice 出现） |
| 依赖安装 | **不要 `npm install`**。源码是原始 ESM、裸导入 `@deepseek-ai/*`：git / tarball 装法由 DSH resolver 路由到安装内副本；`link:` 装法依赖仓库里那个 `node_modules/@deepseek-ai` 符号链接（见上），它让本机 `node --check` / `import()` 也能直接跑 |

## 测试策略

本仓库**没有自动化测试**（无 `test/`、无测试脚本、无 lint/格式化配置），验收靠人工冒烟。改状态机或
timer 逻辑时至少覆盖这五条：

1. **空闲直压**：idle 时 `/compact_queue` → 立即完成回执，带 `sourceEventSeq`。
2. **忙时排队**：running 时 `/compact_queue` → 回「已排队，最长 24 小时」；running 时 `/compact_queue_unlimited` → 回「无限等待，不设超时」，且超时不会清队列；本轮结束后自动补跑，摘要以 notice 出现。
3. **撤销**：排队中 `/compact_queue_cancel` → 「已撤销」且不再触发；执行中 → abort 生效，回执「压缩已取消」。
4. **重复入队**：排队中再次 `/compact_queue` → 报「已在队列中（约 N 分钟）」，不产生第二份压缩。
5. **agent 离场**：会话销毁时定时器清掉、执行中的压缩被 abort、日志无 unhandled rejection。
6. **auto 不递归**：`/compact_queue_auto` 开 → 每轮结束一条 `自动压缩完成：` notice；**不敲新消息不再出第二条**（关键：验证 compression 自身没触发自己）。
7. **auto 撤销/隔离**：auto 开着时 `/compact_queue_cancel` → 回执带「并关闭自动压缩」，之后不再自动压；两会话分别开 auto 互不影响；重启后 auto 默认关。
8. **命令名拦截**：四条命令在 `/` 补全菜单里都能出现，且敲下去都被拦截（不变成普通消息发给模型）。
9. **10 条门槛**：手动命令 / 排队补跑 / auto 在历史不足 10 条时都回「不足 10 条」提示，且 `compactNow` 一次都不调用；攒到 10 条后正常压缩。
10. **开始提示即时可见**：忙时排队 → 本轮结束、压缩一开始就要看到 `排队压缩开始：…`（durable surface 消息，不能延迟到下次唤醒）；auto 同理 `自动压缩开始：…`；tick 通道反复重试只应出一条开始提示。`busy` 时 auto 要补 `自动压缩跳过：会话正忙，本次未执行。`

无可用压缩范围时 `compactNow` 返回 `null`，按终态成功处理（「当前没有可压缩的历史」），不重试——
这是刻意口径，不是 bug。`ManualCompactionError` 除 `busy` 外全部终态，避免坏循环烧摘要请求。

## 编码规范

- **ESM + tab 缩进 + 单引号**，与 `index.js` 现状一致；不引入第三方依赖（只用 `@deepseek-ai/dsh-*` 与 `node:` 内置）。
- 注释写**为什么**（哪个官方接缝、哪条源码注释支撑），不写「这里做了什么」的复述；文件头用编号小节承载设计决策。
- 用户可见文案一律中文，且与核心 `/compact` 的失败口径对齐（`FAILURE_TEXT` 逐条映射 `ManualCompactionError.code`）。
- 新增/修改回执必须保持 `form: 'notice'`；任何时候都不得把系统回执标成 `kind: 'user'`。
- 常量集中在文件头（`QUEUE_TICK_MS`、`MAX_WAIT_MS`、`MAX_WAIT_TEXT`、`MIN_MESSAGES`），文案常量（`USAGE`、`AUTO_ON_TEXT`、`AUTO_OFF_TEXT`、`FAILURE_TEXT`）放在函数之前；`/compact_queue_unlimited` 的无限等待由 `unlimited` 布尔控制，跳过 `MAX_WAIT_MS` 判定。
- auto 通道与排队通道共用 `running` 锁与 `activeAbort`：处理 auto 时先判 `state !== 'none'` 让排队优先，busy 只跳过不排队；新增触发通道必须同时核对「不重叠」与「不递归」两条。
- **10 条门槛的判定要三条路径都加**：`messageCount()` 读 `agent.session.surface.nodes.length`（拿不到返回 `null`，不拦截，交给核心）；手动命令在置 `queued` 前、排队补跑在超时判定后、`autoCompact()` 在 `running` 检查后各判一次。三条路径的跳过都要给提示——手动走 CommandResult 文本，另两条走 `notify()` notice。别只改一条路径。
- **开始提示走 `publishNotice()`（durable surface），不要改回 `notify()`（inject）**：空闲会话里 inject 的 notice 会滞留 inbox 到下一次唤醒，用户就会重新变成「压缩无声进行、结束时突然冒出卡片」。手动命令路径不需要开始提示——`ctx.commands` 在 handler 运行期间已经写了 `command/run`，UI 的命令卡片自带 running 态。`startNotified` 只用来压 tick 通道的重复提示：每轮排队只发一条，busy 后保持 true，`stopQueue()` 才复位。
- **可用 DSH 版本与跨版本兼容**：`package.json` 的 `engines.dsh` 就是「可用 DSH 版本」声明（DSH `evaluatePluginCompatibility` 读它，有 `engines.dsh` 时忽略 `peerDependencies`，预发布版也参与比较）；每次适配新 DSH 版本发布时升一个插件版本、把已验证的最新版纳入该区间，旧版本不在区间内会被 DSH 拒绝安装。`CommandDefinitionId` 只能从 `@deepseek-ai/dsh-commands` 包根导入（0.3 移除了 `./brand` 子路径导出；0.2.x 根入口本就重导出）；`ManualCompactionError` 的判定不能只靠 `instanceof`，要同时认公开的 `name === 'ManualCompactionError'` + `code`——`link:` 安装时宿主与插件可能各持一份 `@deepseek-ai/dsh-compaction`，跨模块实例的 class 不相等。升级适配前先读目标版本安装目录的 `docs/upgrade-guide/README.md`。每日巡检中若最新版兼容且插件代码无需改动，发空版本（只改版本号、`engines.dsh` 与版本文案）。

## AI 使用指引

- **注册位置是硬约束**：四条命令都在宿主 `ctx.commands.register()` 上注册（各注册一次、共用 handler），动作靠 `mode`、agent 维度靠 `invocation.agent` 分流——`agent.ctx.commands` 在宿主层插件里必然抛错（见上表）。但监听器/定时器/teardown 仍走 `agent.ctx.on/effect`：那是 Context 自身成员，不触发服务解析，且随 agent scope 卸载。
- **别再给命令加参数**：DSH 的输入 UX 不送参数，`/compact_queue auto` 会整段变普通消息；新动作一律新注册一个无参命令名，别指望 `rawInput`。
- **改队列逻辑前先读 `attempt()` 全文**：`state`、`running`、`activeAbort`、`watcher` 四个变量互相牵制，只改一条通道（status 或 tick）会破坏「不重叠」保证。
- **别顺手"优化"乐观排队**：handler 先置 `queued` 再立刻试一次是刻意设计——省掉二次竞态判定，代价只是忙时多一次无副作用调用。
- **别给 auto 补 tick 兜底**：auto 的"不递归"完全依赖 maintenance 不发 idle 事件；一旦给它加轮询/排队，压缩自己就会触发下一次压缩，变成无限烧摘要请求。busy 跳过本次是刻意的。
- **两条已知问题在 README 末尾有账**：① tick 通道命中 24 小时超时是静默取消（`attempt(false)` 不发 notice，`/compact_queue_unlimited` 排队不设超时可绕过）；② `attempt()` 开头连续两次 `isLive()` 属死代码。修任一条要同步更新 README 的「已知边界」。
- **发版口径**：`package.json.version` 与 tag 同步（当前 `0.9.0` ↔ 附注 tag `0.9`，不带 `v`，与 `gitea_task_issues` 一致）；远端 `origin` = `git@github.com:dongasai/dsh_compact_queue.git`，发版＝本地提交 → `git tag -a 0.9 -m …` → `git push origin main` 与 `git push origin 0.9` 两条都推（只推分支会丢 tag）。直连 GitHub 超时，用 SOCKS5 代理：`GIT_SSH_COMMAND="ssh -o ProxyCommand='nc -X 5 -x 127.0.0.1:1080 %h %p' ssh" git push origin main`。
- 提交信息沿用 `类型(范围): 中文描述`（已落地的两条：`功能(压缩排队):`、`文档(接入):`）。

## 变更记录

- **2026-12-31T09:22+08:00** 用户明确本插件属于当前维护范围，旧专用任务 `schedule-533b9f62-8213-4f85-a720-8696b12882f8` 已不在调度存储。按目标版 DSH `0.4.0-rc.2`（latest/next；本机 0.4.0-rc.1）核对升级指南：rc.1→rc.2 仅新增 POSIX 新文本文件默认 `0644` 一项，不涉及本插件接口；插件代码无需改动。发布空版本 `0.9.0`，`engines.dsh` 对齐其它自研插件为 `>=0.3.0-rc.2 <0.5.0-0`（0.2.x 不再支持）：release commit `65c44b8`（`文档(发版): 发布空版本 0.9，可用 DSH 版本覆盖 0.4`），附注 tag `0.9`（对象 `ffc25eb`）指向 `65c44b8`，`main` 与 tag `0.9` 均已推送并核对。CI 成功，npm 0.9.0 与 GitHub Release 0.9 已创建。验证：`node --check index.js`；在 DSH 0.4.0-rc.1 / 0.4.0-rc.2 的 `@deepseek-ai` 下用 fake-ctx 调 `apply()`，四条命令均注册；两个版本的隔离实例用 worktree 链接启动，均未跳过本插件、无导入错误，`dsh web` 正常监听。README/AGENTS 的检视任务说明同步为当前任务（每天 12:00/22:00）。
- **2026-12-16T21:22+08:00** 每日巡检发现 npm 最新 DSH 为 `0.3.0-rc.3`，原 `0.7.0` 的可用 DSH 版本上界 `0.3.0-rc.2` 未覆盖它。核对目标版升级指南（`v0.3.0-rc.2` 条目为 CUA / chat 预设相关，不涉及本插件接口）并做兼容测试：在 DSH `0.3.0-rc.3` 上导入成功、fake-ctx 模拟（四条命令注册、立即压缩、busy、changed、取消、auto）通过，`0.2.2-rc.5` 旧包导入仍通过。因插件代码无需改动，发布空版本 `0.8.0`：提交 `75950a5`（`文档(发版): 发布空版本 0.8，可用 DSH 版本加入 0.3.0-rc.3`），附注 tag `0.8`（对象 `716ac17`）指向 `75950a5`，`engines.dsh` = `>=0.2.2-rc.5 <=0.3.0-rc.3`；`main` 与 tag `0.8` 均已推送并核对远端。按 `~/.dsh/AGENTS.md` 的 npm 只读规则，未执行 `npm pack --dry-run`，改为核对 `package.json.files` 与工作区文件。
- **2026-12-15T17:40+08:00** 每日任务改为每天两个时间点：`schedule-533b9f62-8213-4f85-a720-8696b12882f8` 的 rrule 由每天 09:00 改为 `DTSTART;TZID=Asia/Shanghai:20261215T120000` + `RRULE:FREQ=DAILY;BYHOUR=12,21;BYMINUTE=0`，即每天 12:00 和 21:00（Asia/Shanghai）；下次执行 2026-12-15 21:00。因直接改的是 `~/.dsh/storages/schedule.json`（当时会话没有 schedule_* 工具），需重启 dsh 才会被 Host 重新载入；已安排 idle 重启。任务 id、prompt、目标会话不变。README/AGENTS 同步两个时间点。
- **2026-12-15T08:12+08:00** 发版 `0.7` 完成：修复提交 `f09bd5b`（`修复(兼容): 适配 DSH 0.3 的包导出与错误识别`），发版提交 `bd4b915`（`文档(发版): 发布 0.7 并声明可用 DSH 版本`），附注 tag `0.7`（对象 `745fbe6`）指向 `bd4b915`；经 SOCKS5 代理 `git push origin main` 与 `git push origin 0.7` 均成功，`git ls-remote` 核对远端 main = `bd4b915`、`0.7^{}` = `bd4b915`。每日任务 id `schedule-533b9f62-8213-4f85-a720-8696b12882f8`，下次执行 2026-12-16 09:00（Asia/Shanghai）。`npm pack --dry-run` 4 个文件；用 DSH `evaluatePluginCompatibility` 核对 `engines.dsh` 对 0.2.2-rc.5/0.3.0-rc.1/0.3.0-rc.2 通过、对 0.3.0-rc.3/0.3.0/0.2.2-rc.4 拒绝。
- **2026-12-15T08:05+08:00** 发布 0.7：`package.json` 升 `0.7.0` 并新增 `engines.dsh` 声明「可用 DSH 版本」`>=0.2.2-rc.5 <=0.3.0-rc.2`（DSH `evaluatePluginCompatibility` 读取；0.1–0.6 未声明，在 0.2.2-rc.5 上可导入、0.3.x 上因 `./brand` 导入失败不可用，README 已列出版本表）。新增每天 09:00（Asia/Shanghai）的 DSH 定时任务「每日检查 DSH 新版本并发布兼容版本」（id `schedule-533b9f62-8213-4f85-a720-8696b12882f8`，投递到当前会话）：检查 npm 最新版，未落在 `engines.dsh` 内则按目标版升级指南与导入/fake-ctx 测试做兼容，兼容后升一个插件版本并把最新版纳入可用 DSH 版本（无需改代码时发只改版本号/`engines.dsh`/版本文案的空版本），不兼容或测试失败只报告不发版。README / AGENTS / `.agents/index.json` 同步 0.7、可用 DSH 版本表与巡检说明。
- **2026-12-15T07:55+08:00** 修 DSH 0.3.x 兼容：0.3.0 起 `@deepseek-ai/dsh-commands/brand` 子路径导出被移除，启动日志报 `ERR_PACKAGE_PATH_NOT_EXPORTED`（导入自 `index.js`）；改为从包根 `@deepseek-ai/dsh-commands` 导入 `CommandDefinitionId`（0.2.2-rc.5 根入口同样重导出，双向兼容）。同时把 `performCompact()` 的 `ManualCompactionError` 判定改为 `instanceof || error?.name === 'ManualCompactionError'`，避免 `link:` 安装下宿主与插件各持一份 `@deepseek-ai/dsh-compaction` 时 `busy` 被误判成致命失败。依据目标版本 0.3.0-rc.2 的 upgrade-guide 逐条核对本插件用到的接缝（`ctx.commands.register` / `ctx.agents` / `agentPresets.serviceFor` / `agent.session.surface` / `session.append` / `agent.inject` / `agent/status` / `compactNow` 均未变）。验证：`node --check`；在 0.2.2-rc.5、0.3.0-rc.1、0.3.0-rc.2 三套包的 `@deepseek-ai` 下 import 成功；fake-ctx 模拟立即压缩、busy（外来 class 实例）、changed、取消、auto 开关均通过。README 增补「可用 DSH 版本」与排错条目。当时未改 version / 未提交 / 未发版。
- **2026-12-13T03:20+08:00** 修「压缩无声进行、结束时突然冒出卡片」：用户实测会话结束后没有压缩开始提示，过一会儿直接出现「上下文已压缩」卡片。根因是后台路径（排队补跑 / auto）在 `compactNow` 前没有任何提示，而 `agent.inject` 的 notice 在空闲会话里会滞留 inbox 到下一次唤醒，即使补了也不即时。`attach()` 新增 `publishNotice()`：用 `session.append('user/message', createUserMessage({...form:'notice'}), { surfaceOp: 'append' })` 把开始提示直接落 surface（与 agent-loop 落盘上下文消息同形制）；`attempt()` 在 `running = true` 前发 `排队压缩开始：正在压缩 N 条历史，摘要生成后会自动生效。`（`startNotified` 去重，tick 每 2 秒重试不刷屏，busy 保持 true，`stopQueue()` 复位）；`autoCompact()` 发 `自动压缩开始：…`，`busy` 时补 `自动压缩跳过：会话正忙，本次未执行。`。手动命令路径不加（命令卡片已有 running 态）。开始提示落在 surface 末尾，核心 `selectCompactableRange(retainTokens=0)` 保留最后节点，不会被本次压缩吃掉。README / AGENTS / `.agents/index.json` 同步功能表、回执对照、验证清单与已知边界。`node --check` + fake-ctx 模拟：手动不发、排队补跑一条开始 + 一条完成、auto 一条开始 + 一条完成、不足 10 条零提示、tick 反复 busy 只发一条开始、auto busy 开始 + 跳过两条。
- **2026-11-24T01:30+08:00** 新增**最少 10 条历史消息门槛**（用户定 N=10，并强调「没压缩也要有提示」）：`MIN_MESSAGES = 10`，`attach()` 加 `messageCount()`（读 `agent.session.surface.nodes.length`，拿不到返回 `null` 不拦截）/ `belowMin()`。三条路径各加一次判定：手动命令在置 `queued` 前返回 `当前历史消息 N 条，不足 10 条，未压缩。`；排队补跑 `attempt()` 在超时判定后 `stopQueue()` 并发 notice `排队压缩跳过：当前历史消息 N 条，不足 10 条，本次未执行。`（tick 通道也发，用户要提示）；`autoCompact()` 在 `running` 检查后发 notice `自动压缩跳过：…`。notice 不唤醒模型，不递归。核心 `compactNow` 未改（它 2 条就肯压，门槛只在插件侧）。`AUTO_ON_TEXT` 同步加门槛说明。README / AGENTS / `.agents/index.json` 同步功能表、回执表、排错、验证、已知边界与版本到 0.6。本地 `node --check` + fake-ctx 模拟四路径：9 条时三路径都提示且 `compactNow` 零调用，20 条时正常压缩。发版 `0.6`：提交 `cb67a02`，附注 tag `0.6`（对象 `f534160`）指向同一提交，`git push origin main` 与 `git push origin 0.6` 经 SOCKS5 代理推送成功；`git ls-remote` 核对远端 main = `cb67a02`、`0.6^{}` = `cb67a02`。本机 01:27:41 重启 dsh（在 01:22 改完源码之后），宿主日志无 `ERR_MODULE_NOT_FOUND` / bundle 激活失败。
- **2026-11-22T13:45+08:00** 命令改为**无参命令族**：用户实测 DSH 的斜杠命令输入框不接受参数（`/compact_queue auto` 整段被当普通消息发给模型），尽管后端 `parseCommand` 会解析 `rawInput`。`apply()` 由注册一条改为注册四条无参命令：`/compact_queue`、`/compact_queue_unlimited`、`/compact_queue_auto`、`/compact_queue_cancel`，共用 handler 按 `mode` + `invocation.agent` 分派；`runCommand(mode, invocation)` 保留旧参数写法兼容。README / AGENTS / `.agents/index.json` 同步命令名、排错口径、版本到 0.5。本机 web profile 从 `#0.2` 副本切到 `link:` 安装；为修 `ERR_MODULE_NOT_FOUND`，仓库内加了 `node_modules/@deepseek-ai` 符号链接（`.git/info/exclude` 排除）。`node --check` 与本地模拟注册验证四条命令全部注册；13:49 重启 dsh，宿主日志无 `ERR_MODULE_NOT_FOUND` / bundle 激活失败。发版 `0.5`：提交 `8316264`，附注 tag `0.5` 指向同一提交，`git push origin main` 与 `git push origin 0.5` 经 SOCKS5 代理推送成功，`git ls-remote` 核对远端 main = `8316264`、`0.5^{}` = `8316264`。
- **2026-11-22T12:10+08:00** 新增 `/compact_queue auto`（每次空闲自动压缩，仅限当前会话，不递归）：`attach()` 增 `autoEnabled` 布尔，新增 `autoCompact()` 只由 `agent/status` 的 idle 翻转调用（不启动 tick、不排队，靠 maintenance 不发事件 + notice `wakeup=false` 保证不递归）；`cancel` 连带关 auto；`dispose` 清 autoEnabled。USAGE 加 auto、新增 `AUTO_ON_TEXT`/`AUTO_OFF_TEXT`，命令 description 更新。README（功能/用法/auto 专节/回执/排错/验证/已知边界）与本文件（愿景/架构图/双通道/模块图/测试/编码规范/AI 指引）同步更新。已纳入 `0.4`（已推送到 origin）；本机 web profile 仍指向 0.2 副本，需切依赖 + 重启才生效。
- **2026-11-22T12:15+08:00** 发版 `0.4`：承接上条的 `/compact_queue auto`，`package.json.version` → `0.4.0`，附注 tag `0.4` 指向提交 `a3d19c2`。README / AGENTS / `.agents/index.json` 的版本号、钉版本示例、发版口径、tag 清单同步到 0.4。直连 GitHub 的 SSH(22)/HTTPS(443) 超时，改走本地 SOCKS5 代理 `socks5h://127.0.0.1:1080`（`GIT_SSH_COMMAND` 里配 `nc -X 5 -x` 的 ProxyCommand）后，`git push origin main` 与 `git push origin 0.4` 均成功；`git ls-remote` 核对远端 main 与 `0.4^{}` 都是 `a3d19c2`。本机 web profile 仍指向 `#0.2`，未随发版切换（切依赖 + 重启是独立动作）。
- **2026-11-21T17:47+08:00** 发版 `0.3`：`package.json.version` → `0.3.0`，附注 tag `0.3` 随 `main` 一并推送到 origin。README / AGENTS / `.agents/index.json` 的版本号、钉版本示例、发版口径、tag 清单同步到 0.3；`package.json` 既有的去 `private` + `publishConfig.public` 改动随本次一并提交（尚未发 npm），文档里对应的 `private: true` 描述已改为实际状态。本机 web profile 仍指向 `#0.2`，未随发版切换。
- **2026-11-21T17:36+08:00** 排队默认时长 30 分钟 → 24 小时，并新增 `/compact_queue ~`（无限等待）：`MAX_WAIT_MS` 改 24h，新增联动文案常量 `MAX_WAIT_TEXT` 避免回执显示「1440 分钟」；`attach()` 增 `unlimited` 布尔，`~` 置位后跳过超时判定、`stopQueue()` 复位；USAGE 与忙时回执区分「最长等待 24 小时」/「无限等待，不设超时」。README（功能/用法/回执对照/排错/验证/已知边界）与本文件（愿景/双通道/模块图/测试/编码规范/已知问题）同步更新。同日发版 `0.3`。
- **2026-10-21T11:20+08:00** 发版 `0.2`：`package.json.version` → `0.2.0`，附注 tag `0.2` 随 `main` 一并推送。实测依据：宿主命令目录里 `compact_queue` 与 `compact`/`permission`/`plan` 并列；忙时排队后由 idle 通道补跑，回执 `排队压缩完成：压缩了 217 条历史（约 144578 tokens）。`。`.agents/index.json` 同步：命令 `scope` 由 `agent` 改为 `host`、`registeredVia` 改 `ctx.commands.register()`、版本与 tags 更新；当日本机 profile 依赖由本地 tarball 切到 `github:dongasai/dsh_compact_queue#0.2`（装完 `index.js` md5 与本仓一致，`import()` 与 `--dump-config` 均通过）。
- **2026-10-20T14:35+08:00** 修「命令从未注册」：`agent.ctx.commands.register()` 在宿主层插件里必抛 `cannot get property "commands" without inject`（agent scope 的 backing fiber 无 inject，`commands` 不在其 fiber 祖先链上），改为宿主 `ctx.commands.register()` 全局注册一次 + handler 按 `invocation.agent` 分流状态机；profile 改用本地 tarball 装成真实目录。README 的「仅本会话可见」与扩展点表同步改写。
- **2026-10-20T11:15+08:00** 安装章节按 gitea README 的写法重写：恢复「Web 界面装法」（插件页 → 添加插件 → 立即启用，第六版误判为不存在）、删掉「必须手写 `dsh.profile.bundles`」的错误步骤（`dsh plugin` 已走 `@deepseek-ai/dsh-plugin-manager/operations`，装完由 `reconcile()` 自动选中 bundle）、补齐「副本 vs `link:`」区别、无构建步骤说明、装完 `--dump-config | grep -A1` 的实测三行输出与 `systemctl --user restart dsh.service` 提示。
- **2026-10-20T11:05+08:00** 按插件 README 编写规范（`note/readme-spec.md` §2.3）重写 README 安装章节：改成「装 → 登记 bundles → 重启 → 确认」四步编号（每步带命令 + 期望输出），明说没有 registry 装法且插件市场搜不到，补「首次配置：没有」的「情况 → 显示 → 动作」表；`--dump-config` 期望输出改为本机实测三行；删掉重复的独立「确认它真的在工作」「生效条件」两节（并入第 3、4 步）。
- **2026-10-20T10:05+08:00** 按「dsh 插件 README 编写经验」重写 README：补三种装法与四条坑（`--profile` 必填、`bundles` 清单必须手加、`github:` 前缀、tag 必须真实）、回执原文对照表、扩展点占用表、两层验证、已知边界逐条带原因与代价；同时纠正旧 README 的装法——`plugin_manager` 是桌面端内置工具，本环境没有，登记 bundles 也不会由 `dsh plugin` 代劳。
- **2026-10-20T09:52+08:00** 远端落定：`origin` = `git@github.com:dongasai/dsh_compact_queue.git`（新建空仓，`git ls-remote` 无任何 ref）；附注 tag `0.1` 重挂到本提交后与 `main` 一并推送。
- **2026-10-19T20:46+08:00** 初始化架构文档：新增本文件与 `.agents/index.json`；扫描覆盖 4/4 个被跟踪文件（100%）。无子模块，故不生成下级 `AGENTS.md`。
- **2026-10-19T20:29+08:00** `29c6b52 文档(接入): 补 cordis.patch.yml 与 README，使包可按 bundle 装入 profile`
- **2026-10-19T20:20+08:00** `c8b85bf 功能(压缩排队): agent 作用域 /compact_queue 命令，busy 时排队、下次 idle 自动补跑`
