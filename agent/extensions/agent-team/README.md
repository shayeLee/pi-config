# agent-team 数据流说明

`agent-team` 扩展向 Pi 注册 `subagent` 工具，通过独立的 Pi 子进程运行项目级或用户级子角色。扩展只负责角色发现、任务转发、事件采集和结果汇总，不包含具体领域的角色提示词。

## 核心原则：数据与展示分离

数据流与展示是本扩展的两条独立主线，必须保持单向、可替换的分层：

- **数据流层**（`agents.ts` + `index.ts`）：负责角色发现、任务转发、子进程编排、JSON 事件采集、结果汇总与失败判定。其产物只有两个：`content`（进入主代理模型上下文）和 `details`（结构化完整记录）。
- **展示层**（`fleet-view.ts` + `fleet-web.ts`）：只消费数据流层的事件与 `SingleResult` 引用，负责 TUI FleetView、对话浮层和只读 Web UI。展示层不持有数据流逻辑，也不反向写入任何数据。
- **中立契约**（`fleet-store.ts`）：两层共享的 Fleet 运行状态容器。数据流层向它发布状态与事件，展示层订阅它渲染；它不 import 任何一层，可单独被替换。停止操作是显式的控制端口——展示层调用 `FleetStore.stop()` 请求、由数据流层持有的 `run.stop()` 回调实际执行进程终止，不属于“只读消费”的违例。

由此派生两条硬性规则：

1. **单向依赖**：数据流层不得 import 或依赖展示层的渲染组件；两层都只依赖中立契约 `fleet-store.ts`。唯一例外是扩展入口（composition root）需要 import `FleetWidget` / `showFleetOverlay` 等来注册 UI 组件，属于装配行为，不属于数据流逻辑依赖（`harness/presentation.mjs` [0] 用静态断言守护该边界）。
2. **只读消费**：展示层不得修改主代理收到的 `content`、结构化 `details` 或 `{previous}` 传递规则；删除或替换展示层不应影响数据流产物（`harness/presentation.mjs` 用深冻结 fixture 断言序列化器不改源数据）。

两层之间的契约由类型显式定义：`FleetRun`、`SingleResult`、`Message`、`FleetUsage`、`FleetToolUpdate`。新增能力时，先确定它属于数据流还是展示；跨层通信一律通过 `FleetStore` 的订阅者事件与控制端口，不直接互相调用内部函数。

## 数据流概览

```text
主代理调用 subagent
  → 按 agentScope 发现角色 Markdown
  → 读取角色 frontmatter 和正文
  → 将角色正文作为子代理追加系统提示词
  → 将 task 作为子代理用户任务
  → 启动无会话的 Pi JSON 子进程
  → 采集 message_end 等 JSON 事件
  → 提取最终 assistant 文本
  → content 返回主代理，details 保留完整过程供 UI 使用
```

## 角色发现

角色由 `agents.ts` 从 Markdown 文件加载。每个文件需要以下 frontmatter：

```yaml
---
name: worker
description: 角色说明
tools: read, grep, find, ls, bash, edit, write
model: provider/model
---
```

Markdown 正文是该角色的系统提示词。

### JSON 覆盖（agents.override.json）

角色目录下可放置同名的 `agents.override.json`，按角色名对 Markdown frontmatter 做字段级覆盖：

```json
{
  "worker": {
    "model": "provider/model",
    "thinking": "high",
    "tools": ["read", "bash", "edit", "write"]
  }
}
```

覆盖规则：

- 只覆盖 JSON 里显式出现的字段；未出现的字段沿用 Markdown frontmatter 的值。
- `tools` 可以是逗号分隔字符串或字符串数组，替换（而非合并）Markdown 里的工具列表。
- 传空值表示清除 Markdown 值、回退到子进程默认：`"model": ""`、`"thinking": ""`、`"tools": []`（清除后不再传 `--tools`）。
- 字段类型不合法（如 `"model": 123`，或 `tools` 数组含非字符串元素）时忽略该字段，保留 Markdown 值。
- 角色键名会去除首尾空格后再匹配。
- 无法解析的 JSON、非对象根节点静默忽略；覆盖键在适用作用域中没有对应 Markdown 角色时会被忽略（`both` 作用域下，项目级覆盖可以匹配同名用户级 Markdown）。
- `user` 作用域只应用用户级覆盖，`project` 作用域只应用项目级覆盖。`both` 作用域下，同名项目 Markdown 角色整体优先并使用项目级覆盖；若项目中没有同名 Markdown，则项目级覆盖会按字段应用到同名用户级角色（角色来源、描述和正文仍来自用户级 Markdown）。

