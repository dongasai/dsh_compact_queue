# @dongasai/dsh-compact-queue

给每个 DSH 会话一组**能排队**的压缩命令：`/compact_queue` 及其三个无参兄弟命令。

核心 `/compact` 只认「严格 idle 的 agent」—— `compactNow` 底下的 `runMaintenance` 在非 idle 时
直接 throw，外层包成 `ManualCompactionError('busy')`，命令层把它原样转成一句报错就完事。
会话正忙（上一轮还没收尾、maintenance 还没跑完）时想压一下历史，只能等、只能反复敲。

本插件**不改核心**，另注册四条**无参数**命令（DSH 的命令输入 UX 只认命令名，带空格的参数会被
整段当成普通消息发给模型）：`/compact_queue` 空闲时立刻压缩、忙时把请求排进**本会话**队列等下一次
idle 自动补跑；`/compact_queue_unlimited` 无限等待；`/compact_queue_auto` 切换每次空闲自动压缩；
`/compact_queue_cancel` 撤销。

npm publish --registry https://registry.npmjs.org/ --access public

| 文档 | 只写 | 不写 |
| --- | --- | --- |
| **本文件** | 怎么用：装、用法、回执、排错、验证、边界 | 设计取舍、给 agent 的约束 |
| [index.js](index.js) 文件头「一 ~ 七」 | 为什么：三条官方接缝、双通道触发、失败口径、auto 不递归、开始提示写 surface 的来龙去脉 | 装法与操作步骤 |
| [AGENTS.md](AGENTS.md) | 给 agent 的约束：硬规则、改动连带项、模块地图 | 用户用法 |

## 功能

四条命令都是**无参数**命令 —— DSH 的斜杠命令输入框不接受参数，所以每种动作各占一个命令名。

| 能力 | 说明 |
| --- | --- |
| `/compact_queue` | 空闲 → 立即压缩；忙 → 排队并回执「已排队，最长等 24 小时」 |
| `/compact_queue_unlimited` | 同上，但排队**不设超时**（无限等待本会话空闲），适合长任务会话 |
| `/compact_queue_auto` | **切换本会话自动压缩**：开启后每次 AI 轮次结束（回到 idle）自动压一次，**不递归**（压缩自身不会再触发压缩），仅限当前会话 |
| `/compact_queue_cancel` | 排队中 → 撤销；执行中 → abort 其 signal；auto 开着时连带关闭 |
| 自动补跑 | 本会话下一次 idle 触发；`agent/status` 翻转与 2 秒兜底 tick 双通道，不漏触发、不重叠执行 |
| 开始提示即时可见 | 排队补跑 / auto 在摘要生成前先发一条 `排队压缩开始：…` / `自动压缩开始：…`，压缩不再「无声进行、结束时突然冒出卡片」 |
| 回执不吵人 | 后台完成/失败以折叠 notice 注入，不唤醒模型、不额外烧 token |
| 最少 10 条才压 | 历史消息不足 10 条时，手动命令 / 排队补跑 / auto 三条路径都**跳过并给提示**（`当前历史消息 N 条，不足 10 条，未压缩。`），连摘要请求都不发 |
| 失败不重试 | `ManualCompactionError` 除 `busy` 外一律终态，避免坏循环反复烧摘要请求 |
| 排队按会话隔离 | 命令只注册一次；每个会话各自一份排队状态机，`/compact_queue_cancel` 只影响当前会话 |

不提供：跨会话全局队列、持久化队列、UI 面板、HTTP 路由。本包**没有浏览器半边**，只有 Host 半边。

## 安装

三种装法，按场景选。**都走同一条 pnpm 路径**（`@deepseek-ai/dsh-plugin-manager/operations`，
共用一把 profile 写锁），装完都会出现在侧栏「插件」页的**已安装**列表里。

