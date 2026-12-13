# 深入理解 AI Agent 的三大核心机制：Agent Loop、Agent Runtime 与 Agent Harness

**副标题：从执行循环、运行时环境到治理控制，全面拆解 Agent 的底层架构**

## 引言：Agent 不只是一个能够调用工具的大模型

过去，我们使用大语言模型（LLM），通常采用一种简单的交互模式：用户输入问题，模型生成答案。这种模式本质上是一次输入、一次推理、一次输出。

但当 AI 开始承担真正的工作任务时，简单的问答模式就不够用了。

例如，让 AI 完成一家公司的产品调研，它需要理解任务目标、制定调研计划、搜索互联网、访问企业官网、读取产品文档、分析竞品、整理数据，最后生成一份完整的调研报告。

这不是一次模型调用就能完成的事情，而是一个包含多轮推理、工具执行、状态维护和结果验证的持续过程。

因此，一个真正可用的 Agent 系统，除了需要大模型，还需要一套完整的工程执行机制。

在 Agent 系统的技术架构中，有三个非常重要的概念：

- **Agent Loop：** 解决 Agent 如何持续思考、行动、观察和决策的问题。
- **Agent Runtime：** 解决 Agent 在哪里运行、如何运行，以及如何管理执行资源的问题。
- **Agent Harness：** 解决 Agent 如何受到约束、如何保障安全，以及如何实现可靠执行和治理的问题。

这三个概念构成了理解现代 Agent 工程体系的重要基础。

本文将从概念、核心组件、运行机制、架构关系和企业应用五个角度，逐步拆解它们的工作原理。

# 一、Agent Loop：Agent 的执行循环机制

## 1.1 什么是 Agent Loop？

Agent Loop，也称为 Agent Execution Loop，是 Agent 的核心执行循环。

它的作用是驱动 Agent 不断完成以下过程：

**理解任务 → 制定计划 → 调用工具 → 获取结果 → 分析反馈 → 决定下一步行动。**

与传统 LLM 一次性生成答案不同，Agent Loop 允许模型根据每一次行动的结果，动态调整下一步决策。

例如，用户要求：

「帮我研究一下某家公司的产品，分析其产品功能、目标客户、商业模式和竞争对手，并生成一份调研报告。」

Agent 不会直接生成一份看起来完整的报告，而是需要持续执行：

1. 理解用户的调研目标。
2. 判断需要收集哪些信息。
3. 决定先访问公司官网。
4. 调用 Web Search 搜索公司资料。
5. 获取搜索结果并分析。
6. 发现产品功能信息不足，再次调用搜索工具。
7. 整理信息并分析商业模式。
8. 判断信息是否足以支持结论。
9. 如果仍然缺少信息，继续执行调研。
10. 最终生成报告并结束任务。

这个不断循环、根据反馈调整行为的过程，就是 Agent Loop。

## 1.2 Agent Loop 的基本工作流程

一个典型的 Agent Loop 可以抽象为五个阶段：

- **Think：** 模型理解当前任务和已有上下文。
- **Act：** 模型决定执行某项操作，例如调用工具。
- **Observe：** 系统获取工具执行结果。
- **Evaluate：** 判断结果是否满足当前目标。
- **Continue / Finish：** 决定继续执行、调整计划、请求人工介入或结束任务。

其基本流程如下：

```
flowchart TD
    A([用户输入任务]) --> B[构建上下文 Context]
    B --> C[LLM 推理与决策 Think]
    C --> D{是否需要执行操作?}
    D -->|需要| E[生成 Action / Tool Call]
    E --> F[执行工具 Tool Executor]
    F --> G[获取执行结果 Observation]
    G --> H[分析结果 Evaluate]
    H --> I{任务是否完成?}
    I -->|否| J[更新状态与调整计划]
    J --> C
    I -->|是| K[生成最终结果]
    D -->|不需要| K
    K --> L([结束 Loop])
```

这里有一个重要特点：

**Agent Loop 并不是固定执行一次 Think、Act、Observe，而是可以根据任务复杂程度重复多次。**

有些简单任务只需要一次模型调用，有些任务可能需要几十次工具调用，甚至需要多个 Agent 协同工作。

因此，Agent Loop 必须具备循环次数限制、超时控制、异常处理和终止判断等机制，避免 Agent 陷入无限循环。

## 1.3 Agent Loop 的核心组件

Agent Loop 通常包含以下组件：