`agentScope` 决定发现范围：

- `both`：默认值。同时读取用户级角色和当前工作目录向上最近的 `.pi/agents`；同名角色由项目级配置覆盖用户级配置。
- `project`：只读取当前项目的 `.pi/agents`。
- `user`：只读取用户级 Pi agent 目录中的 `agents`。

角色配置在每次 `subagent` 调用时重新发现，不缓存到扩展的长期状态中。

## 系统提示词与任务提示词

每个子代理使用独立 Pi 进程和独立上下文窗口。

角色正文会写入权限为 `0600` 的 UTF-8 临时文件，并通过：

```text
--append-system-prompt <临时文件>
```

传给子进程。子进程结束后，扩展删除该临时文件和临时目录。

在当前 Pi 0.82.1 中，显式传入 `--append-system-prompt` 后，角色正文会作为本次调用的追加系统提示词来源；项目自动发现的 `.pi/APPEND_SYSTEM.md` 不会再次追加。Pi 的基础系统提示词以及正常发现的 `AGENTS.md`、`CLAUDE.md` 等项目上下文仍按子进程规则加载。

任务以单个进程参数传递：

```text
Task: <task>
```

子进程使用 `shell: false`，因此任务中的换行、引号、Unicode 和普通 `$` 字符不会经过 Shell 展开。

父代理的会话历史、附件、工具结果和隐含上下文不会自动复制给子代理。调用方需要让 `task` 自包含，明确给出目标、范围、约束、相关路径、已有发现和验收方式。

## 子进程

扩展使用以下等价参数启动子代理：

```text
pi --mode json -p --no-session
```

并根据角色配置和本次调用的覆盖值追加：

```text
--model <model>
--thinking <level>
--tools <逗号分隔的工具名>
--append-system-prompt <临时文件>
```

`--no-session` 表示子代理不保存可恢复会话。这里的“隔离”是上下文和进程隔离，不是文件系统或命令权限沙箱。`tools` 控制 Pi 暴露的工具列表，但不能把包含 `bash` 的角色变成强制只读角色。

子进程工作目录按以下顺序确定：

1. 当前任务上显式提供的 `cwd`。
2. 主代理调用工具时的 `ctx.cwd`。

## JSON 事件采集

Pi JSON 模式按行输出事件。扩展解析每一行，并主要采集：

- `message_end`：一条 user、assistant 或 toolResult 消息已经结束。
- `tool_execution_update` / `tool_execution_end`：仅用于 Fleet 的运行中展示；不会写入 durable 消息记录。
- `tool_result_end`：旧版 runner 的兼容事件；存在时会采集其中的 durable toolResult。若同一 `toolCallId` 也收到 `message_end`，仅保留一次，避免重复。

所有采集到的消息保存在 `SingleResult.messages` 中。对于 assistant 消息，扩展还累计：

- 输入、输出和缓存 token；
- 费用；
- assistant 回合数；
- 当前上下文 token；
- 模型；
- `stopReason`；
- `errorMessage`。

最终文本通过倒序查找最后一条包含 `text` 内容块的 assistant 消息获得。工具结果、thinking 和其他非文本内容不会拼入最终文本，但仍保留在 `details` 中。

当前失败判定包括：

- 子进程退出码非零；
- `stopReason === "error"`；
- `stopReason === "aborted"`。

`stopReason === "length"` 表示模型输出达到长度限制；当前扩展保留部分文本，并按非错误结果处理。

## 执行模式

### 发现角色与选择模型

`subagent({ "list": true })` 不启动子进程，不能与 `agent`、`task`、`tasks`、`model`、`thinking` 混用。返回：

