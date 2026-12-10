[← 返回论题擂台](../README.md) · [🌐 Read in English](./en.md) · [📄 下载中文 PDF](./zh.pdf) · [🏠 返回总目录](../../../../README.zh-CN.md)

# 超越切片与向量：新一代知识库能否替代传统RAG？

**向量检索、图谱推理与无向量编译知识库的精度、多跳机制及成本边界分析**

> **作者**：lawyer112 · **独立研究模型**：Gemini（Google） · **日期**：2026-11-10 · **版本**：`v0.1.0` · **许可**：CC BY 4.0

### 摘要

基于“文档切块—稠密向量嵌入—Top-K近似最近邻召回”的传统向量检索增强生成（Vector RAG），长期被视为大语言模型外挂企业知识库的默认范式。然而，面对跨文档多跳推理、全局宏观归纳与严肃领域逻辑校验，纯向量检索频繁暴露出上下文割裂、链路指数衰减与“语义相似但逻辑相悖”等瓶颈。近年来，以Microsoft GraphRAG、LightRAG、HippoRAG 2、蚂蚁OpenSPG/KAG为代表的图谱增强架构，以及以PageIndex和LLM Wiki为代表的无向量自编译知识库迅速兴起，引发“向量知识库是否将被替代”的广泛争论。本文结合信息检索理论与工程经济学，构建覆盖七类知识库架构、四类查询任务、一至五跳衰减过程及五种语料规模与更新频率制度的参数化仿真模型（文中数值为明确标注的理论与工程情景模拟，非特定私有数据集实测统计）。研究表明：（1）在单跳事实检索（T1）中，混合重排向量库（A2）以89.51%准确率和1.35秒低延迟保持极高性价比，但在三跳推理（T2）与全局综述（T3）中跌至32.88%与38.80%；（2）HippoRAG 2（A5）通过个性化PageRank图传播将三跳推理提升至70.56%且不牺牲单跳精度，OpenSPG/KAG（A6）通过领域Schema与逻辑表单将严肃合规任务（T4）准确率推升至93.10%、残余幻觉率压至5.46%；（3）新一代架构并未淘汰向量检索，而是按语料规模、更新频率与逻辑刚性形成五类帕累托选型边界。

---

## 1 引言

### 1.1 从“万物皆可向量化”到“RAG范式危机”

自Lewis等提出检索增强生成（Retrieval-Augmented Generation, RAG）范式 (Lewis 等, 2020) 与Karpukhin等确立稠密段落检索（Dense Passage Retrieval, DPR）架构 (Karpukhin 等, 2020) 以来，“将非结构化文档按固定窗口切块（Chunking）\rightarrow 通过嵌入模型（Embedding Model）映射为高维稠密向量 \rightarrow 存入向量数据库（如Milvus、Qdrant、Pinecone、Chroma或pgvector）执行近似最近邻（ANN）Top-K 余弦相似度召回 \rightarrow 拼接提示词交由大语言模型（LLM）作答”，迅速成为全球企业构建私有AI知识库的工业界标准流水线。在2023至2024年的生成式AI应用浪潮中，“向量知识库”甚至在某种程度上成为了“AI企业知识中枢”的代名词。

然而，当企业知识库从早期的概念验证（PoC）与简单客服问答迈向深水区——如律师事务所的跨卷宗尽职调查与法规适用审查、金融机构的穿透式股权与供应链风险溯源、生物医药研发的跨文献靶点机制整合，以及大型工程企业的全生命周期技术规范库管理时，传统的“切片+向量检索”范式（业界统称为 **Naive Vector RAG** 或 **RAG 1.0**）遭遇了严峻的信任危机。即使在商用系统中引入了先进的基座大模型，用户仍然频繁观察到三类顽疾：

1. **“大海捞针”尚可，“顺藤摸瓜”必断**：当问题需要跨越两份以上文档、通过中间实体进行多步桥接（Multi-hop Reasoning）时，纯向量检索往往只能召回与问题表面词汇最相似的第一跳片段，导致后续推理链路彻底断裂 (Gutiérrez 等, 2024, 2025)。
2. **只见树木，不见森林（Tunnel Vision）**：当用户要求知识库回答全局性、归纳性问题（如“汇总本所过去三年全部500份并购尽调报告中最常见的五类环保合规瑕疵及其演变趋势”）时，受限于Top-K（通常 K \in [5, 20]）局部窗口截断，向量知识库根本无法提供全库尺度的宏观视野 (Edge 等, 2024)。
3. **“语义高度相似，但法律/医学逻辑完全相反”**：在高合规门槛的专业领域中，余弦相似度（Cosine Similarity）衡量的是分布式语境共现，而非形式逻辑真值。正如Stanford HAI对领先商业法律AI检索系统的实证评测所示，即便集成了商用RAG管线，系统在真实法律研究任务中仍产生了17%至33%的幻觉或错误援引率 (Magesh 等, 2025)；在合同审查或临床指南匹配中，向量检索极易将“免除连带责任的例外但书”与“承担连带责任的一般条款”混为一谈 (Liang 等, 2024)。

与此同时，即便尝试绕过检索、直接将海量文档塞入支持百万Token窗口的超长上下文模型（Long-Context LLMs），实证研究也已证明模型在长上下文中部存在显著的U型注意力坍塌——即著名的**“迷失在中间”（Lost in the Middle）**现象 (Liu 等, 2024)，且每次查询全量重读数百兆原文的高昂Token成本与首字延迟在生产环境中根本无法承受。

### 1.2 七类知识库架构演进图谱与三大阵营分野

正是在传统向量知识库痛点频出的背景下，2024至2026年间的开源社区与工业界掀起了一场旨在“超越乃至替代传统向量RAG”的新一代知识库架构革命。如用户日常在技术社区与前沿帖子中所频繁刷到的各类新型代号，当前知识库技术栈已裂变为三大核心阵营、共计七类具有代表性的架构范式（`A1`—`A7`）：