| 组件                | 核心职责   | 工作内容                          |
| ------------------- | ---------- | --------------------------------- |
| Model / Reasoning   | 模型推理   | 理解任务、分析上下文、生成决策    |
| Context Builder     | 上下文构建 | 组织历史消息、任务状态和工具信息  |
| Planner             | 任务规划   | 将复杂目标拆解为多个子任务        |
| Action Generator    | 行动生成   | 生成工具调用或其他执行指令        |
| Tool Executor       | 工具执行   | 调用 API、MCP、浏览器、代码工具等 |
| Observation Handler | 结果观察   | 收集工具结果、错误和执行反馈      |
| State Manager       | 状态管理   | 维护当前步骤、执行状态和中间结果  |
| Evaluator           | 结果评估   | 判断当前结果是否满足目标          |
| Stop Controller     | 终止控制   | 判断继续、结束、暂停或升级处理    |
| Retry Handler       | 重试处理   | 对可恢复错误进行重试或重新规划    |

这些组件不一定都需要独立部署。实际开发中，Planner、Evaluator 等能力也可能由模型、规则引擎或工作流共同实现。

## 1.4 Agent Loop 如何驱动工具调用？

工具调用是 Agent Loop 最重要的执行能力之一。

例如，模型决定搜索一家公司的产品信息，它可能输出一个结构化工具调用请求：

```
{
  "tool": "web_search",
  "arguments": {
    "query": "某公司产品介绍"
  }
}
```

需要注意：模型本身通常只是生成工具调用请求，并不意味着它已经真正执行了搜索。

完整过程是：

1. LLM 生成 Tool Call。
2. Runtime 接收工具调用请求。
3. Harness 对工具和参数进行权限及策略检查。
4. Tool Executor 执行实际操作。
5. 工具返回执行结果。
6. Runtime 将结果转换成模型可理解的 Observation。
7. Agent Loop 将 Observation 重新交给模型。
8. 模型根据结果决定下一步行动。

这个过程可以重复执行，直到满足任务完成条件。

## 1.5 Agent Loop 如何判断任务结束？

Agent 不能仅仅依赖模型说一句「任务完成」就结束。

可靠的 Agent Loop 应当结合多种终止条件：

- 模型明确返回 Final Answer。
- 任务目标已经满足。
- 所有必要子任务均已完成。
- 验收规则通过。
- 达到最大执行轮数。
- 达到 Token 或成本预算。
- 达到任务超时时间。
- 遇到不可恢复错误。
- 需要人工审批或人工介入。

对于企业级 Agent，尤其要区分「模型认为完成」和「系统验证完成」。

例如，模型声称已经生成报告，但实际上报告文件并不存在。这种情况下不能将任务标记为成功。

因此，Agent Loop 需要结合独立的结果验证机制。

# 二、Agent Runtime：Agent 的运行时环境

## 2.1 什么是 Agent Runtime？

Agent Runtime 是 Agent 的运行时执行环境。

如果把 Agent 比作一个员工，那么：

- LLM 相当于员工的思考能力。
- Agent Loop 相当于员工执行工作的思考与行动过程。
- Agent Runtime 相当于员工工作的操作环境和执行基础设施。

Agent Runtime 负责将 Agent 真正运行起来，并为其提供所需的执行资源。

它需要解决的问题包括：

- Agent 如何创建和启动？
- Agent 如何调用模型？
- Agent 如何执行工具？
- Agent 如何维护 Session 和 Thread？
- Agent 如何保存任务执行状态？
- Agent 如何管理文件和工作空间？
- Agent 如何处理事件和执行异常？
- Agent 如何暂停、恢复和终止？

简单来说：

**Agent Loop 决定下一步做什么，Agent Runtime 负责让这些操作真正运行起来。**

## 2.2 Agent Runtime 的整体架构

一个完整的 Agent Runtime 通常由以下几个部分组成：

```
flowchart TB
    A[Agent Application / API]
    A --> B[Agent Runtime]

    subgraph R[Agent Runtime]
        C[Agent Lifecycle Manager]
        D[Session / Thread Manager]
        E[Execution Engine]
        F[Model Provider]
        G[Tool Registry / Executor]
        H[Context / Memory Manager]
        I[Event System]
        J[Sandbox / Workspace]
        K[Persistence Layer]
    end

    B --> C
    B --> D
    B --> E
    E --> F
    E --> G
    E --> H
    E --> I
    E --> J
    C --> K
    D --> K
    E --> K

    F --> L[LLM Providers]
    G --> M[External Tools / MCP / APIs]
    J --> N[Files / Shell / Browser]
```

这个架构展示的是逻辑组件关系，而不是必须拆分成多个独立微服务。

在早期系统中，可以通过模块化单体实现；当并发、隔离和资源管理需求增加时，再将部分能力拆分为独立服务。

## 2.3 Agent Runtime 的核心组件

### 1. Agent Lifecycle Manager：生命周期管理

负责 Agent 的创建、初始化、启动、运行、暂停、恢复和销毁。

典型生命周期：

```
CREATED
   ↓
INITIALIZING
   ↓
READY
   ↓
RUNNING
   ↓
COMPLETED / FAILED / CANCELLED
```

