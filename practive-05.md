# 实践 05：Pi Agent 源码泛读与功能定位

- 姓名：马轩
- 班级：软件一班
- 学号：202430224041
- 小组组织：RoxyOS-i
- 小组仓库：https://github.com/RoxyOS-i/pi-hunnu-2026
- 个人报告仓库：https://github.com/RoxyMax1173/pi-agent-assignment-05

## A. 单轮交互与工具调用

工作目录：

```text
E:\Pi-Agent\pi-hunnu-2026
```

`handoff.txt` 内容：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile maxuan-731
```

启动本地构建的 Pi，使用 `read` 工具读取：

```powershell
node .\packages\coding-agent\dist\cli.js --provider deepseek --model deepseek-flash --print --tools read "请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。"
```

实际日志顺序：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

模型回复：

```text
handoff.txt 内容（原文，文件开头带 BOM）：

待办：补充 README 的启动说明
启动命令：npm run demo -- --profile maxuan-731
```

- 用户输入：1 次
- 工具调用：1 次 `read`
- 模型调用：2 次
- 最终回复包含待办和完整启动命令

![A 读取 handoff.txt](images/A-read-handoff.png)

### 图 1：单轮工具调用的代码级时序图

```mermaid
sequenceDiagram
    actor U as 用户
    participant I as 交互与会话层<br/>InteractiveMode / AgentSession
    participant A as Agent 执行层<br/>Agent / agent-loop
    participant M as 模型请求层<br/>ai adapter + 远程模型
    participant T as read 工具

    U->>I: 编辑器 onSubmit(text)
    I->>I: InteractiveMode.setupEditorSubmitHandler
    I->>I: AgentSession.prompt(text)
    I->>A: Agent.prompt(messages)
    A->>A: agentLoop / streamAssistantResponse
    A->>M: streamFunction(config.model, llmContext)
    M->>M: pi-ai provider adapter
    M-->>A: 模型返回 toolCall(read)
    A->>T: executeToolCalls(...)
    T->>T: readLocalFileChunks / handle.createReadStream
    T-->>A: toolResult(practice4/handoff 内容)
    A->>A: currentContext.messages.push(result)
    A->>M: 第二次 streamFunction(...)
    M-->>A: 最终 assistant message
    A-->>I: message_update / message_end
    I->>U: 渲染回复