- `agents`：角色信息，以及已配置的 `model`、`thinkingLevel`（Claude 为 `claudeEffort`）。
- `availableModels`：当前可用的 Pi 模型，按 `provider/id` 去重排序。宿主没有 `getAvailable` 时列出全部已注册模型。
- `thinkingLevels`：`off`、`minimal`、`low`、`medium`、`high`、`xhigh`、`max`。

单任务和 `tasks` 的每一项都可独立指定 `model`、`thinking`，只影响该次运行。Pi 支持 `provider/id`、唯一的裸 ID 和 `provider/id:thinking`。显式 `thinking` 优先于本次模型的 `:thinking` 后缀。两者都未指定时，仅在未覆盖模型或覆盖后仍解析为原模型时沿用角色档位；切换模型时跳过角色档位。若仍未确定档位，则依次使用目标模型的 `modelThinkingLevels`、全局 `defaultThinkingLevel` 和内置默认值 `medium`，最后按目标模型能力调整。启动回执显示实际采用的配置。

Claude 的 `model` 直接使用非空模型名，不查 Pi 模型列表；`thinking` 对应 effort，仅支持 `low`、`medium`、`high`、`xhigh`、`max`。无效覆盖会在启动前报错，不影响同批其他合法任务。

### Single

输入：

```json
{
  "agent": "worker",
  "task": "..."
}
```

立即返回一个 `runId`。用 `subagent_wait` 收取结果，完整消息记录保存在它返回的 `details.results[0]`。

### Parallel

输入：

```json
{
  "tasks": [
    { "agent": "worker", "task": "...", "model": "provider/id", "thinking": "high" },
    { "agent": "worker", "task": "...", "thinking": "low" }
  ]
}
```

关键行为：

- 一次最多接收 8 个任务。
- 每个任务都是**独立的后台 run**，各自有 `runId`，可单独 supervise / stop。
- 立即返回全部 `runId`；用无参 `subagent_wait` 一次收齐全部结果。
- 任务立即全部启动，不受固定的并发上限约束。
- 单个任务失败不会阻止其他并行任务完成。

### 顺序执行

需要顺序执行时，由主代理自己调度：先跑一个子代理，用 `subagent_wait` 拿到结果，
再把该结果写进下一个子代理的 `task` 里。

这样每一步的输入与验证都是显式的，主代理可以在任意一步改方向、停止或放弃后续步骤。

> 历史兼容：旧 session 中记录的 chain 结果仍可被恢复与渲染（只读）。

## 主代理可见结果

Pi 工具结果包含两个用途不同的字段：

- `content`：进入主代理模型上下文。
- `details`：保存结构化完整记录，供日志和 TUI 渲染使用。

因此主代理依赖的是子代理最终汇报，而不是完整中间过程。主代理仍应根据仓库状态、diff、文件内容和验证命令自行确认结果，不能只根据子代理汇报接受变更。

子角色的最终汇报应至少覆盖：

- 完成了什么或发现了什么；
- 修改了哪些文件；
- 执行了哪些验证及其结果；
- 剩余风险、阻塞和未验证项。

## TUI 展示

TUI 使用独立的轻量展示，不铺满工具成功/失败背景色。

**同一 run 只在收口处展开一次**：`subagent` 行只报告状态（agent、来源、`running` / 终态图标、实时 usage），其工具调用与助手消息由收口该 run 的 `subagent_wait` 行渲染——否则同一 run 的 `Activity` 与 `Progress` 会在对话里出现两遍。所以在 `subagent_wait` 之前，`subagent` 行的工具活动是**故意不显示**的，不是丢失：`Ctrl+O` 展开该行可看到 Task，完整轨迹在 `subagent_wait` 行或 Fleet 浮层 / Web UI。

`subagent_wait` 行的折叠视图按 `Activity` 和 `Result` 分区：

- `Activity` 汇总工具调用数量与类型，并只列出最近的调用；
- `Result` 使用 Markdown 渲染子代理最终结论；
- 流式执行期间显示 `running` / `Progress`，不会提前显示成功状态。

按 `Ctrl+O` 可展开完整调用轨迹，查看保存于 `details` 的每次工具调用、对应结果和各步骤消息。Single 和 Parallel 使用相同的分区与状态语义。

