# Claude Code 源码深度研究报告

> 基于 Claude Code 完整源码的系统性研究。本文以研究视角覆盖：整体架构定位、核心引擎机制、Prompt 工程体系、工具执行链与权限治理、上下文压缩策略、Agent 调度与 Fork 机制、Memory 持久化系统、MCP 集成架构、扩展生态设计，以及从源码中提炼出的工程护城河分析。

---

## 目录

1. 研究范围与核心结论
2. 架构全景：为什么它是 Agent Operating System
3. 查询引擎：多轮对话的状态机本质
4. Prompt 工程体系：不是文本，是运行时编排
5. 工具执行链：从 API 响应到工具结果的完整管道
6. 权限与安全：blast radius 思维的工程化
7. 上下文压缩：四层压缩策略与缓存经济学
8. 状态管理：三层架构的设计权衡
9. Agent 调度链：Fork、Subagent 与 Coordinator
10. Memory 系统：四种记忆类型与持久化架构
11. MCP 集成：标准协议下的工具与资源扩展
12. 扩展生态：Plugin / Skill / Hook / MCP 四维体系
13. 终端 UI 工程化：Ink 框架下的产品级体验
14. 从源码看 Claude Code 的真正护城河
15. 改进方向与未来演进空间

---

# 1. 研究范围与核心结论

## 1.1 研究了什么

本次研究不是目录级扫描，而是沿着以下主线对 Claude Code 源码进行系统性拆解：

- 36 个核心模块目录的职责与交互关系
- 查询引擎的完整执行链路（从用户输入到流式输出）
- 系统提示词的动态拼装架构
- 40+ 内置工具的执行管道与权限治理
- Plugin / Skill / Hook / MCP 四大扩展机制的接入方式
- 多代理协调（Coordinator）的调度模型
- 终端 UI 的组件化与性能优化策略

## 1.2 核心结论

Claude Code 的强，不是来自某个"神秘 system prompt"，而是来自一个完整的软件工程系统。一句话总结：

> Claude Code 的价值，不是一段 prompt，而是一整套把 prompt、tool、permission、agent、skill、plugin、hook、MCP、cache 和产品体验统一起来的 **Agent Operating System**。

具体而言：

- **Prompt 不是静态文本**，而是模块化的运行时编排（runtime assembly），并且做了 cache boundary 优化
- **Tool 不是直接裸调**，而是走 validation → permission → hook → execution 的治理管道
- **Agent 不是一个万能 worker**，而是多种 built-in / fork / subagent 的分工系统
- **Skill 不是说明文档**，而是 prompt-native 的工作流包
- **Plugin 不是外挂**，而是 prompt + metadata + runtime constraint 的扩展机制
- **MCP 不是单纯工具桥**，而是同时能注入工具与行为说明的集成平面

## 1.3 项目规模速览

| 维度 | 数量 |
|------|------|
| 核心模块目录 | 36+ |
| 内置工具 | 40+（FileRead, FileEdit, Bash, Agent, Skill, WebSearch 等） |
| 内置命令 | 60+（/init, /review, /memory, /permissions 等） |
| React Hooks | 40+（useVoice, useTypeahead, useReplBridge 等） |
| 快捷键操作 | 70+（18 个上下文分组） |
| 任务类型 | 7 种（local_bash, local_agent, remote_agent, in_process_teammate 等） |
| 权限模式 | 7 种（default, acceptEdits, bypassPermissions, plan, auto, dontAsk, bubble） |
| 钩子类型 | 4 种（command, prompt, http, agent） |

---

# 2. 架构全景：为什么它是 Agent Operating System

## 2.1 分层架构

从源码结构看，Claude Code 采用五层架构，自上而下职责递进：

```
┌─────────────────────────────────────────────────┐
│  入口层   entrypoints/cli.tsx → init.ts → setup.ts │
├─────────────────────────────────────────────────┤
│  UI 层    ink.ts → REPL.tsx → Messages → PromptInput │
├─────────────────────────────────────────────────┤
│  引擎层   QueryEngine → query loop → Tool → Task   │
├─────────────────────────────────────────────────┤
│  服务层   API / MCP / LSP / Analytics / Compact     │
├─────────────────────────────────────────────────┤
│  基础层   types / constants / utils / schemas       │
└─────────────────────────────────────────────────┘
```

这个分层不是"为了好看"，而是有明确的工程目的：

- **入口层**支持多种消费方式（CLI、SDK、MCP Server、Bridge），说明它从设计上就是平台而非单一界面
- **UI 层**与**引擎层**解耦，使得 headless 模式（SDK、远程会话）可以完全绕过 UI
- **服务层**封装了所有外部依赖（API、MCP、LSP），引擎层不直接触碰网络或协议细节
- **基础层**提供类型安全（TypeScript + Zod）和常量管理，是整个系统的"地基"

## 2.2 入口层暴露出的平台化思维

入口不只有 `cli.tsx`，还包括：

- `entrypoints/mcp.ts` — 作为 MCP Server 运行
- `entrypoints/sdk/` — 作为 SDK 被其他程序消费
- Bridge 模式 — 远程控制和工作分配

这意味着同一个 agent runtime，可以服务多个入口和多个交互表面。这是平台化思维，不是 CLI 工具思维。

## 2.3 命令系统是产品的操作面板

`commands.ts` 暴露出的命令不是"锦上添花"，而是用户与系统运行时交互的重要控制面：

- `/mcp` — MCP 服务器管理
- `/memory` — 记忆管理
- `/permissions` — 权限控制
- `/hooks` — 钩子配置
- `/plugin` — 插件管理
- `/model` — 模型切换
- `/plan` — 规划模式
- `/review` — 代码审查

更关键的是，命令系统不仅注册 builtin commands，还统一加载 plugin commands、skill commands、MCP commands。命令系统本身就是生态入口。

## 2.4 三种命令类型的设计意图

命令被分为三种类型，每种有不同的执行语义：

- **PromptCommand** — 通过向模型注入提示词来实现功能（如 `/init`、`/review`），本质是"让 AI 去做"
- **LocalCommand** — 在本地直接执行逻辑（如 `/clear`、`/status`），不经过模型
- **LocalJSXCommand** — 延迟加载的 JSX 组件（如 `/ultrareview`），用于重型 UI 交互

这个分类说明 Claude Code 对"什么该让模型做、什么该本地做"有清晰的边界意识。

---

# 3. 查询引擎：多轮对话的状态机本质

## 3.1 QueryEngine 是会话管理器，不是查询函数

很多 AI 工具的"查询"就是一次 API 调用。Claude Code 不是。

`QueryEngine` 管理的是整个会话的生命周期：消息历史、文件缓存、使用量统计、权限拒绝记录、中断控制。它的 `submitMessage` 方法返回 `AsyncGenerator`，实现流式输出——这不是技术炫技，而是 LLM 响应通常耗时数秒至数十秒的现实需求。

关键设计决策：`submitMessage` 在调用核心查询循环之前，会先包装 `canUseTool` 函数来跟踪权限拒绝。这意味着权限系统不是"事后审计"，而是"实时织入"查询流程。

## 3.2 查询循环是显式状态机

`query.ts` 中的查询循环不是简单的 while 循环，而是一个显式状态机。它维护的状态包括：

