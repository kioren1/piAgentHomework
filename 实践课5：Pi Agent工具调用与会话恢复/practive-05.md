# 实践 05｜Pi Agent 源码泛读与功能定位 —— 实验报告

## 0. 实验环境

| 项目 | 内容 |
| --- | --- |
| 源码仓库 | `D:\pi-hunnu-2026`（本地构建 `packages/coding-agent/dist/cli.js`，构建时间 2026-12-03 15:06） |
| Pi 版本 / 模型 | v1.5.2 / deepseek-v4-pro（thinking high） |
| 工作目录 | `D:\pi-hunnu-2026` |
| 本组随机标识 | `P5-HUNNU-145` |
| 实验日期 | 2026-12-03 |
| 会话持久化目录 | `C:\Users\chris-huang\.pi\agent\sessions\--D--pi-hunnu-2026--\` |

工作目录中预先创建 `handoff.txt`，内容两行（提问中未透露启动命令）：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile P5-HUNNU-145
```

---

## A. 单轮交互与工具调用

### A.1 实验步骤与观察

1. 在工作目录启动本地构建的 Pi：`node .\packages\coding-agent\dist\cli.js`，开启新会话。
2. 输入提问：**请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。**
3. 观察结果：
   - 这一轮用户输入触发了 **1 次 `read handoff.txt` 工具调用**（终端出现绿色 read 工具事件条）；
   - 工具执行后发生了 **2 次模型调用**（第 1 次返回 toolCall，第 2 次基于工具结果生成最终回复，终端扩展提示「工具结果已加入上下文 → Agent 即将请求模型」印证了这一点）；
   - 模型最终原样回复：待办「补充 README 的启动说明」、启动命令 `npm run demo -- --profile P5-HUNNU-145`。

**截图 A：单轮 read 工具调用现场**（提问 → read 工具事件 → 原样回复）

![实验A：单轮read工具调用](screenshots/A-单轮read工具调用.png)

### A.2 图 1：单轮工具调用的代码级时序图

五条生命线按职责划分：用户、交互与会话层、Agent 执行层、模型请求层、read 工具。箭头与注释均为源码中的真实函数/语句（行号以本仓库当前代码为准）。

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant UI as 交互与会话层<br/>interactive-mode.ts + agent-session.ts
    participant AG as Agent 执行层<br/>agent.ts + agent-loop.ts
    participant LLM as 模型请求层<br/>streamSimple 适配器 pi-ai
    participant RD as read 工具<br/>core/tools/read.ts

    U->>UI: 输入提问并回车<br/>defaultEditor.onSubmit (interactive-mode.ts:3325)
    UI->>UI: 跨文件调用 this.session.prompt(text)<br/>interactive-mode.ts:3494 → agent-session.ts:2175
    UI->>AG: this.agent.prompt(messages)<br/>agent-session.ts:1982 → agent.ts:382
    AG->>AG: runPromptMessages → runAgentLoop<br/>agent.ts:441 → agent-loop.ts:111
    AG->>LLM: 第1次模型调用 streamAssistantResponse<br/>→ streamFunction(config.model, llmContext)<br/>agent-loop.ts:251 / 414
    LLM->>LLM: 适配器与远端模型的边界：<br/>streamSimple 经 sdk.ts:46 setDefaultStreamFn 注入<br/>HTTPS/SSE 流式请求远端 deepseek-v4-pro
    LLM-->>AG: 流式返回 assistant 消息<br/>含 toolCall: read handoff.txt
    AG->>RD: executeToolCalls → executeToolCallsSequential<br/>→ read 工具 execute()<br/>agent-loop.ts:279 / 542 → read.ts:245
    RD->>RD: 文件系统调用（流式读取）：<br/>isStreamableRange(undefined,undefined)=true (read.ts:122)<br/>→ ops.createReadStream = readLocalFileChunks<br/>→ handle.createReadStream({end, autoClose:false}) (read.ts:88)
    RD-->>AG: toolResult：handoff.txt 两行内容
    AG->>LLM: 第2次模型调用 streamAssistantResponse<br/>上下文 = 历史消息 + toolResult
    LLM-->>AG: 流式返回最终 assistant 文本<br/>（待办 + 完整启动命令）
    AG-->>UI: processEvents 派发事件<br/>agent.subscribe(this._handleAgentEvent)<br/>agent-session.ts:548
    UI->>UI: sessionManager.appendMessage 持久化到 jsonl<br/>agent-session.ts:1232
    UI-->>U: 会话订阅处理 message_update / message_end<br/>interactive-mode.ts:3649 / 3685<br/>渲染回复，用户看到待办与启动命令
