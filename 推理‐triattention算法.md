## attention
内容参考：https://www.orczhou.com/index.php/2025/12/understanding-llm-attention/
### attention数学计算：

<img alt="image" src="https://github.com/user-attachments/assets/16f2b695-e91f-436f-8e20-cd8860e8b915" />

## multi-head attention

<img alt="image" src="https://github.com/user-attachments/assets/2dc23b98-08dc-479d-b456-ba9c0d0653ff" />

<img alt="image" src="https://github.com/user-attachments/assets/23952962-02f3-40e2-bd7c-5438b5fa2170" />

## MQA GQA 和 MLA

MQA（多查询注意力，Multi-Query Attention）是一种大语言模型中优化Transformer解码速度的重要技术。它通过让所有的查询头（Query Heads）共享唯一的一组键（Key）和值（Value）头，大幅减少了KV Cache显存占用并提升了推理速度，但是共享 K/V 可能会带来微小的模型精度或表达能力损失。
......

GQA（Grouped-Query Attention，分组查询注意力）是一种介于多头注意力（MHA）和多查询注意力（MQA）之间的注意力机制，其核心是通过将查询头（Query heads）分组并共享键值头（KV heads）来大幅减少推理时的显存带宽压力，同时保持接近MHA的模型精度。
......

Multi-Head Latent Attention (MLA) 是 DeepSeek-V3模型中用于高效推理的核心注意力机制。MLA 通过低秩联合压缩技术减少了推理时的键值（KV）缓存，从而在保持性能的同时显著降低了内存占用。
......

## triattention

论文地址：https://arxiv.org/pdf/2604.04921

论文核心是提出一种新的 KV cache 压缩方法，针对长推理场景下 KV cache 内存爆炸的问题。

---                                                                                                                                                     
### 核心问题                                                                                                                                          
                                                                                                                                                          
  LLM 做长推理（chain-of-thought）会产生数万 token 的序列，KV cache 随序列长度线性增长，成为严重的内存瓶颈。                                              
                                                                                                                                                          
  现有方法的缺陷：主流 KV cache 压缩方法（H2O、SnapKV、R-KV 等）使用 post-RoPE 空间的 attention score 来估计 key 的重要性。但 RoPE 会让 query             
  向量随位置旋转，导致只有最近几个 query 的方向是"对的"，可用的观测窗口极小（~25 个 query）。这意味着一个 token 如果在这个短窗口内没被 attend             
  到，就会被永久驱逐，即使之后它变得关键。                                                                                                                
                                                                                                                                                          
  ---                                                                                                                                                     
### 核心发现：Q/K Concentration（Q/K 聚集性）                                                                                                           
                                                                                                                                                          
  #### 观察                                                                                                                                                  
                                                                                                                                                          
  在 pre-RoPE 空间（即施加 RoPE 旋转之前），Q 和 K 向量在大部分 attention head                                                                            
  中高度集中在固定的非零中心附近。这种聚集性跨位置、跨上下文、跨模型架构都稳定存在。                                                                      
                                                                                                                                                          
  量化指标：Mean Resultant Length (MRL)                                                                                                                   
  R = ||E[q]|| / E[||q||]
  - R → 1：完美聚集（所有向量方向几乎相同）                                                                                                               
  - R → 0：均匀分散                                                                                                                                       
                                                                                                                                                          
  在 Qwen3-8B 上，约 90% 的 head 的 R > 0.95。                                                                                                            
                                                                                                                                                          
  数学推导：从聚集性到三角级数                                                                                                                            
                                                                                                                                                          
  把 RoPE 用复数形式写出来，一个 frequency band f 上的 attention logit 是：                                                                               
                                                                                                                                                        
  logit(q, k) = Σ_f ||qf||·||kf||·cos(ω_f·Δ + φ_f)                                                                                                        
                                                                                                                                                          
  其中 Δ = p_q - p_k 是 Q-K 距离，φ_f = arg(q_f) - arg(k_f)。                                                                                             
                                                                                                                                                          
  如果 Q/K 高度聚集，可以用它们的中心近似 q_f ≈ E[q_f], k_f ≈ E[k_f]，得到：                                                                              
                                                                                                                                                        
  logit(Δ) ≈ Σ_f ||E[q_f]||·||E[k_f]||·cos(ω_f·Δ + φ_f)                                                                                                   
                                                                                                                                                          
  这是一个只与 Q-K 距离 Δ 有关的三角级数（trigonometric series）。不同 head 的 Q/K 中心决定了不同的系数，从而产生不同的
  "attention vs 距离"曲线——有的偏好近距离（local attention），有的偏好远距离（attention sinks）。                                                                       
                                                                                                                                                          
  #### 验证                                                                                                                                                    
   
  论文用三角级数从 Q/K 中心预测 attention logit，与实际的 attention logit 计算 Pearson 相关系数，在 Qwen3-8B 上平均 r > 0.5，部分 head 达到               
  0.72-0.9。这证明 attention 模式确实可以从中心向量预测。                                                                                               
                                                                                                                                                          
  ---                                                                                                                                                   