- **消息列表** — 多轮对话的完整历史
- **自动压缩追踪** — 何时需要压缩上下文以避免超出窗口
- **最大输出 token 恢复计数** — 错误恢复的重试次数
- **轮次计数** — 防止无限循环
- **状态转换** — Continue（继续循环）或 Terminal（结束）

每一轮循环的流程是：

1. 消息规范化（适配 API 格式）
2. 检查停止条件（maxTurns、预算、中断信号）
3. 调用 Claude API（流式响应）
4. 处理响应：文本内容直接输出，工具调用则执行工具
5. 工具结果添加到消息列表
6. 检查是否需要自动压缩上下文
7. 状态转换：决定继续还是终止

这个设计的价值在于：**状态转换是显式的、可追踪的、可测试的**。查询循环的每一步都有明确的状态定义，而不是隐藏在嵌套回调中。

## 3.3 错误恢复不是"重试"，而是"降级策略链"

查询循环内置了多层错误恢复策略：

1. **最大输出 token 恢复** — 如果 API 返回 `max_output_tokens` 错误，增加 token 限制并重试（最多 3 次）
2. **响应式上下文压缩** — 如果上下文过长导致错误，尝试压缩历史消息后重试
3. **缺失工具结果补全** — 如果工具调用因错误中断，为每个未完成的工具调用生成错误结果消息，确保 API 的请求/响应配对完整

这不是简单的"出错就重试"，而是一条有优先级的降级策略链。

## 3.4 依赖注入为测试铺路

查询循环通过 `QueryDeps` 类型注入核心依赖：

```typescript
type QueryDeps = {
  callModel: typeof queryModelWithStreaming
  microcompact: typeof microcompactMessages
  autocompact: typeof autoCompactIfNeeded
  uuid: () => string
}
```

这意味着测试时可以替换 API 调用、压缩逻辑、UUID 生成，而不需要 mock 整个模块。这是少数 AI 工具项目中能看到的测试友好设计。

---

# 4. Prompt 工程体系：不是文本，是运行时编排

## 4.1 系统提示词是编排器，不是文本文件

`constants/prompts.ts`（53KB）是整个系统最关键的源码之一。不是因为它写了一大段神奇文案，而是因为它承担了系统提示词的**总装配**。

Claude Code 的 prompt 不是静态字符串，而是一个 **system prompt assembly architecture**。`getSystemPrompt()` 的结构分为两部分：

**静态前缀**（适合缓存）：
- 身份与基础定位（`getSimpleIntroSection`）
- 系统规范（`getSimpleSystemSection`）
- 任务执行哲学（`getSimpleDoingTasksSection`）
- 风险动作规范（`getActionsSection`）
- 工具使用规范（`getUsingYourToolsSection`）
- 语气与风格（`getSimpleToneAndStyleSection`）
- 输出效率（`getOutputEfficiencySection`）

**动态后缀**（按会话条件注入）：
- `env_info` — 环境信息（工作目录、Git 状态、平台、模型）
- `hooks` — Hooks 配置说明
- `ant_model_override` — 模型覆盖配置
- `language` — 语言偏好
- `output_style` — 输出风格
- `mcp_instructions` — MCP 服务器指令（**uncached**，会破坏缓存）
- `scratchpad` — 临时目录说明
- `frc` — 函数结果清理策略
- `summarize_tool_results` — 工具结果摘要
- `token_budget` — Token 预算（feature gated）
- `brief` — Brief 主动指令（feature gated）

## 4.2 Section 缓存架构：两种 Section 类型

Prompt section 的缓存通过 `systemPromptSections.ts` 中的两个工厂函数实现：

- **`systemPromptSection(name, compute)`** — 创建可缓存的 section。首次计算后缓存，直到 `/clear` 或 `/compact` 清除。大多数 section 使用此类型。
- **`DANGEROUS_uncachedSystemPromptSection(name, compute, reason)`** — 创建每次重新计算的 volatile section。每次调用都会破坏 prompt cache。目前只有 MCP 指令使用此类型，因为 MCP 服务器可能在会话中动态连接/断开。

`resolveSystemPromptSections()` 批量解析所有 section，使用 `Promise.all` 并行计算，非 cacheBreak 的 section 优先从缓存读取。`clearSystemPromptSections()` 在 `/clear` 和 `/compact` 命令时清除所有缓存状态。

## 4.3 Cache boundary：基础设施级的成本优化

源码中明确存在 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 标记（值为 `'__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'`），并且注释说明：边界前的内容尽量可缓存，边界后是用户/会话特定内容，不能随意调整否则会破坏缓存逻辑。

这个标记被两个关键文件消费：
- `src/utils/api.ts` 的 `splitSysPromptPrefix` — 将系统提示词分割为可缓存前缀和动态后缀
- `src/services/api/claude.ts` 的 `buildSystemPromptBlocks` — 构建 API 请求时的系统提示词块

这说明 Claude Code 已经不是"会写 prompt"的水平，而是在做：

> **Prompt assembly with cache economics**

连系统提示词的 token 成本与缓存命中都做了工程化优化。这是把 prompt 当作可编排的运行时资源来管理。

### Delta Attachment 优化

源码中还有两个进一步的缓存优化机制：

- **MCP 指令 Delta**：当 `isMcpInstructionsDeltaEnabled()` 启用时，MCP 指令不再放在系统提示词中（避免破坏缓存），而是通过 `attachments.ts` 注入 `mcp_instructions_delta` 附件。这解决了 MCP 异步连接、`/reload-plugins`、权限模式变化导致的缓存失效问题。

- **Agent List Delta**：动态 agent 列表曾占 10.2% fleet cache_creation tokens。通过 `shouldInjectAgentListInMessages()` 控制，启用时 agent 列表通过附件注入而非内联在 prompt 中。

这两个优化说明 Anthropic 在生产环境中精确测量了每个 prompt 组件的缓存成本，并针对性地做了架构调整。

## 4.4 任务执行哲学：行为漂移的制度化防线

`getSimpleDoingTasksSection` 是 Claude Code 行为稳定性的核心。它非常明确地约束模型：

**代码风格约束**：
- 禁止过度工程化（gold-plating）
- 不添加未要求的功能
- 不添加不必要的错误处理/验证
- 不创建一次性抽象
- 三行相似代码优于过早抽象
- 默认不写注释（仅隐藏约束、微妙不变量、特定 bug 变通时）

**工作流约束**：
- 先读代码再改代码，不要轻易创建新文件
- 方法失败时先诊断再换策略
- 完成前验证（运行测试、执行脚本）
- 避免安全漏洞（OWASP Top 10）
- 避免向后兼容性 hack

**结果报告约束**：
- 如实报告结果（测试失败需说明）
- 不压制或简化失败检查
- 不将不完整工作描述为完成

这块本质上不是 prompt 细节，而是 **Anthropic 对 AI 工程师行为规范的制度化表达**。很多 coding agent 不稳定，不是不会写代码，而是行为发散。这一段就是为了解决行为漂移。

## 4.5 工具使用规范：操作语法的显式定义

系统提示词中有非常清楚的工具策略：

- 读文件优先 FileRead，不要 `cat` / `head` / `tail`
- 改文件优先 FileEdit，不要 `sed` / `awk`
- 新建文件优先 FileWrite，不要 `echo` 重定向
- 搜文件优先 Glob，搜内容优先 Grep
- Bash 只保留给真正需要 shell 的场景
- 没有依赖关系的工具调用要并行

