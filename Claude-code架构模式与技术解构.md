
# Claude Code 架构模式与技术解构

## 📋 目录

- [架构概览](#架构概览)
- [核心架构解构](#核心架构解构)
- [Agent 协作模式](#agent-协作模式)
- [技术对比分析](#技术对比分析)
- [总结](#总结)

---

## 架构概览

Claude Code 的架构遵循 **"极简核心 + 弹性外围"** 的设计哲学：

- **核心**：一个单线程的 ReAct 循环，负责推理与行动
- **外围**：围绕核心构建的庞大支撑系统，处理上下文、工具、安全与扩展

这种设计的优势在于：**简单、健壮、高度可控**，所有复杂性都被有序地剥离到外围子系统中。

---

## 核心架构解构

### 架构全景图

```mermaid
flowchart TD
    A[用户输入] --> B[CLI入口 & React/Ink UI]

    subgraph C [核心引擎: QueryEngine]
        direction LR
        C1[上下文管理<br>五级压缩流水线]
        C2[模型推理<br>Anthropic API]
        C3[工具执行循环<br>ReAct Loop]
        C1 <--> C2 <--> C3
    end

    B --> C
    C --> D{工具系统<br>40+ 内置工具}
    C --> E{扩展系统}
    C --> F{状态与记忆}
    C --> G{安全与权限}

    D --> D1[文件操作]
    D --> D2[Shell执行]
    D --> D3[代码智能]

    E --> E1[MCP协议]
    E --> E2[Plugins插件]
    E --> E3[Skills技能]
    E --> E4[Hooks钩子]

    F --> F1[AppState<br>全局状态]
    F --> F2[会话存储<br>JSONL]
    F --> F3[自动记忆<br>MEMORY.md]

    G --> G1[7种权限模式]
    G --> G2[Checkpoints<br>文件快照]
```

---

### 1. 极简核心：Agentic Loop

最内层的核心是 `QueryEngine`，本质上是一个**单线程的 `while` 循环**，遵循经典的 **ReAct (Reasoning + Acting)** 模式：

```
┌─────────────────────────────────────────────────────────────┐
│                     ReAct 循环流程                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌──────────┐      ┌──────────┐      ┌──────────┐       │
│   │ 推理      │ ──▶ │ 行动      │ ──▶ │ 观察      │       │
│   │ Reason   │      │ Act      │      │ Observe   │       │
│   └──────────┘      └──────────┘      └──────────┘       │
│        │                                  │                 │
│        └────────────── ◀ ────────────────┘                 │
│                                                             │
│   1. 推理：分析上下文，决定下一步行动                        │
│   2. 行动：执行工具调用（文件读写、Shell命令等）            │
│   3. 观察：收集工具执行结果，加入上下文                     │
│   4. 循环：重复直至任务完成或需用户介入                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**关键设计决策**：
- 单线程循环保证了**可预测性和可调试性**
- 所有复杂性被剥离到外围子系统
- 上下文历史是扁平的，没有复杂的多代理协调

---

### 2. 终端 UI：React + Ink

```mermaid
flowchart LR
    subgraph UI架构
        A[React组件] --> B[Ink渲染引擎]
        B --> C[终端输出]
        D[用户键盘输入] --> A
    end
    
    style A fill:#61dafb,stroke:#333
    style B fill:#000,stroke:#333,color:#fff
```

- 将 React 的声明式 UI 开发模式带入终端
- 每个界面元素（文本、进度条、选项）都由 React state 驱动
- 实现了复杂的交互和动态更新

---

### 3. 上下文工程：五级压缩流水线

这是 Claude Code 最精妙的设计之一，通过**成本递增**的压缩策略管理有限的上下文窗口：

```mermaid
flowchart LR
    subgraph 压缩级别[五级压缩流水线]
        L1[级别1<br>截断工具输出] --> L2[级别2<br>截断对话历史]
        L2 --> L3[级别3<br>压缩文件内容]
        L3 --> L4[级别4<br>LLM摘要生成]
        L4 --> L5[级别5<br>项目级摘要]
    end
    
    subgraph 成本[成本递增]
        C1[💰 免费]
        C2[💰 免费]
        C3[💰 极低]
        C4[💰💰 高]
        C5[💰💰💰 极高]
    end
    
    L1 -.-> C1
    L2 -.-> C2
    L3 -.-> C3
    L4 -.-> C4
    L5 -.-> C5
```

| 级别 | 策略 | 成本 | 说明 |
|:---:|:---|:---:|:---|
| 1 | 截断工具输出 | 免费 | 只保留 stdout/stderr 的关键部分 |
| 2 | 截断对话历史 | 免费 | 移除早期冗余的对话轮次 |
| 3 | 压缩文件内容 | 极低 | 去除注释、空行，保留结构 |
| 4 | LLM 摘要生成 | 高 | 调用模型对大量内容进行语义压缩 |
| 5 | 项目级摘要 | 极高 | 生成整个项目的知识图谱摘要 |

**Prompt Cache 技术**：通过保持消息序列前缀稳定，最大化缓存命中率，降低成本和延迟。

---

### 4. 工具系统

Claude Code 拥有 **40+ 内置工具**，分为三大类别：

```mermaid
mindmap
  root((工具系统))
    文件操作
      读取文件
      写入文件
      编辑文件
      重命名
      删除
      搜索文件
    Shell执行
      运行命令
      Bash脚本
      进程管理
    代码智能
      代码搜索
      符号查找
      引用分析
      依赖分析
      代码诊断
```

每个工具都包含：
- **输入校验**：使用 Zod schema 定义参数
- **权限模型**：定义所需权限级别
- **执行逻辑**：实际功能实现

---

### 5. 安全与权限

#### 7 种权限模式

```mermaid
flowchart LR
    subgraph 权限光谱[权限控制光谱]
        P1[默认询问] --> P2[自动允许]
        P2 --> P3[自动拒绝]
        P3 --> P4[只读模式]
        P4 --> P5[沙箱模式]
        P5 --> P6[黑名单]
        P6 --> P7[白名单]
    end
```

| 模式 | 行为 | 使用场景 |
|:---|:---|:---|
| 默认询问 | 每项操作都需要用户确认 | 默认安全模式 |
| 自动允许 | 自动批准所有操作 | 信任的环境 |
| 自动拒绝 | 自动拒绝所有操作 | 高风险操作 |
| 只读模式 | 仅允许读取，禁止写入 | 代码审查 |
| 沙箱模式 | 限制访问范围 | 测试环境 |
| 黑名单 | 禁止特定操作 | 安全管理 |
| 白名单 | 仅允许特定操作 | 严格管控 |

#### Checkpoints 机制

```mermaid
sequenceDiagram
    participant Agent
    participant Checkpoint
    participant 文件系统
    
    Note over Agent: 准备编辑文件
    Agent->>Checkpoint: 请求创建快照
    Checkpoint->>文件系统: 备份当前文件
    文件系统-->>Checkpoint: 备份完成
    Checkpoint-->>Agent: 快照ID返回
    Agent->>文件系统: 执行文件编辑
    Note over Agent: 需要回滚
    Agent->>Checkpoint: 请求恢复快照
    Checkpoint->>文件系统: 恢复文件
    文件系统-->>Checkpoint: 恢复完成
    Checkpoint-->>Agent: 回滚完成
```

---

### 6. 状态与记忆

```mermaid
flowchart LR
    subgraph 状态管理
        A[AppState<br>全局状态] --> B[会话管理]
        B --> C[JSONL存储<br>~/.claude/projects/]
        D[MEMORY.md<br>持久记忆] --> B
        E[CLAUDE.md<br>项目知识] --> B
    end
```

- **会话存储**：JSONL 格式，支持对话恢复和分叉
- **自动记忆**：跨会话持久化用户偏好和项目知识
- **CLAUDE.md**：项目级上下文文件，自动注入

---

### 7. 扩展系统

```mermaid
flowchart TD
    subgraph 扩展生态[四层扩展体系]
        E1[MCP协议<br>Model Context Protocol]
        E2[Plugins<br>插件系统]
        E3[Skills<br>技能定义]
        E4[Hooks<br>事件钩子]
    end
    
    E1 --> A[外部工具集成]
    E2 --> B[功能增强]
    E3 --> C[自定义能力]
    E4 --> D[流程干预]
```

| 扩展方式 | 用途 | 示例 |
|:---|:---|:---|
| MCP 协议 | 连接外部数据源和工具 | 数据库、API 服务 |
| Plugins | 安装第三方功能包 | 代码质量检查 |
| Skills | 定义专业任务流程 | 代码审查、测试生成 |
| Hooks | 在特定事件触发自定义逻辑 | 提交前检查 |

---

## Agent 协作模式

### 模式决策流程图

```mermaid
flowchart TD
    A[开始：面对一个任务] --> B{任务是否复杂<br>需要多步协作？};
    
    B -- 否，简单直接 --> C[主Agent直接处理<br>（核心Agentic Loop）];
    
    B -- 是，需要拆分 --> D{是否需要多个Agent<br>并行或平等协作？};
    
    D -- 否，主要需要<br>上下文隔离或专业分工 --> E[采用 Subagents 委派模式<br>（如 Explore, Plan）];
    
    D -- 是，需要高度并行<br>或Agent间直接通信 --> F{是否需要中央<br>强控制与决策？};
    
    F -- 是，防止Agent跑偏 --> G[采用 Coordinator 模式<br>（星型拓扑，集中协调）];
    
    F -- 否，追求最高效率<br>和自主性 --> H[采用 Agent Swarms 模式<br>（蜂群拓扑，竞争认领）];
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#ccf,stroke:#333
    style E fill:#ccf,stroke:#333
    style G fill:#ccf,stroke:#333
    style H fill:#ccf,stroke:#333
```

---

### 1. 任务委派模式 (Subagents)

```mermaid
flowchart LR
    subgraph 主Agent
        M[主控Agent]
    end
    
    subgraph 子Agent池
        S1[Explore<br>探索者<br>Haiku模型]
        S2[Plan<br>规划者<br>强推理模型]
        S3[通用者<br>完整工具集]
        S4[Verification<br>验证者<br>只读]
    end
    
    M -->|委派任务| S1
    M -->|委派任务| S2
    M -->|委派任务| S3
    M -->|委派任务| S4
    S1 -->|返回结果| M
    S2 -->|返回结果| M
    S3 -->|返回结果| M
    S4 -->|返回结果| M
```

| 子Agent类型 | 模型 | 权限 | 用途 |
|:---|:---|:---|:---|
| **Explore** | Haiku | 只读 | 快速搜索和理解代码库 |
| **Plan** | 强推理模型 | 只读 | 设计架构方案和生成实施计划 |
| **general-purpose** | 全功能 | 完整 | 执行范围明确的多步骤任务 |
| **verification** | 全功能 | 只读 | 独立验证代码实现 |

**采用场景**：需要独立、专注的"助手"完成特定任务，且输出需与主对话上下文隔离时。

---

### 2. 协调者模式 (Coordinator Mode)

```mermaid
flowchart TD
    subgraph 星型拓扑
        C[Coordinator<br>无工具权限<br>仅编排能力]
        C -->|启动任务| W1[Worker 1]
        C -->|启动任务| W2[Worker 2]
        C -->|启动任务| W3[Worker 3]
        W1 -->|汇报结果| C
        W2 -->|汇报结果| C
        W3 -->|汇报结果| C
        C -->|综合决策| C
    end
```

**Coordinator 特性**：
- ❌ 被剥夺所有"动手"工具（写代码、读文件）
- ✅ 保留编排能力（启动 Worker、发送消息、停止任务）
- 🎯 像"项目经理"，必须深入理解问题
- 🚫 不能懒惰地将理解任务推给 Worker

**采用场景**：处理**极其复杂、需要集中决策**的大型项目，确保对任务流程的绝对控制。

---

### 3. 蜂群模式 (Agent Swarms)

```mermaid
flowchart TD
    subgraph 蜂群拓扑
        L[Team Lead<br>创建团队和任务列表]
        L --> T[共享任务列表]
        
        subgraph 工蜂集群
            A[Teammate A] -->|竞争认领| T
            B[Teammate B] -->|竞争认领| T
            C[Teammate C] -->|竞争认领| T
        end
        
        A <-->|Mailbox直接通信| B
        B <-->|Mailbox直接通信| C
        A <-->|Mailbox直接通信| C
    end
```

**蜂群模式特性**：
- 🔄 **去中心化**：无中央协调者
- 🏁 **竞争认领**：Teammate 竞争获取任务
- 💬 **直接通信**：通过 Mailbox 系统直接交流
- ⚡ **高度并行**：追求极致并行效率

**采用场景**：**并行度高、需要多 Agent 直接协作**的大型工程（如同时开发多个微服务）。

---

## 技术对比分析

### 与其他 Agent 框架的对比

| 特性维度 | Claude Code | LangChain / AutoGen | 关键差异 |
|:---|:---|:---|:---|
| **Agent定义方式** | **声明式** (Markdown + YAML) | **编程式** (Python/C# 类) | 无需编程即可定义Agent，用自然语言写指令 |
| **运行时** | **Bun** + 死代码消除 + 懒加载 | Node.js / Python | 启动速度更快，构建产物更小 |
| **上下文管理** | **五级渐进式压缩流水线** | 简单截断 / LLM摘要 / 向量存储 | 工程化的成本与效果平衡策略 |
| **安全模型** | **7种权限模式 + ML分类器** | 简单白名单 / 人工审批 | 更细粒度、动态的权限决策 |
| **扩展方式** | MCP + Plugins + Skills + Hooks | 通常仅插件或API | 多层次、多模式的扩展体系 |
| **会话管理** | JSONL 持久化 + 分支恢复 | 各异 | 支持完整的对话历史和分支 |
| **UI交互** | React + Ink (终端声明式UI) | 通常为命令行 | 更丰富的终端交互体验 |

---

### 核心技术优势总结

```mermaid
mindmap
  root((Claude Code<br>核心优势))
    上下文工程
      五级压缩流水线
      Prompt Cache优化
      文件系统作为上下文
    安全体系
      7种细粒度权限
      ML分类器决策
      自动Checkpoints
    协作范式
      委派模式
      协调者模式
      蜂群模式
    扩展生态
      MCP协议
      插件系统
      技能定义
      事件钩子
    性能优化
      Bun运行时
      死代码消除
      懒加载
```

---

## 总结

Claude Code 的架构是一次精彩的**价值驱动设计**实践：

1. **极简核心**：一个单线程的 ReAct 循环，保证了可预测性和可调试性
2. **精密的工程子系统**：五级上下文压缩、7种权限模式、Checkpoints 等
3. **灵活的协作范式**：从委派到协调者再到蜂群模式，覆盖不同复杂度场景
4. **开放的扩展体系**：MCP + Plugins + Skills + Hooks 四层扩展

这种设计使其在**自主执行能力、安全性以及与环境的深度集成**方面，与目前市面上多数作为"框架"或"库"存在的 Agent 项目（如 LangChain）拉开了显著差距。它是一种为**高价值、高风险的生产环境**而设计的工程化产品。

---