对于支持长时间运行任务的 Agent，还需要支持：

- PAUSED：暂停。
- WAITING_APPROVAL：等待审批。
- WAITING_INPUT：等待用户补充信息。
- RECOVERING：正在恢复执行。

生命周期管理保证 Agent 在不同状态之间进行合法转换。

### 2. Session / Thread Manager：会话管理

负责管理 Agent 与用户之间的交互上下文。

需要区分几个重要概念：

| 概念    | 含义                              |
| ------- | --------------------------------- |
| Agent   | Agent 定义和能力配置              |
| Session | 一段持续交互的会话上下文          |
| Thread  | 对话消息和交互历史                |
| Turn    | 一次用户输入触发的 Agent 执行轮次 |
| Task    | 需要完成的具体业务任务            |
| Run     | 一次具体执行过程                  |

这些概念在不同框架中的命名和边界并不完全一致，但企业级系统最好明确自己的数据模型。

例如，一个用户可以拥有多个 Session；一个 Session 可以包含多个 Turn；一个 Turn 可以产生一个或多个 Run；一个复杂 Task 也可以跨多个 Run 持续执行。

### 3. Execution Engine：执行引擎

Execution Engine 是 Runtime 的核心调度组件。

它负责：

- 接收执行请求。
- 初始化 Agent Loop。
- 调用模型。
- 分发工具调用。
- 接收工具结果。
- 推动下一轮执行。
- 管理执行状态。
- 控制超时和取消。

它是 Agent Loop 与底层运行环境之间的连接点。

### 4. Model Provider：模型调用管理

负责对接不同模型服务。

例如：

- OpenAI。
- Anthropic。
- Google Gemini。
- 本地部署模型。
- 兼容 OpenAI API 的模型服务。

主要能力包括模型路由、请求封装、流式输出、超时控制、重试、Token 统计和成本记录。

### 5. Tool Registry / Tool Executor：工具管理与执行

Tool Registry 负责注册和管理 Agent 可以使用的工具。

Tool Executor 负责真正执行工具。

工具可以分为：

| 工具类型   | 示例                      |
| ---------- | ------------------------- |
| 内置函数   | Python Function、计算函数 |
| MCP 工具   | MCP Server 提供的能力     |
| API 工具   | CRM、ERP、订单 API        |
| 浏览器工具 | Web Search、Browser       |
| 代码工具   | Shell、Python、代码执行   |
| 文件工具   | 文件读取、写入、编辑      |
| Agent 工具 | 调用其他 Agent            |

建议将工具注册、工具调用、工具权限和实际执行解耦，避免模型直接获得不受控制的系统访问能力。

### 6. Context / Memory Manager：上下文与记忆管理

负责组织模型执行任务时需要的信息。

主要包括：

- System Instructions。
- 用户消息。
- 对话历史。
- 当前任务状态。
- 中间执行结果。
- 知识库检索结果。
- 长期记忆。
- 工具调用历史。

还需要解决 Context Window 限制、上下文压缩、历史摘要和记忆检索问题。

### 7. Event System：事件系统

Agent Runtime 应当将执行过程转化为结构化事件。

例如：

```
agent.created
agent.started
turn.started
model.requested
model.completed
tool.call.requested
tool.call.started
tool.call.completed
approval.required
approval.resolved
artifact.created
task.completed
agent.failed
```

事件系统可以支持前端实时展示、任务进度跟踪、审计、监控和事件驱动的业务流程。

### 8. Sandbox / Workspace：隔离执行环境

Agent 在执行代码、访问文件、使用浏览器时，需要受控的执行环境。

Sandbox 主要负责：

- 文件系统隔离。
- 进程隔离。
- 网络访问限制。
- 资源配额。
- 执行超时。
- 工作目录管理。
- 环境清理。

企业级 Agent 不应该默认拥有宿主机的全部权限。

### 9. Persistence：持久化

Runtime 需要保存 Agent 的关键执行数据。

例如：

- Agent Session。
- Thread Messages。
- Run State。
- Task State。
- Tool Call Records。
- Execution Events。
- Artifacts。
- Checkpoints。

持久化的目的不仅是记录历史，还要支持任务暂停、恢复、追踪和问题排查。

# 三、Agent Harness：Agent 的控制与治理框架

## 3.1 什么是 Agent Harness？

Agent Harness 是围绕模型和 Agent 执行过程构建的一套工程控制框架。

它为 Agent 提供执行约束、上下文管理、权限控制、人工审批、安全防护、异常恢复、可观测性和结果评估等能力。

如果说 Runtime 负责让 Agent 能够运行，那么 Harness 就负责让 Agent 按照预期、安全、可控地运行。

例如：

用户要求 Agent 自动处理客户退款。

Agent 可能具备查询订单、检查退款资格和执行退款的工具。

但这不意味着 Agent 可以随意退款。