这不只是说"你有工具"，而是说"你要以正确的操作语法使用这些工具"。Claude Code 的稳定性，和这套 tool usage grammar 有很大关系。

## 4.6 环境信息的两种粒度

`computeEnvInfo()` 和 `computeSimpleEnvInfo()` 提供两种粒度的环境信息：

**详细版**（`computeEnvInfo`）：
- 工作目录、Git 仓库状态
- 平台、Shell、OS 版本
- 模型名称/ID
- 知识截止日期

**简化版**（`computeSimpleEnvInfo`）：
- 在详细版基础上增加 Git worktree 特殊处理
- 最新 Claude 模型家族信息
- Claude Code 可用平台（CLI、桌面、Web、IDE）
- Fast mode 说明

**Undercover 模式**：当 `USER_TYPE === 'ant'` 时，可以完全隐藏所有模型名称/ID，防止内部模型信息泄露到公开 commit/PR。这个检查必须内联（不能提取为常量），以支持 DCE（Dead Code Elimination）优化。

**知识截止日期映射**：
- Sonnet 4.6 → August 2025
- Opus 4.6/4.5 → May 2025
- Haiku 4 → February 2025
- Claude 4 → January 2025

## 4.7 Agent 与 Skill 的 Prompt 协议

### AgentTool Prompt

`AgentTool/prompt.ts` 生成 AgentTool 的使用说明，区分协调器模式和非协调器模式：

**非协调器模式**包含完整的使用指南：
- **何时不使用**：读特定文件用 FileRead、搜类定义用 Glob、搜 2-3 个文件用 FileRead
- **Fork 策略**：Fork 自己（省略 `subagent_type`）当中间输出不值得保留在上下文中。Fork 共享 prompt cache，所以不要设置不同的 model。传一个短的 `name`（一两个词，小写）
- **Prompt 写作规范**："Brief the agent like a smart colleague who just walked into the room"——解释你在做什么、为什么、已经学到了什么。**Never delegate understanding**——不要写"based on your findings, fix the bug"，而是写出证明你理解了的 prompt

**协调器模式**返回简洁版本，因为协调器系统 prompt 已包含详细说明。

### SkillTool Prompt

`SkillTool/prompt.ts` 实现了 **budget-aware truncation**：

- 使用 `SKILL_BUDGET_CONTEXT_PERCENT = 0.01`（1% 上下文窗口）作为 token 预算
- 每条 skill 描述最大 250 字符（硬上限）
- 当预算不足时：bundled skills 从不截断，其他 skills 先截断描述，极端情况下只显示名称
- 使用 `memoize` 缓存 prompt 结果

这个设计说明 Claude Code 对 prompt 空间的管理精确到了百分比级别。

## 4.8 Proactive 模式：自主工作的行为约束

`getProactiveSection()` 定义了 Claude Code 的自主工作模式（feature gated: PROACTIVE/KAIROS）：

**节奏控制**：使用 `SLEEP_TOOL_NAME` 控制等待时间。无事可做时必须调用 sleep。

**首次唤醒**：简短问候，询问任务（不主动探索）。

**后续唤醒**：寻找有用工作（调查、降低风险、验证），不重复提问，不叙述即将做什么。

**终端焦点感知**：
- **未聚焦**：高度自主（探索、提交、推送）
- **已聚焦**：更协作（展示选择、询问确认）

这是一个非常有意思的设计——AI 的自主程度根据用户是否在看屏幕而动态调整。

## 4.9 上下文管理：Git 状态与 CLAUDE.md

`context.ts` 负责在每次会话开始时收集上下文信息：

- **Git 状态**：并行获取分支、默认分支、status、最近提交、用户名，超过 2000 字符时截断
- **CLAUDE.md**：从项目根目录和用户目录收集配置文件，作为项目级指令注入

这些上下文信息使用 `memoize` 缓存，在整个会话期间保持不变。这意味着 Claude Code 的每次对话都"知道"自己在哪个项目、哪个分支、最近做了什么——这是"上下文感知"的工程化实现。

## 4.10 Prompt 注入防护与安全

系统提示词中内置了 prompt 注入防护：
- 检测工具结果中的 prompt 注入尝试
- 直接向用户标记可疑内容
- 禁止猜测或生成 URL（除非用于编程帮助）
- 单次授权不等于全局授权

---

# 5. 工具执行链：从 API 响应到工具结果的完整管道

## 5.1 工具不是函数，是有生命周期的执行单元

Claude Code 的工具系统通过 `buildTool()` 构建，每个工具都有三阶段执行管道：

1. **validateInput** — 输入验证（如检查文件路径是否合法、是否是设备文件）
2. **checkPermissions** — 权限检查（根据权限模式和规则集合决定 allow / ask / deny）
3. **call** — 实际执行（读文件、写文件、执行命令等）

这个设计的价值在于：**验证、权限、执行三个关注点完全分离**。一个工具的权限策略可以独立于其执行逻辑进行修改，而不会影响其他部分。

## 5.2 完整的工具执行链路

从 Claude API 返回 `tool_use` 到工具结果写回消息历史，经历以下完整链路：

**第一阶段：API 响应解析**
Claude API 流式返回 `content_block_start`，其中 `type: tool_use` 的块包含工具 ID、名称和输入参数。`query.ts` 收集所有 `tool_use` 块到数组。

**第二阶段：工具编排（toolOrchestration.ts）**
`runTools()` 是工具执行的入口。它调用 `partitionToolCalls()` 将工具调用分区为批次：
- **并发安全批次**（如多个 FileReadTool、WebSearchTool）→ `runToolsConcurrently()`
- **非并发安全批次**（如 BashTool、FileEditTool）→ `runToolsSerially()`

分区规则基于每个工具的 `isConcurrencySafe` 标志。这意味着 Claude Code 不是简单地串行执行所有工具，而是在保证安全性的前提下最大化并发。

**第三阶段：流式执行（StreamingToolExecutor.ts）**
并发批次通过 `StreamingToolExecutor` 管理，它维护一个执行队列：

```
addTool(tool1, concurrencySafe=true)  → 立即开始执行
addTool(tool2, concurrencySafe=true)  → 立即开始执行
addTool(tool3, concurrencySafe=false) → 等待 tool1, tool2 完成
```

每个工具在执行器中有五种状态：`queued` → `executing` → `completed` → `yielded`。进度消息（progress）通过 `pendingProgress` 数组单独存储，**立即产出**而不等待工具完成——这确保了用户能实时看到工具执行进度。

**第四阶段：单工具执行（toolExecution.ts）**
`runToolUse()` 是单个工具执行的入口，返回 `AsyncGenerator<MessageUpdateLazy>`。核心流程在 `checkPermissionsAndCallTool()` 中：

1. 解析工具输入
2. 执行 **PreToolUse Hooks**（`executePreToolHooks()`）
3. 将 Hook 决策转换为最终权限决策（`resolveHookPermissionDecision()`）
4. 调用 `canUseTool()` 进行交互式权限确认
5. 执行工具（`tool.execute(input, context)`）
6. 执行 **PostToolUse Hooks**（`executePostToolHooks()`）
7. 构造 `tool_result` 消息返回

**第五阶段：结果回写**
工具结果构造为 `tool_result` 消息（包含 `tool_use_id`、`content`、`is_error`），追加到消息历史，作为下一轮 API 调用的输入。

## 5.3 Hook 在执行链中的三个插入点

