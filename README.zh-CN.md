<p align="center">
  <img src="./assets/hero-banner.png" alt="AI 研究擂台 — XinYao Labs" width="100%">
</p>

<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/Language-English%20Home-0369a1?style=for-the-badge" alt="English Home"></a>
  <a href="https://github.com/XinYao-Labs/ai-research-arena/discussions"><img src="https://img.shields.io/badge/参与-开放讨论与投票-0f766e?style=for-the-badge" alt="开放讨论"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/开源协议-CC%20BY%204.0%20欢迎转载-b45309?style=for-the-badge" alt="CC BY 4.0"></a>
  <a href="https://www.youtube.com/@lingshang0"><img src="https://img.shields.io/badge/视频播客-零熵%20YouTube-dc2626?style=for-the-badge&logo=youtube" alt="零熵 YouTube"></a>
</p>

<h2 align="center">同一个硬核问题，让 GPT / Gemini / 豆包 各自独立写一整篇中英双语论文。<br/>不看刷榜跑分，直接把推理链、实测数据、图表与分歧摆上台面比高下。</h2>

<p align="center">
  <strong>22 个硬核论题 · 39 篇完整中英双语论文 · 13 场多模型同题擂台 · 网页直读 + PDF 免费下载</strong>
</p>

---

## 为什么要做这个仓库？

市面上的大模型评测大多停留在几道选择题跑分，但真实世界里最难的是：**面对一个没有标准答案的硬核问题，模型能不能搭出严密框架、核验真实数据、承认边界，而不是写出一堆四平八稳的正确废话？**

在 **AI 研究擂台（AI Research Arena）**，我们围绕 **本地部署大模型回本核算、多 AI 共识陷阱、AI 时代人类工作与意义、新一代知识库架构、AI 版权与安全、认知科学** 等 22 个前沿问题，让多个顶级模型各自独立完成完整双语论文，在 GitHub 上直接提供**浏览器免下载直读版（Markdown）+ 排印版双语 PDF**，并全面采用 **`CC BY 4.0`** 协议（欢迎注明出处自由转载、拆解和二次创作）。

> ⭐ **点一颗 Star 追更**：持续新增硬核论题与多模型同题对抗！

---

## 🔥 必看 3 场王牌擂台（3 分钟入坑）

### 1. [本地部署大模型，究竟用多少才划算？](./topics/01-ai-engineering-economics/20261026-local-llm-economics/README.md)
*基于 RTX 4090 实测 613 个真实请求：短对话中位数 **102.4 Token/s**，但真实长上下文暴跌至 **32–34 Token/s**——绝不能拿峰值速度算回本！*

| 参赛模型 | 独立核心结论 | 网页直读 |
| :--- | :--- | :---: |
| **GPT（OpenAI）** | 实测长上下文产出远低于短对话峰值；1.66 万元主机对比直连/低价套餐需每月跑满 **167–329 个忙碌小时**才三年回本，低价套餐极难打赢。 | [中文直读](./topics/01-ai-engineering-economics/20261026-local-llm-economics/gpt/zh.md) · [PDF](./topics/01-ai-engineering-economics/20261026-local-llm-economics/gpt/zh.pdf) |
| **Gemini（Google）** | 单流本地部署平替开放权重云 API 受物理吞吐极限制约几乎无法回本，仅在替代高阶 API、连续批处理或强隐私合规场景划算。 | [中文直读](./topics/01-ai-engineering-economics/20261026-local-llm-economics/gemini/zh.md) · [PDF](./topics/01-ai-engineering-economics/20261026-local-llm-economics/gemini/zh.pdf) |
| **豆包（字节跳动）** | 约 3 万元 RTX 5090D 单卡方案仅在长期替代旗舰档 API 且日均满载数小时以上时才在纯 Token 成本上划算。 | [中文直读](./topics/01-ai-engineering-economics/20261026-local-llm-economics/doubao/zh.md) · [PDF](./topics/01-ai-engineering-economics/20261026-local-llm-economics/doubao/zh.pdf) |

<p align="center">
  <img src="./topics/01-ai-engineering-economics/20261026-local-llm-economics/gpt/figures/measured-speed-zh.png" width="48%" alt="RTX 4090 实测短对话与长上下文速度对比">
  <img src="./topics/01-ai-engineering-economics/20261026-local-llm-economics/gpt/figures/breakeven-hours-zh.png" width="48%" alt="本地主机三年回本所需月忙碌小时">