### TriAttention 方法
                       
  整体流程：离线校准 → scoring → 剪枝
                                                                                                                                                          
#### 离线校准                                                                                                                                             
                                                                                                                                                          
  从一小段校准数据中计算每个 head 每个 frequency band 的：                                                                                                
  - Q 中心 E[q_f]（复数，含方向和幅度）                                                                                                                 
  - Q 范数期望 E[||q_f||]                                                                                                                                 
  - 每个 band 的聚集度 R_f                                                                                                                              
                                                                                                                                                          
  这些都是模型固有属性，与校准数据的具体内容无关。                                                               
                                                                                                                                                          
#### 重要性评分函数                                                                                                                                       
                                                                                                                                                          
  三角级数分数 S_trig：                                                                                                                                   
  S_trig(k, Δ) = Σ_f ||E[q_f]||·||k_f||·cos(ω_f·Δ + φ_f)                                                                                                
  用 Q 中心代理未来 query，评估 key 在不同距离下能获得的 attention。                                                                                      
                                                                                                                                                          
  范数分数 S_norm：                                                                                                                                       
  S_norm(k) = Σ_f (1 - R_f)·E[||q_f||]·||k_f||                                                                                                            
  对聚集度低的 head 提供补充信号，用 (1 - R_f) 加权。                                                                                                     
                                                                                                                                                          
  自适应融合：S(k, Δ) = S_trig(k, Δ) + S_norm(k)                                                                                                          
                                                                                                                                                          
  多偏移聚合：由于未来 query 的位置未知，在多个未来偏移 D = {1, 2, 4, ..., 2^16} 上计算平均值：                                                           
  S̃(k) = (1/|D|) Σ_{δ∈D} S(k, Δ+δ)                                                                                                                        
                                                                                                                                                          
#### KV Cache 剪枝                                                                                                                                        
                                                                                                                                                          
  - 每 128 token 触发一次剪枝                                                                                                                             
  - 保留 top-B 个 key，驱逐其余                                                                                                                           
  - GQA 场景：对每个 KV head 共享的多个 query head 的分数做 z-score 归一化后取 max 聚合 

  ---                                                                                                                                                     
#### 实验结果                                                                                                                                            
                                                                                                                                                          
  ┌────────────────────────┬────────────────┬──────────────┬────────────────────────────────────────────┐
  │          指标          │ Full Attention │ TriAttention │                    提升                    │                                                 
  ├────────────────────────┼────────────────┼──────────────┼────────────────────────────────────────────┤                                               
  │ AIME25 准确率          │ 40.8%          │ 40.8% (匹配) │ 2.5× throughput 或 10.7× KV 内存 reduction │                                                 
  ├────────────────────────┼────────────────┼──────────────┼────────────────────────────────────────────┤                                               
  │ AIME25 (2048 budget)   │ —              │ 32.9%        │ R-KV 仅 17.5%                              │                                                 
  ├────────────────────────┼────────────────┼──────────────┼────────────────────────────────────────────┤                                                 
  │ MATH 500 (1024 budget) │ 69.6%          │ 68.4%        │ 6.3× throughput 提升                       │                                                 
  ├────────────────────────┼────────────────┼──────────────┼────────────────────────────────────────────┤                                                 
  │ AIME24 (2048 budget)   │ 57.1%          │ 42.1%        │ R-KV 仅 25.4%                              │                                               
  └────────────────────────┴────────────────┴──────────────┴────────────────────────────────────────────┘                                                 
                                                                                                                                                        
  在 DFS 递归记忆保持测试中，TriAttention 在 depth ≤ 16 时接近 Full Attention，而 R-KV 在 depth 16 时准确率从 61% 暴跌到 31%。                            
                                                                                                                                                        
  消融实验关键结论                                                                                                                                        
                                                                                                                                                        
  - 去掉 S_trig：AIME24 从 42.1% → 18.8%（-23.3pp），说明距离偏好信息至关重要                                                                             
  - 去掉自适应加权 R：AIME24 从 42.1% → 41.3%（-0.8pp），说明 MRL 加权起正向作用                                                                        
  - 跨域校准（用代码数据校准、在数学上测试）：效果相当，说明 Q/K 统计量是模型固有属性 