Hook 系统（`toolHooks.ts`，651 行）在工具执行链中有三个精确的插入点：

**PreToolUse**（工具调用之前）：
- 可修改输入参数
- 可返回 `{decision: "block"}` 阻止执行
- 可返回 `{decision: "allow"}` 跳过交互式确认
- 可返回 `{decision: "deny"}` 拒绝执行
- 可返回 `{decision: "ask"}` 进入交互式确认

**PostToolUse**（工具成功后）：
- 可修改工具输出
- 可添加额外上下文
- 可返回 `{preventContinuation: true}` 阻止后续工具执行
- 可返回 `{updatedMCPToolOutput}` 修改 MCP 工具输出

**PostToolUseFailure**（工具失败后）：
- 可处理错误信息
- 可添加上下文帮助恢复

这三个插入点覆盖了工具生命周期的完整阶段，使得外部逻辑可以在不修改工具实现的情况下介入执行流程。

## 5.4 错误级联机制

`StreamingToolExecutor` 实现了智能的错误级联：

- **只有 Bash 错误会取消兄弟工具**。原因是 Bash 命令通常有隐式依赖链（`mkdir` 失败 → 后续命令无意义），而 FileRead 失败不应影响其他文件的读取。
- 当 Bash 工具出错时，设置 `this.hasErrored = true` 并调用 `this.siblingAbortController.abort('sibling_error')`，其他正在执行的工具检测到 abort 信号后生成合成错误消息。
- 非 Bash 工具的错误只影响自身，不会级联。

这个设计体现了对不同工具语义的深入理解——不是所有错误都应该级联，只有具有隐式依赖关系的工具才需要。

## 5.5 上下文修改器模式

工具执行可以修改后续工具的执行上下文：

```typescript
type MessageUpdateLazy = {
  message: Message
  contextModifier?: {
    toolUseID: string
    modifyContext: (context: ToolUseContext) => ToolUseContext
  }
}
```

非并发工具的上下文修改器会被应用到后续工具。这使得工具之间可以传递状态（如一个工具修改了文件，后续工具需要知道文件已被修改），而不需要全局状态。

## 5.6 FileWriteTool 的安全设计

FileWriteTool 的 `validateInput` 阶段包含多重安全检查：

- **密钥泄露检查**：检查写入内容是否包含团队记忆文件中的密钥
- **读取前置检查**：文件必须先被读取过才能写入（防止盲写）
- **外部修改检测**：比较文件的最后修改时间与读取时间，如果文件在读取后被外部修改则拒绝写入

写入完成后还会：
- 通知 LSP 服务器（代码补全、诊断更新）
- 通知 VSCode（如果在 IDE 中运行）
- 更新文件读取状态缓存
- 生成 Git diff

这不是"写个文件"那么简单，而是一个完整的文件变更治理流程。

## 5.7 工具注册表的多层过滤

`tools.ts` 中的工具注册不是简单的数组，而是经过多层过滤：

- **权限过滤**：根据 `alwaysDenyRules` 过滤被禁止的工具
- **模式过滤**：Simple 模式只保留 Bash / FileRead / FileEdit
- **REPL 过滤**：REPL 模式隐藏通过 REPL VM 访问的原始工具
- **Feature flag 过滤**：根据功能开关条件性地包含工具（如 WebBrowserTool）
- **MCP 合并**：内置工具与 MCP 工具合并后去重，按名称排序以保持缓存稳定性

这说明工具集合不是固定的，而是根据运行时条件动态组装的。

## 5.8 工具错误分类与遥测

`classifyToolError()` 将工具执行错误分类为不同类型，用于遥测和监控。`findMcpServerConnection()` 负责查找 MCP 服务器连接，`buildSchemaNotSentHint()` 为延迟加载的工具构建模式提示。

这些辅助函数说明工具系统不仅关注"执行"，还关注"可观测性"——每个错误都被分类、记录、上报。

---

# 6. 权限与安全：blast radius 思维的工程化

## 6.1 七种权限模式

Claude Code 定义了七种权限模式，覆盖从最宽松到最严格的完整光谱：

| 模式 | 语义 | 适用场景 |
|------|------|----------|
| `bypassPermissions` | 绕过所有权限检查 | 受信任的自动化环境 |
| `acceptEdits` | 自动接受文件编辑 | 开发者信任 AI 的编辑能力 |
| `auto` | 自动模式 | 无人值守执行 |
| `default` | 逐个询问 | 标准交互模式 |
| `dontAsk` | 不询问（拒绝需要权限的操作） | 只读场景 |
| `plan` | 规划模式（只读） | 分析和规划阶段 |
| `bubble` | 冒泡模式 | 子代理向上级请求权限 |

每种模式不是简单的开关，而是与三类规则集合（alwaysAllow / alwaysDeny / alwaysAsk）组合使用，形成细粒度的权限矩阵。

## 6.2 权限决策是三值逻辑

权限检查的结果不是简单的 true / false，而是三值逻辑：

- **allow** — 允许执行，可选地修改输入
- **ask** — 需要用户确认，附带解释消息和建议的权限更新
- **deny** — 拒绝执行，附带拒绝原因

`ask` 的存在特别重要——它不是"不确定"，而是"需要人类判断"。这是 human-in-the-loop 的工程化实现。

## 6.3 风险动作的 blast radius 思维

系统提示词中明确定义了什么是"风险动作"：

- 破坏性操作（删除文件、重置分支）
- 难以撤销的操作
- 修改共享状态（数据库、配置）
- 对外可见动作（发布、推送）
- 上传到第三方工具

并且强调：不要用破坏性操作当捷径，发现陌生状态先调查，merge conflict 和 lock file 不要粗暴删除。

这本质上是把 **blast radius 思维**（爆炸半径——一个操作出错时影响范围有多大）编码进了系统提示词。这是运维工程中的核心概念，被 Anthropic 移植到了 AI 编程助手中。

---

# 7. 上下文压缩：四层压缩策略与缓存经济学

## 7.1 为什么需要压缩

LLM 的上下文窗口是有限的（即使是 200K tokens 的窗口）。长对话中，工具结果会快速消耗上下文空间。Claude Code 设计了四层压缩策略，从轻量到重量级逐步应对：

| 层级 | 策略 | 触发条件 | 成本 |
|------|------|----------|------|
| 第一层 | 缓存微压缩 | 工具结果数量超过阈值（默认 20 个） | 极低（使用 cache_edits API） |
| 第二层 | 时间微压缩 | 距上次助手消息超过 10 分钟 | 低（直接修改消息内容） |
| 第三层 | 会话记忆压缩 | 自动压缩触发时优先尝试 | 中（调用 Sonnet 提取关键信息） |
| 第四层 | 完整压缩 | token 使用超过阈值（context window - 13K） | 高（fork agent 生成摘要） |

## 7.2 缓存微压缩：零缓存失效的清理

缓存微压缩（`cachedMicrocompactPath`）是最轻量的压缩方式。它使用 Claude API 的 `cache_edits` 功能删除旧工具结果，**不使缓存失效**。

**可压缩的工具类型**：FileRead、Bash/PowerShell、Grep、Glob、WebSearch、WebFetch、FileEdit、FileWrite。

**工作流程**：
1. 收集所有可压缩的工具 ID（`collectCompactableToolIds`）
2. 注册每个工具结果和工具消息
3. 计算需要删除的工具结果（保留最近 N 个，默认 5 个）
4. 创建 `cache_edits` 块，通过 API 删除旧结果