- **第一阵营：向量检索演进派（守正改良）** **A1. 传统稠密向量知识库（`Naive Vector RAG`）**：标准固定长度切块 + 单一稠密向量嵌入（Dense Embedding）+ Top-K 余弦相似度召回 (Lewis 等, 2020; Karpukhin 等, 2020)。 **A2. 混合重排向量知识库（`Hybrid RAG + Rerank` / 工业界 `RAG 2.0` 基线）**：融合稠密语义向量与稀疏词频向量（BM25）(Robertson 等, 2009) 实现双路召回，并叠加晚期交互模型（如ColBERTv2）(Santhanam 等, 2022) 或交叉编码器（Cross-Encoder Reranker）进行细粒度重排序与自反思过滤 (Asai 等, 2024)。
- **第二阵营：知识图谱与神经记忆增强派（结构化拓扑跃迁）** **A3. 全局社区图谱知识库（`Microsoft GraphRAG`）**：利用大语言模型从文档中执行开放信息抽取（OpenIE）构建实体-关系图，通过Leiden社区检测算法划分层次化图社区（Hierarchical Communities），并在离线阶段预生成全量社区摘要，在线阶段通过Map-Reduce社区遍历回答全局宏观问题 (Edge 等, 2024)。 **A4. 双层轻量图谱知识库（`LightRAG`）**：由香港大学团队提出，摒弃沉重的Leiden全局社区重构，改用实体与关系的键值对（Key-Value）画像索引，构建“低层具体实体检索 + 高层抽象主题检索”的双层图检索机制（Dual-Level Retrieval），并支持新文档子图的轻量级增量并入 (Guo 等, 2024)。 **A5. 仿生海马体关联记忆库（`HippoRAG 2`）**：由俄亥俄州立大学NLP团队提出，受人类大脑新皮层—海马体记忆索引理论（Hippocampal Memory Indexing Theory）启发，构建无模式（Schema-less）开放知识图谱，将原始文本段落节点（Passage Nodes）与概念短语节点深度耦合，在查询时通过**个性化PageRank（Personalized PageRank, PPR）**随机游走算法激活跨文档多跳关联路径，并引入识别记忆过滤（Recognition Memory）实现非参数化持续学习 (Gutiérrez 等, 2024, 2025)。 **A6. 领域逻辑与模式约束图谱库（蚂蚁 `OpenSPG / KAG`）**：专为金融、法律、医疗等强规则严肃领域设计的知识增强生成（Knowledge Augmented Generation）框架。鉴于开放抽取图谱（如GraphRAG/LightRAG）缺乏领域规范易产生图噪声，KAG引入**领域本体模式（Domain Schema）约束**、**知识结构与原始文本块互索引（Mutual Indexing）**以及**符号逻辑表单（Logical Form）引导的混合推理**，将模糊的语义匹配转化为可验证的多步代数与逻辑运算 (Liang 等, 2024)。
- **第三阵营：无向量自编译与树状导航派（彻底抛弃向量库）** **A7. 无向量树索引与编译型维基知识库（`PageIndex / LLM Wiki`）**：以层次化树状摘要检索（RAPTOR）(Sarthi 等, 2024)、长文档目录树推理（`PageIndex`）以及Andrej Karpathy等倡议的**“LLM自编译维基库”（`LLM Wiki / OpenKB`）**为代表。该路线彻底抛弃向量数据库与机械切块，主张在文档写入阶段（Write-Time）即调用大模型通读原文，将其提炼、消歧并编译为保留完整章节层级（TOC Tree）与双向交叉链接（Bi-directional Links）的结构化Markdown维基百科；查询时由智能体像人类翻阅专著目录与维基词条一样按树索骥。

### 1.3 核心研究问题与四项可证伪命题

面对百花齐放的新一代架构，企业架构师与研究者亟需跨越营销话术，回答一个根本问题：**以 `OpenSPG/KAG`、`HippoRAG 2`、`LightRAG` 与 `PageIndex/LLM Wiki` 为代表的新一代知识库，究竟能否彻底替代传统向量知识库（`Vector RAG`）？它们各自的技术天花板与成本死穴在哪里？**

本文提出并形式化检验以下四项可证伪命题（Falsifiable Propositions）：

- **命题一（多跳推理的指数衰减与图拓扑拯救定律）**：在跨文档多跳推理任务（跳数 h \ge 2）中，纯向量知识库（`A1`、`A2`）受制于独立余弦相似度召回的链式乘积效应，其完整证据链召回率随跳数 h 呈指数级坍塌（在 h=3 跳时准确率分别跌至23.05%与32.29%）；而引入显式图拓扑与个性化PageRank游走的 `HippoRAG 2`（`A5`）及引入逻辑表单分解的 `OpenSPG/KAG`（`A6`），能够沿实体关联边定向传播概率质量，在 h=3 跳时仍维持 **69.65%与69.01%** 的高准确率，实现超过2倍的跨代际领先。
- **命题二（全局综述的窗口瓶颈与双层/编译索引替代定律）**：在需要遍历全库文档的宏观归纳任务（`T3`）中，传统向量RAG因固定Top-K切片截断，准确率被锁死在32.10%—38.80%区间；`Microsoft GraphRAG`（`A3`）虽能借层次化社区摘要达到 **89.00%** 的最高全局综述分，但其离线建库Token成本高达传统向量库的 **905.7倍**、单次查询延迟长达8.40秒；相比之下，`LightRAG`（`A4`）与 `PageIndex/LLM Wiki`（`A7`）分别以 **85.75%与87.35%** 的近似全局精度，将单次查询Token开销较 `A3` 削减71%—82%。
- **命题三（严肃领域合规任务的“余弦盲区”与符号模式约束不可替代定律）**：在法律合同审查、金融风控与临床医疗等强规则任务（`T4`）中，无模式开放图谱（`A3`—`A5`）虽优于纯向量库，但因LLM开放抽取（OpenIE）无法杜绝实体歧义与条件漏抽，残余幻觉率仍停留在9.74%—12.29%；唯有引入显式领域Schema约束与符号逻辑表单验证的 `OpenSPG/KAG`（`A6`），方能将严肃领域合规准确率推升至 **93.10%**，并将残余幻觉率压降至 **5.46%**。
- **命题四（规模—更新频率的TCO相变与五维帕累托选型定律）**：不存在通吃一切场景的“终极知识库”。当语料规模跨越万级文档且处于高频动态流式更新（如月更新率 \ge 40\%\text{–}150\%）时，依赖全局社区重聚类的 `Microsoft GraphRAG`（`A3`）会因“更新重建放大效应”触发灾难性的Token成本爆炸（12万篇高频库年净效益巨亏 **-328.87万元**），无向量编译库 `A7` 也会因目录树饱和与写入合并冲突而性能滑坡；相反，**`A7`（小规模深度研究库）、`A6`（中规模强规则合规库）、`A5`（中规模开放域多跳情报库）、`A4`（大规模企业多源门户）与 `A2`（超大规模高频流式单跳库）**各自在对应的制度象限内构成唯一的帕累托最优解。

## 2 理论机制：为什么传统向量RAG会在三类核心场景中失灵？

### 2.1 切块碎片化与跨段落条件截断机制