`renderCall` 和 `renderResult` 只控制 Pi TUI 展示，不改变主代理实际收到的 `content`，也不自动改变 pi-web 等其他宿主的渲染方式。

`subagent_steer` 行在此之上有一条自己的渲染契约：投递成功的状态行下会再打印实际发出的指令文本（读自 `context.args`，不进入 `content`），被拒绝的 steer 也保留指令原文并配以错误文本——一眼就能核对「到底引导了什么」，并且被拒绝的 steer 不会看起来像已生效。

### FleetView 与对话浮层

TUI 会在编辑器下方显示当前 session 的 FleetView：

- 运行中的子代理持续显示 agent、model、任务、耗时和 token/费用摘要；
- 已完成、失败或停止的子代理短暂保留 15 秒，便于确认终态；
- FleetView 最多显示最近 6 项，扩展内存中保留最近 32 项供浮层查看。

恢复已有 session 时，浮层会从当前 session 分支中已保存的 `subagent` 工具结果重建最近 32 条记录。历史记录为只读，不能执行停止；没有最终工具结果的中断调用显示为 `interrupted`。切换 session tree 分支后，列表会按新分支重新构建。历史记录不会重新写入 session，也不会进入 LLM 上下文。

按 `Ctrl+Alt+F` 或运行 `/subagents` 打开对话浮层。列表中可以：

- 使用方向键、`j` / `k` 或 `Ctrl+N` / `Ctrl+P` 选择子代理；
- 按 `Enter` 在本机只读 Web UI 查看任务、实时状态、assistant 文本、工具调用和工具结果；macOS 明确使用 Safari，Windows/Linux 使用系统默认浏览器。页面只监听 `127.0.0.1`，关闭 Pi 后不可访问；
- 按 `i` 保持在终端内查看同样的对话详情；
- 在对话中使用方向键、`j` / `k`、`Ctrl+N` / `Ctrl+P`、`PageUp` / `PageDown`、鼠标滚轮或触摸板滚动；
- 在对话中使用 `Home` / `End` 回到内容顶部或底部；
- 连续按两次 `x` 停止运行中的子代理；首次按下后 3 秒内再按一次确认，其他按键会取消；
- 按 `Esc` 返回列表，再按一次关闭浮层。

进入对话详情时会临时启用终端 mouse tracking，返回列表或关闭浮层时恢复；agent 列表不响应触摸板滑动。Warp 需要先在 `Settings → Features` 开启 `Enable Mouse Reporting` 和 `Scroll Reporting`；按住 `Shift` 滚动或选择时，事件交还给 Warp。

停止操作针对单个子进程：在 POSIX 平台向独立进程组发送 `SIGTERM`，5 秒后仍有成员则发送 `SIGKILL`；已退出组长的后代仍会被该进程组信号覆盖。Windows 使用 `taskkill /T` 尝试终止进程树；这属于 best-effort，若根进程已先退出，后代可能无法被可靠发现或终止。已采集的消息和部分输出会保留，终态标记为 `stopped`，与正常完成和失败分开显示。Parallel 中停止一个任务不会终止其他任务。

FleetView、对话浮层和运行注册表只消费现有的 JSON 事件与 `SingleResult` 引用，不改变主代理收到的 `content` 或结构化 `details`。

## 后台子代理与运行中 steer

每个 `subagent` 调用立即返回一个 `runId`，子代理继续在后台执行。

⚠️ **子代理的输出不在 `subagent` 的返回值里**，用 `subagent_wait` 收取。

⚠️ **不要在自己依赖其结果的子代理仍在运行时结束回合**：回合结束后 session 可能被销毁，
提醒会丢失（结果本身仍可由 `subagent_wait` 取回）。

```json
{ "agent": "worker", "task": "..." }
```

`single` 与 `parallel` 行为一致：都是后台启动、都通过 `subagent_wait` 收口。

### 控制工具