**触发条件**：主线程查询源 + 模型支持缓存编辑 + GrowthBook 配置启用 + 工具结果数量超过触发阈值。

这个设计的价值在于：**清理旧数据的同时不破坏 prompt cache**。在 LLM API 调用中，缓存命中可以节省大量成本和延迟，所以"不使缓存失效"本身就是一个重要的设计约束。

## 7.3 时间微压缩：对话间隙的主动清理

时间微压缩（`evaluateTimeBasedTrigger`）在用户长时间不活跃时触发：

- **默认间隔**：10 分钟（`gapThresholdMinutes`）
- **保留策略**：保留最近 3 个工具结果（`keepRecent`）
- **清理方式**：将旧工具结果内容替换为 `[Old tool result content cleared]`

这个策略的洞察是：如果用户 10 分钟没有操作，之前的工具结果大概率已经不再需要。主动清理可以为后续对话腾出上下文空间。

## 7.4 会话记忆压缩：Session Memory 的自动提取

会话记忆压缩（`sessionMemoryCompact.ts`）在自动压缩触发时优先尝试。它使用 fork agent 分析当前对话，提取关键信息到 `~/.claude/session-memory/session_memory.md`。

**提取触发条件**（三个阈值同时满足）：
1. 满足初始化 token 阈值（`minimumMessageTokensToInit`）
2. 满足更新间隔 token 阈值（`minimumTokensBetweenUpdate`）
3. 满足工具调用间隔（`toolCallsBetweenUpdates`），或最后轮次无工具调用（自然对话中断）

**安全限制**：提取 agent 只被允许使用 FileEdit 工具，且只能编辑 memory 文件。通过 `createMemoryFileCanUseTool()` 实现工具权限限制。

**后台执行**：使用 `sequential()` 包装确保串行执行，使用 fork 机制共享 prompt cache，不阻塞主对话。

## 7.5 完整压缩：Fork Agent 生成摘要

当 token 使用超过阈值时，触发完整压缩（`compactConversation`）：

**压缩阈值计算**：
```
自动压缩阈值 = effectiveContextWindow - 13,000 tokens
警告阈值 = 自动压缩阈值 - 20,000 tokens
错误阈值 = 警告阈值 - 20,000 tokens
手动压缩阈值 = effectiveContextWindow - 3,000 tokens
```

例如 200K context window：自动压缩在 187K（93.5%）触发，警告在 167K（83.5%），错误在 147K（73.5%）。

**压缩流程**：
1. 从消息中剥离图片（`stripImagesFromMessages`）
2. 剥离重新注入的附件（`stripReinjectedAttachments`）
3. 调用 fork agent 生成摘要
4. 替换旧消息为摘要 + 边界消息
5. 执行压缩后清理（`runPostCompactCleanup`）
6. 清除 prompt section 缓存
7. 重置微压缩状态

## 7.6 压缩策略的优先级链

压缩不是"一刀切"，而是一条有优先级的策略链：

```
微压缩（缓存/时间） → 会话记忆压缩 → 完整压缩
```

每一层只在前一层不足以解决问题时才触发。这种渐进式压缩最大化了信息保留，同时确保上下文窗口不会溢出。

---

# 8. 状态管理：三层架构的设计权衡

## 7.1 为什么需要三层状态

Claude Code 的状态管理分为三层，每层有不同的生命周期和访问模式：

### 第一层：全局状态（bootstrap/state.ts）

存储会话级别的全局信息：工作目录、成本统计、模型使用量、会话 ID、OpenTelemetry 遥测。使用模块级变量和访问器函数实现。

这一层的设计权衡是：**简单但不可扩展**。源码注释中明确标注"DO NOT ADD MORE STATE HERE"，说明团队已经意识到全局状态的局限性。

### 第二层：应用状态（state/AppState.tsx）

基于 React 的不可变状态管理。使用 `DeepImmutable` 类型确保编译时不可变性（零运行时开销），通过 `useSyncExternalStore` 实现与 React 的高效集成。

这一层管理的是 UI 相关的运行时状态：设置、权限上下文、任务列表、MCP 连接、插件状态、通知队列、待办事项等。

### 第三层：上下文缓存（context.ts）

使用 `memoize` 实现会话级别的上下文缓存。Git 状态、CLAUDE.md 内容等信息在会话期间只计算一次。

## 7.2 成本追踪的持久化设计

`cost-tracker.ts` 实现了完整的成本追踪：

- 按模型分别统计 input / output / cache read / cache creation tokens
- 计算 USD 成本（包括 Advisor 工具的递归成本）
- 持久化到项目配置文件，支持会话恢复
- 集成 OpenTelemetry counter，支持外部监控

成本追踪不是"锦上添花"，而是 AI 工具的核心基础设施。没有成本可见性，就无法做预算控制和使用优化。

---

# 9. Agent 调度链：Fork、Subagent 与 Coordinator

## 9.1 AgentTool 的完整生命周期

AgentTool 是 Claude Code 中最复杂的工具之一。它的生命周期远不止"启动一个子代理"：

```
用户请求 → AgentTool.call()
  → 解析参数（subagent_type, prompt, isolation, model, name...）
  → 选择 Agent 定义（loadAgentsDir）
  → resolveAgentTools() — 解析工具集合
  → initializeAgentMcpServers() — 初始化 MCP 连接
  → runAgent() — 核心执行循环
    → query() — 调用 Claude API
    → 工具调用循环
  → finalizeAgentTool() — 收集结果
  → 清理 MCP 连接
  → 返回 AgentToolResult
```

## 9.2 六种内置 Agent 类型

Claude Code 预定义了六种 Agent 类型，每种有不同的工具集和行为约束：

| Agent 类型 | 定位 | 工具限制 |
|-----------|------|----------|
| `GENERAL_PURPOSE_AGENT` | 通用代理 | 所有工具 |
| `EXPLORE_AGENT` | 代码探索 | 只读工具 |
| `PLAN_AGENT` | 规划代理 | 只读 + ExitPlanMode |
| `VERIFICATION_AGENT` | 验证代理 | 测试和验证工具 |
| `CLAUDE_CODE_GUIDE_AGENT` | 代码指南 | 文档和搜索工具 |
| `STATUSLINE_SETUP_AGENT` | 状态栏设置 | 配置工具 |

每个 Agent 定义包含：`agentType`、`whenToUse`、`tools`（允许列表）、`disallowedTools`（禁止列表）、`model`、`permissionMode`、`mcpServers`、`memory`（作用域）、`isolation`、`maxTurns` 等。

## 9.3 工具解析：resolveAgentTools 的过滤逻辑

`resolveAgentTools()` 负责将 Agent 定义中的工具配置解析为实际可用的工具集合：

1. **全局过滤**：所有 Agent 都排除 `ALL_AGENT_DISALLOWED_TOOLS` 中的工具
2. **通配符处理**：`'*'` 表示所有可用工具
3. **MCP 工具**：所有 Agent 都允许 `mcp__` 前缀的工具
4. **模式特殊处理**：Plan 模式允许 ExitPlanMode 工具
5. **异步限制**：异步 Agent 只允许 `ASYNC_AGENT_ALLOWED_TOOLS` 中的工具
6. **进程内队友**：允许 AgentTool 和任务协调工具

## 9.4 Fork 机制：缓存共享的子代理