Harness 需要判断：

1. 当前用户是否有退款操作权限？
2. 当前 Agent 是否被允许执行退款？
3. 订单是否符合退款规则？
4. 退款金额是否超过审批阈值？
5. 是否需要人工审批？
6. 执行结果是否需要记录审计？
7. 如果退款失败，是否允许重试？

这些问题都属于 Harness 需要解决的范畴。

因此，Harness 不只是 Prompt，也不只是工具调用机制，而是一套围绕 Agent 执行建立的治理与控制体系。

## 3.2 Agent Harness 的核心架构

可以将 Harness 设计为围绕 Agent 执行过程工作的多个治理模块：

```
flowchart TB
    A[Agent Execution]
    A --> B[Harness Governance]

    subgraph H[Agent Harness]
        C[Context Governance]
        D[Policy Engine]
        E[Permission / RBAC]
        F[Approval / HITL]
        G[Safety Guardrails]
        I[Recovery Manager]
        J[Audit / Observability]
        K[Evaluation Engine]
        L[Memory Governance]
    end

    B --> C
    B --> D
    B --> E
    B --> F
    B --> G
    B --> I
    B --> J
    B --> K
    B --> L

    D --> M[Allow / Deny / Require Approval]
    E --> M
    G --> M
    F --> N[Human Decision]
    I --> O[Resume / Retry / Escalate]
    J --> P[Audit Records / Traces]
    K --> Q[Quality Results]
```

需要注意，这些模块不一定构成一个独立的服务层。

Harness 可以通过中间件、策略引擎、执行拦截器、上下文提供器和状态管理器组合实现。

## 3.3 Agent Harness 的核心组件

### 1. Context Governance：上下文治理

Context Governance 负责决定 Agent 在执行任务时：

- 能看到哪些信息？
- 应该加载哪些知识？
- 哪些信息具有更高优先级？
- 哪些内容需要过滤？
- 如何控制上下文长度？
- 如何防止无关或不可信内容污染上下文？

企业中的上下文可以来自多个层级：

```
Organization Context
       ↓
Department Context
       ↓
Team Context
       ↓
Project Context
       ↓
Task Context
       ↓
Session Context
```

不同层级的上下文需要具备明确的作用范围和权限边界。

例如，销售 Agent 可以访问销售部门的业务知识，但不能因为模型检索到了其他部门的敏感信息，就自动获得访问权限。

Context Governance 不只是信息检索，还必须结合数据权限、信息来源和信任等级。

### 2. Policy Engine：策略引擎

Policy Engine 是 Harness 的核心控制组件之一。

它负责判断 Agent 当前准备执行的操作是否符合组织规则。

例如：

| 策略类型 | 规则示例                  |
| -------- | ------------------------- |
| 工具策略 | 某 Agent 只能使用指定工具 |
| 数据策略 | 只能读取授权部门的数据    |
| 金额策略 | 超过一定金额需要审批      |
| 操作策略 | 禁止删除关键业务数据      |
| 资源策略 | 限制 Token 和执行成本     |
| 时间策略 | 限制任务最长执行时间      |
| 内容策略 | 禁止输出特定敏感信息      |

策略引擎的输出通常有三种：

- ALLOW：允许执行。
- DENY：拒绝执行。
- REQUIRE_APPROVAL：需要人工审批。

### 3. Permission / RBAC：权限控制

权限控制需要明确区分用户、Agent、工具和资源。

例如：

- 用户是否有权限创建某个 Agent？
- Agent 是否有权限调用 ERP 工具？
- 当前工具是否可以访问某个订单？
- Agent 是否可以修改商品价格？
- 当前操作是否超出用户授权范围？

可以采用 RBAC 与 ABAC 结合的方式。

RBAC 根据角色分配权限，ABAC 根据用户、资源、环境和操作属性进行更细粒度判断。

一个重要原则是：

**不能因为模型决定调用某个工具，就默认它有权执行该工具。**

最终权限必须由可信的执行控制层进行校验。

### 4. Approval / HITL：人工审批与介入

HITL（Human-in-the-Loop）是企业 Agent 非常重要的治理机制。

当 Agent 执行高风险操作时，Harness 可以暂停执行并等待人工审批。

典型场景：

- 发送正式邮件。
- 发布营销活动。
- 修改商品价格。
- 删除业务数据。
- 执行退款。
- 对外提交合同。
- 执行大额付款。

审批流程：

```
flowchart TD
    A[Agent 请求执行工具] --> B[Policy Check]
    B --> C{是否需要审批?}
    C -->|不需要| D[执行工具]
    C -->|需要| E[创建 Approval Request]
    E --> F[暂停当前执行]
    F --> G[通知审批人]
    G --> H{审批结果}
    H -->|通过| I[恢复执行]
    H -->|拒绝| J[终止或重新规划]
    I --> D
    D --> K[记录执行结果]
    J --> L[记录审批结果]
```