```

### A.3 关键源码定位表

| 职责 | 文件 | 位置与语句 |
| --- | --- | --- |
| 输入入口 | `packages/coding-agent/src/modes/interactive/interactive-mode.ts` | :3325 `this.defaultEditor.onSubmit = async (text) => {...}`；:3494/:3506 `await this.session.prompt(text)` |
| 会话封装 | `packages/coding-agent/src/core/agent-session.ts` | :2175 `async prompt(...)`；:1982 `await this.agent.prompt(messages)`；:548 订阅 Agent 事件；:1232 `sessionManager.appendMessage` 持久化 |
| 启动循环 | `packages/agent/src/agent.ts` | :382 `Agent.prompt()` → :441 `runPromptMessages` → `runAgentLoop(...)` |
| 循环体 | `packages/agent/src/agent-loop.ts` | :111 `runAgentLoop`；:251 `streamAssistantResponse`；:414 `streamFunction(config.model, llmContext, ...)`；:279/:520/:542 `executeToolCalls(Sequential)` |
| 模型适配器 | `packages/coding-agent/src/core/sdk.ts` + pi-ai | sdk.ts:46 `setDefaultStreamFn(streamSimple)`，`streamSimple` 负责与远端模型的实际请求/流式响应 |
| read 工具 | `packages/coding-agent/src/core/tools/read.ts` | :245 `execute()`；:301 读取方式分支；:88 `handle.createReadStream` |
| 显示回复 | `interactive-mode.ts` | :3649 `case "message_update"`、:3685 `case "message_end"` |

**流式还是缓冲？** `read.ts:301` 的分支条件是 `ops.createReadStream && isStreamableRange(offset, limit)`。本次调用不带 offset/limit，`isStreamableRange(undefined, undefined)` 返回 true（read.ts:122–127），且本地文件操作默认提供 `createReadStream: readLocalFileChunks`（read.ts:70），因此**本次实际走的是流式读取**：`readLocalFileChunks` 打开文件后按 `handle.createReadStream({ end, autoClose: false })` 分块产出（read.ts:88），行为对齐 `fs.readFile` 的「按打开时文件大小读取」语义；只有当范围参数异常或操作不提供流式接口时，才回退到 `selectLinesFromBuffer(await ops.readFile(...))` 的整文件缓冲读取（read.ts:308）。

---

## B. 恢复上次会话 vs 新建会话

### B.1 实验步骤与观察

A 阶段结束后退出 Pi（进程已确认结束），在同一工作目录、同一模型下做两组对照，提问一字不差：

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

**① 恢复原会话**：`node .\packages\coding-agent\dist\cli.js -c` 重启，终端可见 A 阶段完整聊天记录（截图 B1）。输入提问后，模型**没有调用任何工具**，直接写出 README 启动说明草稿，包含完整命令 `npm run demo -- --profile P5-HUNNU-145`，并注明「命令直接取自 handoff.txt 的『启动命令』条目」（截图 B2）。

![实验B1：-c恢复后显示A阶段历史](screenshots/B1-恢复会话显示A阶段历史.png)

![实验B2：恢复会话回答含完整命令且未调用工具](screenshots/B2-恢复会话回答含完整命令.png)

**② 新建会话**：输入 `/new`（终端显示「✓ New session started」，上下文占用归零），输入完全相同的提问。模型**没有调用任何工具**，明确回答「本次会话只有这一条消息，我没有看到『交接单』或其中记录的启动命令……缺少以下信息，无法起草」，并列出缺少的信息请用户补充（截图 B3）。

![实验B3：新会话缺少启动命令](screenshots/B3-新会话缺少命令.png)

**对照结论**

| 对照项 | -c 恢复旧会话 | /new 新建会话 |
| --- | --- | --- |
| 是否调用工具 | 否 | 否 |
| 回答是否含 A 阶段完整命令 | 是（P5-HUNNU-145） | 否，明确说明缺少命令 |
| 发给模型的消息 | 恢复出的历史消息 + 本次提问 | 仅本次提问 |

恢复后的回答包含 A 的完整命令且没有重新读文件，**有证据支持它使用了已恢复的会话历史**，与预期一致。

### B.2 会话持久化证据

- A 阶段会话文件：`2026-12-03T08-06-46-462Z_01a23af1-0fbe-76f0-a475-e3a0f40de474.jsonl`。B① 提问后该文件由 28470 字节增长到 30384 字节，jsonl 中依次可见：A 提问 → toolResult（handoff.txt 两行内容）→ B 提问，证明恢复与追加写入都落在同一文件。
- `/new` 生成新文件：`2026-12-03T08-16-16-105Z_01a23af9-c0e7-744d-9176-ec34018d3781.jsonl`，其中用户消息只有 B 提问一条，不含 A 阶段任何内容。

### B.3 图 2：恢复旧会话和新建会话的对照图

```mermaid
flowchart TD
    S["A 阶段已结束：Pi 已读到并回答了启动命令<br/>会话消息已持久化到 jsonl"] --> L1["退出 Pi 后加 -c 重新启动<br/>cli/args.ts:111 解析 --continue / -c"]
    S --> R1["输入 /new<br/>interactive-mode.ts:3429 → handleClearCommand:7117<br/>→ runtimeHost.newSession()"]

    L1 --> L2["Pi 打开 A 阶段保存的会话文件<br/>main.ts:480 SessionManager.continueRecent(cwd, sessionDir)<br/>session-manager.ts:1811 定位最近 jsonl"]
    L2 --> L3["从文件恢复历史消息<br/>session-manager.ts:577 buildSessionContext()<br/>把持久化条目还原为 LLM 消息列表"]
    L3 --> L4["用户输入：请起草 README 的启动说明"]
    L4 --> L5["请求模型：恢复出的历史消息 + 本次提问<br/>历史里有 handoff.txt 的完整启动命令"]
    L5 --> L6["实测：未调用工具<br/>回答含完整命令 P5-HUNNU-145"]

    R1 --> R2["创建聊天历史为空的新会话<br/>SessionManager.create (session-manager.ts:1773)<br/>新 jsonl 文件，buildSessionContext 为空"]
    R2 --> R3["用户输入完全相同的提问"]
    R3 --> R4["请求模型：仅本次提问<br/>新会话历史里没有 A 阶段读到的启动命令"]
    R4 --> R5["实测：未调用工具<br/>明确说明缺少命令，无法起草"]
```

---

## 结论

1. 一次用户输入是一轮交互，其中发生了 2 次模型调用、1 次 read 工具执行；完整链路为 `onSubmit → AgentSession.prompt → Agent.prompt → runAgentLoop → streamAssistantResponse(streamSimple) → executeToolCalls → read.execute`，回复经 `message_update / message_end` 分支渲染给用户（图 1）。
2. read 工具对无 offset/limit 的本地小文件实际走**流式读取**分支（`createReadStream`），缓冲读取是回退路径。
3. `-c` 通过 `SessionManager.continueRecent + buildSessionContext` 把 jsonl 中持久化的历史还原进 LLM 上下文，因此模型能不读文件直接写出交接单里的命令；`/new` 创建空会话，模型只能如实说明缺少信息（图 2）。会话恢复的本质是**把哪些历史消息发给模型**，而不是模型「记住」了什么。

## 提交说明

- 将本报告（含 `screenshots/` 目录）以 `practive-05.md` 提交到个人作业仓库；
- 在课程作业仓库提 Issue，标题 `实践课5：Pi Agent工具调用与会话恢复 [姓名拼音]`，正文附作业链接。