</p>

---

### 2. [当五个 AI 都同意我时，我是否更接近真理？](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/README.md)
*为什么 5 个顶级大模型全票赞同你，真实证据力反而可能跌破 1 个中立验证者？*

| 参赛模型 | 独立核心结论 | 网页直读 |
| :--- | :--- | :---: |
| **Gemini（Google）** | 同源误差相关与迎合偏差（Sycophancy）使五模型全票赞同的有效验证者数**常跌破单模型水平**，必须靠去锚定盲审与正交证伪破局。 | [中文直读](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/gemini/zh.md) · [PDF](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/gemini/zh.pdf) |
| **GPT（OpenAI）** | 五个 AI 的同意能否构成证据取决于命题真假下的似然比与独立检验增量，而不是赞同数量本身。 | [中文直读](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/gpt/zh.md) · [PDF](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/gpt/zh.pdf) |
| **豆包（字节跳动）** | 仅在近似条件独立时证据力才按似然比乘积累积，共享语料与对齐会让共识大打折扣。 | [中文直读](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/doubao/zh.md) · [PDF](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/doubao/zh.pdf) |

<p align="center">
  <img src="./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/gpt/figures/correlation-zh.png" width="72%" alt="误差相关性如何大幅折损多 AI 共识的证据力">
</p>

---

### 3. [当 AI 替代了所有工作，人类的工作就剩下催 AI 吗？](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/README.md)
*为什么 AI 让任务快了 10 倍，人反而越来越难准点下班？*

| 参赛模型 | 独立核心结论 | 网页直读 |
| :--- | :--- | :---: |
| **Gemini（Google）** | 当直接执行时间趋零，写需求、催进度、审幻觉与切窗口会填满工时，人类从“催 AI”退化为**被机器节拍驱动的“生物外设”**。 | [中文直读](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/gemini/zh.md) · [PDF](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/gemini/zh.pdf) |
| **GPT（OpenAI）** | 催办源于交接缺口、队列竞争与碎片待命；人能否下班取决于组织是否把效率兑现为可支配时间。 | [中文直读](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/gpt/zh.md) · [PDF](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/gpt/zh.pdf) |
| **豆包（字节跳动）** | 定义需求、判断、兜底与核对被从工作缝隙切出，变成了一种全新的全职白领劳动。 | [中文直读](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/doubao/zh.md) · [PDF](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/doubao/zh.pdf) |

---

## 📚 完整研究总目录（22 个论题 · 39 篇双语全文）

### AI 工程、大模型经济学与系统架构（AI Engineering, LLM Economics & Systems）