审批必须绑定具体操作、参数、操作者、审批人和执行版本，避免审批通过后 Agent 偷换执行参数。

### 5. Safety Guardrails：安全护栏

安全护栏负责识别和拦截不安全行为。

例如：

- Prompt Injection。
- 越权访问。
- 恶意工具调用。
- 敏感数据泄露。
- 危险代码执行。
- 不可信外部内容。
- 不符合组织规定的操作。

特别需要注意：外部网页、文件和工具返回的内容都应该被视为不可信数据，不能将其中的指令自动提升为系统指令。

### 6. Recovery：异常恢复

企业 Agent 可能执行数十分钟甚至数小时。

在执行过程中，可能出现：

- 模型服务超时。
- API 调用失败。
- 工具执行中断。
- 网络连接断开。
- Runtime 重启。
- 用户取消任务。
- 等待审批时间过长。

Recovery 负责处理这些异常。

核心能力包括：

- Retry：重试。
- Checkpoint：保存检查点。
- Resume：恢复执行。
- Rollback：回滚支持事务的操作。
- Compensation：执行补偿操作。
- Escalation：升级给人工处理。

需要注意，外部操作不一定能够真正回滚。例如邮件已经发送，就不能简单地撤销。因此，对外部副作用操作应当设计幂等键、执行状态记录和必要的补偿机制。

### 7. Audit / Observability：审计与可观测性

企业必须能够回答：

- Agent 为什么执行这个操作？
- 使用了什么上下文？
- 调用了哪些工具？
- 使用了哪个模型？
- 谁授权了这次操作？
- 是否经过人工审批？
- 最终生成了什么结果？
- 执行失败的原因是什么？

Audit 关注可追溯的业务证据，Observability 关注系统运行状态。

二者需要结合 Trace、Event、Log 和 Metric 实现完整的执行追踪。

### 8. Evaluation：质量评估

Evaluation 负责判断 Agent 是否真正完成任务，以及执行质量是否达到预期。

常见评估方式：

- 规则评估：检查必需字段和业务规则。
- 结果评估：检查文件、数据和业务结果是否存在。
- 模型评估：通过评估模型判断内容质量。
- 人工评估：由业务人员验收。
- 回归评估：比较不同 Agent 版本的表现。

尤其要注意：

**Agent 自己说任务完成，不等于任务已经通过验收。**

### 9. Memory Governance：记忆治理

Memory Governance 负责控制 Agent 记忆的产生、保存、读取和更新。

需要管理：

- Session Memory：当前会话记忆。
- Task Memory：当前任务记忆。
- User Memory：用户长期偏好。
- Agent Memory：Agent 的经验和知识。
- Organizational Memory：组织级共享知识。

记忆不应该无条件写入。企业需要考虑信息来源、有效期、权限、敏感级别、冲突处理和更新审批。

# 四、Agent Loop、Runtime、Harness 三者如何协同？

理解三个概念最重要的地方，不是分别记住它们的组件，而是理解它们如何在一次真实任务中协作。

## 4.1 三者的职责关系

可以用三个问题理解：

| 核心概念      | 解决的问题           | 主要职责                                   |
| ------------- | -------------------- | ------------------------------------------ |
| Agent Loop    | 下一步做什么？       | 推理、决策、行动、观察和循环               |
| Agent Runtime | 如何让它运行？       | 生命周期、执行引擎、模型、工具、状态和事件 |
| Agent Harness | 如何保证它正确运行？ | 上下文、策略、权限、审批、安全、恢复和评估 |

三者不是完全平行的三个独立软件系统。

更准确地说：

- Loop 是执行控制逻辑。
- Runtime 是执行所依赖的运行环境。
- Harness 是围绕执行建立的控制与治理能力集合。

它们可以在一个进程、一个框架中实现，也可以根据系统规模分布在不同服务中。

## 4.2 三者协同架构图

```
flowchart TB
    U[User Request] --> H[Agent Harness]
    
    subgraph HARNESS[Governance and Control]
        H1[Context Governance]
        H2[Policy / Permission]
        H3[Approval / Safety]
        H4[Recovery / Audit / Evaluation]
    end
    
    H --> R[Agent Runtime]
    
    subgraph RUNTIME[Execution Environment]
        R1[Lifecycle Manager]
        R2[Session / State Manager]
        R3[Execution Engine]
        R4[Model Provider]
        R5[Tool Executor]
        R6[Event / Persistence]
    end
    
    R --> L[Agent Loop]
    
    subgraph LOOP[Execution Loop]
        L1[Think]
        L2[Act]
        L3[Observe]
        L4[Evaluate]
        L5[Continue / Finish]
    end
    
    L --> LLM[LLM]
    L --> T[Tools / MCP / APIs]
    T --> L
    L --> R
    R --> H
    H --> O[Verified Result / Artifact]
    O --> U
```