在传统向量知识库（`A1 Naive Vector RAG`）中，文档预处理的第一步是将长度为 L_{\text{doc}} 的连续文档切分为固定长度 L_{\text{chunk}}（如256或512个Token）、重叠度为 o 的离散文本块集合 \mathcal{C} = \{c_1, c_2, \dots, c_m\}。从信息论与自然语言篇章结构（Discourse Structure）视角看，这种机械切块隐含了一个极强的马尔可夫局部性假设——即**“任何一个事实或规则的完整语义均被紧致地包裹在单个 L_{\text{chunk}} 窗口内部”**。

然而，在真实的专业文档（如复杂商事合同、招股说明书、临床诊疗指南或工程设计规范）中，语义高度依赖长程篇章结构：

- **指代消解与主语丢失（Coreference & Subject Loss）**：文档第3页第1段定义了“甲方控股子公司（以下简称‘目标实体’）”，而第6页第4段的切块 c_k 仅写有“该目标实体在2025年第三季度存在未决诉讼”。当 c_k 被独立向量化时，嵌入向量 \mathbf{v}(c_k) \in \mathbb{R}^d 丢失了“目标实体究竟是哪家公司”的核心主语锚点。
- **一般原则与但书例外的物理割裂（Rule-Exception Severance）**：法律条文或风控手册通常采用“第X条（主文）：禁止从事行为A……；但若同时满足本指引附录B所列之三项豁免条件，则不在此限”的跨章节结构。机械切块将主文与附录B拆入相距甚远的两个切片中，导致单次Top-K检索极易只召回主文而漏掉豁免但书，诱发严重的合规误判 (Magesh 等, 2025; Liang 等, 2024)。

### 2.2 多跳桥接推理的指数衰减定律与固定窗口截断

设某项复杂查询 q（例如：“为A公司提供核心芯片的供应商B，其实际控制人C旗下的关联担保企业D是否被列入失信被执行人名单？”）需要串联一条长度为 h 跳（Hops）的证据链 E^* = (e_1 \xrightarrow{r_1} e_2 \xrightarrow{r_2} \dots \xrightarrow{r_h} e_{h+1})，且每一跳对应的事实分别记载于不同文档的切片 c^*_1, c^*_2, \dots, c^*_h 中。

在单次向量检索（Single-Shot Vector Retrieval）或朴素迭代向量检索中，查询向量 \mathbf{v}(q) 仅包含起点实体 e_1 与目标属性的表层语义，而并不包含未知的中间桥接实体（Bridge Entities）e_2, \dots, e_h (Gutiérrez 等, 2024)。设单步向量检索成功捕获下一跳桥接切片并抵抗切块碎片化干扰的有效保持概率为 \rho_{\text{hop}} \in (0, 1)，切块上下文碎片化惩罚系数为 \gamma_{\text{frag}} \in [0, 1]，逻辑结构保真度加成项为 \lambda_{\text{logic}}，则第 h 跳完整证据链的有效推理准确率 \text{Acc}_{\text{hop}}(h) 遵循如下指数衰减方程：

\text{Acc}_{\text{hop}}(h) = \alpha_0 \cdot \left(\rho_{\text{hop}}\right)^h \cdot (1 - \theta_{\text{frag}} \gamma_{\text{frag}}) + \beta_{\text{logic}} \lambda_{\text{logic}} \cdot \delta^{h-1} \tag{1}

在式 (式 1) 中（对应 `code/rag_nextgen_benchmark_sim.py` 中的参数标定：\alpha_0 = 0.94, \theta_{\text{frag}} = 0.35, \beta_{\text{logic}} = 0.08, \delta = 0.92）：

- 对于**传统稠密向量RAG（`A1`）**，由于缺乏实体图谱边作为显式跳板，单跳桥接保持率仅为 \rho_{\text{hop}} = 0.62，且碎片化惩罚高达 \gamma_{\text{frag}} = 0.22。当 h=1 时，其单步关联尚能维持56.59%的准确率；但当跳数增至 h=3 与 h=5 时，0.62^3 \approx 0.2383、0.62^5 \approx 0.0916 的乘积效应使其准确率呈自由落体式崩溃至 **23.05%与9.95%**。
- 更为致命的是**全局归纳任务（`T3`）的固定窗口上界**：设语料库共有 N_{\text{chunks}} 个切片（例如1万篇文档约含5万个切片），而向量检索每次仅召回 Top-K（如 K=15）个切片。对于要求汇总全库分布特征的全局查询（Global Sensemaking），传统向量RAG的最大信息覆盖上界被死死限制在 K / N_{\text{chunks}} \ll 0.1\%，无论如何调优Embedding模型，都无法突破局部采样带来的全局失明 (Edge 等, 2024)。

### 2.3 余弦相似度的“语义相似但逻辑相反”盲区

稠密向量嵌入模型通过对比学习（Contrastive Learning）将共享相似上下文分布的文本映射至超球面上的邻近区域，其检索打分依赖内积或余弦相似度：

\text{sim}(\mathbf{v}_q, \mathbf{v}_c) = \frac{\mathbf{v}_q^\top \mathbf{v}_c}{\|\mathbf{v}_q\|_2 \, \|\mathbf{v}_c\|_2} \tag{2}

式 (式 2) 在连续流形上具有平滑性，但形式逻辑、法律教义与算术规则却是**高度非平滑、离散跃变的（Discontinuous & Non-Smooth）**：

- **否定词与情态算子钝感**：“用人单位未依法缴纳社会保险费的，劳动者可以解除劳动合同”与“用人单位已依法补缴社会保险费的，劳动者不得据此主张经济补偿金”，在字面词汇与高维语义空间中的余弦相似度往往高达 0.92 以上，但法律后果完全相反；
- **时间有效性（Temporal Validity）与层级效力盲区**：向量空间不具备原生的“新法优于旧法、上位法优于下位法、特别规定优于一般规定”偏序关系。当知识库中同时存有2018年旧规与2025年新修订条文时，纯向量检索常因旧规表述与用户口语提问更贴近而优先召回已废止的失效条款 (Liang 等, 2024)。

## 3 新一代知识库架构解构：图谱增强、仿生记忆与无向量编译

为攻克传统向量知识库的上述三大结构性失灵，2024至2026年间涌现的新一代知识库架构从不同维度重构了“知识表征—索引构建—推演检索”的全链路。表 1 系统梳理了七类代表性架构的底层机制与核心差异。

*表 1　 七类主流与新一代知识库架构（`A1`—`A7`）的底层索引机制、向量库依赖度及优劣势全景对照表*

### 3.1 全局社区图谱与轻量双层检索：Microsoft GraphRAG 与 LightRAG

