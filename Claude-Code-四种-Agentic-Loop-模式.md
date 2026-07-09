# Claude Code 四种 Agentic Loop 模式

> 来源: [Getting started with loops — Claude Blog](https://claude.com/blog/getting-started-with-loops) (2026-06-30)
>
> Claude Code 团队对 Loop 的定义: **Agent 重复执行工作周期，直到满足停止条件。**

---

## 总览

| 维度 | 说明 |
|------|------|
| **分类依据** | 触发方式、停止条件、使用的 Claude Code 原语、适用的任务类型 |
| **核心原则** | 不是所有任务都需要复杂 Loop；从最简单方案开始，有选择地使用这些模式 |
| **选择路径** | Turn-based → Goal-based → Time-based → Proactive（复杂度递增） |

```mermaid
graph LR
    A[Turn-based<br/>回合制] -->|需要迭代验证| B[Goal-based<br/>目标驱动]
    B -->|需要定时执行| C[Time-based<br/>时间驱动]
    C -->|需要无人值守| D[Proactive<br/>主动循环]
    
    style A fill:#e1f5fe
    style B fill:#fff3e0
    style C fill:#e8f5e9
    style D fill:#fce4ec
```

---

## 四种 Loop 模式

### 1️⃣ 回合制循环（Turn-based loops）

| 属性 | 说明 |
|------|------|
| **触发方式** | 用户输入 Prompt（手动触发） |
| **停止条件** | Claude 判断任务已完成或需要更多上下文 |
| **最佳场景** | — 较短的任务<br/>— 不属于常规流程或日程的一次性工作 |
| **用量管理** | — 编写精确的 Prompt<br/>— 用 Skills 改进验证，减少回合数 |
| **复杂度** | ⭐ 最低 |

**工作机制：**

每次 Prompt 启动一个手动循环。Claude 经历完整的 **"感知 → 行动 → 验证 → 决策"** 周期：
<img width="1012" height="506" alt="image" src="https://github.com/user-attachments/assets/ed83b9f4-99fa-4e40-af17-1568bac75f5f" />


```mermaid
sequenceDiagram
    participant U as 👤 用户
    participant C as 🤖 Claude
    participant E as 🔧 外部环境<br/>(代码/文件/Shell)
    
    loop 每一轮交互
        U->>C: 发送 Prompt（新任务 / 反馈）
        activate C
        C->>E: 收集上下文（读代码、查文档）
        E-->>C: 返回上下文
        C->>E: 执行操作（编辑代码、运行命令）
        E-->>C: 返回结果
        C->>C: 检查工作质量<br/>(运行测试、语法检查)
        alt 工作完成 or 需要更多信息
            C-->>U: 返回结果 / 提出问题
            deactivate C
        else 需要继续迭代
            C->>C: 自我修正并继续
        end
    end
```

**典型场景示例：**

> 让 Claude 创建一个"点赞"按钮。它读取代码库结构 → 找到相关组件 → 修改代码 → 运行测试 → 返回"认为可行"的结果。用户手动审查后，输入下一个 Prompt 继续完善。

**优化方法：**

| 方法 | 说明 |
|------|------|
| **精确 Prompt** | 初始 Prompt 越精确，需要的回合数越少 |
| **Self-Verification** | 将手动验证步骤编码为 `SKILL.md`，让 Claude 自行端到端验证 |
| **量化标准** | 验证标准越量化，Claude 越容易自检（如"零错误"而非"看起来没问题"） |
| **工具集成** | 在 Skill 中包含工具/连接器，让 Claude **看到**、**测量**或**交互**结果 |

**Skill 验证示例：**
```yaml
---
name: verify-frontend-change
description: 端到端验证 UI 变更后才声明完成
---
# Verifying frontend changes
Never report a UI change as complete based on a successful edit alone.
Verify it the way a human reviewer would:

1. 启动开发服务器，在浏览器中打开编辑后的页面
2. 直接交互变更（点击按钮/输入框/开关），确认状态变化并截图
3. 检查浏览器控制台：无新增错误或警告
4. 使用 Chrome Devtools MCP 运行性能追踪，审计 Core Web Vitals

若任一步骤失败，修复问题并从步骤 1 重新开始 ——
不要交回部分验证通过的工作。
```

---

### 2️⃣ 目标驱动循环（Goal-based loops）— `/goal`

| 属性 | 说明 |
|------|------|
| **触发方式** | 实时手动 Prompt（含 `/goal` 指令） |
| **停止条件** | 目标达成 **或** 达到最大回合数 |
| **最佳场景** | — 具有可验证退出条件的任务<br/>— 需要多次迭代才能完成的复杂任务 |
| **用量管理** | 设定具体的完成标准和明确的回合上限，如"stop after 5 tries" |
| **复杂度** | ⭐⭐ |

**工作机制：**

使用 `/goal` 定义"完成"的样子。Claude 每次尝试停止时，**评估模型**（Evaluator Model）会检查条件是否满足 —— 不满足则送回继续工作，直到目标达成或达到指定回合数。
<img width="1012" height="525" alt="image" src="https://github.com/user-attachments/assets/747599b9-81ad-4192-8c2d-76978f4502a5" />


```mermaid
flowchart TD
    Start(["用户输入: /goal + Prompt"])
    Start --> Action[Claude 执行操作<br/>修改代码 / 运行命令]
    Action --> Check{Claude 判断<br/>是否完成?}
    Check -->|"是"| Eval["评估模型 (Evaluator)<br/>检查目标是否达成"]
    Eval --> GoalMet{"目标达成?<br/>例如: Lighthouse ≥ 90"}
    GoalMet -->|"✅ 是"| Done(["✅ 返回结果"])
    GoalMet -->|"❌ 否"| Retry{"已达最大<br/>回合数?"}
    Retry -->|"否"| Action
    Retry -->|"是"| Fail(["⚠️ 返回当前最佳结果"])
    
    style Start fill:#fff3e0
    style Done fill:#e8f5e9
    style Fail fill:#ffebee
    style Eval fill:#e3f2fd
```

**与 Turn-based 的关键区别：**

| 维度 | Turn-based | Goal-based |
|------|-----------|------------|
| **控制权** | 用户每一轮手动决策 | Claude + Evaluator 自动迭代 |
| **停止决策** | Claude 自行判断"够不够好" | 评估模型依据量化标准判断 |
| **适用性** | 简单、明确的一次性任务 | 需要多次尝试、有量化退出条件的任务 |

**确定性标准最有效：**
- 测试通过数量
- 达到特定分数阈值（如 Lighthouse 90+）
- 编译/构建成功
- 代码覆盖率达标

**示例：**
```
/goal 将首页 Lighthouse 分数提升到 90 以上，5 次尝试后停止
```

---

### 3️⃣ 时间驱动循环（Time-based loops）— `/loop` / `/schedule`

| 属性 | 说明 |
|------|------|
| **触发方式** | 指定的时间间隔（5 分钟、每小时、每天等） |
| **停止条件** | — 用户手动取消<br/>— 工作完成（PR 合并、队列清空等） |
| **最佳场景** | — 重复性工作（任务不变，输入变化）<br/>— 与外部环境/系统交互（等待 CI、Review） |
| **用量管理** | — 设置较长间隔<br/>— 基于事件而非时间来触发 |
| **复杂度** | ⭐⭐⭐ |

**两种子模式：**

#### A. 本地循环 `/loop`

在本地机器上运行，关机则停止。

```mermaid
flowchart TD
    Timer["⏱️ 定时触发<br/>例如: 每 5 分钟"] --> Task["执行任务<br/>检查 PR → 处理 Review → 修复 CI"]
    Task --> Check{"工作完成?<br/>(PR 合并/队列空)"}
    Check -->|"✅ 是"| Done(["✅ 停止"])
    Check -->|"❌ 否"| Next{"下次触发<br/>时间到?"}
    Next -->|"⏳ 等待"| Next
    Next -->|"⏲️ 到点"| Task
    
    style Timer fill:#e8f5e9
    style Done fill:#c8e6c9
```

**示例：**
```
/loop 5m check my PR, address review comments, and fix failing CI
```

#### B. 云端定时任务 `/schedule`

将循环移至云端，关机不影响执行。

```mermaid
flowchart TD
    Scheduler["☁️ 云端调度器<br/>(Anthropic 托管)"] -->|定时触发| Routine["执行例行任务"]
    Routine --> Check{"工作完成?"}
    Check -->|"✅ 是"| Done["✅ 任务完成<br/>等待下次调度"]
    Check -->|"❌ 否"| Auto{"Auto Mode<br/>是否开启?"}
    Auto -->|"✅ 是"| Routine
    Auto -->|"❌ 否"| Wait["等待用户确认后继续"]
    Wait --> Routine
    
    style Scheduler fill:#e3f2fd
    style Routine fill:#e8f5e9
```

**典型应用场景：**

| 场景 | 示例 |
|------|------|
| **日常汇总** | 每天早上 9 点总结 Slack 消息 |
| **CI 监控** | 每 10 分钟检查 CI 状态，失败时自动修复 |
| **PR 维护** | 定期检查 PR Review 状态，处理反馈 |
| **依赖升级** | 每周检查依赖更新，自动升级并运行测试 |

---

### 4️⃣ 主动循环（Proactive loops）— 事件驱动 + 多 Agent 编排

| 属性 | 说明 |
|------|------|
| **触发方式** | 事件或计划触发，**无需实时人工参与** |
| **停止条件** | — 每个子任务达成目标后退出<br/>— 例行程序本身持续运行直到被关闭 |
| **最佳场景** | 定义良好的重复性工作流：Bug 报告、Issue 分类、迁移、依赖升级等 |
| **用量管理** | — 将例行任务路由到更小、更快的模型<br/>— 用最强模型做判断和审核 |
| **复杂度** | ⭐⭐⭐⭐ 最高 |

**架构总览：**
<img width="1012" height="536" alt="image" src="https://github.com/user-attachments/assets/c16a4688-4466-478c-9020-d62998df345f" />


```mermaid
flowchart LR
    Trigger["⚡ 触发源<br/>定时 / Slack / Webhook"] --> Router["🔀 路由 & 分类<br/>(较小/较快模型)"]
    
    subgraph "并发工作区 (Parallel Worktrees)"
        W1["方案 A<br/>Agent 1"]
        W2["方案 B<br/>Agent 2"]
        W3["方案 C<br/>Agent 3"]
    end
    
    Router --> W1
    Router --> W2
    Router --> W3
    
    W1 --> Judge["⚖️ 对抗性审查<br/>(最强模型)"]
    W2 --> Judge
    W3 --> Judge
    
    Judge -->|"通过"| Merge["📦 合并 & 部署"]
    Judge -->|"拒绝"| Feedback["🔄 反馈给 Agent 改进"]
    Feedback --> W1
    
    Merge --> Done["✅ 完成"]
    
    style Trigger fill:#fce4ec
    style Router fill:#fff3e0
    style Judge fill:#e3f2fd
    style Merge fill:#e8f5e9
```

**完整工作流示例：**

处理用户反馈的 Agent 巡检流水线：

```mermaid
flowchart TD
    Schedule["📅 /schedule every hour"] --> Check["🔍 检查 #project-feedback<br/>查找新的 Bug 报告"]
    Check --> Found{"有新报告?"}
    Found -->|"❌ 无"| Schedule
    Found -->|"✅ 有"| Triage["📋 分类 & 标记<br/>(较小模型)"]
    
    Triage --> Assign["分配修复任务"]
    
    subgraph "修复阶段"
        Fix1["🛠️ Agent 1<br/>修复 Bug A"]
        Fix2["🛠️ Agent 2<br/>修复 Bug B"]
    end
    
    Assign --> Fix1
    Assign --> Fix2
    
    Fix1 --> Review1["👁️ Agent 3 (Judge)<br/>对抗性审查方案 A"]
    Fix2 --> Review2["👁️ Agent 3 (Judge)<br/>对抗性审查方案 B"]
    
    Review1 -->|"拒绝"| Fix1
    Review1 -->|"通过"| Merge1["✅ 提交 PR"]
    Review2 -->|"拒绝"| Fix2
    Review2 -->|"通过"| Merge2["✅ 提交 PR"]
    
    Merge1 --> Respond["💬 回复报告者"]
    Merge2 --> Respond
    Respond --> Schedule
    
    style Schedule fill:#fce4ec
    style Triage fill:#fff3e0
    style Review1 fill:#e3f2fd
    style Review2 fill:#e3f2fd
```

**完整 Prompt 示例：**

```
/schedule every hour: check #project-feedback for bug reports.
/goal: don't stop until every report found this run is triaged, actioned, and responded to.
When fixing a bug, use a workflow to explore three solutions in parallel worktrees
and have a judge adversarially review them.
```

**使用的原语组合：**

| 原语 | 作用 |
|------|------|
| `/schedule` | 定时启动检查（云端运行） |
| `/goal` + Skills | 定义完成标准和验证方法 |
| Dynamic Workflows | 编排多 Agent：分类 → 修复 → 审核 |
| Auto Mode | 自动运行，无需每次请求许可 |

---

## 四种模式对比总表

```mermaid
quadrantChart
    title Loop 模式选型矩阵
    x-axis "触发频率 (低 → 高)"
    y-axis "自动化程度 (低 → 高)"
    quadrant-1 "需要投入: 高频自动化"
    quadrant-2 "理想区: 自动化闭环"
    quadrant-3 "起步区: 手动驱动"
    quadrant-4 "需要投入: 低频自动化"
    "Turn-based": [0.2, 0.15]
    "Goal-based": [0.3, 0.45]
    "Time-based": [0.65, 0.5]
    "Proactive": [0.85, 0.85]
```

| 模式 | 触发方式 | 自动化程度 | 适用复杂度 | Token 消耗 | 人工参与 |
|------|----------|------------|-----------|-----------|---------|
| **Turn-based** | 用户 Prompt | ❌ 低 | 简单 | 低 | 每轮都需要 |
| **Goal-based** | `/goal` 指令 | 🔶 中 | 中等 | 中 | 定义目标即可 |
| **Time-based** | 定时器 | 🔶 中高 | 重复性 | 中高 | 监控结果 |
| **Proactive** | 事件/计划 | ✅ 高 | 复杂工作流 | 高 | 仅异常介入 |

---

## 维护代码质量

Loop 的输出质量取决于其周围系统。在设计系统时：

```mermaid
flowchart LR
    subgraph "质量保障体系"
        A["🧹 整洁代码库<br/>模式和约定清晰"] --> B["✅ 自检能力<br/>Skills 编码标准"]
        B --> C["📚 文档可达<br/>最佳实践文档"]
        C --> D["👁️ 双 Agent 审核<br/>Code Review Agent"]
    end
    
    D --> E["🔄 持续改进<br/>将个案问题编码为系统规则"]
    
    style A fill:#e8f5e9
    style B fill:#e3f2fd
    style C fill:#fff3e0
    style D fill:#fce4ec
    style E fill:#f3e5f5
```

| 原则 | 说明 | 实践 |
|------|------|------|
| **保持代码库整洁** | Claude 遵循代码库中已有的模式和约定 | — 一致的代码风格<br/>— 清晰的目录结构<br/>— 完善的测试 |
| **让 Claude 能自检** | 用 Skills 编码"好"的标准 | — Skill 中定义验证步骤<br/>— 包含量化指标<br/>— 端到端测试 |
| **文档易获取** | 框架和库文档保持最新最佳实践 | — 项目 README 完整<br/>— 架构决策记录 (ADR)<br/>— CLI 使用示例 |
| **双 Agent 审核** | 新鲜上下文更无偏，不受主 Agent 推理影响 | — 内置 `/code-review` Skill<br/>— GitHub Code Review 集成<br/>— 对抗性审查 (Adversarial Review) |
| **编码到系统层面** | 当结果不达标，不只修复问题，还要改进系统 | — 更新 Skills<br/>— 补充测试用例<br/>— 更新文档约定 |

---

## Token 用量管理

```mermaid
flowchart LR
    subgraph "Token 优化策略"
        S1["🎯 选对原语和模型"] --> S2["📏 定义清晰边界"]
        S2 --> S3["🧪 小范围试跑"]
    end
    
    S1 --> D1["小任务 → 小模型<br/>无需多 Agent"]
    S2 --> D2["明确完成标准<br/>设回合上限"]
    S3 --> D3["观察 Token 消耗<br/>调整间隔和阈值"]
    
    style S1 fill:#e3f2fd
    style S2 fill:#fff3e0
    style S3 fill:#e8f5e9
```

| 策略 | 说明 | 具体做法 |
|------|------|----------|
| **选对原语和模型** | 小任务不需要多 Agent 或复杂 Loop | — 简单文件编辑 → Turn-based<br/>— 批量操作 → 较小模型<br/>— 复杂判断 → 最强模型 |
| **定义清晰的停止标准** | 明确"完成"的样子，让 Claude 尽早得出结论 | — `/goal` 配合量化指标<br/>— 设 `stop after N tries`<br/>— 避免过早停止 (too early) |
| **试验性运行** | 上线前先试跑，观察消耗 | — 先小范围跑几次<br/>— 监控每次调用的 Token<br/>— 调整间隔和阈值后再上线 |

---

## 决策速查表

```mermaid
flowchart TD
    Q1{"任务是否<br/>一次性能完成?"}
    Q1 -->|"✅ 是"| Turn["回合制 (Turn-based)<br/>直接 Prompt 即可"]
    Q1 -->|"❌ 否"| Q2{"需要多次迭代<br/>达到特定标准?"}
    
    Q2 -->|"✅ 是"| Goal["目标驱动 (/goal)<br/>定义量化标准"]
    Q2 -->|"❌ 否"| Q3{"任务是否<br/>定时重复?"}
    
    Q3 -->|"✅ 是"| Q4{"需要<br/>无人值守?"}
    Q3 -->|"❌ 否"| Turn
    
    Q4 -->|"❌ 否"| Time["时间驱动 (/loop)<br/>本地定时循环"]
    Q4 -->|"✅ 是"| Proactive["主动循环 (/schedule)<br/>云端自动化"]
    
    style Turn fill:#e1f5fe
    style Goal fill:#fff3e0
    style Time fill:#e8f5e9
    style Proactive fill:#fce4ec
```