**都不需要手写注册行**：本包在 `package.json` 里声明了 `dsh.bundle.patch`，只要这个 bundle 被选中，
生效的那一行就来自本包自带的 [cordis.patch.yml](cordis.patch.yml)。命令行（方式二、三）安装会顺带把它
选进 `dsh.profile.bundles`；Web 上（方式一）是装完点 **立即启用** 才选中 —— 不点就只是「装着但没启用」。

本包尚未发布到 npm，所以没有「按包名从 registry 装」这条路：spec 要么是本地路径，
要么是 git 地址。

### 方式一：Web 界面（推荐）

DSH Web → 左侧栏 **插件** → **添加插件** → 填入本仓库绝对路径（或下面的 git 地址）→ **安装** →
装完点 **立即启用**。

仓库地址：https://github.com/dongasai/dsh_compact_queue

- 「添加插件」接受：包名（可带版本）、Git 地址、压缩包、**本地绝对路径**。
- 装完不点**立即启用**，就只是「装着但没启用」。
- 侧栏这个「插件」页才能装和开关；**设置 → 内置插件** 里的清单是只读的。

### 方式二：命令行 · git 源（分发）

```bash
dsh plugin --profile web add github:dongasai/dsh_compact_queue
# 或
dsh plugin --profile web add git+https://github.com/dongasai/dsh_compact_queue.git
# 钉版本（URL 后加 #<tag>，锁到某个发布版本来复现问题 / 稳定使用）
dsh plugin --profile web add github:dongasai/dsh_compact_queue#0.9
```

`dsh plugin --profile <name> <pnpm args>` 把参数交给
`@deepseek-ai/dsh-plugin-manager/operations`（底层仍是该 profile 目录里的 pnpm）。装进来的是
**副本**：之后改本仓库代码不影响已装的副本（想边改边用就走方式三）。

- `--profile` **必填**（不写直接报 `required option '--profile <name> not specified'`）。
- **必须带 `git+` 或 `github:` 前缀**。`git@github.com:owner/repo.git` 这种 scp 写法不会被认成
  git spec，pnpm 会把它当路径，装出一条指向不存在目录的 `link:` 死链。
- **钉版本**：URL 后加 `#`（上面第三条命令就是钉 `0.9`），tag / 分支 / commit 都行；
  本仓库当前 tag 是 `0.9`，对应 `package.json` 的 `0.9.0` —— 不带 `#` 则跟 `main` 走，
  每次装到的都可能是新代码。
- pnpm 默认会拦 `prepare` 等依赖构建脚本；本包**没有任何构建步骤**（纯 ESM 源码 + 一个 cordis
  补丁，没有编译产物），不会遇到。

### 方式三：命令行 · 本地目录（link，开发）

```bash
dsh plugin --profile web add link:<本仓库绝对路径>
```

装成 `link:` 依赖，代码改动立刻是「已装的那份」—— 适合边改插件边用。

- 改 [index.js](index.js) 或 [cordis.patch.yml](cordis.patch.yml)：**要重启 Harness** 才生效。
- 本包**只有 Host 半边**（没有 `client.js`、没有浏览器 bundle），刷新页面不解决任何问题。

### 装完确认

命令行可以直接看合成后的 profile 树（不启动服务）：

```bash
dsh --profile web --dump-config | grep -A1 dsh-compact-queue
```

期望看到（本机实测，2026-10-20）：

```yaml
# == @dongasai/dsh-compact-queue
- id: dsh-compact-queue
  name: '@dongasai/dsh-compact-queue'
```

**运行中的实例要重启才会加载它**（插件行是启动时合成的）：

```bash
systemctl --user restart dsh.service     # 按你的部署方式替换
```

重启后在会话里敲 `/compact_queue`：出现任意一句回执即注册成功。报「未知命令」= 没重启，或装进了
别的 profile（命令作用域跟着 agent 走，别的 profile 里看不到）。

### 卸

```bash
dsh plugin --profile web remove @dongasai/dsh-compact-queue
```

卸载时插件管理会把它从 `dsh.profile.bundles` 里一并摘掉；重启后命令消失。