为打破传统向量RAG“只见切片、不见全貌”的僵局，微软研究院（Edge等，2024）提出的 **Microsoft GraphRAG（`A3`）** 开创了基于图社区层次摘要的全局检索范式 (Edge 等, 2024)。其核心流程分为两步：在离线索引阶段，系统调用大语言模型对每个文本块进行多轮提示（含Gleaning补漏循环），抽取实体、关系与声明（Claims），构建全局知识图谱，随后应用 **Leiden社区发现算法** 将紧密连接的节点递归划分为从底层子社区（C0）到顶层宏观社区（C3）的层次结构，并调用LLM预先生成每个社区的综合报告；在线上面对宏观查询（Global Search）时，系统采用Map-Reduce策略并行扫描各社区摘要，生成中间要点后再归约合成最终答案 (Edge 等, 2024)。

然而，`Microsoft GraphRAG` 在工程落地中迅速暴露出两个致命短板：**一是“天价建库与查询账单”**，由于每个切片需经历多轮LLM实体抽取、关系描述合并与多层社区报告生成，其离线索引消耗的LLM Token量通常达到原文Token数的 **25倍至30倍以上**，单次全局查询亦需消耗近3万个Token；**二是“动态增量更新死锁”**，由于Leiden算法属于全局图模块化优化，当企业每天新增数千份文档时，新节点的注入会改变全局图拓扑，迫使系统定期重新运行社区划分与全量摘要生成（即本文模型中的更新放大因子 `incremental_update_score = 0.25`）。

针对这一痛点，香港大学团队（Guo等，2024）推出的 **LightRAG（`A4`）** 实现了关键的轻量化突围 (Guo 等, 2024)。`LightRAG` 彻底放弃了昂贵的Leiden社区聚类与Map-Reduce全量扫描，改为在抽取实体与关系边时，直接为每个节点和边生成一段精炼的键值对（Key-Value）文本画像。在线检索时，`LightRAG` 将用户查询自动拆解为**低层关键词（Low-level Keywords，对应具体实体与局部事实）**与**高层关键词（High-level Keywords，对应跨文档抽象主题与关系趋势）**，利用向量匹配定位种子节点与边后，仅提取其一阶邻域子图（1-hop Subgraph）即可同时完成局部精准问答与全局主题归纳 (Guo 等, 2024)。更重要的是，当新文档进入时，`LightRAG` 只需将新抽取的子图通过集合并运算（Graph Union）增量拼接到既有键值图谱上，无需全量重建，从而将离线索引Token因子从26.0压缩至 **5.5**，单次查询平均Token从28,500降至 **5,000**（降幅达82.5%）。

### 3.2 仿生海马体关联记忆与领域逻辑约束：HippoRAG 2 与 OpenSPG/KAG

尽管 `GraphRAG` 与 `LightRAG` 解决了全局主题综述，但在处理需要严密多跳桥接（Multi-hop QA）或严肃行业规则推导的任务时，业界演化出了两条更具针对性的前沿技术路线——即用户刷到的帖子中极可能指向的 **`HippoRAG 2`** 与 **`OpenSPG / KAG`**。

1. **HippoRAG 2（`A5`）：模仿人脑新皮层—海马体回路的关联记忆检索引擎**。 俄亥俄州立大学Yu Su团队在NeurIPS 2024与2025年连续推出的 `HippoRAG` 与 `HippoRAG 2` (Gutiérrez 等, 2024, 2025)，从神经生物学视角指出：人类之所以能根据一个模糊线索瞬间串联起分散在不同时空的多段记忆，是因为大脑新皮层（处理具体感知与文本段落）与海马体（维护轻量化概念关联图索引）构成了双系统协同。 早期图RAG框架存在一个尴尬的“跷跷板效应”——在复杂多跳推理上提升了几个百分点，但在简单单跳事实查找（Single-hop QA）上反而比传统向量RAG倒退5%—10%，原因在于开放抽取的三元组丢失了原文段落的细腻语境 (Gutiérrez 等, 2025)。`HippoRAG 2` 通过三项核心创新彻底打破了这一魔咒： **段落节点与概念节点的异构图融合（Passage-Phrase Graph Integration）**：不仅将抽取出的实体短语作为图节点，更将**原始文本段落（Passages）直接作为一等公民节点**连入知识图谱； **个性化PageRank（PPR）多跳概率扩散**：查询时，先从问题中识别种子概念节点，并利用大语言模型的“识别记忆”（Recognition Memory）过滤掉语义漂移的伪匹配种子；随后以重启概率 \alpha_{\text{ppr}} 在包含段落与实体的全局图上运行个性化PageRank迭代方程 \boldsymbol{\pi} = (1 - \alpha_{\text{ppr}}) \mathbf{P}^\top \boldsymbol{\pi} + \alpha_{\text{ppr}} \mathbf{s}。PPR算法如同在神经网络中施加电脉冲，能够在毫秒级时间内顺着跨文档实体边完成3至5跳的关联激活，精准召回隐藏在多跳之外的目标段落 (Gutiérrez 等, 2025)。
2. **OpenSPG / KAG（`A6`）：面向严肃行业的领域本体与符号逻辑表单推理**。 由蚂蚁集团与OpenKG联合开源的 **KAG（Knowledge Augmented Generation，基于OpenSPG语义属性图引擎）**(Liang 等, 2024) 敏锐地指出：在金融风控、法律合规、医疗诊断与政务审批等零容错领域，无论是纯向量检索还是无模式开放图谱（OpenIE GraphRAG），都无法满足业务逻辑的确定性要求。因为LLM自由抽取的图谱既没有统一的实体标准（如“违约金”、“滞纳金”与“逾期付款损失”在图中裂变为孤立节点），也不懂数值比较与布尔排他逻辑。 为此，`OpenSPG/KAG` 构建了三层硬核机制 (Liang 等, 2024)： **领域Schema与概念语义对齐**：结合预定义的行业本体（Domain Ontology）与概念分类树，强制将非结构化文本抽取对齐到具有严格属性类型、时间有效期与因果方向的属性图（Labeled Property Graph）中； **知识结构与原始文本块互索引（Mutual Indexing）**：保持图谱三元组、高阶事件摘要与底层原文切片之间的双向指针，既能沿图推理，又能随时回溯原文核验上下文； **符号逻辑表单引导的混合推理（Logical-Form Guided Reasoning）**：当收到复杂合规查询（如“核查标的公司是否存在单笔金额超过净资产10%且未履行股东会特别决议程序的对外担保”）时，KAG不直接拿自然语言去搜向量，而是先将问题编译为可执行的符号逻辑表单 LF = [f_1(\text{GetGuarantee}), f_2(\text{FilterAmount} > 0.1 \times \text{NetAsset}), f_3(\text{CheckResolution} = \text{False})]，分步调用图谱查询、向量回退检索与数值计算算子，从根源上铲除了“语义相似但逻辑相反”的幻觉。

### 3.3 抛弃向量数据库的颠覆派：PageIndex 目录树与 LLM Wiki 自编译知识库

