# 实践课 4：Pi Agent 的模型调用与运行流程 —— 实验报告

## 实验环境

- 代码仓库：`D:\pi-hunnu-2026`（pi-monorepo，与教师演示版同版代码，修改前行号一致）
- Node.js：v22.23.2（满足 `engines >= 22.19`）
- 模型：deepseek-v4-pro（Pi 内已配置授权，两次会话使用同一模型）
- 实验日期：2026-12-03
- 实验代号：`P4-HUNNU-1203`（写在仓库根目录 `practice4.txt` 中）

## 一、源码修改（任务一）

修改文件：`packages/agent/src/agent-loop.ts`，共插入两行 `console.error` 日志。使用 `console.error`（stderr）而不是 `console.log`，避免与 Pi TUI 的 stdout 渲染互相覆盖。

代码差异（`git diff`）：

```diff
@@ -282,6 +282,7 @@ async function runLoop(
 
 				for (const result of toolResults) {
 					currentContext.messages.push(result);
+					console.error("[P4] 工具结果已加入上下文"); // 新增
 					newMessages.push(result);
 				}
 			}
@@ -409,6 +410,7 @@ async function streamAssistantResponse(
 	const resolvedApiKey =
 		(config.getApiKey ? await config.getApiKey(config.model.provider) : undefined) || config.apiKey;
 
+	console.error("[P4] Agent 即将请求模型"); // 新增
 	const response = await streamFunction(config.model, llmContext, {
 		...config,
 		apiKey: resolvedApiKey,
```

### 1. 模型调用前的日志（S1）

插入位置：原第 412 行 `const response = await streamFunction(...)` 的**上方**（修改后位于第 413 行）。该行在 `streamAssistantResponse` 函数内部、`llmContext` 与 `resolvedApiKey` 准备好之后，因此每发起一轮模型请求就打印一次。

![S1 模型调用前日志](assets/S1-模型调用前日志.png)

### 2. 工具结果加入上下文后的日志（S2）

插入位置：原第 284 行 `currentContext.messages.push(result);` 的**下方**（修改后位于第 285 行），在 `for (const result of toolResults)` 循环体内，每写入一条工具结果打印一次。

![S2 工具结果日志](assets/S2-工具结果日志.png)

## 二、重新编译并启动（任务二）

在项目根目录执行 `npm run build`，按 telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent 的顺序全量构建，无编译错误；构建结束返回提示符后执行 `$LASTEXITCODE`，得到 **0**。

![S3a 构建命令](assets/S3a-构建命令.png)

![S3b 构建完成与退出码0](assets/S3b-构建完成与退出码0.png)

构建成功后启动编译产物：

```powershell
node .\packages\coding-agent\dist\cli.js
```

说明：Pi 的 TUI 启动后会重绘整屏，键入的启动命令会被界面覆盖，无法与交互界面同屏，因此 S4 拆为 S4a（键入启动命令）与 S4b（成功打开的 Pi 交互界面）两张。

![S4a 启动命令](assets/S4a-启动命令.png)

![S4b Pi交互界面](assets/S4b-Pi界面.png)

## 三、对比两次运行（任务三）

先在仓库根目录创建 `practice4.txt`，内容为一行实验代号 `P4-HUNNU-1203`。两次运行均在 Pi 内用 `/new` 开新会话，使用同一模型 deepseek-v4-pro。

### 会话 A：直接问答（S5）

- **输入指令：** 请直接用一句话解释什么是 Git 分支。
- **是否调用工具：** 否（界面中没有出现任何工具调用记录）。
- **[P4] 日志（按出现顺序）：**

```text
[P4] Agent 即将请求模型
```

- **模型调用轮数：** 1 轮。
- **最终回复（原文）：** Git 分支是一个指向某个提交对象的可变指针，让你能在不互相干扰的情况下并行开发多条提交线。

![S5 会话A](assets/S5-会话A.png)

### 会话 B：读取文件（S6a、S6b）