## 用法

| 输入 | 行为 |
| --- | --- |
| `/compact_queue` | 立即尝试；会话忙则排队（回执写明「已排队，最长等 24 小时」与撤销方式） |
| `/compact_queue_unlimited` | 立即尝试；会话忙则排队且**不设超时**（回执写明「无限等待，不设超时」） |
| `/compact_queue_auto` | 切换本会话自动压缩（开/关）：开启后每次回到 idle 自动压一次；关掉后不再自动压 |
| `/compact_queue_cancel` | 排队中 → 撤销；执行中 → abort；都没有 → 报「当前没有排队的压缩」；同时关掉 auto |
| `/compact_queue <其它参数>` | 若客户端真把参数送进来，旧写法 `auto` / `~` / `cancel` 仍兼容；其余参数回用法提示 |

**最少 10 条历史消息**：三种触发路径在调用核心 `compactNow` 之前都先数一遍
`agent.session.surface.nodes.length`，不足 10 条就直接跳过并给提示，不产生摘要请求。核心本身
2 条就肯压（首条是 system 消息时 3 条），这里主动抬高门槛，避免短会话白烧 token。

一次典型交互（忙时）：

```
你  ▸ /compact_queue
dsh ▸ 会话正忙，压缩已排队：将在本会话下一次空闲时自动执行（最长等待 24 小时）。/compact_queue_cancel 可撤销。

    …本轮结束、会话回到 idle…

dsh ▸ 排队压缩开始：正在压缩 42 条历史，摘要生成后会自动生效。   ← 立即出现，不用等摘要
dsh ▸ 排队压缩完成：压缩了 42 条历史（约 18304 tokens）。     ← 折叠 notice

    …核心写入 checkpoint，「上下文已压缩 · 已压缩 42 条历史记录（约 18304 tokens）」卡片出现…
```

空闲时打这条命令不排队，直接回 `压缩完成：42 条历史（约 18304 tokens）。`，并带
`sourceEventSeq` 指向摘要事件（与核心 `/compact` 同规格）。没有可压缩范围时回
`当前没有可压缩的历史。`

忙时想彻底不限等待时长，用 `/compact_queue_unlimited`：回执里的「最长等待 24 小时」换成
「无限等待，不设超时」，其余行为一致；一直挂到本会话空闲或被 `/compact_queue_cancel` 撤销。

### auto：每次空闲自动压缩（不递归）

`/compact_queue_auto` 是**本会话**的开关：开启后，每次这一轮 AI 结束、会话回到 idle，
就自动压一次历史，不用每轮手敲。再敲一次 `/compact_queue_auto` 关闭，`/compact_queue_cancel` 也会连带关闭。

它**不会递归压缩**，原因有三条（源码文件头「五」有详细论证）：

1. 自动压缩只挂在 `agent/status` 的 idle **翻转**上；一轮 AI 是 idle→running→idle，
   只有最后一次翻转触发；
2. 压缩自身的 maintenance 阶段，DSH 把 `maintenance` 也算作 `idle`，状态不翻转就不发
   事件——所以压缩过程不会触发下一次压缩；
3. 完成回执走 `form:'notice'` 的 inject，不唤醒模型、不产生新的轮次。

因此：压完没有新消息时，auto 会安静停着；只有**新一轮 AI 真的结束**才再压一次。
忙时（`busy`）只跳过本次，不排队、不重试，等下一次 idle。auto 与手动排队互斥，共用
一个 `running` 锁，不会重叠执行。开启/关闭只影响当前会话，别的会话不受影响。

每次自动压完（哪怕是「没有可压缩的历史」）都会发一条折叠 notice，回执如下：