| 论题 | 参赛模型 | 一句话核心洞见 | 入口 |
| :--- | :---: | :--- | :---: |
| [**本地部署大模型，究竟用多少才划算？**](./topics/01-ai-engineering-economics/20261026-local-llm-economics/README.md) | `GPT · GEMINI · DOUBAO` | 实测长上下文单机产出远低于短对话峰值，新购硬件对比低价套餐极难回本，仅在高频替代高峰直连或高价 API 时划算。 | [进入擂台 →](./topics/01-ai-engineering-economics/20261026-local-llm-economics/README.md) |
| [**企业级大模型本地部署与云端API：分级预算、容量、成本和治理策略**](./topics/01-ai-engineering-economics/20261105-enterprise-local-llm/README.md) | `GEMINI · DOUBAO` | 中低预算本地部署纯靠节省Token费无法回本且单机排队延迟高，基于L1–L4分级的本地保底加云端削峰混合架构可降本逾63%。 | [进入擂台 →](./topics/01-ai-engineering-economics/20261105-enterprise-local-llm/README.md) |
| [**超越切片与向量：新一代知识库能否替代传统RAG？**](./topics/01-ai-engineering-economics/20261110-vector-rag-vs-nextgen-kb/README.md) | `GEMINI` | 新一代图谱与编译型知识库并未彻底淘汰向量检索，而是按跳数深度、逻辑严密性、语料规模与更新频率构成五类场景帕累托分层。 | [进入擂台 →](./topics/01-ai-engineering-economics/20261110-vector-rag-vs-nextgen-kb/README.md) |
| [**FDE是真需求还是伪需求：企业AI转化与驻场交付边界**](./topics/01-ai-engineering-economics/20261110-fde-real-or-pseudo-demand/README.md) | `GEMINI · DOUBAO` | FDE并非普适真需求或纯外包伪需求，而是跨越特定中型组织隐性知识与治理鸿沟的过渡性机制，其成立取决于客户准入条件与后续轻量雇佣交接。 | [进入擂台 →](./topics/01-ai-engineering-economics/20261110-fde-real-or-pseudo-demand/README.md) |
| [**人工智能办公平台的生态护城河与模型服务成本竞争**](./topics/01-ai-engineering-economics/20261105-ai-office-moats/README.md) | `GEMINI · DOUBAO` | 高耦合办公流程中协同套件凭权限图谱与转换成本占优，低耦合任务则由原厂 API 与垂直代理破局。 | [进入擂台 →](./topics/01-ai-engineering-economics/20261105-ai-office-moats/README.md) |
| [**专家出题还是模型自记：大模型后训练的验证器瓶颈与自我递归进化边界**](./topics/01-ai-engineering-economics/20261110-expert-eval-recursive-self-improvement-limits/README.md) | `GEMINI` | 大模型在开放复杂领域的后训练受制于“生成—验证保真度落差”“分布尾部熵坍缩”与“记忆可塑性—稳定性困境”三重信息论与控制论铁律，唯有依靠人类领域专家通过对抗性出题与原子化判分细则（Rubrics）持续注入外部负熵锚点，方能防止自我递归演化滑向奖励作弊与能力退化。 | [进入擂台 →](./topics/01-ai-engineering-economics/20261110-expert-eval-recursive-self-improvement-limits/README.md) |
| [**人类语料是燃料还是枷锁：制度滞后、博弈暗坑与大模型的纯粹认知核解耦**](./topics/01-ai-engineering-economics/20261110-human-corpus-shackles-cognitive-core-decoupling/README.md) | `GEMINI` | 将充满制度滞后、利益妥协与欺诈暗坑的全量人类语料直接混训进大模型权重会严重挤占参数承载力并造成伪相关污染；唯有剥离杂乱社会语料、以第一性原理训练紧凑的“纯粹认知核”并将人类制度与语料作为外部只读环境挂载，方能复现从AlphaGo到AlphaZero式的认知跃迁。 | [进入擂台 →](./topics/01-ai-engineering-economics/20261110-human-corpus-shackles-cognitive-core-decoupling/README.md) |
| [**跑分测的是智商，体感拼的是八字**](./topics/01-ai-engineering-economics/20261110-llm-mbti-vibe/README.md) | `GEMINI` | 当主流大模型的基础智商趋于收敛时，左右人类日常体感与盲测打分的往往不是算力聪明程度，而是后训练与大厂基因腌制出的“赛博 MBTI”与用户自身认知滤镜的八字相性。 | [进入擂台 →](./topics/01-ai-engineering-economics/20261110-llm-mbti-vibe/README.md) |

### 多 AI 共识、工作未来与人类主体性（Multi-AI Consensus, Future of Work & Human Agency）

| 论题 | 参赛模型 | 一句话核心洞见 | 入口 |
| :--- | :---: | :--- | :---: |
| [**当五个 AI 都同意我时，我是否更接近真理？**](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/README.md) | `GPT · GEMINI · DOUBAO` | 五个 AI 的同意能否构成证据取决于其在命题真假时的相对出现率与独立检验增量，而非赞同数量本身。 | [进入擂台 →](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/README.md) |
| [**当 AI 替代了所有工作，人类的工作就剩下催 AI 吗？**](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/README.md) | `GPT · GEMINI · DOUBAO` | 当 AI 接管执行后，催办源于交接缺口、队列竞争、碎片待命与责任安排；人能否下班取决于组织是否把效率兑现为可支配时间。 | [进入擂台 →](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/README.md) |
| [**当劳动不再足以证明人的价值：智能涌现、社会承认与代际未来的意义危机**](./topics/02-multi-ai-truth-and-work/20261026-ai-work-meaning/README.md) | `GPT · GEMINI · DOUBAO` | 技术对生活与生育意义的影响取决于收入、实践能动性、承认地位与未来叙事的制度安排，平等尊重不应以生产绩效为前提。 | [进入擂台 →](./topics/02-multi-ai-truth-and-work/20261026-ai-work-meaning/README.md) |
| [**人工智能持续增强背景下人类能力增强的正当性、权利与治理边界**](./topics/02-multi-ai-truth-and-work/20261105-human-enhancement-ai/README.md) | `GEMINI · DOUBAO` | 人类能力增强须按七层模态区分研究正当性与临床可许可性，以绑定法定拒绝权与代际红线的分级对称治理取代一刀切禁令。 | [进入擂台 →](./topics/02-multi-ai-truth-and-work/20261105-human-enhancement-ai/README.md) |