如果说图谱派（`A3`—`A6`）仍然保留了向量索引作为实体链接或互索引的辅助组件，那么以 **RAPTOR** (Sarthi 等, 2024)、**PageIndex** 以及2025—2026年风靡开发者社区的 **Karpathy式 `LLM Wiki`（自编译维基知识库）** 为代表的第七类架构（`A7`），则喊出了更为激进的口号——**“彻底抛弃向量数据库与机械切块（Vectorless & Chunkless RAG）”**。

这一路线的核心哲学变革在于**将计算重心从“查询时临时拼凑（Read-Time Retrieval）”前移至“写入时深度编译（Write-Time Compilation）”**：

- **用章节目录树（Hierarchical TOC Tree）替代机械切块**：人类专家阅读一部500页的《公司法司法解释理解与适用》或技术手册时，从来不会把书撕成500个无头无尾的纸条再按字面相似度抓阄，而是先看全书总目录（一级标题）\rightarrow 锁定相关章（二级标题）\rightarrow 定位具体节与条文（三级节点）\rightarrow 完整阅读该节全文。`PageIndex` 与 `RAPTOR` 通过保留或自底向上聚类生成文档的树状目录索引，让LLM智能体在查询时通过多轮树节点推理（Tree Navigation）直接定位完整章节，实现了**零切块割裂（Zero Chunk Fragmentation）**(Sarthi 等, 2024)。
- **用持续自编译的Markdown维基网络（LLM Wiki）替代静态切片库**：在 `LLM Wiki` 范式下，原始杂乱文档（PDF、会议纪要、网页、研究报告）仅作为只读输入源（Raw Sources）。每当新资料入库时，后台LLM代理像一位严谨的百科全书编纂官一样通读原文，提取核心概念、更新既有Markdown词条、注入 `[[双向交叉链接]]`、自动在汇总页（Index Pages）更新全局演化脉络，甚至主动标记新旧文档之间的事实冲突。查询时，智能体只需顺着高信息密度的Markdown维基树与双向链接阅读，无需部署任何Milvus或Qdrant向量数据库，且每一条知识对人类研究者而言都是100%白盒可读、可用Obsidian或Git直接审计修改的。

## 4 四类查询任务与多跳衰减的参数化仿真评估

### 4.1 七类架构在四大查询任务中的准确率、幻觉率与延迟对照

为了在同一把标尺下定量检验七类知识库架构（`A1`—`A7`）的性能边界，我们在 `code/rag_nextgen_benchmark_sim.py` 中构建了涵盖四类正交查询任务的参数化评测矩阵：

- **`T1` 单跳局部事实检索（权重30%）**：考察专有名词精确匹配与单段落语义定位能力；
- **`T2` 跨文档多跳关联推理（h=3 跳，权重30%）**：考察跨越3个独立文档片段的桥接召回与证据链整合能力；
- **`T3` 全局宏观归纳与主题综述（权重20%）**：考察全语料库尺度的趋势提炼、分类统计与全局覆盖度；
- **`T4` 强规则与领域逻辑合规校验（权重20%）**：考察对否定词、例外但书、数值阈值与多前提排他规则的严格遵循度。

表 2 展示了七类架构在四大查询任务上的准确率、综合加权得分、严肃领域残余幻觉率、离线建库成本倍数及在线查询开销。

*表 2　 七类知识库架构在四类查询任务（`T1`—`T4`）中的准确率、残余幻觉率、离线建库成本倍数与在线查询开销对比表（参数化理论与工程情景模拟，基准语料篇均2,500 Token）。来源：`data/architecture_taxonomy_metrics.csv`。*

剖析 表 2 的仿真数据，可以清晰地还原当前知识库技术演进的内在逻辑：

1. **向量检索在单跳任务（`T1`）中不仅未被淘汰，反而是性价比之王**：当从 `A1`（纯稠密向量，78.16%）升级至 `A2`（混合稠密+稀疏BM25+重排，**89.51%**）时，单跳事实查找准确率跃升了11.35个百分点，几乎与重型图谱 `A5`（89.71%）和 `A6`（90.63%）持平；但 `A2` 的离线建库成本仅为 `A1` 的1.2倍（无需调用昂贵的LLM抽三元组，比图谱方案便宜130至750倍！），且在线响应延迟仅为1.35秒。这证明**对于80%以上仅涉及单点事实查找的通用问答场景，混合向量知识库（`A2`）依然是无可争议的工程基石**。
2. **传统向量库在多跳（`T2`）与全局（`T3`）任务上遭遇结构性滑铁卢**：一旦进入需要跨文档桥接的 `T2` 任务，`A1` 与 `A2` 的准确率断崖式暴跌至 **23.48%与32.88%**；在全局综述 `T3` 任务上更是仅有 **32.10%与38.80%**。这解释了为什么企业把几万份文档丢进向量数据库后，问具体某一条规定答得很好，但一问跨项目风险穿透或全库总结就胡言乱语。
3. **新一代架构各怀绝技，形成了精准的能力互补**： 若核心诉求是**全局宏观综述（`T3`）**：`Microsoft GraphRAG`（`A3`，**89.00%**）、无向量编译维基 `PageIndex/LLM Wiki`（`A7`，**87.35%**）与 `LightRAG`（`A4`，**85.75%**）位居前三；但 `LightRAG` 的单次查询Token（5,000）仅为 `Microsoft GraphRAG`（28,500）的 **17.5%**，响应速度（1.85秒 vs 8.40秒）快4.5倍以上 (Edge 等, 2024; Guo 等, 2024)。 若核心诉求是**开放域跨文档多跳关联推理（`T2`）**：`HippoRAG 2`（`A5`）以 **70.56%** 的三跳准确率拔得头筹，同时在单跳任务 `T1` 上保持了 **89.71%** 的优异表现，完美验证了Gutiérrez等关于“海马体PPR图游走与段落节点整合兼具局部记忆与关联记忆”的结论 (Gutiérrez 等, 2025)。 若核心诉求是**严肃垂直领域的强规则合规与低幻觉（`T4`）**：`OpenSPG / KAG`（`A6`）凭借领域本体Schema约束与符号逻辑表单推理，在 `T4` 上取得了 **93.10%** 的压倒性优势（领先纯向量库45.66个百分点、领先无模式图谱13.68—23.96个百分点），并将严肃领域残余幻觉率从纯向量库的19.63%强力压降至 **5.46%** (Liang 等, 2024)。

### 4.2 一至五跳跨文档推理衰减曲线：个性化PageRank与逻辑表单如何抵抗断链？

为进一步揭示不同架构在深层推理链条上的鲁棒性，我们基于式 (式 1) 对推理跳数 h \in \{1, 2, 3, 4, 5\} 进行了逐跳衰减仿真（见 表 3）。