| 场景 | 原文 |
| --- | --- |
| 开启 | `已开启本会话自动压缩：每次会话回到空闲时压缩一次（历史不足 10 条会跳过，压缩自身不会触发再次压缩）。/compact_queue_auto 可关闭。` |
| 关闭 | `已关闭本会话自动压缩。` |
| 自动压开始 | `自动压缩开始：正在压缩 N 条历史，摘要生成后会自动生效。` |
| 自动压跳过（不足 10 条） | `自动压缩跳过：当前历史消息 N 条，不足 10 条，未执行压缩。` |
| 自动压跳过（会话忙） | `自动压缩跳过：会话正忙，本次未执行。` |
| 自动压成功 | `自动压缩完成：压缩了 N 条历史（约 M tokens）。` |
| 自动压无历史 | `自动压缩检查：当前没有可压缩的历史。` |
| 自动压失败 | `自动压缩失败：<原因>` |

### 回执原文对照

排错时按文案直接查表：

| 场景 | 原文 |
| --- | --- |
| 忙、已排队（默认） | `会话正忙，压缩已排队：将在本会话下一次空闲时自动执行（最长等待 24 小时）。/compact_queue_cancel 可撤销。` |
| 忙、已排队（无限等待） | `会话正忙，压缩已排队：将在本会话下一次空闲时自动执行（无限等待，不设超时）。/compact_queue_cancel 可撤销。` |
| 重复入队 | `压缩已在队列中（已排队约 N 分钟）。/compact_queue_cancel 可撤销。` |
| 正在压缩 | `压缩正在执行中。` |
| 开启 auto | `已开启本会话自动压缩：每次会话回到空闲时压缩一次（历史不足 10 条会跳过，压缩自身不会触发再次压缩）。/compact_queue_auto 可关闭。` |
| 关闭 auto | `已关闭本会话自动压缩。` |
| 撤销排队 | `已撤销排队的压缩。`；若 auto 开着则 `已撤销排队的压缩，并关闭自动压缩。` |
| 取消执行中 | `正在取消执行中的压缩。`；若 auto 开着则 `正在取消执行中的压缩，并关闭自动压缩。` |
| 撤销空操作 | `当前没有排队的压缩。`；若 auto 开着则 `已关闭自动压缩（当前没有排队的压缩）。` |
| 参数不对（旧客户端） | `可用命令：/compact_queue（排队或立即压缩）· /compact_queue_unlimited（无限等待）· /compact_queue_auto（切换本会话自动压缩）· /compact_queue_cancel（撤销）` |
| 手动压缩不足 10 条 | `当前历史消息 N 条，不足 10 条，未压缩。` |
| 预设缺服务 | `本会话挂载的 agent preset 没有提供 compaction 服务，无法压缩。` |
| 排队补跑成功 | `排队压缩完成：压缩了 N 条历史（约 M tokens）。` |
| 排队补跑跳过（不足 10 条） | `排队压缩跳过：当前历史消息 N 条，不足 10 条，本次未执行。` |
| 排队补跑无历史 | `排队压缩完成前检查：当前没有可压缩的历史。` |
| 排队补跑失败 | `排队压缩失败：<原因>` |
| 排队超时 | `/compact_queue 排队超时（等待超过 24 小时，会话一直未空闲），本次压缩已取消。` |
| 排队补跑开始 | `排队压缩开始：正在压缩 N 条历史，摘要生成后会自动生效。` |
| 自动压开始 | `自动压缩开始：正在压缩 N 条历史，摘要生成后会自动生效。` |
| 自动压跳过（会话忙） | `自动压缩跳过：会话正忙，本次未执行。` |

压缩本身的失败按 `ManualCompactionError.code` 逐条映射，原文如下（源码 `FAILURE_TEXT`）：

| code | 回执原文 |
| --- | --- |
| `cancelled` | `压缩已取消。` |
| `changed` | `选定的历史在替换前发生了变化，本次未执行。详情见会话日志。` |
| `summary` | `未能生成有效摘要。详情见会话日志。` |
| `commit` | `压缩未正常结束，部分历史可能已变动；请先检查会话状态再重试。` |
| `persistence` | `压缩已完成，但会话未能保存。` |