| 工具 | 作用 |
| --- | --- |
| `subagent_wait` | **收取结果**。传入 `runIds` 等待指定 run；不传则等待所有「仍在运行或结果尚未被收取」的 run（包括 parallel 的全部任务）。带 `timeoutMs`（默认 10 分钟）。 |
| `subagent_status` | 列出全部后台 run，或查询单个 run 的状态（running / completed / failed / stopped / interrupted）。 |
| `subagent_logs` | 读取 run 的消息记录：已结束的 run 返回最终报告，运行中的 run 返回目前已采集的消息。可用 `tail` 限制条数。 |
| `subagent_stop` | 停止运行中的 run。复用与浮层相同的终止链（SIGTERM → 5 秒 → SIGKILL），已采集的消息保留，终态为 `stopped`。 |
| `subagent_steer` | 向运行中的 run 发送指令，**在下一个回合边界投递**（当前 assistant 回合执行完工具调用后、下一次 LLM 调用前）。指令内容从工具调用参数读取并原样打印在该行的 TUI 结果里，成功与失败都会显示，无需回翻参数。 |

典型流程：先发起一个或多个子代理 → 期间可以继续工作或再发起 → 用 `subagent_wait` 收齐结果后再下结论。

### 未被收取的结果提醒

子代理结束后，如果其结果一直没被收取，扩展会发一条 `followUp` 提醒主代理去 `subagent_wait`。
提醒有两个触发时机，因为 run 可能在任一时点结束：

- **回合进行中结束**：不打断当前工作，等到回合结束（`agent_settled`）再检查。此时主代理通常已经用 `subagent_wait` 收取了，于是**什么也不发**；只有真正漏收的 run 才会被提醒。
- **回合已空闲时结束**：没有别的东西会唤醒主代理，立即提醒。

所以**正常使用（用 `subagent_wait` 收口）不会有任何提醒消息**；提醒只在遗漏时出现，且同一个 run 只提醒一次。

提醒本身是尽力而为的：

- **TUI 交互模式**：session 长驻，提醒能送达；
- **`-p` / `--mode json` 非交互模式**：回合结束后 pi 会 dispose session（abort agent + 使扩展 ctx 失效）并退出，提醒会因 ctx 失效而失败。

提醒失败不会报错，结果也不会丢：始终可以用 `subagent_wait` / `subagent_logs` / `subagent_status` 按 `runId` 取回。
**依赖结果时用 `subagent_wait`，不要依赖提醒。**

### steer 的语义边界

`steer` 是**改方向**，不是**急停**：

- 指令在子代理当前回合结束后才生效，不会中断正在进行的生成或工具调用；
- 对 worker 这类多轮工具调用的子代理足够及时（每个回合边界都会检查）；
- 若子代理是「一次长生成」，steer 必须等它生成完才生效。

需要**立即停止**时用 `subagent_stop`。

### 实现说明

后台 run 通过 `SUBAGENT_CONTROL_SOCKET`（Unix domain socket）接收 steer 指令：子进程内
注入的 `control-ext.js` 监听该 socket，收到命令后调用 `pi.sendUserMessage(msg, { deliverAs: "steer" })`。

继续使用 `--mode json` 而非 RPC 模式，原因是 JSON 模式下 `ctx.hasUI === false`：RPC 模式下
`hasUI` 为 `true`，扩展的对话框请求若无人应答，会让子进程在启动阶段静默 `exit 0`
（事件循环排空触发 `beforeExit`），极难排查。

`control-ext.js` 在 `agent_settled` 与 `session_shutdown` 时关闭 socket listener——`net.Server` 会让 Node 事件循环
常驻，不关闭会导致子进程永不退出、父进程永久挂起。

#### 启动门控（必读）

socket 从 `session_start` 就监听，但 CLI **要等所有扩展的 `session_start` 处理完才提交初始 Task prompt**
（print 模式的 `prompt(initialMessage)`）。父代理若在这条缝里 steer，命令会在 `isStreaming === false`
时到达：`deliverAs` 被忽略，steer **自己启动一轮**，随后 CLI 提交 Task 时抛
`Agent is already processing`，run 在产出任何东西前就 `exit=1`（实测 `turns=0`）。

这个窗口是**跨进程**的，且被完整扩展集显著放大（stitch-mcp 等在 `session_start` 里做远程初始化）。
因此 `control-ext.js` 把首个 `agent_start` 之前到达的命令**缓冲**起来，等任务回合真正取得会话后
再按到达顺序放行。放行后的 steer 正常入队，不抢跑。

