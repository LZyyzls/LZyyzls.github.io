---

title: "多智能体编排技术调研"

date: 2026-07-14T00:00:00+08:00

draft: false

author: "LZ"

description: "系统梳理多智能体编排的基础模式、协作支撑机制，以及 Claude Code、Kimi、AutoGen、Google ADK、OpenAI 等主流产品和框架的结构映射。"

categories: ["AI Agent"]

tags: ["multi-agent", "orchestration", "agent", "workflow", "swarm"]

toc: true

mermaid: true

math: false

---


## 1. 调研背景

### 1.1 为什么复杂任务需要多个 Agent

**单智能体的瓶颈：**

| 瓶颈  | 说明  |
| --- | --- |
| **记忆膨胀** | 随着历史对话、文档和任务记录不断累积，上下文越来越长，导致响应速度下降，同时模型注意力被无关信息分散，影响回答质量。 |
| **上下文污染** | 不同领域的知识和任务状态混合在同一个上下文中，导致信息相互干扰，例如编码任务受到写作历史影响，降低任务专注度。 |
| **成本爆炸** | 每次请求都需要加载大量历史上下文，其中部分内容与当前任务无关，导致 Token 消耗增加，推理成本显著上升。 |

### 1.2 什么是多智能体编排

多智能体编排（Multi-Agent Orchestration）是指 **对多个具有不同角色、能力和工具的智能体进行组织、调度和协作管理，使其共同完成复杂任务的机制**。

与单智能体不同，多智能体系统通过任务分解，将复杂目标拆分为多个子任务，并根据任务需求选择合适的 Agent 执行，同时协调 Agent 之间的信息交互和结果融合。

## 2. 多智能体编排的主要结构