Fork 是 Claude Code 最精巧的设计之一。它的核心思想是：**当子代理的中间输出不值得保留在父代理上下文中时，fork 一个共享 prompt cache 的子代理**。

**Fork 消息构建**（`buildForkedMessages`）：
1. 克隆完整的 assistant 消息（所有 tool_use 块）
2. 为每个 tool_use 构建占位符 tool_result（文本为 `FORK_STARTED — processing in background`）
3. 添加子代理特有的指令文本块

**缓存共享策略**：所有 fork 子代理产生字节相同的 API 请求前缀，只有最后一个文本块不同。这最大化了缓存命中率——fork 是"便宜的"，因为它复用了父代理的 prompt cache。

**Fork 的使用约束**：
- 不要在 fork 上设置不同的 model（不同模型无法复用缓存）
- 传一个短的 name（一两个词，小写）
- **Don't peek**：不要读取 fork 的 output_file，除非用户明确要求
- **Don't race**：不要预测 fork 结果

**Fork 的启用条件**：
- Feature gate `FORK_SUBAGENT` 启用
- 非 Coordinator 模式
- 非非交互式会话

## 9.5 任务系统的七种类型

Task 系统支持七种任务类型，反映了 Claude Code 对"并行工作"的多种理解：

| 类型 | 语义 | 状态管理 |
|------|------|----------|
| `local_bash` | 本地 shell 命令 | 简单状态 |
| `local_agent` | 本地子代理 | 完整生命周期 |
| `remote_agent` | 远程代理（Bridge） | WebSocket 隧道 |
| `in_process_teammate` | 进程内队友 | 共享终端 |
| `local_workflow` | 本地工作流 | 步骤追踪 |
| `monitor_mcp` | MCP 监控 | 连接状态 |
| `dream` | Dream 任务 | 实验性 |

任务 ID 使用类型前缀 + 8 位随机字符串生成（约 2.8 万亿种组合），既保证唯一性又支持从 ID 识别任务类型。

## 9.6 LocalAgentTask：异步 Agent 的状态管理

`LocalAgentTask` 管理异步 Agent 的完整生命周期：

**状态模型**：`running` → `completed` / `failed` / `killed`

**进度追踪**：
- `toolUseCount` — 工具调用次数
- `latestInputTokens` — 最新输入 token 数
- `cumulativeOutputTokens` — 累计输出 token 数
- `recentActivities` — 最近的工具活动列表

**消息管理**：支持 `pendingMessages` 队列，允许在 Agent 运行期间向其发送消息。`retain` 标志控制 Agent 完成后是否保留状态。`diskLoaded` 标志支持从磁盘恢复状态。

## 9.7 InProcessTeammateTask：共享终端的并行代理

进程内队友（InProcessTeammate）是一种特殊的 Agent 类型，它在主进程内运行，共享终端和任务列表：

**与 LocalAgent 的区别**：
- 共享主终端（可以显示权限提示）
- 通过共享任务列表协调
- 使用 `SendMessage` 工具通信
- 不允许后台 Agent 和队友 spawning

**消息注入**：`injectMessageIntoTeammate()` 将消息追加到队友的 `pendingUserMessages` 队列。如果队友处于终端状态（completed/failed），消息被丢弃。

## 9.8 Coordinator 模式：研究 → 综合 → 实现 → 验证

Coordinator 模式是 Claude Code 的多代理协调方案。它的核心思想是：

- 主代理（Coordinator）负责任务分解和结果综合
- 子代理（Worker）负责具体执行
- 工作流遵循"研究 → 综合 → 实现 → 验证"的四阶段模型
- 独立任务尽可能并行执行

Coordinator 只能使用三种工具：AgentTool（创建子代理）、SendMessage（向子代理发消息）、TaskStop（停止任务）。这种工具限制确保 Coordinator 专注于协调而非执行。

**Prompt 写作规范**（来自 AgentTool prompt）：
> "Brief the agent like a smart colleague who just walked into the room — it hasn't seen this conversation, doesn't know what you've tried, doesn't understand why this task matters."

> "**Never delegate understanding.** Don't write 'based on your findings, fix the bug' or 'based on the research, implement it.' Those phrases push synthesis onto the agent instead of doing it yourself."

这两条规范说明 Anthropic 对"如何正确使用子代理"有深入的思考——子代理不是"甩手掌柜"，而是需要精心 brief 的协作者。

## 9.9 远程桥接：WebSocket 隧道

Bridge 系统实现了完整的远程工作分配：

- 本地 Claude Code 实例通过 WebSocket 连接到远程服务器
- 远程服务器分配工作项（work items）
- 本地实例为每个工作项创建独立的会话
- 支持 Git worktree 隔离（每个会话一个独立的工作目录）
- 心跳机制保持连接活跃

Agent 定义中的 `isolation` 字段控制隔离方式：
- `'worktree'` — 创建临时 git worktree，隔离文件系统
- `'remote'` — 在远程 CCR 环境运行

这不是简单的"远程执行"，而是一个完整的分布式任务调度系统。

---

# 10. Memory 系统：四种记忆类型与持久化架构

## 10.1 Memory 不是"保存聊天记录"

Claude Code 的 Memory 系统（`memdir/` 目录）不是简单的聊天历史持久化，而是一个结构化的知识管理系统。它区分四种记忆类型，每种有不同的语义、作用域和衰减特性。

## 10.2 四种记忆类型

### user（用户信息）
- **作用域**：始终私有
- **内容**：用户角色、目标、职责、技术专长
- **示例**：用户是数据科学家，专注于可观测性
- **衰减**：极慢（用户身份很少变化）

### feedback（反馈指导）
- **作用域**：默认私有，可团队共享（项目级约定）
- **内容**：用户给出的工作方法指导（避免/保持的行为）
- **结构**：规则 + Why（原因）+ How to apply（如何应用）
- **衰减**：慢（工作方法相对稳定）

### project（项目信息）
- **作用域**：私有或团队，倾向团队
- **内容**：正在进行的工作、目标、计划、bug、事件
- **衰减**：快（项目状态频繁变化），需要 Why 判断是否仍然有效

### reference（引用信息）
- **作用域**：通常团队
- **内容**：外部系统资源指针
- **示例**：Linear 项目、Slack 频道、Grafana 仪表板
- **衰减**：中等（外部资源可能迁移）

## 10.3 MEMORY.md 索引文件

每个 Memory 目录有一个 `MEMORY.md` 入口文件，作为记忆的索引：

```markdown
# Persistent Agent Memory

## Types of memory
<!-- 类型定义和说明 -->

## How to save memories
<!-- 保存指南 -->

---

- [User Role](user/user_role.md) — Senior engineer with Go expertise
- [Testing Policy](feedback/testing_policy.md) — Always run tests before commit
```

**限制**：最大 200 行、25KB。超出会被截断并显示警告。

## 10.4 Memory 文件格式

每个记忆文件使用 Markdown + frontmatter 格式：

```yaml
---
name: user_role
description: User is a senior software engineer with Go expertise
type: user
---

# User Role

The user is a senior software engineer...
```

## 10.5 Memory 路径架构

Memory 文件存储在分层的目录结构中：

```
~/.claude/projects/<sanitized-git-root>/memory/
├── MEMORY.md          # 索引文件
├── user/              # 用户信息
│   ├── user_role.md
│   └── preferences.md
├── project/           # 项目信息
│   └── goals.md
├── feedback/          # 反馈指导
│   └── testing_policy.md
└── reference/         # 引用信息
    └── external_resources.md
```