其余 code 回 `压缩失败（<code>）。`；非 `ManualCompactionError` 回 `压缩失败：<message>`。
`busy` 不会出现在回执里——它只表示「还没轮到」，继续排队等下一次 idle。

上面都是**命令回执**（完整一句话）。排队补跑 / auto 的 notice 在 UI 里折叠成一行，文案是
`排队压缩开始：N 条` / `自动压缩开始：N 条` / `排队压缩完成：N 条 ~M tokens` /
`自动压缩跳过：会话正忙` / `排队压缩：没有可压缩的历史` / `排队压缩失败` /
`compact_queue 排队超时，已取消`，展开可见完整正文。

## 结构

| 文件 | 作用 |
| --- | --- |
| [index.js](index.js) | 唯一源码：`apply(ctx)` 遍历/监听 agent，`attach(ctx, agent)` 为每个 agent 挂状态机与命令 |
| [cordis.patch.yml](cordis.patch.yml) | bundle 补丁，`- insert:` 一行把插件挂到**宿主层** |
| [package.json](package.json) | `exports` / `files` / `dsh.bundle.patch`；`publishConfig.public` |
| [AGENTS.md](AGENTS.md) | 给 agent 的架构地图与硬约束 |

Host 半边 `inject: ['commands', 'agents', 'agentPresets']` —— 要宿主层的 agent 注册表、预设注册表
和命令服务；压缩服务是运行时跨 realm 取的（`ctx.agentPresets.serviceFor(agent, 'compaction')`），
不在 inject 里。

扩展点占用：

| 槽位 / 服务 | 占用 | 说明 |
| --- | --- | --- |
| `commands`（宿主层全局） | `compact_queue` / `compact_queue_unlimited` / `compact_queue_auto` / `compact_queue_cancel` | 四条无参命令；handler 用 `invocation.agent` 找该会话的排队状态机 |
| `agent/status` 事件 | 监听 `idle` 翻转 | 双通道之一，挂在 `agent.ctx`；auto 模式也只吃这条通道（不启动 tick） |
| 定时器 | 2 秒 `unref()` tick | 双通道之二，兼做默认 24 小时超时判定；`/compact_queue_unlimited` 排队跳过超时；auto 模式不启动它 |
| HTTP 路由 / UI 槽位 / 其它服务 | 不占 | 本包没有浏览器半边 |

## 与 Agent 的关系

- 命令由**人**敲；agent 那边看到的是压缩之后的历史，不需要（也无法）自己触发排队。
- 排队/自动压缩完成的 notice 是**系统回执**（`source.kind: 'compact-queue'`、`form: 'notice'`），不唤醒模型、不计为你发的消息。
- 排队补跑 / auto 的**开始提示**同样带 `kind: 'compact-queue'`、`form: 'notice'`，但它直接写进 surface（不走 inject），所以压缩一开始就能在聊天流看到；代价是它是一条持久化的 user 消息，会被下一次压缩吸收进摘要。
- auto 的开关也由人敲命令控制（`/compact_queue_auto` 开/关、`/compact_queue_cancel` 连带关）；agent 不会自己开启它。开启状态只在该会话内存里，重启即关闭。
- 核心 `/compact` 行为一字未改；本插件失败也不影响那条命令。

## 可用 DSH 版本

`package.json` 的 `engines.dsh` 声明**可用 DSH 版本**范围（DSH 的 `evaluatePluginCompatibility` 读取它；声明了 `engines.dsh` 时忽略 `peerDependencies`，预发布版本也参与比较）：