#### 与现有方法的系统对比                                                                                                                                
                                                                                                                                                          
  vs. 标准 Attention (Full Attention)
                                                                                                                                                          
                                                                        
  │          │    Full Attention     │              TriAttention              │                                                                           
  ├──────────┼───────────────────────┼────────────────────────────────────────┤                                                                           
  │ 复杂度   │ O(n²) 计算, O(n) 内存 │ O(n) 内存（压缩后）, O(n) scoring 开销 │      
  │ KV 存储  │ 所有 token            │ top-B 个（B << n）                     │                                                                             
  │ 准确率   │ 上界                  │ 接近匹配（长推理场景）                 │                                                                                 
  │ 适用场景 │ 无限制                │ 长序列推理加速                         │       

  vs. 现有 Sparse Attention 方法                                                                                                                          
                                                                                                                                                
  │         方法          │                 核心思想                  │                 关键局限                   │                                         
  ├──────────────────────┼──────────────────────────────────────────┼───────────────────────────────────────────┤                                         
  │ StreamingLLM         │ 保留 sink tokens + sliding window         │ 固定规则，不依赖内容                         │ 
  │ H2O                  │ 累积历史 attention score 找 heavy-hitter   │ post-RoPE，观测窗口小                       │                                         
  │ SnapKV               │ 局部窗口内计算 attention 并聚合             │ post-RoPE，不稳定                           │                                         
  │ R-KV                 │ 最近 query attention + 冗余检测            │ 仅约 50% 的 Full Attention 准确率            │                                        
  │ VATP                 │ 加入 value norm 补充 attention score       │ 在 post-RoPE 空间，方向信息被位置旋转污染      │                                         
  │ TriAttention（本文）  │ pre-RoPE 空间的 Q/K 聚集性 + 三角级数        │ 需离线校准（开销极小）                       │                                         
                                                                                                                                                        
#### 核心突破点                                                                                                                                              
                                                                                                                                                        
  TriAttention 与所有现有方法最本质的区别：                                                                                                               
                                                                                                                                                        
  1. 空间不同：现有方法都在 post-RoPE 空间操作，query 随位置旋转导致观测窗口极窄。TriAttention 转向 pre-RoPE 空间，Q/K 向量不随位置变化，稳定可靠。       
  2. 预测 vs. 观测：现有方法是"观测"过去几个 step 的 attention score 来推断重要性，是后验的。TriAttention 用三角级数直接从 Q/K 中心"预测"不同距离 key   
  的重要性，是先验的。                                                                                                                                    
  3. 数学基础：将 attention logit 简化为三角级数，揭示了 attention 模式与 Q-K 距离之间的解析关系——attention 偏好什么样的距离，完全由 Q/K 中心决定。     
  4. 跨架构通用性：不仅在标准 GQA 架构上有效，在 MLA（Multi-head Latent Attention）架构上同样成立（96.6% 的 MLA head 的 R > 0.95）。 

#### 局限与未来工作                                                                                                                                      
                                                                                                                                                          
  - 当前没有专用推理 kernel，scoring 还有进一步加速空间
  - 可以扩展到 coding、agent 等更多领域                                                                                                                   
  - 可以探索 head-specific budget 等更精细的压缩策略   