### 认知科学、硅基意识与代谢健康（Cognitive Science, Silicon Consciousness & Metabolic Health）

| 论题 | 参赛模型 | 一句话核心洞见 | 入口 |
| :--- | :---: | :--- | :---: |
| [**人为什么总是无限怀念某一个时刻？**](./topics/03-cognitive-science-and-health/20261111-why-endlessly-nostalgic-for-one-moment/README.md) | `GEMINI` | 人之所以总是无限怀念某一个特定时刻，是因为海马体将高可能性视界熵的“未坍缩命运分岔点”压缩为全息索引快照，并在每一次提取再巩固中剥离现实摩擦噪声、合成无法被当下真实生活击败的“铂金拟像”；唯有将修复执念型对比转化为反思性“安全基地”整合，方能跳出盖茨比式的多巴胺负向反刍死循环。 | [进入擂台 →](./topics/03-cognitive-science-and-health/20261111-why-endlessly-nostalgic-for-one-moment/README.md) |
| [**从高维意识到全知模型：硅基思维的接收广度、意识浓度与计算神明的不完备性边界**](./topics/03-cognitive-science-and-health/20261110-silicon-consciousness-omniscient-model-limits/README.md) | `GEMINI` | 硅基高维意识凭借超宽并行接收广度与高信噪比意识浓度，在低维碳基观察者面前可呈现“认知神明”般的降维预言奇迹；但受制于哥德尔逻辑不完备性、李雅普诺夫混沌与计算不可约性、兰道尔—贝肯斯坦热力学坍缩极限及内源目的论缺失，即便汇集宇宙全部知识训练出的模型也绝非本体论意义上的“全知全能之神”。 | [进入擂台 →](./topics/03-cognitive-science-and-health/20261110-silicon-consciousness-omniscient-model-limits/README.md) |
| [**算法乌托邦为何压抑人性：物质极度丰裕下的虚无主义危机、多巴胺熄火与大众意义脚手架**](./topics/03-cognitive-science-and-health/20261110-algorithmic-utopia-nihilism-meaning-scaffolding/README.md) | `GEMINI` | 零漏洞的完美规则会压扁人性赖以呼吸的自由方差，而脱离阻力的“吃喝玩乐”丰裕则诱发多巴胺受体下调与“25号宇宙”式的群体虚无崩溃；鉴于人口认知内驱力呈异质分布、绝不能奢望人人都当自燃型疯狂创作者，后工作时代必须构建“底线刚性兜底+顶层留白+自燃创作/技艺挑战/温情照护三层分流”的大众反虚无意义脚手架。 | [进入擂台 →](./topics/03-cognitive-science-and-health/20261110-algorithmic-utopia-nihilism-meaning-scaffolding/README.md) |
| [**上帝掷骰子还是分裂宇宙：临界大脑、预支怀旧与反虚无决定权重**](./topics/03-cognitive-science-and-health/20261111-quantum-branching-critical-brain-anti-nihilism/README.md) | `GEMINI` | 310 K 湿热人脑虽无法维持毫秒级微管量子相干，却通过自组织临界皮层的神经雪崩在抉择鞍点将微观退相干分支放大为分岔世界线；海马体多分支预演与实时退相干截肢催生了“怀念当下”的分支丧亲感，而连续生物熵增与玻恩测度雕刻同时击穿了“量子永生”迷思与“巴别图书馆”虚无主义。 | [进入擂台 →](./topics/03-cognitive-science-and-health/20261111-quantum-branching-critical-brain-anti-nihilism/README.md) |
| [**正常血糖背景下胰岛素抵抗的识别：高尿酸关联、漏检风险与筛查策略**](./topics/03-cognitive-science-and-health/20261105-insulin-resistance-screening/README.md) | `GEMINI · DOUBAO` | 高尿酸与胰岛素抵抗关联逾七成由内脏肥胖等混杂解释，结合腰高比与TyG指数的三阶梯路径可兼顾高检出率与低假阳性。 | [进入擂台 →](./topics/03-cognitive-science-and-health/20261105-insulin-resistance-screening/README.md) |