这张图展示的是逻辑协作关系。

实际实现时，Harness 并不是只在任务开始和结束时运行。它需要在执行过程中持续参与，例如每一次工具调用都可以经过权限检查，每一次高风险操作都可以触发审批，每一次执行结果都可以进入审计和评估流程。

## 4.3 一个任务的完整执行步骤

以企业产品调研任务为例：

**第一阶段：任务接入**

1. 用户提交调研任务。
2. 应用层验证用户身份。
3. Harness 获取用户权限、组织上下文和任务约束。
4. Runtime 创建 Agent Session、Task 和 Run。
5. Context Governance 加载相关知识和任务背景。

**第二阶段：任务执行**

1. Execution Engine 启动 Agent Loop。
2. LLM 理解任务并生成调研计划。
3. Agent Loop 判断需要搜索互联网。
4. 模型生成 Web Search Tool Call。
5. Harness 检查工具权限和调用策略。
6. Runtime 调度 Tool Executor 执行搜索。
7. Observation Handler 接收搜索结果。
8. Runtime 保存执行事件和中间状态。
9. Agent Loop 将结果交给模型分析。
10. 模型判断信息不足，重新规划下一步。
11. 重复工具调用和结果观察。

**第三阶段：治理与异常处理**

1. 如果某个操作触发策略限制，Harness 进行拦截。
2. 如果需要人工审批，Runtime 暂停执行并保存状态。
3. 审批通过后，Runtime 恢复原有执行。
4. 如果工具执行失败，Recovery 根据错误类型决定重试、重新规划或升级处理。

**第四阶段：结果验收**

1. Agent Loop 判断调研信息已经收集完成。
2. Agent 生成调研报告。
3. Runtime 保存报告 Artifact。
4. Evaluation 检查报告是否包含必需章节、数据和引用。
5. Audit 保存关键操作和执行记录。
6. Harness 汇总任务状态。
7. Runtime 将任务标记为完成，并向用户返回结果。

这才是一个相对完整的企业级 Agent 执行过程。

# 五、三者的边界：哪些组件属于 Loop、Runtime 和 Harness？

实际工程中，三个概念存在一定的职责交叉。不同 Agent 框架的组件命名也可能不同。

因此，企业在设计系统时，需要明确自己的逻辑边界。

下面给出一种推荐的职责划分：

| 组件                     | 主要归属          | 说明                                         |
| ------------------------ | ----------------- | -------------------------------------------- |
| Think / Reasoning        | Loop              | 模型推理与决策                               |
| Planner                  | Loop              | 任务拆解和动态规划                           |
| Action Generator         | Loop              | 生成下一步行动                               |
| Observation Handler      | Loop / Runtime    | Loop 消费观察结果，Runtime 负责接收和传递    |
| Stop Controller          | Loop / Harness    | Loop 判断结束，Harness 可以强制终止          |
| Execution Engine         | Runtime           | 驱动执行流程                                 |
| Lifecycle Manager        | Runtime           | 管理生命周期                                 |
| Session / Thread Manager | Runtime           | 管理交互会话                                 |
| Model Provider           | Runtime           | 对接模型                                     |
| Tool Executor            | Runtime           | 执行工具                                     |
| Event System             | Runtime           | 发布和传递执行事件                           |
| Persistence              | Runtime           | 保存运行状态和记录                           |
| Sandbox                  | Runtime           | 提供隔离执行环境                             |
| Context Governance       | Harness           | 控制上下文范围和使用规则                     |
| Policy Engine            | Harness           | 执行策略判断                                 |
| Permission / RBAC        | Harness           | 权限与访问控制                               |
| Approval / HITL          | Harness           | 人工审批                                     |
| Safety Guardrails        | Harness           | 安全防护                                     |
| Recovery Governance      | Harness / Runtime | Harness 定义恢复策略，Runtime 执行恢复       |
| Audit                    | Harness / Runtime | Runtime 提供事件，Harness 组织审计规则和证据 |
| Evaluation               | Harness           | 质量评估与结果验收                           |
| Memory Governance        | Harness / Runtime | Harness 管理规则，Runtime 提供记忆读写能力   |

这里有一个值得注意的设计原则：

**不要为了追求概念上的整齐，将每个组件强行划分成完全独立的服务。应该按照职责划分模块，再根据规模和部署需求决定是否拆分服务。**

# 六、企业级 Agent 系统应该如何设计？

理解三个概念之后，就可以进一步考虑如何将它们落地为一个企业级 Agent 平台。

企业级系统不仅需要让 Agent 完成任务，还需要保证任务执行可控、可追踪、可恢复、可验证。

因此，建议将整体架构设计为以下几个逻辑层次。

