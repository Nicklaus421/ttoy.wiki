业界顶尖AI Agent的记忆检索系统，核心已从"把所有记忆塞进上下文"进化到了"按需检索、分层存储"的工程化阶段。下面从**分层检索架构**、**顶尖系统方案对比**和**核心技术范式**三个维度来拆解。

---

### 一、 通用架构：分层记忆与检索

当前顶尖方案的共识是，不能依赖单一的检索机制，而是构建**分层记忆系统**。不同记忆对应不同的检索策略：

| 记忆层级 | 代表系统 | 存储介质 | 检索方式 | 核心特征 |
| :--- | :--- | :--- | :--- | :--- |
| **提示词/核心记忆** | Hermes, Claude Code | 纯文本文件 (`MEMORY.md`) | 会话启动时直接加载 | 高度凝练（字符硬上限），作为稳定前缀以利用Prompt Cache |
| **情景/会话记忆** | Hermes, ccRecall | SQLite + FTS5 (全文索引) | 关键词检索 + LLM摘要 | 存储完整历史，按需检索，避免污染主上下文 |
| **语义/向量记忆** | Agentic Memory MCP, Coding Memory MCP | 向量数据库 (PostgreSQL/pgvector) | 语义相似度检索 (Embedding) | 适合模糊查询和概念关联，通常默认关闭以降低复杂度 |
| **程序/技能记忆** | Hermes, Raven Agent | 文件系统 (`/skills/`) | 按需加载/调用 | 将成功的工作流封装为可复用技能，实现"经验内化" |

---

### 二、 顶尖系统方案深度对比

#### 1. Claude Code 记忆生态（自进化系统 + ccRecall）

Claude Code 本身不内置记忆，但其生态通过**Hook机制**和**MCP协议**实现了最完整的闭环。

- **自进化系统（得物技术方案）**：通过`Stop Hook`在会话结束时触发**观测层**（捕获100%工具调用）和**提炼层**（统计模式检测+AI语义分析），自动生成"行为准则"（Instincts），并在下次会话注入。这是一个**"越用越懂你"**的系统。
- **ccRecall**：一个轻量级方案，通过`SessionStart Hook`注入历史记忆（<300 tokens），通过`SessionEnd Hook`触发后台提取。其**核心巧思**是使用`notBefore`门控机制防止过期会话被重复提取，并过滤掉子Agent的干扰。

#### 2. Hermes Agent（开源标杆：克制且工程化的四层架构）

Hermes代表了开源Agent记忆系统的最高工程水平。其设计哲学是**"稳定压倒一切"**。

- **Prompt缓存优先**：系统Prompt在会话启动时冻结（包括从`MEMORY.md`和`USER.md`读取的记忆）。会话中写入新记忆会立即落盘，但**不刷新当前会话的Prompt快照**，直到下次启动。这一设计牺牲了实时性，但稳住了Provider侧的Prompt Cache，大幅节省Token成本。
- **记忆写入机制**：采用**原子写入**（temp file + `os.replace`）防止竞态条件；写入前进行**威胁扫描**（检测Prompt Injection、隐形Unicode），防止恶意记忆污染后续所有会话。
- **技能学习闭环**：Agent自主判断（如调用工具超5次、从错误恢复）是否将当前流程封装为Skill，实现从"记忆"到"能力"的跃迁。

#### 3. Codex + Hindsight（云端化与无感注入）

针对Codex无记忆的痛点，Hindsight提供了一个生产级增强方案。

- **双Hook注入**：**Recall Hook**在用户每次Prompt前查询云端记忆库，通过`additionalContext`参数**无感注入**上下文（终端不可见）；**Retain Hook**在会话结束时抽取事实。
- **云端优先**：推荐使用Hindsight Cloud，无需本地守护进程，记忆跨机器同步，解决了本地系统的碎片化问题。

#### 4. 微软 Memora（学术级检索革新）

微软研究院的方案侧重于解决**记忆碎片化**问题，提出了全新的检索架构。

- **双组件设计**：将记忆拆分为**主要抽象**（6-8个词的核心主题短语）和**记忆值**（完整内容），以及**线索锚点**（动态生成的元数据标签）。这种解耦设计让针对同一话题的新信息可以合并，而非散落成碎片。
- **策略引导检索器**：并非一次性返回Top-K结果，而是迭代优化查询，通过线索锚点扩展范围，在信息充足时自动停止。
- **效果**：在基准测试中，Token用量减少高达**98%**，且在准确率上超越全量上下文推理。

#### 5. Coding Memory MCP（标准化的基础设施）

这是一个面向Cursor、Claude Code、Codex的**统一记忆层**。

- **混合检索**：同时支持SQLite FTS5（全文检索，对中文采用trigram策略）和可选的向量检索（Embedding，默认关闭）。
- **实体图谱**：支持构建实体间的2-hop关系，实现"扩散检索"（通过关系联想）。
- **审计与隔离**：支持Scope硬隔离（项目级/个人级）、Secret防护和完整的审计日志，适合对合规有要求的企业场景。

---

### 三、 核心技术范式总结

1.  **检索不只在"读"，更在"写"**：顶尖系统非常看重写入时的**提炼**（Extraction/Summarization）。写进去的是原子事实或行为模式，而非原始日志。检索时是查询提炼后的"高信号"内容。
2.  **工程权衡优于算法炫技**：Hermes为了缓存稳定性牺牲实时更新；Coding Memory MCP默认关闭向量检索以降低部署门槛。**检索系统的价值在于可靠性，而非功能多寡**。
3.  **从"记忆库"到"技能库"的进化**：最前沿的记忆系统（如Hermes、Raven）不再仅仅检索"发生过什么"，而是检索"怎么做"。通过提炼工作流为可执行技能（Skills），记忆系统变成了**经验系统**。
4.  **检索融合与智能停止**：现代系统倾向于融合多种信号（FTS5全文、向量语义、标量过滤），并通过Reranker优化结果排序。Memora提出的策略引导检索则更进一步，让检索本身成为一个可交互、可停止的智能过程。

参考链接：
https://ai.zhiding.cn/2026/0706/3192484.shtml#1
https://cloud.tencent.cn/developer/article/2686369#1
https://cloud.tencent.com.cn/developer/article/2698432#1
https://cloud.tencent.cn/developer/article/2699119?from=15425&frompage=seopage#1
https://www.geekpark.net/news/367030#1#1
https://www.alibabacloud.com/help/zh/analyticdb/analyticdb-for-mysql/long-term-memory-overview?spm=a2c63.p38356.0.i0#1
https://developer.cloud.tencent.cn/article/2668217
https://github.com/tznthou/ccRecall#readme#1
https://hindsight.vectorize.io/blog/2026/04/08/adding-memory-to-codex-with-hindsight