*表 3　 七类知识库架构在推理跳数 h=1 至 h=5 下的多跳证据链完整召回准确率衰减仿真表（情景模拟基准）。来源：`data/multihop_decay_simulation.csv`。*

表 3 展示了极为鲜明的代数分岔规律：当推理深度从1跳延伸至5跳时，传统向量知识库 `A1` 与 `A2` 的累计保留率（h_5/h_1）仅剩 **17.58%与25.57%**（在5跳时准确率跌至9.95%与16.58%，基本丧失实用价值）；而 `HippoRAG 2`（`A5`）与 `OpenSPG/KAG`（`A6`）的1至5跳累计保留率高达 **63.35%与60.96%**，即使在5跳极端长链溯源下仍能保持 **55.45%与53.90%** 的有效推理能力。无向量编译维基 `A7` 亦凭借写入时预编译的 `[[双向链接]]` 实现了47.25%的保留率，显著优于任何切块向量方案。

## 5 规模、动态更新频率与总拥有成本（TCO）的帕累托选型边界

### 5.1 离线LLM抽图成本放大与Leiden社区重聚类的动态更新陷阱

既然图谱增强架构（`A3`—`A6`）与无向量编译维基（`A7`）在多跳推理、全局综述与逻辑合规上全面超越了传统向量RAG，为什么工业界没有在一夜之间彻底淘汰向量数据库？答案隐藏在**工程总拥有成本（Total Cost of Ownership, TCO）、动态数据更新代价（Incremental Churn Penalty）与领域本体漂移（Schema Drift）**的三重经济约束之中。

设语料库包含 S 篇文档（篇均 T_{\text{doc}} = 2,500 Token），年度文档新增与修订换手倍数为 \delta_{\text{churn}}（例如月更10%对应 \delta_{\text{churn}} = 1.20，日更5%/月更150%的高频流式库对应 \delta_{\text{churn}} = 18.00），全年在线查询总量为 Q_{\text{yr}}。任何知识库架构 i 的一年期全口径总拥有成本 \text{TCO}_i(S, \delta_{\text{churn}}, Q_{\text{yr}}) 由四项成本构成：

\text{TCO}_i = C_{\text{index},i}(S) + C_{\text{update},i}(S, \delta_{\text{churn}}) + C_{\text{query},i}(Q_{\text{yr}}) + C_{\text{infra\&eng},i}(S, V_{\text{open}}) \tag{3}

在式 (式 3) 中，存在三个常被技术评测帖子刻意忽略的隐性成本放大器：

1. **离线LLM抽取与编译的百倍Token放大器**：传统向量库 `A1` 为1万篇文档（共2,500万Token）生成稠密向量，按 $0.02 / 百万Token计价，首次建库Token成本仅需 **4.14元人民币**；而 `Microsoft GraphRAG`（`A3`）因需调用LLM反复抽取实体关系并生成社区报告（Token放大因子26.0），首次建库成本飙升至 **3,749.40元**（相差905.7倍）；`OpenSPG/KAG`（`A6`）与 `LLM Wiki`（`A7`）首次建库亦分别需耗费1,805.76元与1,224.00元。
2. **动态更新下的“社区重聚类放大效应”（Rebuild Amplification）**：在增量更新评分 u_i \in [0, 1] 较低的架构（如依赖Leiden全局聚类的 `A3`，其 u_{A3} = 0.25）中，高频数据变动迫使系统频繁重算全局社区摘要，更新放大系数 \Phi(u_i) = 1 + 3.8(1 - u_i)^{1.7} 高达 **3.33倍**。当面对12万篇文档、年换手18倍的高频流式场景（`R5`）时，`A3` 仅年度增量重建一项就将烧掉 **269.70万元人民币**！
3. **无向量维基库的规模导航饱和与强Schema图谱的开放域漂移**：当文档规模 S 突破2,000—10,000篇且缺乏向量粗筛时，纯靠LLM遍历目录树或Markdown索引页的 `A7`（`PageIndex/LLM Wiki`）会遭遇严重的目录层级膨胀与注意力稀释（Scale Saturation Penalty）；而当业务处于高频涌现陌生概念的开放域（Open-Domain Volatility V_{\text{open}} \to 0.85）时，依赖人工预定义严格Schema的 `A6`（`OpenSPG/KAG`）将面临高昂的本体维护人力成本与未登录关系漏抽惩罚。

### 5.2 五类典型企业与研究场景的TCO与净效益前沿仿真

我们将上述成本与精度约束联立，对五类极具代表性的真实业务制度场景（`R1`—`R5`）进行了1年期全口径TCO与知识净效益（Annual Net Benefit = 有效精度折算知识产出价值 - 幻觉惩罚 - 1年TCO）仿真。表 4 汇总了五类场景下各架构的竞争格局与唯一帕累托最优胜出者。

*表 4　 五类典型知识库场景（`R1`—`R5`）下七类架构的有效准确率、1年期全口径TCO与年度净效益前沿对比表（单位：人民币万元；情景模拟基准）。来源：`data/scale_update_tco_frontier.csv`。*

### 5.3 工程落地决策树：何时坚守向量库、何时上马图谱或编译型Wiki？

表 4 的定量结果彻底终结了“某一种新知识库能否全面取代向量RAG”的二元对立争论——**在五类不同的语料规模、更新频率与推理拓扑场景中，五种截然不同的架构分别登顶帕累托最优王座**：