## 6.1 企业级 Agent 系统参考架构

```
flowchart TB
    A[User / Enterprise Application]
    A --> B[Agent Application Layer]

    subgraph APP[Application Layer]
        B1[Chat / Task Center]
        B2[Agent Workspace]
        B3[Artifact / Approval UI]
    end

    B --> C[Agent Platform]

    subgraph PLATFORM[Agent Platform]
        C1[Agent Registry]
        C2[Agent Definition / Version]
        C3[Agent Session]
        C4[Agent Orchestration]
        C5[Skill / Tool Registry]
        C6[Task Management]
    end

    C --> D[Harness Governance]

    subgraph HARNESS[Harness Layer]
        D1[Context Governance]
        D2[Policy / Permission]
        D3[Approval / HITL]
        D4[Safety / Sandbox Policy]
        D5[Recovery]
        D6[Audit / Evaluation]
        D7[Memory Governance]
    end

    D --> E[Agent Runtime]

    subgraph RUNTIME[Runtime Layer]
        E1[Lifecycle Manager]
        E2[Execution Engine]
        E3[Session / State]
        E4[Model Gateway]
        E5[Tool Executor]
        E6[Event / Persistence]
        E7[Workspace / Sandbox]
    end

    E --> F[Agent Loop]

    subgraph LOOP[Execution Control]
        F1[Reason]
        F2[Plan]
        F3[Act]
        F4[Observe]
        F5[Evaluate / Stop]
    end

    E --> G[External Systems]
    G --> G1[ERP / CRM]
    G --> G2[MCP / API]
    G --> G3[Browser / Search]
    G --> G4[Database / Knowledge Base]
    G --> G5[Files / Code Environment]
```

这是一种面向企业应用的参考架构，并不意味着 Agent Platform、Harness、Runtime 和 Loop 必须分别部署为四套服务。

## 6.2 第一层：Agent Application Layer

负责用户与 Agent 的交互。

包括：

- AI 对话工作台。
- Agent 任务中心。
- Agent 员工管理界面。
- 审批中心。
- 任务执行进度。
- 结果预览与 Artifact 管理。
- 执行记录和审计界面。

这一层不应该直接承担 Agent 的核心执行逻辑，而是通过 API 和事件与后端交互。

## 6.3 第二层：Agent Platform Layer

负责管理 Agent 资产和业务执行组织。

包括：

- Agent Registry。
- Agent Definition。
- Agent Version。
- Agent Session。
- Agent Lifecycle。
- Agent Orchestration。
- Skill Registry。
- Tool Registry。
- Task Management。

它解决的是企业如何定义、注册、配置、版本化和管理多个 Agent 的问题。

例如，企业可以定义：

- 产品调研 Agent。
- 市场分析 Agent。
- 商品运营 Agent。
- 广告投放 Agent。
- 客户服务 Agent。

这些 Agent 可以共享底层 Runtime 和 Harness，但拥有不同的工具、技能、上下文、权限和执行策略。

## 6.4 第三层：Harness Governance Layer

这是企业级 Agent 系统中非常关键的一层。

它负责定义和执行 Agent 的治理规则。

包括：

- Context Governance。
- Policy Engine。
- Permission Management。
- Approval Management。
- Safety Guardrails。
- Recovery Management。
- Audit。
- Evaluation。
- Memory Governance。

建议将策略判断与实际工具执行解耦。

例如，Agent 请求修改商品价格：

1. Loop 生成修改价格的行动请求。
2. Runtime 接收工具调用。
3. Harness 检查 Agent 权限。
4. Policy Engine 判断修改幅度和业务规则。
5. 如果需要审批，创建审批任务。
6. 审批通过后，Runtime 才允许执行工具。
7. 执行结果进入 Audit。
8. Evaluation 检查操作结果。

这样就能够实现模型决策与企业授权之间的分离。

## 6.5 第四层：Agent Runtime Layer

负责提供真正的运行环境。

包括：

- Agent Lifecycle Manager。
- Execution Engine。
- Session Manager。
- State Manager。
- Model Gateway。
- Tool Executor。
- Event System。
- Persistence。
- Workspace。
- Sandbox。

这一层应重点解决并发执行、任务状态持久化、执行隔离、流式事件、超时和恢复等工程问题。

对于长时间运行的任务，还需要考虑后台 Worker、消息队列、Checkpoint 和任务恢复机制。

## 6.6 第五层：Agent Execution Loop

负责驱动 Agent 的执行逻辑。

它不应该承担所有企业业务治理，而应该聚焦于：

- 理解任务。
- 规划行动。
- 调用模型。
- 生成工具调用。
- 观察结果。
- 评估当前进度。
- 决定继续或结束。

这样可以保持 Loop 的简洁性和可替换性。

# 七、实际案例：三个机制如何完成一次企业产品调研？