| 本插件版本 | 可用 DSH 版本（`engines.dsh`） | 实测 / 说明 |
| --- | --- | --- |
| 0.9.0 | `>=0.3.0-rc.2 <0.5.0-0` | 空版本：插件代码同 0.8.0；范围对齐其它自研插件（覆盖 0.3.x / 0.4.x，0.2.x 不再支持，拒绝 0.5.x 预发布），已在 DSH 0.4.0-rc.1 与 0.4.0-rc.2 上通过导入与启动验证 |
| 0.8.0 | `>=0.2.2-rc.5 <=0.3.0-rc.3` | 空版本：插件代码同 0.7.0；已在 DSH 0.3.0-rc.3 上通过导入与 fake-ctx 模拟 |
| 0.7.0 | `>=0.2.2-rc.5 <=0.3.0-rc.2` | 在 DSH 0.2.2-rc.5、0.3.0-rc.1、0.3.0-rc.2 上验证 |
| 0.1–0.6 | 未声明 | 在 DSH 0.2.2-rc.5 上可导入/运行；0.3.x 上因 `@deepseek-ai/dsh-commands/brand` 子路径被移除而加载失败 |

0.9.0 起 `engines.dsh` 的下限对齐其它自研插件为 `0.3.0-rc.2`（0.8.0 曾声明支持 `0.2.2-rc.5`，0.9.0 不再支持 0.2.x）。

0.3.x 的适配改动：

- `CommandDefinitionId` 改为从包根 `@deepseek-ai/dsh-commands` 导入（0.3 移除了 `./brand` 子路径导出；0.2.x 根入口本就重导出同一函数，两端通用）。
- `ManualCompactionError` 同时按 `instanceof` 与 `name === 'ManualCompactionError'` 识别；`link:` 安装或宿主/插件各持一份 `@deepseek-ai/dsh-compaction` 时，不同模块实例的 class 无法通过 `instanceof`，只认 `instanceof` 会把 `busy` 误判成致命失败。

其他说明：

- 升级 DSH 前先读安装目录的 `docs/upgrade-guide/README.md`；本插件只占用宿主接缝 `commands` / `agents` / `agentPresets`，并导入 `dsh-commands`、`dsh-compaction`、`dsh-llm` 的公开导出。
- `link:` 开发安装依赖仓库内的 `node_modules/@deepseek-ai` 符号链接；它必须指向**正在运行**的 DSH 安装里的同名目录（版本不一致会出现 `ERR_PACKAGE_PATH_NOT_EXPORTED` 或跨版本模块实例问题）。git / tarball 安装由 DSH resolver 路由到安装内副本，没有这个坑。
- **每日巡检**：DSH 定时任务「检查 DSH next 兼容并发布维护插件版本」每天 12:00 和 22:00（Asia/Shanghai）检查 `@deepseek-ai/dsh` 的 next/latest 是否落在 `engines.dsh` 内。不在范围内时按目标版做兼容性测试；通过后升一个插件版本并扩大「可用 DSH 版本」；不需要改代码时发一个只更新可用 DSH 版本和版本文案的空版本；无法兼容或测试失败时只报告，不发版、不推送。