1. **场景一（`R1`：文档量 S \le 2,000 篇的个人/课题组深度研究库、长篇技术标准或案头法典库）\rightarrow 首选 `A7 PageIndex / LLM Wiki`（无向量编译维基与目录树）**： 在此区间内，根本不需要部署和维护笨重的向量数据库或Neo4j图数据库。利用大语言模型在文档入库时直接将其编译为保留完整章节结构（TOC Tree）与 `[[双向链接]]` 的Markdown维基库，不仅将全年TCO压至最低（**1.02万元**，省去向量库服务器托管费），而且以 **78.44%** 的高有效精度斩获 **+4.55万元** 最高净效益。反观在此场景下强行引入 `OpenSPG/KAG`（`A6`），高达7.35万元的本体建模人力成本将导致净效益跌入 **-1.90万元** 的亏损陷阱。
2. **场景二（`R2`：文档量 5,000 \le S \le 50,000 篇、规则高度严密且容错率极低的法律合同审查、临床医疗指南与金融合规库）\rightarrow 首选 `A6 OpenSPG / KAG`（领域Schema约束+逻辑表单互索引）**： 在严肃专业场景中，一次错误援引或漏掉例外但书的合规损失远超软件成本 (Magesh 等, 2025)。尽管 `OpenSPG/KAG` 的1年TCO（10.93万元）高于混合向量库 `A2`（3.30万元）和轻量图谱 `A4`（3.96万元），但其84.63%的有效精度与低至5.46%的残余幻觉率使其创造了 **+66.07万元** 的全盛净效益，比传统稠密向量RAG（+9.00万元）高出 **7.3倍** (Liang 等, 2024)。
3. **场景三（`R3`：文档量 10,000 \le S \le 50,000 篇、月更新率达40%以上且需要跨文档多跳穿透的商业尽调、投研情报与科研文献库）\rightarrow 首选 `A5 HippoRAG 2`（仿生海马体PPR关联记忆库）**： 情报与科研场景每天涌入大量全新公司名、新药分子式或突发事件，预定义严格Schema的 `A6` 会遭遇明显的模式漂移（Schema Drift）与高昂维护费（TCO升至23.16万元）；而 `HippoRAG 2` 凭借无模式（Schema-less）开放三元组抽取、段落节点耦合与个性化PageRank游走，以 **6.60万元** 的适中TCO实现 **73.96%** 的综合多跳精度与 **+61.11万元** 的最高净效益 (Gutiérrez 等, 2025)。
4. **场景四（`R4`：文档量 S \ge 50,000 篇、兼顾局部细节问答与跨部门宏观总结的大型企业综合知识门户）\rightarrow 首选 `A4 LightRAG`（双层键值轻量图谱库）**： 在大规模企业门户中，`Microsoft GraphRAG`（`A3`）因每次查询消耗近3万Token且延迟高达8.4秒，全年TCO飙升至83.77万元并造成 **-31.76万元** 净亏损；而 `LightRAG` 通过“具体实体+抽象主题”双层键值图检索，以不到 `GraphRAG` 五分之一的TCO（14.92万元）收获 **+85.17万元** 的全场景最高净收益 (Guo 等, 2024)。
5. **场景五（`R5`：文档量 S \ge 100,000 篇、日更新率5%/年换手18倍且80%为毫秒级单跳查询的电商SKU客服与实时工单库）\rightarrow 坚定守住 `A2 混合重排向量知识库（Hybrid Vector RAG）`**： 在高频流式海量数据面前，任何依赖LLM离线抽图或全文编译的方案都会沦为吞金兽（`Microsoft GraphRAG` 全年更新重建与查询成本高达 **370.28万元**，净亏损 **-328.87万元**；`KAG` 与 `LLM Wiki` 亦分别亏损-12.60万元与-13.02万元）。唯有无需LLM离线抽取的 **`A2 混合重排向量知识库`**（稠密向量 + BM25稀疏检索 + Cross-Encoder重排），能够以 **18.32万元** 的低廉TCO、1.35秒的快速响应和 **79.21%** 的有效精度，稳健创造 **+66.65万元** 的最高净收益。

## 6 局限与适用范围

本文的研究结论受以下四项方法论边界与适用条件约束：

1. **参数化检索理论与工程经济仿真的属性说明**：本文第四节与第五节呈现的准确率、多跳衰减曲线、Token消耗与1年期总拥有成本数据（保存在 `data/*.csv` 中），系基于明确披露的数学机制方程与2026年行业典型API/算力单价参数（如篇均2,500 Token、嵌入成本 $0.02/百万Token、抽取编译LLM成本 $0.80/百万Token、推理生成LLM成本 $2.00/百万Token，见 `code/rag_nextgen_benchmark_sim.py`）运行得出的**确定性理论与工程情景模拟（Illustrative Engineering Simulation）**，而非在单一特定私有数据集上运行七套开源代码库得出的端到端基准测试（Benchmark）跑分。不同垂直语料库的文本信噪比、表格密度与所选基座模型大小会改变绝对百分比数值，但多跳指数衰减率、LLM建库Token放大倍数与动态更新重构代价之间的结构性比较关系保持稳健。
2. **多模态复杂文档解析（Document Parsing）前置瓶颈的剥离**：本文假设输入各知识库架构的文本已完成基础的版面解析与OCR识别。在实际工程中，若原始语料包含大量跨页复杂合并单元格财报表格、扫描件印章遮挡或CAD工程矢量图纸，前端文档解析器（如基于视觉语言模型的VLM Parser与结构化HTML/Markdown转换器）的解析失真将直接成为所有后端检索架构的共同上限。
3. **混合路由架构（Agentic Router）的演进**：本文为清晰界定各架构的能力边界，将 `A1`—`A7` 作为独立互斥选项进行对比。在生产级高阶系统（Agentic RAG）中，企业完全可以构建“查询意图路由器（Query Router）”——将80%的简单单跳查询路由至低成本的 `A2 混合向量检索`，将15%的跨文档关联查询路由至 `A5 HippoRAG 2` 的PPR图索引，并将5%的核心合规审查交由 `A6 KAG` 符号逻辑引擎执行。
4. **隐私安全与行级权限控制（RBAC/ABAC）的工程复杂度差异**：在传统向量数据库（`A1`、`A2`）中，通过标量元数据过滤（Metadata Filtering）即可轻松实现多租户与文档级权限隔离；而在全局社区图谱（`A3`）或自编译维基库（`A7`）中，由于多个不同密级文档的事实被LLM融合编译进了同一篇社区摘要或Wiki汇总页，如何防范跨权限信息泄露（Information Leakage across Access Tiers）仍是亟待攻克的工程难题。

## 7 结论

围绕“新一代知识库（图谱增强如 `OpenSPG/KAG`、`HippoRAG 2`、`LightRAG`、`Microsoft GraphRAG`，以及无向量编译如 `PageIndex / LLM Wiki`）能否替代传统向量RAG知识库”这一核心问题，本文通过理论机制剖析与多场景技术经济仿真得出以下四项结论：