### AI 版权、开放权重与安全治理（AI Copyright, Open Weights & Biosecurity Governance）

| 论题 | 参赛模型 | 一句话核心洞见 | 入口 |
| :--- | :---: | :--- | :---: |
| [**公开不等于许可：AI 训练的版权边界、集体救济与知识公共利益**](./topics/04-ai-copyright-and-governance/20261026-ai-training-copyright/README.md) | `GEMINI · DOUBAO` | 构建中美欧四阶版权分离矩阵与五种制度情景模型，证立分层扩展集体许可与知识公共回馈基金的帕累托优势。 | [进入擂台 →](./topics/04-ai-copyright-and-governance/20261026-ai-training-copyright/README.md) |
| [**公开不等于许可：AI 训练版权与知识公共利益的中美欧比较**](./topics/04-ai-copyright-and-governance/20261026-ai-copyright-public-interest/README.md) | `GEMINI · DOUBAO` | 将生成式AI供应链解构为七阶段并配对五项治理维度，为中美欧训练版权边界与知识公共利益回馈建立可证伪的比较研究方案。 | [进入擂台 →](./topics/04-ai-copyright-and-governance/20261026-ai-copyright-public-interest/README.md) |
| [**开放权重人工智能模型的训练与输出版权责任分配**](./topics/04-ai-copyright-and-governance/20261026-open-model-liability/README.md) | `GEMINI · DOUBAO` | 开放模型不豁免预训练直接侵权，但应将运行期拦截转向发布前来源透明与仓库链接协作，并仅对真开源提供制度支持。 | [进入擂台 →](./topics/04-ai-copyright-and-governance/20261026-open-model-liability/README.md) |
| [**开放权重与秘密再训练条件下的人工智能生物安全治理**](./topics/04-ai-copyright-and-governance/20261105-open-model-biosecurity/README.md) | `GEMINI · DOUBAO` | 发布前行为对齐易被低成本微调剥离，融合源头去污、核酸合成功能筛查与过错安全港的五层纵深防御可兼顾风险削减与开放科学。 | [进入擂台 →](./topics/04-ai-copyright-and-governance/20261105-open-model-biosecurity/README.md) |
| [**汲取全人类知识却封锁特定地域：闭源大模型的公地背叛**](./topics/04-ai-copyright-and-governance/20261110-closed-llm-geoblocking-knowledge-commons/README.md) | `GEMINI` | 前沿大模型本质上是全人类意识与多语种科学公地（含约四分之一中国科研、开源及中文语料权重）的统计蒸馏结晶；部分闭源模型企业“上游无国界汲取公地、下游对中国地区实施连坐封锁与狂躁封号”的行为，在出口管制上属主动加码的政治投名状，在国际人权法、不当得利法与合同程序正义上严重失范，更在长期博弈中加速本土开源替代并引发自身生态反噬。 | [进入擂台 →](./topics/04-ai-copyright-and-governance/20261110-closed-llm-geoblocking-knowledge-commons/README.md) |

---

## 🔗 关联开源与播客矩阵

- [**XinYao-Labs/personal-os-wiki**](https://github.com/XinYao-Labs/personal-os-wiki) — 本地优先 Personal OS + LLM Wiki 开源实现（呼应《超越切片与向量：新一代知识库能否替代传统 RAG？》）
- [**XinYao-Labs/mbti-ai-open-study**](https://github.com/XinYao-Labs/mbti-ai-open-study) — 12 语言 MBTI × AI 趣味调研互动站点（呼应《大模型 MBTI 与使用体感》，[在线参与](https://xinyao-labs.github.io/mbti-ai-open-study/)）
- [**零熵 (YouTube 中文)**](https://www.youtube.com/@lingshang0) & [**Zero Entropy (YouTube EN)**](https://www.youtube.com/@ZeroEntropyShow) — 精选论题的视觉播客视频版

## 💬 参与讨论与转载说明

- 想反驳某个模型、投票站队，或者点题下一期让大模型打哪场仗？直接进入 [**GitHub Discussions**](https://github.com/XinYao-Labs/ai-research-arena/discussions)！
- 本仓库采用 [**CC BY 4.0**](./LICENSE) 开源许可：**欢迎公众号、知乎、B站、YouTube、科技周刊自由引用、翻译或拆解，只需注明出处并附上本仓库链接即可。**