## 排错

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 启动日志报 `Package subpath './brand' is not defined by "exports"` | DSH 0.3 移除了 `@deepseek-ai/dsh-commands/brand` 子路径；旧代码从该子路径导入 `CommandDefinitionId` | 升级到包含 0.3 兼容修复的代码（已改为从 `@deepseek-ai/dsh-commands` 包根导入），然后重启 dsh |
| `link:` 安装升级 DSH 后报导入错误或 `busy` 不排队 | 仓库 `node_modules/@deepseek-ai` 符号链接仍指向旧/另一版本的安装 | 把该符号链接改指向当前运行 DSH 安装的 `node_modules/@deepseek-ai`（或改用 git/tarball 安装），重启 dsh |
| 命令补全里没有 `/compact_queue` | 没重启；或 Web 上装了没点「立即启用」；或装到了别的 profile | 按「安装 → 装完确认」逐条核：`dsh --profile web --dump-config \| grep -A1 dsh-compact-queue` 有没有那三行 |
| `/compact_queue_auto` 等命令被当成普通消息发给模型 | 运行中的实例在装 0.5 前就启动了、没重启；或 bundle 没被选中 | 重启 dsh 服务；再敲 `/` 看补全菜单有没有 `compact_queue_auto`。**DSH 命令不接受参数**：`/compact_queue auto` 这种写法一定会变普通消息，必须用无参命令 `/compact_queue_auto` |
| 一直回「已排队」不下去 | 会话确实一直被占用（长任务、subagent、其它 maintenance 占着） | 等本轮结束；或 `/compact_queue_cancel` 撤销 |
| auto 开着但一次都没自动压 | 会话没有产生 idle 翻转（一直 running），或还没发过新消息 | 让一轮 AI 正常结束；auto 只在回 idle 时触发，且不会自己触发自己 |
| 回「当前历史消息 N 条，不足 10 条」 | 本会话 surface 历史不够，门槛拦截，未发摘要请求 | 继续对话攒到 10 条；这是刻意省 token 的门槛，不是故障 |
| 回「本会话挂载的 agent preset 没有提供 compaction 服务」 | 当前 preset 没挂 compaction 实现 | 换回带压缩的 preset；这不是排队逻辑的问题 |
| 排队到 24 小时突然消失、没有任何提示 | tick 通道命中超时的已知静默缺陷 | 用 `/compact_queue_unlimited` 排队可绕过超时；详见「已知边界」第 3 条 |
| 装完报「找不到包」 | git 规格写成 `git@…` scp 写法，被当成本地路径 | 改成 `github:dongasai/dsh_compact_queue#0.9` |
| 报 tag 不存在 | 钉了未发布的版本 | `git ls-remote --tags origin` 选真实 tag（当前 `0.9`） |
| 插件被 DSH 拒绝加载：`incompatible-version` / 要求不满足 | 当前 DSH 版本不在该插件版本的 `engines.dsh`（可用 DSH 版本）区间内 | 换用支持当前 DSH 的插件版本（见「可用 DSH 版本」表），或升级 DSH 后重试 |

## 怎么验证

命令行能覆盖的：

```bash
node --check index.js                                        # 语法：无输出即通过
npm pack --dry-run                                           # 应恰好 4 个文件（index.js / cordis.patch.yml / package.json / README.md）
grep -n 'dsh-compact-queue' ~/.dsh/profiles/web/package.json  # 两行：dependencies + dsh.profile.bundles（安装时自动登记）
git ls-remote --tags origin                                  # 当前应看到 0.1、0.2、0.3、0.4、0.5、0.6、0.7、0.8、0.9 及各自指向的提交
dsh --profile web --dump-config | grep -A1 dsh-compact-queue                 # 期望三行，见「装完确认」
```

只能在会话里打勾的（没有自动化测试，逐条手验）：

1. idle 时 `/compact_queue` → 立即 `压缩完成：N 条历史（约 M tokens）。`
2. 忙时 `/compact_queue` → 回「已排队」；本轮结束后收到 `排队压缩完成：…` notice
3. 排队中 `/compact_queue_cancel` → `已撤销排队的压缩。`，之后不再触发
4. 排队中再敲 `/compact_queue` → `压缩已在队列中（已排队约 N 分钟）。`，不产生第二份压缩
5. 忙时 `/compact_queue_unlimited` → 回执写「无限等待，不设超时」；会话转 idle 后仍会补跑（超时不会清掉它）
6. `/compact_queue_auto` → 回「已开启…」；之后每轮 AI 结束收到一条 `自动压缩完成：…` notice；**不敲新消息时不再出现第二条**（验证不递归）
7. auto 开着时 `/compact_queue_cancel` → 回执带「并关闭自动压缩」，之后再结束一轮不再自动压
8. 两个会话分别开 auto：A 开不影响 B；重启后 auto 默认关闭
9. 关掉该会话 → 后台无残留定时器、无 unhandled rejection（看宿主日志）
10. 历史不足 10 条时敲 `/compact_queue`、或开着 auto 结束一轮 → 回「不足 10 条」提示，且不产生摘要请求（看宿主日志无摘要调用）
11. 忙时 `/compact_queue` 排队 → 本轮结束、压缩刚开始就应看到 `排队压缩开始：…`，不用等摘要生成完；auto 同理（`自动压缩开始：…`）

