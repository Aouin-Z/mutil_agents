# 多智能体协作桌面应用：产品与系统架构方案

> 状态：架构构思稿  
> 更新日期：2026-07-28  
> 参考项目：[Reon-Jin/JYY-Code](https://github.com/Reon-Jin/JYY-Code)  
> 当前基线：优先实现桌面 UI；暂不实现 Web UI 和 CLI

## 1. 执行摘要

本项目建议定位为一个 **UI-first、Local-first 的多智能体协作工作台**，核心面向软件工程、研究、文档和其他可拆分、可审查、可交付的复杂任务。

它不应只是“聊天窗口中同时放置多个 Agent”，而应将一次复杂目标建模为可持久化、可观察、可控制、可恢复的执行过程：

```text
目标输入
  → 计划与任务依赖图
  → 多 Agent 并行执行
  → 独立审查
  → 返工或人工审批
  → 产物汇总
  → 最终交付
```

系统的核心业务对象不是聊天消息，而是：

- `Run`：一次完整的目标执行
- `Task`：执行图中的任务节点
- `Attempt`：任务的一次实际执行尝试
- `Review`：审查结果
- `ApprovalRequest`：人工审批请求
- `Artifact`：代码、文档、图表、测试报告等交付物
- `Event`：执行过程中的不可变事实

当前版本采用桌面端单入口：

- Tauri 2 桌面壳
- React + TypeScript + Vite 桌面界面
- 本地 Runtime Sidecar
- SQLite 持久化
- 本地 Agent 编排和工具执行
- Git worktree 隔离
- 模型 API 与 MCP 扩展

首版不建设服务器，不实现浏览器访问，不实现 CLI，不引入 PostgreSQL、Redis、Temporal 和多租户能力。

## 2. 项目目标与范围

### 2.1 目标用户

第一阶段主要面向：

- 个人开发者
- 独立研究者
- 技术内容与文档工作者
- 需要让多个 AI Agent 协同完成复杂任务的高级用户

### 2.2 需要解决的问题

单 Agent 模式通常存在以下问题：

- 一个上下文同时承担计划、执行和自我审查
- 复杂任务很难可靠拆分和并行
- Agent 在文本中声称完成，但没有可验证状态
- 长时间任务的状态容易随着进程退出而丢失
- 用户难以知道当前正在执行什么、阻塞在哪里
- 代码、测试和文档产物散落在聊天记录中
- 高风险工具调用缺乏统一审批和审计
- 模型成本、返工次数和执行质量不可观察

### 2.3 当前范围

当前版本包括：

- Windows 优先的桌面应用
- 项目和 Run 管理
- 可编辑任务 DAG
- 多 Agent 并行执行
- Planner、Executor、Reviewer、Synthesizer 协作
- 暂停、恢复、取消、重试和人工接管
- 文件、Shell、Git、搜索和 MCP 工具
- Git worktree 隔离
- 权限审批
- SQLite 持久化和崩溃恢复
- Artifact、Diff、测试报告和事件时间线
- Token、成本和耗时统计

当前版本暂不包括：

- Web UI
- CLI
- 公网 API
- 用户注册和登录
- 组织、团队和 RBAC
- 云端 Worker
- 多机任务调度
- PostgreSQL、Redis 和对象存储
- 浏览器部署
- SaaS 计费

这些能力属于后续扩展，不应影响首版核心领域模型。

## 3. 参考项目 JYY-Code 分析

### 3.1 值得继承的设计

JYY-Code 的主要价值不是 Agent 数量，而是将多智能体执行做成闭环：

```text
Plan → Delegate → Execute in parallel → Review → Revise → Synthesize
```

值得保留的设计包括：

- 任务依赖图和并发调度
- Planner、Executor、Reviewer 职责分离
- 子任务绑定独立 Session
- Run、Task、Message 和 Event 的持久化
- Reviewer 拒绝后返回原 Agent 继续返工
- 任务完成门禁
- Git worktree 隔离并行编码任务
- 多模型路由
- MCP 和 Skill 扩展
- 工具权限控制
- TUI 和桌面端共享同一本地后端

相关设计可以从以下文件确认：

- [JYY-Code README](https://github.com/Reon-Jin/JYY-Code#readme)
- [Desktop 设计说明](https://github.com/Reon-Jin/JYY-Code/blob/main/packages/desktop/README.md)
- [根目录 package.json](https://github.com/Reon-Jin/JYY-Code/blob/main/package.json)
- [桌面 App package.json](https://github.com/Reon-Jin/JYY-Code/blob/main/packages/app/package.json)

### 3.2 不建议直接照搬的部分

本项目不应简单复制以下倾向：

- 核心演进路径偏 CLI/TUI-first
- Simple、Complex、Visual 等固定角色路由不够通用
- SQLite 结构主要面向本地单用户
- 产品仍较依赖 Session 和聊天记录
- 工作流版本、人类审批、成本预算和回放评测尚未成为完整的一等对象
- 团队协作、远程 Worker 和多租户不是当前架构的主要目标

### 3.3 推荐实施路径

| 方案 | 优点 | 主要问题 | 适用情况 |
|---|---|---|---|
| 直接 Fork JYY-Code | 快速获得 Agent、工具、TUI 和数据库能力 | 会继承现有领域耦合和 TUI 路径 | 目标就是快速制作本地编码 Agent |
| 全新模块化单体 | 可以重新设计 UI、领域模型和协作机制 | 初期工作量比 Fork 大 | 推荐，适合长期产品 |
| 云端微服务 | 支持团队、弹性 Worker 和远程执行 | 基础设施和调试复杂 | 产品验证后再采用 |

当前建议是：

> 参考 JYY-Code 的执行闭环，但重新建立 UI-first 的领域模型和模块边界，以模块化单体完成 MVP。

## 4. 产品设计原则

### 4.1 Run 是业务对象，聊天只是输入方式

用户可以通过聊天提出目标，但系统不应通过解析聊天文本推断真实状态。

Run、Task、Attempt、Review、Approval 和 Artifact 必须有独立、结构化、可查询的状态。

### 4.2 Agent 是执行者，不是事实来源

Agent 在输出中写“任务已经完成”，不能直接改变 Task 状态。

只有当：

- 预期 Artifact 已生成
- 验收条件已检查
- Reviewer 已接受
- 必要的人工审批已通过

任务才能进入终态。

### 4.3 Artifact 优先于 Transcript

最终交付应围绕 Artifact 展示，而不是要求用户翻阅长聊天记录。

Artifact 可以是：

- 代码 Patch
- Git Diff
- 文档
- 图表
- PDF
- 测试结果
- 构建产物
- 调研报告
- 决策记录

### 4.4 状态必须可恢复

应用退出、崩溃或机器重启后：

- 已完成的工具写操作不能重复执行
- 已接受的任务不能重新进入运行
- 正在执行的 Attempt 应识别为中断并进入恢复流程
- Run 的进度和 Artifact 必须能够重新加载

### 4.5 默认最小权限

Agent 应只获得当前 Task 所需的工具和目录权限。

读取、写入、Shell、网络、Secrets 和外部系统操作应分级控制。

## 5. 功能规划

### 5.1 P0：桌面 MVP

- 本地项目管理
- Run 创建、暂停、恢复、取消
- Planner 生成可编辑任务 DAG
- Task 依赖校验
- 多 Agent 并行执行
- 子任务独立上下文
- Reviewer 审查和自动返工
- 最终结果汇总
- SQLite 持久化
- 崩溃恢复
- 文件、Shell、Git 和搜索工具
- Git worktree 隔离
- 工具调用权限审批
- 实时事件流
- Artifact 和代码 Diff
- 测试报告
- Token、成本和耗时统计
- 模型提供商配置
- MCP 服务连接

### 5.2 P1：增强版本

- 可视化 Workflow Studio
- 工作流模板和版本管理
- 人工审批节点
- Agent 重分配和人工接管
- 评论、决策记录和任务批注
- 基于能力、风险和成本的模型路由
- 项目知识库
- 分层记忆管理
- Run 回放
- Fake LLM 和确定性测试
- Prompt、Agent 和 Workflow 评测
- 预算超限自动暂停
- MCP 和 Skill 管理中心
- 自动更新

### 5.3 P2：团队和云端版本

- Web UI 和 CLI
- 多用户和组织
- RBAC
- PostgreSQL
- 云端容器 Worker
- 远程执行节点
- 对象存储
- Webhook 和定时触发
- 集中 Secrets 管理
- API 和 SDK
- Workflow/Agent 模板市场
- 用量配额和计费
- Debate、Consensus、Map-Reduce 等协作策略插件

## 6. 桌面 UI 信息架构

### 6.1 主工作台：Run Cockpit

推荐采用五区布局：

```text
┌──────────────────────────────────────────────────────────────┐
│ 项目 / Run       状态      预算/成本      暂停 取消 重新运行 │
├────────────┬──────────────────────────────┬──────────────────┤
│ Runs       │ 计划 DAG / 对话 / 事件时间线 │ Task Inspector   │
│ Tasks      │                              │ Agent / Context  │
│ Agents     │                              │ Approval         │
│            │                              │ Artifacts        │
├────────────┴──────────────────────────────┴──────────────────┤
│ Terminal / Diff / Tests / Logs / Token Trace                │
└──────────────────────────────────────────────────────────────┘
```

### 6.2 主要交互

- 点击 DAG 节点查看 Agent、输入上下文、工具调用、Artifact 和审查意见
- 暂停或恢复整个 Run
- 取消或重试单个 Task
- 修改尚未执行的任务依赖
- 重新分配 Agent 或模型
- 人工接管 Task
- 在 Diff 或 Artifact 上查看 Reviewer 的具体问题
- 在 Approval Inbox 中处理高风险操作
- 在底部抽屉查看终端、测试、日志和模型 Trace

### 6.3 页面规划

- **Home**：项目、最近 Run、失败任务和成本概览
- **Run Cockpit**：任务图、执行状态、对话、事件和 Artifact
- **Workflow Studio**：后续提供可视化编排
- **Agent Studio**：角色、提示词、模型、工具和权限
- **Artifacts**：代码 Diff、文档、报告和测试结果
- **Memory**：记忆搜索、来源、编辑、删除和过期策略
- **Connections**：模型提供商和 MCP
- **Observability**：耗时、Token、成本、成功率和返工率
- **Evaluations**：后续提供 Run 回放和版本对比
- **Settings**：权限、并发、预算、通知和沙箱

## 7. UI-first 领域模型

### 7.1 UI-first 不是什么

UI-first 不代表：

- 先画界面再考虑后端
- UI 可以决定业务状态
- 为了界面方便而复制数据库状态
- 让 React 组件直接访问 SQLite

### 7.2 UI-first 的真实含义

UI-first 表示：

> 先明确用户需要看到什么、判断什么、控制什么，再让领域模型提供可靠的状态、命令和事件。

例如任务卡需要展示：

```text
任务：实现登录模块
状态：等待审查
执行 Agent：Coder
执行次数：2
耗时：3m 21s
成本：$0.42
阻塞原因：无
产物：5 个文件、1 个测试报告
审查结果：发现 2 个问题
可执行操作：批准 / 返工 / 取消 / 人工接管
```

因此领域模型必须正式提供：

- `Task.status`
- `Task.assignedAgentInstanceID`
- `Attempt.startedAt`
- `Attempt.finishedAt`
- `Attempt.cost`
- `Task.blockedReason`
- `Artifact[]`
- `Review[]`
- `ApprovalRequest[]`

这些字段不是 UI 从聊天文本中猜测出来的，而是后端的权威状态。

### 7.3 暂停 Run 的示例

```text
用户点击暂停
  → UI 发送 PauseRun Command
  → Application 校验当前状态
  → Orchestrator 写入 RunPaused Event
  → Scheduler 停止派发新任务
  → SQLite 持久化
  → UI 收到事件并刷新
```

暂停不是让按钮变灰，也不是给 Agent 发送一句“请暂停”。

## 8. 模块边界

模块边界决定：

- 谁拥有状态
- 谁能够修改状态
- 其他模块如何访问它
- 哪些依赖方向被禁止

| 模块 | 负责 | 不负责 |
|---|---|---|
| Desktop UI | 展示、交互、本地通知 | 不直接访问 SQLite 或模型 |
| Application | 接收命令、校验用例、组织事务 | 不执行模型推理 |
| Orchestrator | Run/Task 状态机、依赖、调度和恢复 | 不实现模型 SDK |
| Agent Runtime | 单次 Attempt、上下文和工具循环 | 不决定全局任务完成 |
| Model Gateway | 模型适配、路由、用量和降级 | 不修改 Task |
| Tool Gateway | 工具注册、参数、权限和审计 | 不绕过审批 |
| Sandbox | Worktree、进程和文件隔离 | 不处理 UI |
| Persistence | SQLite、Repository 和事务 | 不包含业务规则 |
| Artifact | Diff、文档、报告和产物版本 | 不把聊天文本直接当产物 |
| Contracts | Command、Event、DTO 和 Schema | 不包含具体实现 |

推荐依赖方向：

```text
Desktop UI
  → Contracts
  → Application
  → Orchestrator
  → Domain

Model / Tool / SQLite / Sandbox
通过接口从外部接入
```

必须遵守的规则：

- React 组件不能直接访问 SQLite
- Orchestrator 不能直接调用 OpenAI、Anthropic 等 SDK
- Agent 不能直接将 Task 标记为完成
- Tool Gateway 不能绕过权限模块
- SQLite Row 类型不能直接成为 UI DTO
- 领域模块不依赖 Tauri、React、Fastify 或 Drizzle
- 模型和工具实现依赖领域端口，而不是领域依赖具体实现

## 9. 总体系统架构

```mermaid
flowchart LR
    UI["Tauri Desktop<br/>React UI"] -->|Authenticated localhost API| API["Local Runtime Sidecar"]
    API --> APP["Application Layer"]
    APP --> ORC["Orchestrator<br/>状态机与 DAG 调度"]
    ORC --> STORE["Run Store<br/>SQLite"]
    ORC --> EVENTS["Event Log 与状态投影"]
    EVENTS --> UI

    ORC --> WORKER["Agent Worker Pool"]
    WORKER --> MODEL["Model Gateway"]
    WORKER --> TOOLS["Tool Gateway"]
    WORKER --> MEMORY["Memory"]
    WORKER --> ARTIFACT["Artifact"]

    TOOLS --> MCP["MCP Servers"]
    TOOLS --> SANDBOX["Worktree / Process Sandbox"]
    WORKER --> REVIEW["Reviewer"]
    REVIEW --> ORC
    UI --> APPROVAL["Human Approval"]
    APPROVAL --> APP
```

### 9.1 Desktop

负责：

- React UI
- 窗口和托盘
- 文件选择器
- 系统通知
- Sidecar 生命周期
- 自动更新
- OS Keychain 接入

不负责 Agent 编排和业务持久化。

### 9.2 Local Runtime Sidecar

负责：

- 本地 API
- SSE 事件推送
- WebSocket 终端
- Orchestrator 启动和恢复
- SQLite 生命周期
- Agent Worker
- 工具和模型接入

安全要求：

- 只绑定 `127.0.0.1`
- 使用随机空闲端口
- 每次启动生成高强度随机 Token
- Token 不持久化
- 限制允许的 Origin
- Tauri 退出时终止所属 Sidecar
- Sidecar 崩溃时提供受控重启

### 9.3 Orchestrator

负责：

- 计划验证
- DAG 环检测
- 任务依赖判断
- 并发控制
- Task Lease
- 重试和超时
- 暂停、恢复和取消
- Review 和 Revision
- 成本与时间预算
- Run 最终汇总门禁

### 9.4 Agent Runtime

负责：

- 构建单个 Attempt 的上下文
- 调用模型
- 执行工具循环
- 处理上下文压缩
- 输出结构化结果
- 提交 Artifact

Agent Runtime 不拥有 Run 状态机。

### 9.5 Model Gateway

负责：

- OpenAI、Anthropic、Gemini、OpenRouter 等适配
- 输入和输出格式归一化
- Streaming
- 模型能力标记
- Token 和成本统计
- 超时、重试和降级
- 按能力、风险和预算路由

业务层不直接依赖具体模型 SDK。

### 9.6 Tool Gateway

负责：

- 内置工具注册
- MCP 工具接入
- 参数 Schema 校验
- 权限检查
- 调用审计
- 输出大小限制
- 敏感字段脱敏

MCP 适合作为外部工具扩展协议，其 Host、Client、Server 结构以及 Tool、Resource、Prompt 等原语可参考 [MCP 官方架构说明](https://modelcontextprotocol.io/docs/learn/architecture)。

## 10. 核心执行流程

### 10.1 Run 创建

```text
用户提交目标
  → 创建 Run
  → Planner 生成计划
  → 校验任务、依赖、预算和验收条件
  → 用户确认或自动批准计划
  → 任务进入调度
```

### 10.2 Task 执行

```text
Task 依赖满足
  → Task 进入 ready
  → Scheduler 创建 Lease
  → 创建 Attempt
  → Agent Runtime 执行
  → 提交结构化结果和 Artifact
  → Task 进入 reviewing
```

### 10.3 Review 和返工

```text
Reviewer 检查验收条件
  ├─ 接受 → Task accepted
  ├─ 拒绝 → revision_requested → 原 Agent 继续返工
  └─ 无法判断 → waiting_user
```

### 10.4 最终汇总

只有当所有必要 Task 进入终态，Orchestrator 才能进入 `synthesizing`。

Synthesizer 只能使用：

- 已接受的 Artifact
- 已确认的事实
- 已完成 Task 的结构化摘要

不能将失败或未审查的中间结果直接作为最终交付。

## 11. 状态机

### 11.1 Run 状态

```text
draft
  → planning
  → awaiting_approval
  → executing
  ↔ reviewing
  ↔ revising
  → synthesizing
  → completed

旁路状态：
paused / waiting_user / failed / cancelled
```

### 11.2 Task 状态

```text
pending
  → ready
  → leased
  → running
  → reviewing
  → accepted

reviewing
  → revision_requested
  → ready 或 running

旁路状态：
blocked / waiting_user / failed / cancelled / skipped
```

### 11.3 关键约束

1. Agent 的自然语言声明不能直接改变 Task 状态。
2. Task 只有通过验收才能进入 `accepted`。
3. 每个写操作必须关联 Run、Task、Attempt 和 ToolCall。
4. 已成功且具有幂等键的工具操作不能重复提交。
5. 已接受 Artifact 应保持不可变，通过新版本修改。
6. Run 完成必须通过 Orchestrator 门禁。

## 12. 核心领域模型

### 12.1 主要实体

- `Project`
- `Session`
- `Run`
- `WorkflowDefinition`
- `WorkflowRevision`
- `Task`
- `TaskDependency`
- `AgentProfile`
- `AgentInstance`
- `Attempt`
- `Review`
- `ApprovalRequest`
- `Artifact`
- `ToolCall`
- `Event`
- `MemoryEntry`
- `ModelUsage`

### 12.2 AgentProfile 与 AgentInstance

`AgentProfile` 是版本化模板，包括：

- 角色
- 系统提示词
- 默认模型策略
- 技能
- 工具
- 权限策略
- 上下文策略

`AgentInstance` 是某次 Run 中冻结后的配置快照。

这样可以避免用户在运行过程中修改 AgentProfile，导致历史 Task 的执行配置漂移。

### 12.3 Attempt

Task 与 Attempt 必须分离：

- 一个 Task 可以有多次 Attempt
- 每次 Attempt 有独立模型、上下文、成本、开始时间和结束时间
- Reviewer 拒绝后可以创建新 Attempt
- 崩溃恢复时可以识别中断 Attempt

### 12.4 Artifact

Artifact 建议包含：

- ID
- 类型
- 内容地址或文件路径
- 内容哈希
- MIME 类型
- 版本
- Run ID
- Task ID
- Attempt ID
- 创建 Agent
- 创建时间
- 元数据
- 审查状态

### 12.5 Event

建议保存追加式 Event：

- `RunCreated`
- `PlanProduced`
- `PlanApproved`
- `TaskReady`
- `TaskLeased`
- `AttemptStarted`
- `ModelRequestStarted`
- `ToolApprovalRequested`
- `ToolExecuted`
- `ArtifactCreated`
- `ReviewCompleted`
- `RevisionRequested`
- `TaskAccepted`
- `RunPaused`
- `RunResumed`
- `RunSynthesized`
- `RunCompleted`

UI 查询优化使用状态投影表，不直接扫描全部 Event。

## 13. Memory 设计

Memory 分为：

- **Working Memory**：当前 Task 和 Attempt 的短期上下文
- **Episodic Memory**：历史 Run、失败和经验
- **Semantic Memory**：项目规范、用户偏好和稳定事实

作用域包括：

- Task
- Run
- Project
- User
- Organization（未来）

每条长期 Memory 应包含：

- 来源
- 可信度
- 创建时间
- 最近使用时间
- 重要性
- 关键词
- 有效期
- 敏感级别
- 是否允许注入子 Agent

子 Agent 默认不能直接写入长期 Memory，只能提交 Memory Proposal，由主 Agent 或策略模块确认。

## 14. 权限与安全

### 14.1 权限级别

- 只读文件
- 写入文件
- 执行 Shell
- 访问网络
- 使用 Secrets
- 调用外部系统
- 删除或覆盖
- 创建 Git Commit
- 推送远程仓库

### 14.2 审批策略

每个工具和 Agent 可以配置：

- Allow
- Ask
- Deny

审批请求应展示：

- 哪个 Agent 发起
- 所属 Run 和 Task
- 操作内容
- 目标路径或外部系统
- 风险级别
- 参数摘要
- 允许一次或本 Session 允许

### 14.3 Secrets

- API Key 存储在 Windows Credential Manager 或 macOS Keychain
- 不写入 SQLite 明文字段
- 不写入日志
- 不提交 Git
- `.env.example` 只能包含脱敏占位符
- ToolCall 日志对 Header、Token 和密码进行脱敏

### 14.4 Prompt Injection 防护

- 外部网页、邮件和文件内容标记为不可信输入
- 不可信内容不能改变工具权限
- Agent 不能根据外部文本自行提升权限
- 高风险写操作必须经过策略或人工批准
- 工具结果和系统指令使用不同上下文边界

## 15. 技术选型

| 层 | 推荐方案 |
|---|---|
| Monorepo | pnpm + Turborepo |
| 桌面 UI | React + TypeScript + Vite |
| 路由 | TanStack Router |
| 服务端状态 | TanStack Query |
| DAG | React Flow |
| 编辑器和 Diff | Monaco Editor |
| Terminal | xterm.js |
| Desktop Shell | Tauri 2 |
| Local Runtime | Node.js TypeScript Sidecar |
| 本地 API | Fastify + OpenAPI |
| 本地数据库 | SQLite + Drizzle |
| 实时事件 | SSE |
| 交互式终端 | WebSocket |
| 测试 | Vitest + Playwright + Fake LLM |
| 可观测性 | OpenTelemetry |
| 外部工具协议 | MCP |
| 本地隔离 | Git worktree + 进程权限 |

### 15.1 为什么使用 Tauri Sidecar

Tauri 可以将外部二进制打包到桌面应用中。Local Runtime 可以作为自包含 Node Sidecar 分发，使最终用户不需要安装 Node.js。

相关说明：

- [Tauri：Embedding External Binaries](https://v2.tauri.app/develop/sidecar/)
- [Tauri：Node.js as a sidecar](https://v2.tauri.app/learn/sidecar-nodejs/)

### 15.2 为什么 MVP 不使用 Temporal

本地单机版本可以使用 SQLite 事务、任务 Lease、幂等键和追加式 Event 实现可恢复执行。

Temporal 更适合后续场景：

- 跨机器执行
- 长时间暂停
- 云端 Worker
- 多服务故障恢复
- 数天或数月的工作流

其 Durable Execution 和 Event History 机制可参考 [Temporal 官方说明](https://docs.temporal.io/temporal)。

### 15.3 OpenTelemetry 注意事项

可以使用 OpenTelemetry 记录：

- Run Trace
- Task Span
- Attempt Span
- Model Call
- Tool Call
- Token
- 成本
- 延迟
- 错误

GenAI 语义约定仍在演进，因此数据库不应直接绑定实验字段，应通过内部 Telemetry Model 适配。参考 [OpenTelemetry GenAI 说明](https://opentelemetry.io/docs/specs/semconv/gen-ai/)。

## 16. 部署与运行环境

### 16.1 当前部署形态

当前版本部署指的是分发桌面安装包，而不是部署服务器：

```text
用户电脑
├─ Tauri Desktop
├─ Local Runtime Sidecar
├─ SQLite
├─ 本地 Artifact
├─ 项目工作目录
└─ 模型 API / 本地模型服务
```

### 16.2 Windows 开发环境

首版建议以 Windows 11 x64 为主开发环境：

| 项目 | 推荐 |
|---|---|
| 操作系统 | Windows 11 x64 |
| CPU | 4 核以上，推荐 8 核 |
| 内存 | 最低 8 GB，推荐 16 GB |
| Node.js | Node.js 24 LTS |
| 包管理器 | pnpm + Corepack |
| Rust | stable MSVC |
| C++ 工具 | Visual Studio Build Tools |
| Windows SDK | 安装 |
| WebView | Edge WebView2 |
| Git | 安装 |
| Docker Desktop | 可选 |

截至 2026-07-28，Node.js 24 处于 LTS。生产项目应使用 Active LTS 或 Maintenance LTS，状态可从 [Node.js 官方版本页面](https://nodejs.org/en/about/previous-releases)核对。

Windows 开发 Tauri 需要：

- Microsoft C++ Build Tools
- Desktop development with C++
- Rust MSVC 工具链
- Microsoft Edge WebView2

参考 [Tauri 官方前置环境](https://v2.tauri.app/start/prerequisites/)。

### 16.3 最终用户环境

最终用户需要：

- Windows 10/11 x64
- WebView2 Runtime
- 至少 8 GB 内存
- 可用网络或本地模型服务
- 模型提供商 API Key
- 使用编码功能时安装 Git
- 项目自身要求的语言工具链

最终用户不需要安装：

- Node.js
- pnpm
- Rust
- Visual Studio
- SQLite

需要注意：应用本身可以不依赖用户的 Node，但 Agent 操作具体项目时，仍可能需要项目对应的开发环境。

例如：

- 运行 `npm test` 需要项目 Node 环境
- 运行 Python 测试需要 Python
- 编译 Rust 项目需要 Cargo
- 运行容器任务需要 Docker

应用应提供 Environment Check：

```text
✓ Git 可用
✓ Node.js 满足项目要求
✗ Python 未安装
✓ Docker 可用
✗ Java 未检测到
```

### 16.4 Windows 发布产物

MVP 建议生成：

- NSIS 安装包
- Portable ZIP
- 主程序 EXE
- Runtime Sidecar EXE
- SHA-256 校验文件
- 自动更新清单

首版优先 NSIS，暂缓 MSI，可以减少 WiX、VBSCRIPT 和企业安装相关复杂度。Tauri 分发能力可参考 [Tauri Distribute](https://v2.tauri.app/distribute/)。

正式分发前需要：

- Windows 代码签名证书
- 对主程序、Sidecar 和安装包签名
- 干净 Windows 10/11 虚拟机测试
- 验证安装、升级、卸载和自动更新
- 验证应用退出后 Sidecar 不残留

### 16.5 macOS 后续环境

后续支持 macOS 时需要：

- macOS 构建机器
- Xcode Command Line Tools
- Rust 对应 target
- Apple Developer ID
- 代码签名
- Notarization

macOS 产物应在 macOS CI 或构建机上生成，不应将跨平台构建作为首版目标。

### 16.6 未来服务器环境

只有需要以下功能时才增加服务器：

- 多人共享 Run
- 浏览器访问
- 远程 Agent
- 云端容器
- 跨设备同步
- 集中 Secrets
- 定时任务和 Webhook

届时建议增加：

- Linux x64 服务
- PostgreSQL
- 对象存储
- 远程 Worker
- 容器沙箱
- 可选 Redis
- 可选 Temporal

## 17. 本地数据存储

### 17.1 数据分类

| 数据 | 推荐存储 |
|---|---|
| Run、Task、Attempt、Event | SQLite |
| 小型 Artifact 元数据 | SQLite |
| 大型 Artifact | 应用数据目录 |
| 项目代码 | 用户选择的工作目录 |
| 临时 Worktree | 应用管理的工作区目录 |
| API Key | OS Keychain |
| 日志 | 应用日志目录 |
| 缓存 | 应用缓存目录 |

### 17.2 Windows 路径建议

```text
%LOCALAPPDATA%/<AppName>/
├─ data/
│  ├─ app.db
│  ├─ app.db-wal
│  └─ app.db-shm
├─ artifacts/
├─ worktrees/
├─ logs/
├─ cache/
└─ runtime/
```

这些运行数据不应存放在源码仓库中。

## 18. 推荐项目目录结构

```text
multi-agent-desktop/
├─ apps/
│  ├─ desktop/
│  │  ├─ src/                    # React 桌面 UI
│  │  └─ src-tauri/              # Rust 壳、Sidecar 和系统能力
│  └─ runtime/
│     └─ src/                    # 本地 API、SSE 和启动入口
├─ packages/
│  ├─ domain/                    # Run、Task、Attempt、Artifact
│  ├─ application/               # 用例和 Command Handler
│  ├─ orchestration/             # DAG、状态机、调度和恢复
│  ├─ agent-runtime/             # Agent 执行循环
│  ├─ model-gateway/             # 模型适配与路由
│  ├─ tool-gateway/              # 内置工具和 MCP
│  ├─ sandbox/                   # Worktree 和进程隔离
│  ├─ persistence/               # SQLite、迁移和 Repository
│  ├─ contracts/                 # API、Command 和 Event Schema
│  └─ observability/             # 日志、Trace、Token 和 Cost
├─ migrations/                   # SQLite 迁移
├─ e2e/                          # 桌面端端到端测试
├─ docs/
│  ├─ product/
│  ├─ architecture/
│  └─ adr/
├─ scripts/                      # 构建和打包入口
├─ .env.example                  # 脱敏配置示例
├─ package.json
├─ pnpm-workspace.yaml
└─ turbo.json
```

### 18.1 放置规则

- `domain` 不依赖框架、数据库和模型 SDK
- `application` 组织业务用例，不执行具体工具
- `orchestration` 只负责状态机、DAG 和调度
- `agent-runtime` 执行单个 Attempt
- `model-gateway` 和 `tool-gateway` 实现领域端口
- `desktop` 不直接访问 SQLite
- `runtime` 是 Composition Root，负责装配实现
- 数据库迁移统一放在 `migrations`
- 生成产物放在 `dist`、`build` 或 `coverage` 并加入 `.gitignore`
- 本地数据库、日志、缓存和 Artifact 不进入 Git
- Secrets 不进入源码，仓库只提供 `.env.example`

### 18.2 当前项目的迁移影响

当前工作区为空，因此不存在已有代码迁移。

后续初始化时应直接按该目录创建，避免先搭建临时单包项目再进行无意义重构。

## 19. MVP 实施顺序

### 阶段 1：领域与持久化

- 定义 Run、Task、Attempt、Artifact 和 Event
- 实现 SQLite Schema 和迁移
- 实现 Run/Task 状态机
- 实现 DAG 校验
- 实现状态投影

验证：

- 状态转换非法时会被拒绝
- DAG 环能够被检测
- 应用重启后状态可恢复

### 阶段 2：单 Agent Runtime

- 模型 Gateway
- Streaming
- 上下文构建
- 文件和 Shell 工具
- 权限审批
- ToolCall 审计

验证：

- Agent 可以完成一个带工具调用的 Task
- 未批准的写操作无法执行
- 模型和工具用量可记录

### 阶段 3：多 Agent 闭环

- Planner
- 并行调度
- Reviewer
- Revision
- Synthesizer
- 并发和预算

验证：

- 依赖任务按顺序执行
- 无依赖任务可以并行
- Reviewer 拒绝后能够返工
- 未完成 Task 会阻止 Run 完成

### 阶段 4：Run Cockpit UI

- Project 和 Run 列表
- DAG
- Task Inspector
- Artifact
- Diff
- Approval Inbox
- Terminal 和日志抽屉

验证：

- UI 不需要解析自然语言判断任务状态
- 所有关键状态都有明确用户操作
- 刷新或重启后 UI 与 SQLite 一致

### 阶段 5：隔离与恢复

- Git worktree
- Task Lease
- 幂等键
- Sidecar 崩溃恢复
- 应用退出清理

验证：

- 并行任务不会互相覆盖代码
- Sidecar 被杀后不会重复已提交写操作
- 应用退出后不残留所属进程

### 阶段 6：发布

- Windows NSIS
- Portable
- 签名
- 自动更新
- 干净虚拟机测试

## 20. MVP 验收标准

- 进程被杀后可以恢复 Run
- 已成功提交的写操作不会重复执行
- 依赖未完成时下游 Task 不会启动
- Reviewer 拒绝后原 Agent 能保留必要上下文继续返工
- 未批准的 Shell、网络和文件写入无法执行
- 每个最终 Artifact 都能追溯到 Run、Task、Attempt、模型和 ToolCall
- 用户能暂停、取消、重试、重新分配和人工接管
- 达到成本或 Token 预算时系统能够安全暂停
- UI、SQLite 和实际执行状态一致
- 应用退出后 Sidecar 被正确终止
- 最终用户不需要安装 Node.js、pnpm、Rust 或 Visual Studio

## 21. 主要风险

### 21.1 状态和聊天混淆

风险：从模型消息推断任务完成。

对策：所有状态只能由 Orchestrator 命令和事件改变。

### 21.2 并行任务修改冲突

风险：多个 Agent 同时修改同一工作目录。

对策：独立 worktree、明确文件所有权、合并前审查。

### 21.3 工具重复执行

风险：重试或崩溃恢复导致重复写入。

对策：Task Lease、幂等键、ToolCall 状态和事务。

### 21.4 Sidecar 本地安全

风险：本地端口被其他进程调用。

对策：回环地址、随机端口、一次性 Token、Origin 限制和进程所有权。

### 21.5 模型供应商差异

风险：Streaming、Tool Call、Reasoning 和 Token 统计不一致。

对策：Model Gateway 归一化，保留 Provider 原始元数据。

### 21.6 上下文膨胀

风险：多 Agent 长时间执行导致上下文和成本失控。

对策：Task 级上下文、结构化摘要、Artifact 引用、预算和压缩策略。

### 21.7 过早平台化

风险：MVP 阶段引入微服务、云端 Worker 和复杂工作流引擎。

对策：首版坚持桌面模块化单体，只为未来保留端口和 Contracts。

## 22. 当前推荐结论

第一版应聚焦：

> Windows x64、Tauri 桌面端、React UI、本地 Runtime Sidecar、SQLite、多智能体 DAG、Reviewer 返工闭环、Git worktree、工具权限和 Artifact 交付。

当前不需要：

- Web UI
- CLI
- 自建服务器
- PostgreSQL
- Redis
- Temporal
- 多租户
- 云端 Worker

最重要的架构原则是：

> 聊天只是输入方式，Run 才是业务对象；Agent 只是执行者，Artifact 和可验证状态才是结果。

## 23. 参考资料

- [JYY-Code](https://github.com/Reon-Jin/JYY-Code)
- [JYY-Code Desktop README](https://github.com/Reon-Jin/JYY-Code/blob/main/packages/desktop/README.md)
- [Tauri Prerequisites](https://v2.tauri.app/start/prerequisites/)
- [Tauri Embedding External Binaries](https://v2.tauri.app/develop/sidecar/)
- [Tauri Node.js as a Sidecar](https://v2.tauri.app/learn/sidecar-nodejs/)
- [Tauri Distribute](https://v2.tauri.app/distribute/)
- [Node.js Releases](https://nodejs.org/en/about/previous-releases)
- [Model Context Protocol Architecture](https://modelcontextprotocol.io/docs/learn/architecture)
- [Temporal Durable Execution](https://docs.temporal.io/temporal)
- [OpenTelemetry GenAI Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