路径解析优先级：
1. 环境变量 `CLAUDE_CODE_REMOTE_MEMORY_DIR`
2. 用户配置目录（`getClaudeConfigHomeDir()`）
3. 项目路径（基于 sanitized git root）

Agent 的 Memory 作用域（`AgentMemoryScope`）支持三个级别：
- `user` — 跨项目共享（`~/.claude/agent-memory/`）
- `project` — 项目级别（`.claude/agent-memory/`）
- `local` — 本地级别（`.claude/agent-memory-local/`）

## 10.6 相关记忆检索

`findRelevantMemories()` 实现了语义化的记忆检索：

1. **扫描**：递归扫描 Memory 目录所有 `.md` 文件（排除 MEMORY.md），最多 200 个，按修改时间降序排序
2. **读取**：读取每个文件的 frontmatter（前 30 行）
3. **构建清单**：格式化为记忆清单（`formatMemoryManifest`）
4. **语义选择**：调用 Sonnet 选择最相关的记忆（最多 5 个）
5. **过滤**：排除已展示的记忆和最近使用工具的参考文档

选择器的提示词非常简洁：
> "You are selecting memories that will be useful to Claude Code. Return a list of filenames for the memories that will clearly be useful (up to 5). Be selective and discerning."

## 10.7 什么不应该存为记忆

Memory 系统有明确的"不存储"规则：
- 代码模式（可从代码推导）
- 架构信息（可从文档推导）
- Git 历史（可直接查询）

核心原则：**只存储不可从当前项目状态推导的信息**。

## 10.8 Session Memory：自动提取的会话记忆

`services/SessionMemory/` 实现了自动的会话记忆提取，与持久化 Memory 不同，Session Memory 是临时的、会话级别的：

**存储路径**：`~/.claude/session-memory/session_memory.md`

**文件权限**：目录 0o700，文件 0o600（安全限制）

**提取机制**：通过 `registerPostSamplingHook()` 注册钩子，在每轮对话后检查是否需要提取。使用 `sequential()` 包装确保串行执行，避免并发提取冲突。

---

# 11. MCP 集成：标准协议下的工具与资源扩展

## 11.1 MCP 不只是"工具桥"

MCP（Model Context Protocol）在 Claude Code 中的角色远不止"调用外部工具"。它同时承担三个职责：

1. **工具扩展**：将外部服务器的工具注册为 Claude Code 可用的工具
2. **资源管理**：通过 `ListMcpResourcesTool` 和 `ReadMcpResourceTool` 管理外部资源
3. **行为注入**：MCP 服务器可以提供 `instructions`，注入到系统提示词中影响模型行为

## 11.2 六种传输类型

MCP 支持六种传输方式，覆盖不同的集成场景：

| 传输类型 | 适用场景 |
|---------|----------|
| `stdio` | 标准输入输出（本地进程） |
| `sse` | Server-Sent Events（HTTP 长连接） |
| `sse-ide` | IDE 扩展 SSE |
| `http` | HTTP 请求/响应 |
| `ws` | WebSocket（双向通信） |
| `sdk` | SDK 控制（程序化集成） |

## 11.3 七种配置作用域

MCP 服务器配置支持七种作用域，从最局部到最全局：

| 作用域 | 来源 |
|--------|------|
| `local` | 本地配置文件 |
| `user` | 用户级配置 |
| `project` | 项目级配置 |
| `dynamic` | 动态配置（Agent 前言） |
| `enterprise` | 企业级配置 |
| `claudeai` | Claude.ai 代理 |
| `managed` | 托管配置 |

## 11.4 连接状态机

MCP 服务器连接有五种状态：

```
PendingMCPServer → ConnectedMCPServer
                 → FailedMCPServer
                 → NeedsAuthMCPServer
                 → DisabledMCPServer
```

连接流程：
1. 根据配置类型创建传输层
2. 创建 MCP SDK Client
3. 初始化连接
4. 获取服务器能力
5. 返回连接对象

## 11.5 工具注册与命名规范

MCP 工具注册到 Claude Code 时，使用三段式命名：

```
mcp__{serverName}__{toolName}
```

例如：`mcp__github__create_issue`

**名称规范化**：`normalizeNameForMCP()` 将名称转换为小写，替换特殊字符为下划线。

**描述限制**：工具描述最大 2048 字符，超出截断。

## 11.6 工具调用与超时

MCP 工具调用通过 `callMcpTool()` 执行：

- **默认超时**：约 27.8 小时（100,000,000 ms）——极长，避免中断长时间任务
- **可配置**：通过 `MCP_TOOL_TIMEOUT` 环境变量
- **取消支持**：传递 `AbortSignal` 支持取消

## 11.7 Agent 特定的 MCP 服务器

Agent 可以在定义中声明自己的 MCP 服务器（`mcpServers` 字段）。`initializeAgentMcpServers()` 负责初始化：

1. Agent 定义的 MCP 服务器叠加到父代理的 MCP 客户端
2. 动态定义的服务器在 Agent 完成后清理
3. 引用定义的服务器共享父代理连接

**安全限制**：当 MCP 锁定为插件专用时（`isRestrictedToPluginOnly('mcp')`），跳过非管理员信任的 Agent 的 MCP 服务器。

## 11.8 认证体系

MCP 支持三种认证方式：

- **OAuth 2.0**：完整的 OAuth 流程，支持自定义 `clientId`、`callbackPort`、`authServerMetadataUrl`
- **XAA**：跨应用访问（Cross-Application Access）
- **Claude.ai**：Claude.ai 代理认证

认证结果缓存 15 分钟（`~/.claude/mcp-needs-auth-cache.json`），避免频繁认证。

## 11.9 MCP 指令注入

MCP 服务器可以提供 `instructions` 字段，这些指令会被注入到系统提示词中：

```markdown
# MCP Server Instructions

The following MCP servers have provided instructions:

## {serverName}
{instructions}
```

这意味着 MCP 不仅扩展了工具能力，还可以影响模型的行为方式。这是一个强大但需要谨慎使用的机制——恶意的 MCP 服务器可以通过指令注入来操纵模型行为。

---

# 12. 扩展生态：Plugin / Skill / Hook / MCP 四维体系

## 12.1 四种扩展机制的定位差异

| 机制 | 定位 | 扩展内容 | 加载方式 |
|------|------|----------|----------|
| **Plugin** | 重型扩展包 | 命令 + 技能 + 钩子 + MCP 服务器 + LSP 服务器 | Git 仓库 / 本地路径 |
| **Skill** | 轻量工作流 | 单个 Markdown 文件定义的 prompt-native 命令 | 文件系统 |
| **Hook** | 事件拦截器 | 工具调用前后的 shell / prompt / http / agent 回调 | 配置文件 |
| **MCP** | 标准协议集成 | 外部工具和资源的标准化接入 | MCP Server 连接 |

这四种机制不是互相替代，而是覆盖不同层次的扩展需求：

- **想加一个简单的工作流？** → Skill（一个 Markdown 文件）
- **想在工具调用前做检查？** → Hook（一条配置）
- **想接入外部工具？** → MCP（标准协议）
- **想做一个完整的扩展包？** → Plugin（包含以上所有）

## 12.2 Skill 系统：Prompt-native 的工作流包