- **输入指令：** 请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。
- **是否调用工具：** 是，`read` 工具调用 1 次（界面记录：`read practice4.txt`，实际解析为 `D:/pi-hunnu-2026/practice4.txt`）。
- **[P4] 日志（按出现顺序）：**

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

- **模型调用轮数：** 2 轮。
- **最终回复（原文）：** 文件中的实验代号是 P4-HUNNU-1203。

截图说明：第一条“即将请求模型”日志在提交指令后立即打印，随后会被 TUI 重绘覆盖，因此 S6a 在提交后第一时间截取（可见输入指令与第一条日志）；S6b 为**同一会话**完成后的画面（可见 read 调用记录、返回的实验代号，以及循环后半段的“工具结果已加入上下文”和紧接着的第二条“Agent 即将请求模型”）。

![S6a 会话B首条日志](assets/S6a-会话B首条日志.png)

![S6b 会话B结果与日志](assets/S6b-会话B结果与日志.png)

### 两次会话对比

| 会话 | 输入 | 工具调用 | 模型调用轮数 | [P4] 日志条数 |
| --- | --- | --- | --- | --- |
| A 直接问答 | 解释 Git 分支 | 0 次 | 1 轮 | 1 条（即将请求模型 ×1） |
| B 读取文件 | read 读 practice4.txt | 1 次（read） | 2 轮 | 3 条（即将请求模型 ×2 + 工具结果 ×1） |

## 四、运行流程分析

**谁实际读了文件？** 是运行在 coding-agent 进程里的本地 `read` 工具（`packages/coding-agent/src/core/tools/read.ts`），它通过 Node 的 `fs/promises` 在本机打开并读取文件。模型本身没有读文件的能力：第一轮请求中模型只看到用户指令和工具清单，它输出的是一个结构化 `toolCall`（调用 `read`，参数为文件路径）；文件内容是本机读出后变成消息，再随下一轮请求发给模型的。

**下一轮模型请求多带了什么？** 多了一条工具结果消息（toolResult），内容是 `practice4.txt` 的文本，即实验代号 `P4-HUNNU-1203`。它由 `currentContext.messages.push(result)` 追加到消息数组末尾，所以第二轮请求的 `llmContext.messages` 比第一轮多了这一条，模型这才“看到”代号并复述出来。这也解释了 B 的日志顺序：“工具结果已加入上下文”一定紧接在下一轮“Agent 即将请求模型”之前——二者正是 Agent 循环后半段的“写入上下文 → 再次请求”。

**架构简图：**

```text
用户输入
   │
   ▼
coding-agent（CLI/TUI + read/bash 等本地工具）
   │  agent-loop 驱动
   ▼
agent（packages/agent/agent-loop.ts：拼上下文、判 toolCall、把 toolResult 写回 messages）
   │  streamFunction(config.model, llmContext)
   ▼
ai（packages/ai：统一多家 provider 的流式接口、鉴权、消息格式转换）
   │  HTTPS
   ▼
远程模型服务 ── 返回文本 / toolCall ──┐
   ▲                                  │
   └──── 工具结果回灌，进入下一轮 ◀────┘
```

一句话概括：模型只负责“决定调哪个工具”，`agent` 负责执行工具并把结果写回上下文，`ai` 只做协议转换与网络调用；A 会话一轮就结束，B 会话因为工具结果回灌而多进入一轮。

## 五、提交说明

- 本报告即 `practice-04.md` 的内容（截图位于同目录 `assets/`，提交时一并加入仓库）。
- 截图中未出现 API key / token 等授权信息。
- 小组仓库提交只包含本次修改的文件：

```powershell
git add packages/agent/src/agent-loop.ts practice4.txt
git commit -m "feat(agent): practice 4 model call trace logs"
```

- 课程作业仓库 Issue 标题：`实践课4：Pi Agent模型调用与运行流程 [姓名拼音]`，正文附个人报告链接与小组代码仓库链接。