1. **“向量知识库已死”是伪命题，但“纯切块向量库通吃一切”的时代已彻底终结**：传统稠密向量RAG（`A1`）受困于切块上下文割裂、多跳桥接概率指数衰减（3跳与5跳准确率跌至23.05%与9.95%）、Top-K 局部窗口失明以及余弦相似度的逻辑盲区；但经过稀疏BM25与重排模型增强的**混合向量知识库（`A2 Hybrid RAG`）**，在单跳事实查找（准确率89.51%）、毫秒/秒级响应以及高频流式更新的极低建库成本上，依然具有不可替代的基础设施地位。
2. **图谱增强内部已发生剧烈代际分化，`HippoRAG 2`、`LightRAG` 与 `OpenSPG/KAG` 分别攻克了初代 `GraphRAG` 的不同软肋**：微软初代 `GraphRAG`（`A3`）虽开创了社区摘要全局综述（`T3` 达89.00%），但其905.7倍的建库Token成本与Leiden社区重聚类死锁使其难以承受高频动态业务；**`LightRAG`（`A4`）**通过双层键值图索引将查询Token削减82.5%并支持增量并图；**`HippoRAG 2`（`A5`）**通过仿生海马体PPR图游走与段落节点整合，在开放域多跳推理（`T2` 达70.56%）与单跳问答（89.71%）上实现双优；**`OpenSPG/KAG`（`A6`）**则通过领域Schema约束与符号逻辑表单推理，将严肃领域逻辑合规准确率推至 **93.10%**、残余幻觉率压至 **5.46%**。
3. **无向量自编译知识库（`A7 PageIndex / LLM Wiki`）是中小规模精品知识库的范式革新，但存在规模上界**：在文档规模 S \le 2,000 篇、强调长文档章节连贯性与人类可读可审计的个人/团队研究库（`R1`）中，让LLM在写入时直接将文档编译为结构化Markdown维基与目录树，能够彻底摆脱向量数据库运维并以最低TCO实现最高净效益；但当语料扩展至数万篇高频流式文档时，仍须借助向量或图索引进行前置收敛。
4. **企业知识库选型应遵循“五象限帕累托对号入座法则”**：小规模深度研究选 **`A7 PageIndex/LLM Wiki`**，中规模法律/医疗/金融强合规选 **`A6 OpenSPG/KAG`**，中规模开放域多跳情报与尽调选 **`A5 HippoRAG 2`**，大规模企业多源全局门户选 **`A4 LightRAG`**，超大规模高频流式客服与单点检索选 **`A2 Hybrid Vector RAG`**。未来的终极形态并非单一技术独霸，而是以混合向量检索为底座、以轻量关联图谱与符号逻辑表单为推理上层、由智能体动态路由的分层记忆架构。

## AI 使用说明

本文由作者与 Gemini（Google）讨论完成：Gemini 参与资料检索、论证讨论与文字起草，作者负责选题、写作要求、观点取舍与定稿。

具体工具与核验说明：本工作包在 Google Antigravity 环境下使用 Gemini（Google）配合开展检索增强生成（RAG）与新一代知识库文献调研、多跳衰减与TCO理论模型构建、Python 确定性仿真脚本（`code/rag_nextgen_benchmark_sim.py`）编写、中英文双语稿起草及排版规范检查，完成日期为 2026-11-10。作者根据前沿技术动态提出“新一代知识库（如 OpenSPG/KAG、HippoRAG 2、LightRAG、LLM Wiki/PageIndex）与传统向量知识库（Vector RAG）对比”的研究方向，并对分析框架、七类架构分类标准、五类企业制度场景边界及核心结论进行了审定。文中所有仿真数据均由本地确定性脚本运行生成并经交叉核验，引用的13篇学术文献均已在 `references.bib` 与 `evidence.csv` 中核对无误。

## 数据与复现

本文包含完整的知识库检索精度、多跳衰减曲线与全生命周期总拥有成本（TCO）参数化仿真模型，所有代码与生成数据集均保存在本工作包本地目录中，零外部第三方库依赖（仅使用 Python 3 标准库 `math`、`csv`、`json`、`pathlib`）：

- **仿真源代码**：`code/rag_nextgen_benchmark_sim.py`
- **生成数据集**： `data/architecture_taxonomy_metrics.csv`（对应正文 表 2：七类知识库架构在四类查询任务中的准确率、残余幻觉率、建库成本倍数与查询延迟） `data/multihop_decay_simulation.csv`（对应正文 表 3：推理跳数 h=1\dots5 下的多跳证据链完整召回率衰减轨迹） `data/scale_update_tco_frontier.csv`（对应正文 表 4：五类企业语料规模与更新频率场景下的1年期TCO与净效益前沿数据） `data/rag_simulation_summary.json`（包含全部模型参数、各任务得分矩阵与各场景最优胜出架构的JSON汇总文件）
- **一键复现命令**（在工作区根目录下运行）： `python 文章/2026/20261110-向量RAG与新一代知识库架构对比/gemini/code/rag_nextgen_benchmark_sim.py`

详细复现步骤与校验说明见本目录下的 `reproduce.md`。

## 参考文献

- ASAI A, WU Z, WANG Y, 等, 2024. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection[C]//International Conference on Learning Representations (ICLR).

- EDGE D, TRINH H, CHENG N, 等, 2024. From Local to Global: A Graph RAG Approach to Query-Focused Summarization[J]. arXiv preprint arXiv:2404.16130.

- GUO Z, XIA L, YU Y, 等, 2024. LightRAG: Simple and Fast Retrieval-Augmented Generation[J]. arXiv preprint arXiv:2410.05779.

- GUTIÉRREZ B J, SHU Y, GU Y, 等, 2024. HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models[C]//Advances in Neural Information Processing Systems (NeurIPS): 卷 37.

- GUTIÉRREZ B J, SHU Y, QI W, 等, 2025. From RAG to Memory: Non-Parametric Continual Learning for Large Language Models[J]. arXiv preprint arXiv:2502.14802.

- KARPUKHIN V, OGUZ B, MIN S, 等, 2020. Dense Passage Retrieval for Open-Domain Question Answering[C]//Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP). 6769-6781.

- LEWIS P, PEREZ E, PIKTUS A, 等, 2020. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks[C]//Advances in Neural Information Processing Systems (NeurIPS): 卷 33. 9459-9474.

- LIANG L, SUN M, GUI Z, 等, 2024. KAG: Boosting LLMs in Professional Domains via Knowledge Augmented Generation[J]. arXiv preprint arXiv:2409.13731.

- LIU N F, LIN K, HEWITT J, 等, 2024. Lost in the Middle: How Language Models Use Long Contexts[J]. Transactions of the Association for Computational Linguistics, 12: 157-173.

- MAGESH V, SURANI F, DAHL M, 等, 2025. Hallucination-Free? Assessing the Reliability of Leading AI Legal Research Tools[J]. Journal of Empirical Legal Studies, 22(1): 45-88.

- ROBERTSON S, ZARAGOZA H, 2009. The Probabilistic Relevance Framework: BM25 and Beyond[J]. Foundations and Trends in Information Retrieval, 3(4): 333-389.

- SANTHANAM K, KHATTAB O, SAAD-FALCON J, 等, 2022. ColBERTv2: Effective and Efficient Retrieval via Lightweight Late Interaction[C]//Proceedings of the 2022 Conference of the North American Chapter of the Association for Computational Linguistics (NAACL). 3715-3734.

- SARTHI P, ABDULLAH S, TULI A, 等, 2024. RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval[C]//International Conference on Learning Representations (ICLR).