Skill 的设计特别值得关注。它通过 Markdown 文件定义，使用 frontmatter 声明元数据：

```yaml
---
description: "Review a pull request"
allowed-tools: [FileRead, Grep, Glob, Bash]
model: claude-opus-4
---
# 以下是 prompt 内容
请审查当前分支的代码变更...
```

这意味着任何人都可以通过写一个 Markdown 文件来创建一个新的 AI 工作流，不需要写任何代码。Skill 本质上是 **prompt-native workflow package**。

**Skill 的调用协议**（来自 SkillTool prompt）：
- 当用户引用 "slash command" 或 "/<something>" 时，它们指的是 skill
- 当 skill 匹配时，这是一个 **BLOCKING REQUIREMENT**：必须先调用 Skill 工具，再生成其他响应
- 不要提及 skill 而不实际调用
- 不要调用已经在运行的 skill
- 如果看到 `<command_name>` 标签，说明 skill 已经加载——直接执行指令

## 12.3 Hook 系统：四种拦截器类型

Hook 支持四种类型，覆盖不同的拦截场景：

- **command** — 执行 shell 命令（如 lint 检查、格式化）
- **prompt** — 向模型注入额外提示词
- **http** — 调用外部 HTTP 服务（如审批系统）
- **agent** — 启动一个子代理来处理

每种 Hook 都支持条件执行（`if` 字段）、超时控制、一次性执行（`once`）和异步执行（`async`）。Hook 的结果可以是 approve（允许继续）或 block（阻止执行）。

Hook 执行引擎（`utils/hooks.ts`，5023 行）支持四个事件点：
- `executePreToolHooks()` — 工具执行前
- `executePostToolHooks()` — 工具执行后
- `executePostToolUseFailureHooks()` — 工具失败后
- `executePostCompactHooks()` — 上下文压缩后

## 12.4 Plugin 的错误处理：26 种可辨识联合

Plugin 系统定义了 26 种错误类型的可辨识联合（discriminated union），覆盖了从"路径不存在"到"Git 认证失败"到"插件市场找不到"的各种异常场景。

这个数字本身就说明了插件系统的复杂度——它不是"加载一个文件"那么简单，而是要处理网络、认证、版本兼容、权限等多维度的问题。

---

# 13. 终端 UI 工程化：Ink 框架下的产品级体验

## 13.1 为什么选择 Ink

Claude Code 使用 Ink（React 的终端渲染框架）构建 UI。这个选择的核心理由是：

- **声明式渲染**：用 React 组件描述 UI 状态，而非手动操作终端转义序列
- **组件化**：消息、输入框、对话框等都是独立组件，可复用和测试
- **状态驱动**：UI 自动响应状态变化，无需手动刷新

## 13.2 虚拟列表优化

消息列表使用 `VirtualMessageList` 实现虚拟滚动——只渲染可见区域的消息，而非全部。这对于长对话（数百条消息）的性能至关重要。

## 13.3 覆盖层系统

`context/overlayContext.tsx` 管理活动覆盖层，区分模态和非模态覆盖层：

- **非模态**：autocomplete、companion、context_menu、inline_edit、keybinding_hints、selection、tooltip、voice_input
- **模态**：其他所有覆盖层

覆盖层关闭时会强制触发完整的差分渲染（`invalidatePrevFrame`），确保 UI 状态一致性。

## 13.4 通知系统

通知系统支持四种优先级（immediate / high / medium / low），支持通知折叠（fold）和失效（invalidates）。`immediate` 优先级的通知会立即显示并将当前通知推入队列。

## 13.5 Vim 模式：完整的状态机实现

`vim/` 目录实现了完整的 Vim 模式，包括：

- Normal / Insert 模式切换
- 移动（motions）、操作符（operators）、文本对象（text objects）
- 计数前缀（如 `3dw`）
- 状态机驱动的输入处理

这不是"支持几个 Vim 快捷键"，而是一个正式的 Vim 子集实现。

## 13.6 Companion 系统：确定性的个性化

`buddy/` 目录实现了一个虚拟伙伴系统。伙伴的外观（species、eye、hat）和属性（stats）基于用户 ID 确定性生成（使用 Mulberry32 PRNG），并有稀有度系统（common 到 legendary）。

这是一个纯粹的产品体验功能，但它说明 Claude Code 团队在"工具"之外也在思考"情感连接"。

---

# 14. 从源码看 Claude Code 的真正护城河

## 14.1 不是一段 prompt，是一整套系统

很多人试图通过提取 Claude Code 的 system prompt 来复制它的能力。但从源码看，prompt 只是冰山一角。真正的护城河是：

1. **Prompt 是动态编排的**，不是静态文本。相同的 prompt 模板在不同的会话条件下会产生不同的系统提示词。
2. **工具调用走治理管道**，不是直接裸调。validation → permission → hook → execution 的四阶段管道确保了安全性和可控性。
3. **错误恢复是策略链**，不是简单重试。max_output_tokens 恢复 → 响应式压缩 → 缺失结果补全，每一步都有明确的触发条件和回退逻辑。
4. **扩展是四维的**，不是单一插件系统。Plugin / Skill / Hook / MCP 覆盖了从轻量到重型的完整扩展光谱。
5. **状态管理是分层的**，不是全局变量。全局状态 / 应用状态 / 上下文缓存三层架构，每层有不同的生命周期和访问模式。

## 14.2 行为稳定性来自制度化约束

Claude Code 的行为稳定性不是来自"模型更好"，而是来自系统提示词中的制度化约束：

- 不要加用户没要求的功能
- 先读代码再改代码
- 方法失败时先诊断再换策略
- 结果要如实汇报

这些约束把 AI 从"自由发挥的语言模型"变成了"受控的工程协作者"。

## 14.3 产品体验来自工程化细节

- 流式输出让用户实时看到 AI 的思考过程
- 虚拟列表确保长对话不卡顿
- 通知系统有优先级和折叠机制
- 快捷键系统支持 70+ 操作和用户自定义
- Vim 模式是完整的状态机实现
- 成本追踪让用户对花费有完整可见性

这些不是"功能点"，而是把 AI 工具从"能用"推向"好用"的工程化细节。

---

# 15. 改进方向与未来演进空间

## 15.1 模块粒度

`utils/` 目录中多个文件超过 100KB（如 `messages.ts` 188KB、`hooks.ts` 155KB），模块粒度较粗。进一步拆分可以提升可维护性和按需加载的效率。

## 15.2 全局状态的可扩展性

`bootstrap/state.ts` 的全局状态使用模块级变量，注释中已标注"DO NOT ADD MORE STATE HERE"。长期来看，需要更结构化的状态管理方案来替代。

## 15.3 LLM 抽象层

当前工具系统与 Anthropic API 紧密耦合。引入 LLM Provider 抽象层可以降低耦合度，为未来支持多模型提供基础。

## 15.4 系统提示词的可维护性

`constants/prompts.ts` 达 53KB，修改和审查成本高。考虑将各 section 拆分为独立文件，通过编排器组装，可以提升可维护性和团队协作效率。

## 15.5 测试基础设施

`QueryDeps` 的依赖注入设计为测试提供了良好基础，建议扩展到更多模块（如工具执行、权限检查），实现更全面的单元测试覆盖。

---

*本报告基于 Claude Code 源码的系统性分析生成，所有结论均以源码为依据。分析时间：2026 年 3 月。*