```

对应源码：

- 输入入口：`packages/coding-agent/src/modes/interactive/interactive-mode.ts` 的 `setupEditorSubmitHandler()`，第 3324 行；`defaultEditor.onSubmit` 第 3325 行。
- 会话层：`packages/coding-agent/src/core/agent-session.ts` 的 `AgentSession.prompt()`，约第 2175 行；内部调用 `this.agent.prompt(messages)`。
- Agent 执行层：`packages/agent/src/agent.ts` 的 `Agent.prompt()`，第 382 行；核心循环在 `packages/agent/src/agent-loop.ts`。
- 模型边界：`streamAssistantResponse()` 中的 `const response = await streamFunction(config.model, llmContext, ...)`，第 413 行附近。
- 工具结果：`packages/agent/src/agent-loop.ts` 的 `currentContext.messages.push(result)`，第 284 行附近。
- 文件读取：`packages/coding-agent/src/core/tools/read.ts` 的 `readLocalFileChunks()`，通过 `fsOpen` 和 `handle.createReadStream` 流式读取，而不是一次性 `readFile`。
- 显示回复：`interactive-mode.ts` 的 `case "message_update"`（约第 3649 行）和 `case "message_end"`（约第 3685 行），`streamingComponent.updateContent(...)` 负责渲染。

## B. 恢复上次会话，继续写 README

### 1. 恢复原会话

退出 A 阶段后，在同一目录加 `-c`：

```powershell
node .\packages\coding-agent\dist\cli.js -c --provider deepseek --model deepseek-flash --print --no-tools "接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。"
```

实际日志：

```text
[P4] Agent 即将请求模型
```

没有工具调用日志。模型回答包含：

```text
npm run demo -- --profile maxuan-731
```

并且说明命令来自 `handoff.txt`，不需要再次读取文件。

![B 恢复旧会话](images/B-continue.png)

### 2. 新建会话

使用新会话执行完全相同的提问：

```powershell
node .\packages\coding-agent\dist\cli.js --provider deepseek --model deepseek-flash --print --no-tools "接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。"
```

实际日志：

```text
[P4] Agent 即将请求模型
```

模型回答：

```text
这次会话里没有交接单内容，也没有上一条待办的具体命令记录。我无法凭空补出完整启动命令，也不会用仓库里的通用命令冒充它。
```

![C 新建会话](images/C-new.png)

### 3. 对比结果

| 项目 | 恢复旧会话 `-c` | 新建会话 |
|---|---|---|
| 是否看到 A 阶段的命令 | 是 | 否 |
| 是否调用工具 | 否 | 否 |
| 模型请求次数 | 1 次 | 1 次 |
| 是否包含 `maxuan-731` | 是 | 否 |
| 结论 | 使用了恢复的会话历史 | 历史为空，无法回答 |

恢复旧会话时，模型没有重新读文件，却答出了完整命令，说明 A 阶段的工具结果和消息已经通过会话文件恢复，并随本次提问一起发送给模型。

### 图 2：恢复旧会话和新建会话的对照图

```mermaid
flowchart TB
    S[A 阶段结束：已读到启动命令]
    S --> L[退出 Pi]
    L --> C[启动时加 -c]
    C --> CR[main.ts: parsed.continue]
    CR --> SM[SessionManager.continueRecent(cwd, sessionDir)]
    SM --> SF[打开最近的会话文件]
    SF --> H[恢复历史消息]
    H --> Q[用户输入 README 启动说明请求]
    Q --> P[AgentSession.prompt / Agent.prompt]
    P --> M1[请求模型：历史消息 + 本次提问]
    M1 --> R1[模型答出 maxuan-731]

    S --> N[输入 /new]
    N --> NC[InteractiveMode 处理 /new]
    NC --> NS[runtimeHost.newSession()]
    NS --> E[创建空历史的新会话]
    E --> Q2[用户输入相同请求]
    Q2 --> P2[AgentSession.prompt / Agent.prompt]
    P2 --> M2[请求模型：仅本次提问]
    M2 --> R2[模型表示缺少启动命令]
```

对应源码：

- `-c` 参数：`packages/coding-agent/src/main.ts` 中 `if (parsed.continue) return SessionManager.continueRecent(cwd, sessionDir);`，约第 479 行。
- 打开最近会话：`packages/coding-agent/src/core/session-manager.ts` 的 `SessionManager.continueRecent()`，第 1811 行；内部 `findMostRecentSession()`，然后 `new SessionManager(...)`。
- 历史恢复：`sessionEntryToContextMessages()` 将 `SessionEntry` 转成上下文消息，约第 439 行。
- `/new`：`interactive-mode.ts` 的 `if (text === "/new")`，第 3429 行，调用 `handleClearCommand()`；新会话最终由 `runtimeHost.newSession()` 创建，约第 7120 行。
- 两种分支最终都进入 `AgentSession.prompt()` → `Agent.prompt()` → `streamFunction(...)`，差别只在传给模型的 `messages` 是否包含 A 阶段历史。

## 结论

- A 阶段 `read` 工具实际读取了 `handoff.txt`，工具结果加入上下文后触发第二次模型请求。
- 恢复旧会话时，Pi 从会话文件恢复 A 阶段消息，所以只用一次模型请求、不调用工具也能写出完整命令。
- 新建会话没有历史消息，模型只能说明缺少命令。
- 会话恢复的关键不是重新执行工具，而是把保存的历史消息重新放进下一次模型请求的上下文。

## 提交信息

- 小组仓库：https://github.com/RoxyOS-i/pi-hunnu-2026
- 个人报告仓库：https://github.com/RoxyMax1173/pi-agent-assignment-05
- 课程 Issue：https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/527