本节首先参考 Anthropic 在 [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) 中对 Agentic Workflow 的分类，介绍顺序执行、路由、并行化、编排器—工作器和评估器—优化器五种基础编排模式；在此基础上，结合 [OpenAI Swarm](https://github.com/openai/swarm) 和 [AutoGen Swarm](https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/swarm.html) 所代表的 Handoff 协作方式，补充 Decentralized / Swarm，以覆盖无固定中央控制器的多智能体协作。这些模式并非相互排斥，也不天然等同于多智能体系统：当模式中的节点由具有独立职责、上下文或能力边界的 Agent 承担时，才构成相应的多智能体实现。

### 2.1 基础编排模式

#### 2.1.1 Prompt Chaining / Pipeline / Sequential Workflow

##### 核心思想和基本定义

Pipeline（流水线）将多个处理阶段按照预先确定的顺序串联起来，上一个阶段的输出会成为下一个阶段的输入。当这些阶段分别由具有独立职责、上下文或工具的 Agent 承担时，就形成多智能体顺序工作流。它适合将具有稳定步骤和明确依赖关系的任务拆分为一条可控制、可检查的执行链。

与动态编排不同，Pipeline 的执行路径通常在运行前已经确定，基础形式是单向顺序执行。步骤之间可以设置程序化、模型或人工 Gate，用于检查中间结果并决定继续、重试或终止；如果系统以“生成—评价—反馈—修改”作为主要循环，则更接近 Evaluator-Optimizer，而不再是单纯的 Prompt Chaining。

##### 架构示意图及原理说明

```mermaid
flowchart LR
    U["用户请求"] --> A["研究 Agent"]
    A -->|"结构化资料"| B["大纲 Agent"]
    B -->|"已确认的大纲"| C["写作 Agent"]
    C --> O["最终结果"]
```

以内容生成为例，研究 Agent 首先收集资料并形成结构化简报；大纲 Agent 根据简报组织结构；写作 Agent 再根据已经确认的大纲生成正文。各阶段通常不直接协商，而是通过明确的输入输出契约或结构化文件传递信息。必要时可以在阶段之间设置 Gate，但顺序主干保持稳定。

##### 优缺点与适用场景

**适用场景：** 内容生产流程（研究—写作—编辑）、代码开发流程（设计—实现—测试—审查）、数据处理流程（采集—清洗—分析—可视化），以及步骤和验收条件比较明确的企业流程。

**优点：** 结构直观，Agent 职责和阶段边界明确；中间结果容易检查，便于调试、审计和定位错误；执行过程可预测，适合稳定流程。

**缺点：** 总延迟通常是各阶段耗时之和；前序阶段的错误可能沿流水线传播；任一关键阶段失败都可能阻塞后续流程；对于步骤无法预先确定或需要频繁跨阶段协商的任务，灵活性不足。

#### 2.1.2 Router

##### 核心思想和基本定义

Router（路由器）在系统入口分析请求，并根据任务类型、能力需求或预定义规则，将请求分派给最合适的处理路径。被选择的对象可以是专业 Agent、不同能力或成本的模型，也可以是不同的后续工作流；本节重点讨论将请求分派给专家 Agent 的多智能体形式。其目标是避免一个通用 Agent 同时承担过多领域职责，使不同专家能够使用各自独立的提示词、工具和上下文。

##### 架构示意图及原理说明

```mermaid
flowchart TD
    U["用户请求"] --> R["Router / 分类器"]
    R -->|"编码任务"| A["编码 Agent"]
    R -->|"写作任务"| B["写作 Agent"]
    R -->|"调试任务"| C["调试 Agent"]
    A --> O["返回结果"]
    B --> O
    C --> O
```

Router 首先识别请求所属类别，然后将请求发送给相应专家。路由判断可以由确定性规则、嵌入相似度、专用分类模型或 LLM 完成；当置信度不足时，通常还需要默认路径、强模型兜底或人工升级机制。参考文章描述的是“单路由”形式，即一个请求主要交给一个专家处理；如果任务同时跨越多个领域，则需要进一步结合 Supervisor 或 Parallel 等结构。

##### 优缺点与适用场景

**适用场景：** 处理多种任务类型的通用助手、具有多个专业部门的客服系统，以及将编码、调试、测试和文档等能力相互隔离的开发环境。

**优点：** 单次请求通常只调用一个专家，延迟和成本相对较低；各专家可以独立配置模型、工具和上下文；新增专家时通常不需要修改已有专家，扩展较方便。

**缺点：** 路由错误会直接把任务交给不合适的 Agent；跨领域任务难以由单个专家完成；基于模型的路由需要可靠的分类提示或样本，基于规则的路由则难以覆盖未知请求，因此需要设置默认路由、重新路由或人工升级机制。

#### 2.1.3 Parallelization / Fan-out–Fan-in

##### 核心思想和基本定义

Parallelization（并行化）是按照预先设计的拆分规则，将一个任务同时发送到多个相互独立的执行分支，最后再汇总结果的编排模式。它通常采用 Fan-out / Fan-in 结构：Fan-out 节点根据固定规则启动各分支，Fan-in 节点等待分支返回，并按预定义方式合并、比较或选择结果。

Anthropic 将并行化分为两种主要形式：

- **Sectioning（任务拆分）：** 代码、配置或用户在分支执行前确定一组彼此独立的子任务，分别交给不同 Agent 并行执行，主要目的是缩短总体时间或让每个 Agent 专注于一个维度。例如，让多个研究 Agent 分别检索不同类型的信息来源，再统一汇总。这是本节重点讨论的多智能体并行形式。
- **Voting（多次独立求解）：** 针对同一任务，通过不同提示词、角色视角或采样设置进行多次独立求解，再通过投票、评分或综合判断形成结果。它属于 Anthropic 所定义的另一种并行化形式，本节不作重点展开。

##### 架构示意图及原理说明

```mermaid
flowchart TD
    U["用户任务"] --> D["Predefined Fan-out"]
    D -->|"子任务或任务副本"| A["Agent A"]
    D -->|"子任务或任务副本"| B["Agent B"]
    D -->|"子任务或任务副本"| C["Agent C"]
    A -->|"结果 A"| G["Aggregator / Fan-in"]
    B -->|"结果 B"| G
    C -->|"结果 C"| G
    G --> O["最终结果"]
```

其执行过程通常包括四步：系统在分支执行前确定哪些任务可以独立并行，以及每个分支的输入和输出；运行时，Fan-out 节点按照该规则启动各分支；各 Agent 在相对隔离的上下文中同时工作；最后由 Aggregator 等待分支完成，并通过拼接、去重、规则归并或 LLM 综合等方式形成最终结果。

Parallelization 的核心是执行层并行，中央节点本身不负责开放式任务规划。它通常已经知道要启动哪些分支；如果子任务的数量、内容和依赖关系需要由模型在运行时分析决定，则更接近下一节的 Orchestrator-Workers。

##### 优缺点与适用场景

**适用场景：** 拆分方式稳定的多来源检索、多文档分析、不同维度的风险评估、多个独立模块的检查，以及由多个 Agent 同时处理互不冲突模块的编码任务。

**优点：** 独立子任务并发执行可以降低端到端延迟；不同 Agent 可以专注于不同问题，扩大信息覆盖范围；在聚合策略允许的情况下，个别分支失败不一定导致整个任务失败。

**缺点：** 并行调用会增加总 Token 和计算成本；总体等待时间仍可能受最慢分支影响；子任务存在依赖时无法直接并行；多个 Agent 同时修改共享状态、文件或外部系统可能产生冲突；结果之间也可能不一致，需要聚合器或人工处理冲突。

因此，采用并行化通常需要满足三个条件：子任务之间依赖较弱、共享资源冲突可控，并且系统具有明确的结果聚合和失败处理策略。

#### 2.1.4 Orchestrator-Workers / Hierarchical

##### 核心思想和基本定义

Orchestrator-Workers（编排器—工作器）使用一个具备推理和决策能力的中央 Agent 管理多个 Worker Agent。与预定义并行化不同，Orchestrator 会在运行时理解具体目标，动态决定需要哪些子任务、调用多少 Worker、各任务之间的依赖关系，以及采用顺序、并行还是混合执行。

在这一结构中，Planner 侧重形成任务计划，Orchestrator 侧重分派、监控和调整，Worker 侧重完成边界明确的具体工作。在简单实现中，规划和编排可以由同一个中央 Agent 完成。Hierarchical 则是其多层扩展：上层 Orchestrator 可以把较大的子目标交给下层 Orchestrator，由后者继续拆分并管理 Worker。

##### 架构示意图及原理说明

```mermaid
flowchart TD
    U["用户请求"] --> S["Orchestrator：动态规划与调度"]
    S -->|"运行时生成子任务 1"| A["Worker Agent 1"]
    S -->|"运行时生成子任务 2"| B["Worker Agent 2"]
    S -->|"运行时生成子任务 3"| C["Worker Agent 3"]
    A -->|"结果 / 状态"| S
    B -->|"结果 / 状态"| S
    C -->|"结果 / 状态"| S
    S -->|"通过"| O["最终结果"]
    S -.->|"未完成：重新分解或分派"| A
```

中央编排器接收复杂任务后，先根据当前输入和环境状态生成计划，再动态创建或选择 Worker。不存在依赖关系的子任务可以并行，有前后依赖的子任务则顺序执行。Worker 将进度、结果或错误返回中央节点；编排器检查整体目标是否完成，并负责结果整合、任务重派和重新规划。不同输入可能产生完全不同的子任务数量和执行图。

按照编排是否会根据中间结果继续调整，可以分为两种基本形态：**单轮式 O-W** 一次完成分解、执行和综合，适合任务边界在初次规划时已经基本明确的场景；**迭代式 O-W** 会根据 Worker 的结果追加、修改或重新分配子任务，适合需要持续探索和重新规划的开放任务。通信上，经典 O-W 通常要求 Worker 只向 Orchestrator 汇报；协作型 O-W 则允许 Worker 之间进行有限的直接通信，以降低中央节点的信息中转压力，但会增加协调复杂度。

因此，Orchestrator-Workers 的关键不是“多个 Worker 同时运行”，而是中央 Agent 拥有运行时的任务规划与组织权。Parallelization 可以作为它的一种执行手段，但不是它的必要条件。

##### 优缺点与适用场景

**适用场景：** 无法提前确定完整步骤的复杂编码、深度研究、跨系统处理和其他开放任务，尤其适用于子任务数量、内容或依赖关系会随输入变化的场景。

**优点：** 能够处理复杂、多步骤且子任务不确定的工作；可以根据依赖关系动态组合顺序和并行执行；中央节点提供统一的进度管理、质量控制、失败恢复和重新规划；不同 Worker 可以保持独立上下文，减少相互干扰。

**缺点：** 中央编排者和多个 Worker 会显著增加 Token 成本；编排者是控制和决策瓶颈，也可能形成单点故障；任务分解不合理会造成遗漏、重复劳动或修改冲突；结果汇总和共享状态管理比 Pipeline 更复杂。

#### 2.1.5 Evaluator-Optimizer

##### 核心思想和基本定义

Evaluator-Optimizer（评估器—优化器）通过反馈循环提高输出质量：生成器先给出候选结果，评估器根据明确标准检查并提出修改意见，生成器再据此迭代，直到满足标准或达到最大迭代次数。评估器既可以是独立 Agent，也可以是测试程序、规则系统或人工；当生成和评估由职责或上下文相互独立的 Agent 承担时，才构成多智能体实现。

该模式适用于评价标准明确、并且反复修改能够带来可测改进的任务。它既可以由两个独立 Agent 实现，也可以由同一系统中的两个不同模型调用阶段实现。

##### 架构示意图及原理说明

```mermaid
flowchart TD
    U["用户请求"] --> G["Generator / Optimizer"]
    G -->|"候选结果"| E["Evaluator"]
    E --> D{"是否满足标准？"}
    D -->|"是"| O["最终结果"]
    D -->|"否：评价与建议"| G
    D -->|"达到迭代上限"| H["返回当前结果或人工处理"]
```

生成器产生初始结果，评估器按预定义标准评分并给出具体反馈。结果不满足阈值时，反馈返回生成器继续修改；结果通过时结束循环。系统应同时设置质量阈值、最大迭代次数和失败回退策略，防止无限循环。

它与 Prompt Chaining 中 Gate 的区别主要在于控制结构：Gate 是其他流程中的阶段检查点，用来决定是否继续；Evaluator-Optimizer 则把带有可执行反馈的“生成—评估—修改”循环作为主要工作机制。

##### 优缺点与适用场景

**适用场景：** 代码审查与修复、内容质量保证、翻译和写作优化，以及其他具有明确评价标准、能够通过迭代获得明显改善的任务。

**优点：** 通过显式反馈持续改进结果；评估角色能够发现生成角色的部分遗漏；可以使用明确阈值控制完成条件；生成和评估阶段可以采用不同模型以平衡能力和成本。

**缺点：** 多轮迭代增加延迟和调用成本；评价标准不合理可能导致错误通过或循环无法结束；生成器和评估器使用相同模型时可能具有相同盲点；LLM 主观评价通常不如单元测试、编译器或规则检查等外部验证稳定。

#### 2.1.6 Decentralized / Swarm（基于 Handoff 的去中心化协作）

##### 核心思想和基本定义

Decentralized / Swarm 不设置一个持续负责全局规划、任务分解和结果汇总的中央 Orchestrator，而是让多个专业 Agent 根据当前上下文、能力边界和交互结果自主选择下一步。当前 Agent 可以通过 Handoff 将任务和控制权交给更合适的 Agent，整体执行路径由一系列局部转交决策动态形成。

本节讨论的 Swarm 是指 OpenAI Swarm、AutoGen Swarm 所代表的工程型 Handoff 模式。各 Agent 通常具有明确职责，并运行在统一的消息系统或共享上下文之上；系统虽然没有持续做全局规划的中央 Orchestrator，但仍依赖运行时、预定义 Agent 网络和外部终止条件，因此是一种受控的去中心化协作。

它与 Orchestrator-Workers 的关键区别是控制权归属：后者由中央节点理解全局目标并动态组织 Worker；Swarm 则由当前 Agent 基于局部信息决定自己处理还是转交任务，不存在一个持续掌握完整计划的中央决策者。

##### 架构示意图及原理说明

```mermaid
flowchart LR
    U["用户请求"] --> A["Triage Agent"]
    A -->|"销售问题 / Handoff"| B["Sales Agent"]
    A -->|"技术问题 / Handoff"| C["Support Agent"]
    B -->|"需要退款 / Handoff"| D["Refund Agent"]
    C -->|"需要账户处理 / Handoff"| D
    C -.->|"无法处理"| A
    B -->|"任务完成"| O["最终结果"]
    C -->|"任务完成"| O
    D -->|"任务完成"| O
```

以基于 Handoff 的工程型 Swarm 为例，其运行过程通常包括：

1. 用户请求进入入口 Agent，入口 Agent 根据当前信息判断是否具有处理能力。
2. 如果另一个 Agent 更适合，当前 Agent 通过 Handoff 将任务、必要上下文和控制权转交给目标 Agent。
3. 接收者继续调用工具、生成结果或再次进行 Handoff；执行路径因此可以在 Agent 网络中动态变化。
4. 当 Agent 产出完成结果、转交给用户、达到最大轮数或 Token 预算、发生超时，或外部系统发出停止信号时，任务终止。

Agent 的发现和通信通常不是完全自由的。工程系统一般通过显式的可转交 Agent 列表、能力描述、注册中心或 Topic / Subscription 限定通信范围。Handoff 时可以传递完整消息历史，也可以只传递结构化任务摘要；前者连续性较好但容易造成上下文膨胀，后者更易隔离但可能丢失关键信息。

由于缺少持续的中央控制，系统必须在运行时之外设置 Agent 白名单、权限边界、最大轮数、超时、预算、循环检测和人工介入等约束。否则，局部合理的 Handoff 可能形成循环转交、重复劳动或整体目标漂移。

##### 优缺点与适用场景

**适用场景：** 多个专业能力之间需要根据对话和执行结果动态转交的客服或企业助手；无法由入口 Router 一次性确定完整处理路径的任务；异步、分布式或 Agent 可能动态加入和退出的系统。

**优点：** 不需要中央 Orchestrator 处理每一次局部决策，能够减少单一决策节点的压力；专业 Agent 可以基于自身能力自主转交任务；新增或替换 Agent 时具有较好的局部扩展性；不存在唯一控制节点时，部分 Agent 失败后理论上可以通过其他路径继续工作；适合表达动态、非线性的协作流程。

**缺点：** 缺少持续的全局规划，局部正确不一定能保证整体目标完成；容易出现循环 Handoff、重复工作、无人接收任务和执行漂移；全局进度、结果一致性和终止条件更难判断；共享完整上下文可能快速增加 Token 成本；动态路径使调试、审计和复现更加困难。

### 2.2 跨模式的协作支撑机制

以下机制不构成互斥的基础编排模式，而是按需叠加到前述模式中。本节以说明功能和主要实现方式为主。

#### 2.2.1 Agent 间通信机制

Agent 间通信负责传递任务、上下文、中间结果、进度、错误和完成状态，主要方式如下：

| 通信方式 | 基本机制 | 优点  | 局限  | 典型用途 |
| --- | --- | --- | --- | --- |
| 中心转发 | 消息统一经过 Orchestrator 或 Supervisor | 易控制、记录和调试 | 中央节点可能成为瓶颈 | 任务委派、进度汇报、结果回传和统一审计 |
| 点对点消息 | Agent 直接向目标 Agent 发送消息 | 灵活、通信路径短 | 容易产生循环依赖和强耦合 | 定向请求信息、协商分工和任务转交 |
| 广播 / 发布订阅 | Agent 通过事件总线发布和订阅消息 | 发送者与接收者解耦，易于扩展 | 顺序、一致性和消息重复较难管理 | 状态变更通知、异步触发和一对多消息分发 |
| 共享空间通信 | Agent 共同读写 Shared State 或 Blackboard | 支持异步协作，减少点对点传递 | 存在并发冲突和信息污染 | 共享计划、证据、中间产物和待处理事项 |

#### 2.2.2 状态组织与共享机制

通信机制解决信息如何在 Agent 之间传递，状态机制则关注协作过程中产生的信息如何保存、组织和访问。根据状态是由各 Agent 独立维护、由中心统一维护，还是由多个 Agent 共同更新，可以概括为独立上下文、中心共享状态和 Blackboard 三种组织方式。

| 状态组织方式 | 基本机制 | 优点  | 局限  | 典型用途 |
| --- | --- | --- | --- | --- |
| 独立上下文 | 每个 Agent 维护自己的消息、工具结果和局部任务状态，只在调用或 Handoff 时传递必要信息 | 上下文隔离好，职责边界清楚 | Agent 之间容易出现信息不一致，转交时可能丢失关键信息 | 隔离局部推理和工具结果，只向其他 Agent 传递必要信息 |
| 中心共享状态 | Orchestrator 或统一状态存储维护任务计划、进度和中间结果，各 Agent 按权限读写 | 具有统一事实来源，便于监控、恢复和结果汇总 | 中央状态可能成为瓶颈，需要处理并发更新、权限和版本冲突 | 统一维护任务计划、执行进度、中间结果和当前执行位置 |
| Blackboard | 多个 Agent 围绕公共工作区发布发现、候选方案和待处理事项，并根据当前黑板状态选择后续行动 | 支持异步协作和动态加入，减少点对点依赖 | 调度与收敛较复杂，容易产生重复、过期或相互冲突的信息 | 共同积累发现、候选方案和待办事项，支持异步协作 |

## 3. 不同结构的比较

| 维度  | Chaining（链式） | Routing（路由） | Parallelization（并行） | O-W（拆解-归并） | Swarm（协作-转交） | E-O（评估-优化） |
| --- | --- | --- | --- | --- | --- | --- |
| **核心问题** | 按什么顺序执行 | 由谁首先处理 | 哪些任务同时执行 | 如何动态拆分和组织任务 | 接下来由谁接手 | 如何持续改进结果 |
| **反馈机制** | 可设置阶段检查点 | 通常无闭环反馈 | 分支独立执行后统一汇总 | Worker 返回结果，必要时重新规划 | Agent 直接交互并通过 Handoff 转交 | 评价与修改形成闭环 |
| **迭代性** | 通常无 | 通常无 | 通常无 | 可选  | 可选，执行路径动态形成 | 核心特征 |
| **典型类比** | 流水线 | 分诊台 | 施工队 | 项目经理 | 专家接力 | 质检循环 |

```mermaid
flowchart TD
    A["需要选择主要编排模式"] --> B{"是否以生成—评估—修改为核心循环？"}

    B -->|"是"| EO["Evaluator-Optimizer"]
    B -->|"否"| C{"执行路径是否能够预先确定？"}

    C -->|"是"| D{"主要控制关系是什么？"}
    D -->|"固定步骤顺序执行"| PC["Prompt Chaining"]
    D -->|"根据输入选择一条路径"| R["Routing"]
    D -->|"多个独立分支同时执行"| P["Parallelization"]

    C -->|"否"| E{"是否存在持续负责全局规划的中央 Agent？"}
    E -->|"是：中央 Agent 动态拆分、调度和汇总"| OW["Orchestrator-Workers"]
    E -->|"否：当前 Agent 决定下一位接手者"| S["Decentralized / Swarm"]
```

> 该决策树用于识别系统的主要编排骨架，而不是为系统指定唯一模式。主要骨架通常由系统最外层或占主导地位的控制关系决定，实际系统可以在内部嵌套组合其他模式。例如，O-W 内部可以使用 Parallelization，Swarm 中的某个 Agent 可以使用 Evaluator-Optimizer；系统也可以整体采用 Evaluator-Optimizer，由 Optimizer 在每轮迭代中通过 Chaining、Parallelization、O-W 或 Swarm 完成具体执行。

## 4. 主流 Agent 产品与框架的结构映射

### Claude Code

| 模式  | 核心原理 | 流程由谁决定 | 通信与状态 | 架构映射 |
| --- | --- | --- | --- | --- |
| [Subagents](https://code.claude.com/docs/en/sub-agents) | 主 Agent 委派独立 Worker 完成辅助任务并返回摘要 | Main Agent | Main 下发任务，Subagent 返回结果；无直接横向通信 | 经典 Orchestrator-Workers |
| [Agent View](https://code.claude.com/docs/en/agent-view) | 人工分派和监控多个独立后台 Agent | Human | Human 分别与各 Agent 交互；Agent 之间无直接通信 | 人工编排的 Parallelization |
| [Agent Teams](https://code.claude.com/docs/en/agent-teams) | Lead 管理多个能够自主认领任务和直接协作的 Teammate | Lead Agent | 共享任务列表、结果回传及 Agent-to-Agent Messaging | 协作型 Orchestrator-Workers |
| [Dynamic Workflows](https://code.claude.com/docs/en/workflows) | 将多 Agent 的循环、分支、并行和验证逻辑写入可重复执行的脚本 | Workflow Script / Runtime | 中间结果保存在脚本变量中，由脚本传递给后续 Agent | 复合 Workflow（可组合 Prompt Chaining、Routing、Parallelization 和 E-O） |

### Kimi

| 模式  | 核心原理 | 流程由谁决定 | 通信与状态 | 架构映射 |
| --- | --- | --- | --- | --- |
| [Kimi Code Subagents](https://www.kimi.com/code/docs/kimi-code-cli/customization/agents.html) | Main Agent 按任务选择并调用内置的 `coder`、`explore`、`plan` 等专业 Subagent | Main Agent | Subagent 使用独立上下文，完成后将结果返回 Main Agent | 经典 Orchestrator-Workers |
| [Kimi Agent Swarm](https://www.kimi.com/zh-cn/help/agent/agent-swarm) | 主 Agent 根据任务动态创建临时专业 Subagent，并组织多个 Subagent 并行执行 | Main Agent | 每个 Subagent 使用独立的任务上下文，完成后将结果返回主 Agent | 动态 Orchestrator-Workers + Parallelization |

> 二者都是中央编排者调用 Worker；主要区别是 Worker 预先提供还是根据任务动态创建。PARL（Parallel-Agent Reinforcement Learning）是用于训练 Orchestrator 编排能力的方法，使其学习何时创建 Subagent、创建多少个以及如何分配任务，并不构成一种独立的编排结构。

### AutoGen

| 模式  | 核心原理 | 流程由谁决定 | 通信与状态 | 架构映射 |
| --- | --- | --- | --- | --- |
| [RoundRobinGroupChat](https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/tutorial/teams.html) | Agent 按预先确定的顺序轮流执行，直到满足终止条件 | 固定轮询规则 | 所有成员共享会话上下文，每位 Agent 的回复都加入团队消息历史 | Prompt Chaining / Sequential Workflow；配置生成、评估和修改角色并循环执行时，可用于实现 E-O |
| [SelectorGroupChat](https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/selector-group-chat.html) | 根据会话历史和 Agent 职责，每轮动态选择下一位 Agent，但不负责完整任务规划 | LLM Selector 或自定义选择函数 | 所有成员共享会话上下文，Selector 根据消息历史选择下一位执行者 | Routing / 轻量 Supervisor |
| [MagenticOneGroupChat](https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/magentic-one.html) | Orchestrator 制定计划、分配任务和检查进度，任务停滞时重新规划 | Orchestrator | Worker 将结果返回 Orchestrator；Task Ledger 和 Progress Ledger 记录计划与进度 | Orchestrator-Workers |
| [Swarm](https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/swarm.html) | 当前 Agent 通过 Handoff 将任务和控制权转交给另一 Agent | 当前正在执行的 Agent | 接手者继承共享消息上下文，控制权随 Handoff 在 Agent 之间转移 | Decentralized / Handoff Swarm |
| [GraphFlow](https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/graph-flow.html) | 开发者使用有向图定义 Agent 的顺序、条件分支、并行、汇合和循环关系 | 预定义执行图及边条件 | 节点结果沿图中的边传递；汇合节点可以等待全部或任一上游结果 | 通用 Workflow（可组合 Prompt Chaining、Routing、Parallelization 和 E-O） |

> SelectorGroupChat 与 Swarm 的区别在于下一位 Agent 由谁选择：前者由独立 Selector 决定，后者由当前 Agent 通过 Handoff 决定。MagenticOneGroupChat 则不只是选择下一位 Agent，还持续负责整体规划、任务分配、进度跟踪和重新规划。

### Google ADK

| 模式  | 核心原理 | 流程由谁决定 | 通信与状态 | 架构映射 |
| --- | --- | --- | --- | --- |
| [Sequential Workflow](https://adk.dev/agents/workflow-agents/sequential-agents/) | 按预先指定的顺序依次执行多个子 Agent | SequentialAgent | 子 Agent 共享 InvocationContext，通过 Session State 和 output_key 传递中间结果 | Prompt Chaining / Sequential Workflow |
| [Parallel Workflow](https://adk.dev/agents/workflow-agents/parallel-agents/) | 同时执行多个相互独立的子 Agent | ParallelAgent | 各分支执行期间相互独立；结果通常写入不同状态字段，再由后续 Agent 或代码统一合并 | Parallelization / Fan-out–Fan-in |
| [Loop Workflow](https://adk.dev/agents/workflow-agents/loop-agents/) | 重复执行一组子 Agent，直到达到次数上限或收到退出信号 | LoopAgent | 多轮结果通过共享状态持续更新，可由评估 Agent 判断是否继续 | 可用于 Evaluator-Optimizer |
| [Collaborative Workflow](https://adk.dev/workflows/collaboration/) | Coordinator 根据任务动态委派一个或多个专业 Subagent，完成后收回结果 | Coordinator | ADK 自动为 Subagent 生成委派工具；Task 和 Single-turn 模式完成后自动返回 Coordinator | Orchestrator-Workers；Chat 模式也带有 Handoff 特征 |
| [Graph Workflow](https://adk.dev/graphs/) | 将 Agent、工具、代码和人工操作定义为节点，通过有向边组织执行关系 | 图结构、路由条件和代码 | 节点输出传递给后续节点，支持顺序、条件分支、并行、Join 和循环 | 通用 Workflow（可组合 Prompt Chaining、Routing、Parallelization 和 E-O） |

> Sequential、Parallel 和 Loop 是由代码控制的模板工作流，并非由 LLM 自主编排；Collaborative Workflow 是 ADK 中较典型的动态多智能体委派结构，整体属于 Orchestrator-Workers。Graph Workflow 是通用编排容器，节点也可以是工具或普通代码，只有包含多个独立 Agent 时才构成多智能体系统。

### OpenAI

| 模式  | 核心原理 | 流程由谁决定 | 通信与状态 | 架构映射 |
| --- | --- | --- | --- | --- |
| [Agents as Tools](https://developers.openai.com/api/docs/guides/agents/orchestration) | 将预先定义的专业 Agent 封装为工具，由 Manager 按需调用 | Manager | 专业 Agent 完成边界明确的子任务，将结果返回 Manager；Manager 始终保留控制权 | Orchestrator-Workers / Agent-as-Tool |
| [Handoffs](https://developers.openai.com/api/docs/guides/agents/orchestration) | 当前 Agent 将任务、会话和后续回答责任转交给另一个专业 Agent | 当前 Agent | 可向接手 Agent 传递会话历史、过滤后的上下文和结构化元数据 | Decentralized / Handoff Swarm |
| [Responses API Multi-agent](https://developers.openai.com/api/docs/guides/responses-multi-agent) | Root Agent 根据任务动态创建多级 Subagent，并组织多个独立任务并行执行 | Root Agent | 各 Agent 维护独立上下文，通过显式消息协作；Root 最终汇总各分支结果 | 动态、层级式 Orchestrator-Workers + Parallelization |

> OpenAI Agents SDK 主要解决预定义专业 Agent 之间如何调用或转交控制权；Responses API Multi-agent 则由模型在运行时动态创建和协调 Subagent。Agents-as-Tools 转交的是子任务，Handoff 转交的是控制权，而 Responses API Multi-agent 由 Root Agent 保持总体协调与最终结果综合。

### Claude Research

| 模式  | 核心原理 | 流程由谁决定 | 通信与状态 | 架构映射 |
| --- | --- | --- | --- | --- |
| [Claude Research](https://www.anthropic.com/engineering/multi-agent-research-system) | Lead 根据问题动态制定计划，将不同方向委派给多个 Subagent 并行、迭代搜索；Lead 汇总后判断是否补充研究，完成后由 Citation Agent 定位引用 | Lead Researcher | Lead 下发任务，Subagent 返回研究发现；各 Subagent 使用独立上下文且不能直接协调；研究计划保存在 Memory 中，并通过重试和 Checkpoint 支持恢复 | Orchestrator-Workers + Parallelization；包含迭代研究循环，末端为 Sequential Workflow（Citation Agent） |

> Claude Research 是 Anthropic 官方明确说明的生产级多智能体系统。当前 Lead 按批次同步执行 Subagent，需要等待一批任务完成后才能继续决策；因此 Lead 无法在执行过程中实时引导 Subagent，Subagent 之间也不能直接协作。

## 5. 对系统设计的启示

选型建议：

- 固定流程任务：优先考虑 Prompt Chaining / Sequential Workflow。
- 多类型请求：优先考虑 Routing。
- 复杂开放任务：优先考虑 Orchestrator-Workers。
- 可独立拆分的子任务：考虑 Parallelization。
- 高可靠任务：增加 Evaluator-Optimizer 或外部 Verification。
- 长周期任务：增加中心共享状态、Checkpoint 和 Replanning。
- 工业系统通常需要组合多种结构，而不是只采用单一模式。

## 参考资料

1. [构建 AI 智能体应用（三）：多智能体协作与编排模式](https://apframework.com/blog/essay/2026-02-17-multiagent-coordination)
2. [多智能体编排：4 种真正有效的架构模式](https://www.heyuan110.com/zh/posts/ai/2026-02-26-multi-agent-orchestration/)
3. [Building Effective AI Agents \ Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
4. [AI Agent 模式解析：Prompt Chaining 提示链 | 青岩码农兜底日记](https://blog.deepai.wiki/posts/prompt-chaining-agent-pattern)
5. [AI Agent 模式解析：Routing 路由分流 | 青岩码农兜底日记](https://blog.deepai.wiki/posts/ai-agent-routing#%E5%8F%AF%E8%BF%81%E7%A7%BB%E6%80%A7%E5%AD%A6%E5%88%B0%E7%9A%84%E6%98%AF%E9%9A%BE%E5%BA%A6%E4%B8%8D%E6%98%AF%E6%A8%A1%E5%9E%8B)
6. [AI Agent 模式解析：让多个 AI 同时开工 | 青岩码农兜底日记](https://blog.deepai.wiki/posts/ai-agent-pattern-parallelization)
7. [AI Agent 模式解析：让 AI 自己拆任务（Orchestrator-Workers） | 青岩码农兜底日记](https://blog.deepai.wiki/posts/ai-agent-pattern-orchestrator-workers)
8. [AI Agent 模式解析：从"做完"到"做好" | 青岩码农兜底日记](https://blog.deepai.wiki/posts/ai-agent-evaluator-optimizer)
9. [Orchestrate teams of Claude Code sessions - Claude Code Docs](https://code.claude.com/docs/en/agent-teams)
10. [Run agents in parallel - Claude Code Docs](https://code.claude.com/docs/en/agents)
11. [Agent 与子 Agent | Kimi Code 文档](https://www.kimi.com/code/docs/kimi-code-cli/customization/agents.html)
12. [Kimi Agent Swarm 多智能体协作模式介绍 - Kimi 帮助中心](https://www.kimi.com/zh-cn/help/agent/agent-swarm)
13. [Kimi Agent Swarm（Kimi 智能体集群）：核心概念、使用场景与实践说明 | Agent Wiki](https://learnagent.wiki/agent/cards/kimi-agent-swarm)
14. [Kimi Agent Swarm 架构原理 - RMK](https://mengkai.ren/blog/kimi-agent-swarm)
15. [Kimi K2.5: Visual Agentic Intelligence](https://arxiv.org/abs/2602.02276)
16. [AgentChat — AutoGen](https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/)
17. [Workflows: multi-agent, multi-node applications - Agent Development Kit (ADK)](https://adk.dev/workflows/)
18. [Orchestration and handoffs | OpenAI API](https://developers.openai.com/api/docs/guides/agents/orchestration)
19. [Multi-agent | OpenAI API](https://developers.openai.com/api/docs/guides/responses-multi-agent)
20. [How we built our multi-agent research system \ Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)