新增扩展时请注意：**不要在 `session_start` 里做阻塞式初始化**，它直接决定了这个窗口的宽度。
回归守护：`harness/steer-startup-gate.py`（在修复前的 `control-ext.js` 上稳定 FAIL）。

后台 run **不绑定**父代理的 abort signal：父回合结束不应误杀后台子代理，停止只通过
`subagent_stop`。Windows 无 AF_UNIX，`subagent_steer` 会明确返回「无控制通道」，其余工具正常。当前子进程仍使用一次性的 `--no-session` print 模式，不支持运行中 steer。

## 自动化测试

`harness/` 下的独立 Node harness（全程不调用真实模型）守护核心原则的两层，外加角色发现的覆盖规则：

- `harness/run.mjs`（数据流）：加载真实 `index.ts`，用临时 fake `pi` 可执行文件驱动子代理，
  断言数据流产物语义——`tool_result_end` 兼容与去重、transient 事件隔离、parallel 每任务一个
  后台 run、`subagent_wait` 收口、停止流程（AbortSignal 中止 → SIGTERM → 5 秒后 SIGKILL 升级、
  `exitCode 130` / `stopped` 状态、组长退出后同组后代仍被进程组信号终止）。
- `harness/presentation.mjs`（展示层）：加载 `fleet-store.ts` / `fleet-view.ts` /
  `fleet-web.ts`，断言展示层作为只读消费者的行为——静态依赖边界（数据流层只从
  `fleet-store.ts` 取状态、`fleet-view.ts` 只向 composition root 提供 UI）、FleetStore
  状态机与 prune/restore 上限、FleetWidget 的 6 条上限 / 15 秒保留 / 截断、Web payload
  截断与 256 KiB 上限（含超长 id 兜底）、深冻结 fixture 验证序列化不改源数据、
  FleetWebServer 的 token 鉴权 / revision / SSE / close（浏览器打开注入桩，不真实启动）。

```bash
node agent/extensions/agent-team/harness/run.mjs
node agent/extensions/agent-team/harness/presentation.mjs
node agent/extensions/agent-team/harness/overrides.mjs

# 机制验证：JSON 模式下的 socket 侧信道 steer（mock 模式无需凭证）
python3 agent/extensions/agent-team/harness/steer-spike.py
python3 agent/extensions/agent-team/harness/steer-spike.py --real

# 真实模型端到端：background + status/logs/stop + steer
python3 agent/extensions/agent-team/harness/background-e2e.py
```

## 真实 Pi 冒烟清单（剩余手测项）

自动 harness 不涉及真实 TUI 渲染与浏览器打开；这两个交互面仍需在发布前手测。使用临时目录，
避免 Edit 修改真实项目：

```bash
mkdir -p /tmp/agent-team-smoke
cd /tmp/agent-team-smoke
printf 'before\n' > sample.txt
pi
```

### 1. 基本子代理与 Fleet（真实 TUI 渲染与浏览器）

在 Pi 中要求主代理：

```text
使用 subagent 工具调用 worker，任务是：读取当前目录的 sample.txt，并只回复文件内容。
```

预期：主对话返回 `before`；按 `Ctrl+Alt+F` 或执行 `/subagents` 能打开 Fleet；选中任务后，
`Enter` 打开本机 Web UI，`i` 打开终端内详情。真实 TUI 渲染、浮层交互（含停止时连续按两次
`x` 的确认流程）和浏览器打开只能在此验证；其底层状态与停止语义已由自动 harness 覆盖。

### 2. Edit 与实际 diff（浏览器内渲染）

```text
使用 subagent 工具调用 worker，任务是：使用 edit 工具把 sample.txt 中的 before 改为 after，然后读取文件确认结果。
```

预期：`cat sample.txt` 输出 `after`；Fleet 中仅显示工具返回的 actual diff，删除行为红色、
新增行为绿色。edit 参数清理与 diff 序列化已自动化，但浏览器内的 diff 渲染需手测。

更多细节见 `harness/README.md`。