## 已知边界

1. **队列不持久化**。只存在内存，`dsh` 重启即丢。代价：重启前排队的那次压缩不会补跑。原因：压缩请求本身就是一次性的，落盘反而要处理「重启后该不该替你做」。
2. **默认最长等 24 小时**，超过就清队列；`/compact_queue_unlimited` 可跳过超时、无限等待。代价：默认档下真忙超过一天的会话会丢这次请求；`/compact_queue_unlimited` 档下若会话一直不空闲，请求会一直挂着，直到 `/compact_queue_cancel` 或会话销毁。
3. **tick 通道命中的超时是静默的**（未修）。`attempt(false)` 不发 notice，所以「一直忙到超时、期间没有 idle 翻转」时队列被清掉却没有任何提示；只有 idle 事件那条通道会回执。用 `/compact_queue_unlimited` 排队不设超时，不会触发这条。修法在 [AGENTS.md](AGENTS.md) 的连带项里记着。
4. **只对已有/新建 agent 生效**。晚创建的 agent 由 `agent/created` 补挂；但**重启前**已存在的会话不会补注册命令——必须重启。
5. **每个会话独立**。没有全局队列，也不会把 A 会话的压缩请求带进 B 会话；auto 开关同样按会话隔离。
6. **auto 开关不持久化**。只在该 agent 的内存状态里，重启/会话销毁即关闭；每次要用都得重新敲 `/compact_queue_auto`。
7. **auto 下 busy 只跳过、不重试**。会话被占用时那次 idle 翻转白白错过，要等下一次轮次结束才压；这是刻意的——不排队就没有超时/静默取消那类问题，也不会自己烧摘要请求。
8. **`attempt()` 开头重复调用 `isLive()`**，属无害死代码（AGENTS.md 的已知问题清单里也记着）。
9. **开始提示是一条持久化的 user 消息**（不是 inject）。好处是压缩一开始就能看到；代价是每次后台压缩在 surface 上多一条 notice 节点，下一次压缩会把它一起吸收进摘要（它不在最后一次保留的尾节点里时）。这是为了让「开始」可见而付的账，见 [index.js](index.js) 文件头「七」。
10. **无自动化测试**。状态机与定时器只能手验，验证清单见上一节。
11. **10 条门槛只数 surface 节点**（含 system 消息头）；核心实际可压范围还要去掉 system 头、保留最后一个节点，所以 10 条时最多压 9 条（有 system 头时 8 条）。门槛写死为 `MIN_MESSAGES = 10`，没有配置项；要改得动源码。

## 发版

- 当前版本：`package.json` 的 `0.9.0` ↔ 附注 tag `0.9`（**不带 `v`**，延续 `0.1` / `0.2` / `0.3` 的命名）
- 远端：`origin` = `git@github.com:dongasai/dsh_compact_queue.git`
- 流程：改 `package.json.version` 与 `engines.dsh`（可用 DSH 版本）→ `git tag -a 0.9 -m …` → **`git push origin main` 与 `git push origin 0.9` 两条都推**（只推分支会漏 tag，克隆方拉不到对应版本）

## 相关文件

| 文件 | 内容 |
| --- | --- |
| [index.js](index.js) | 命令注册、排队状态机、notice 回执、失败映射（含「为什么」文件头注释） |
| [cordis.patch.yml](cordis.patch.yml) | 宿主层 `insert` 一行 |
| [package.json](package.json) | 包元数据与 `dsh.bundle.patch` |
| [AGENTS.md](AGENTS.md) | agent 侧的架构地图、硬约束、改动连带项 |
| [.agents/index.json](.agents/index.json) | 架构扫描索引（模块快照、覆盖率、缺口） |