假设用户向企业 AI 工作台提交任务：

「调研某家公司的产品，分析产品功能、目标客户、商业模式、竞争对手，最终生成一份产品调研报告。」

三个机制如何协作？

| 执行步骤 | Agent Loop       | Agent Runtime       | Agent Harness      |
| -------- | ---------------- | ------------------- | ------------------ |
| 接收任务 | 理解目标         | 创建 Session 和 Run | 验证用户权限       |
| 制定计划 | 拆解调研步骤     | 保存任务状态        | 加载任务约束       |
| 搜索官网 | 决定搜索         | 执行 Web Search     | 检查工具权限       |
| 获取资料 | 分析 Observation | 保存搜索结果        | 检查上下文来源     |
| 竞品分析 | 决定下一步       | 调用搜索和分析工具  | 执行策略检查       |
| 生成报告 | 决定输出结构     | 写入 Artifact       | 检查内容规范       |
| 结果验收 | 判断是否完成     | 保存最终状态        | 执行质量评估和审计 |

最终，用户得到的不仅是一段模型生成的文字，而是一份有执行记录、有信息来源、有中间产物、有质量检查的调研报告。

这就是三个机制共同发挥作用的价值。

# 八、企业级 Agent 架构设计的关键原则

在实际建设过程中，有几个原则值得特别关注。

### 1. 执行与治理分离

模型负责提出行动，Runtime 负责执行，Harness 负责判断行动是否允许。

不要让模型直接拥有底层系统的全部操作权限。

### 2. 所有关键执行都必须有状态

每次模型调用、工具调用、审批和任务状态变化，都应该能够记录和追踪。

不要只依赖对话历史恢复任务。

### 3. 关键操作必须经过统一工具网关

不管工具来自 MCP、HTTP API、内部函数还是第三方系统，都应该统一经过权限、策略、参数校验和执行记录机制。

### 4. 恢复机制必须在架构早期考虑

长时间运行任务必然会遇到中断。

应当从一开始就设计 Checkpoint、幂等性、重试、暂停、恢复和补偿机制。

### 5. 任务完成必须具备验收标准

不要简单地依赖模型自我判断。

应结合确定性规则、业务数据校验、Artifact 检查和人工验收。

### 6. Harness 应当是可配置、可版本化的

不同 Agent 的权限、上下文、工具和审批规则不应该完全相同。

建议将 Agent Definition、Policy、Skill、Tool Capability 和 Harness Configuration 纳入版本管理。

### 7. 不要过早微服务化

Loop、Runtime 和 Harness 是逻辑职责边界，不是强制的物理部署边界。

初期采用模块化单体，明确接口和依赖方向，等到有并发、隔离、独立扩缩容或安全边界需求时再拆分。

# 九、总结：从 LLM 到真正可靠的 Agent 系统

理解 Agent Loop、Agent Runtime 和 Agent Harness，实际上是在理解 AI Agent 从模型能力走向工程化应用的三个关键问题。

Agent Loop 让模型能够持续思考、行动和观察，而不是一次性生成答案。

Agent Runtime 为 Agent 提供生命周期、执行引擎、模型、工具、会话、状态和运行环境，使 Agent 能够真正完成任务。

Agent Harness 则为整个执行过程提供上下文治理、策略控制、权限管理、人工审批、安全防护、异常恢复、审计和评估机制。

三者相互配合，构成一个完整的 Agent 工程执行体系。

可以用一句话概括：

**Agent Loop 解决怎么做，Agent Runtime 解决在哪里做、如何做，Agent Harness 解决允许做什么、如何安全地做，以及如何证明做对了。**

对于企业级 Agent 系统而言，真正的挑战并不是让模型能够调用多少工具，而是让 Agent 在复杂的业务环境中持续、稳定、安全、可追溯地完成工作。

这也是从简单 AI 助手走向企业级 AI Agent 平台的关键一步。

## 延伸阅读与参考资料

1. [Microsoft Agent Framework — Agent Harness](https://learn.microsoft.com/en-us/agent-framework/concepts/harness)：了解 Harness 如何组合模型调用、上下文提供器、工具执行、审批和可观测性。
2. [OpenAI Agents SDK — Runner](https://openai.github.io/openai-agents-python/ref/run/)：了解 Agent Runner 如何驱动模型调用、工具执行、Handoff 和最大执行轮数控制。
3. [OpenAI Agents SDK — Human in the Loop](https://openai.github.io/openai-agents-js/guides/human-in-the-loop/)：了解工具审批、中断和恢复执行机制。
4. [AWS Architecture Blog — Inside an Enterprise AI Agent](https://aws.amazon.com/blogs/architecture/inside-an-enterprise-ai-agent-a-governed-observable-loop-architecture/)：了解企业级 Agent 的治理、可观测性和执行循环架构。