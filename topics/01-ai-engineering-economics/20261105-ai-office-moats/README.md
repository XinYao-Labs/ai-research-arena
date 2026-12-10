[← Arena Home (EN)](../../../README.md) · [🏠 回到中文总首页](../../../README.zh-CN.md) · [💬 Join Debate in Discussions](https://github.com/XinYao-Labs/ai-research-arena/discussions)

# AI Workplace Platforms: Ecosystem Moats, Switching Costs, and Model-Service Economics
### 人工智能办公平台的生态护城河与模型服务成本竞争

> **Topic ID**: `20261105-ai-office-moats` · **Track**: AI Engineering, LLM Economics & Systems / AI 工程、大模型经济学与系统架构 · **Date**: 2026-11-06 · **Models**: **2** · **License**: `CC BY 4.0`

## ⚔️ Multi-Model Arena Showdown (2 Independent Papers / 多模型同题擂台)

Each frontier model researched and wrote a complete, independent bilingual paper on this exact same question:

| Model / 模型 | Core Verdict (EN / 中文核心结论) | Read Online (GitHub) | Full PDF |
| :--- | :--- | :---: | :---: |
| **Gemini (Google)** | Workplace suites dominate high-coupling workflows via permission graphs and switching costs, whereas direct APIs and coding agents unbundle low-coupling tasks.<br/><sub>高耦合办公流程中协同套件凭权限图谱与转换成本占优，低耦合任务则由原厂 API 与垂直代理破局。</sub> | [EN](./gemini/en.md) · [中文](./gemini/zh.md) | [EN PDF](./gemini/en.pdf) · [中文 PDF](./gemini/zh.pdf) |
| **Doubao (ByteDance)** | Model-level cost competition erodes standalone model-performance barriers but shifts platform moats upward to high-switching-cost ecosystem layers of data, workflows, identity, and agents.<br/><sub>模型成本竞争削弱了单一模型性能壁垒，但将平台护城河上移至数据、工作流、身份与智能体等高切换成本生态层。</sub> | [EN](./doubao/en.md) · [中文](./doubao/zh.md) | [EN PDF](./doubao/en.pdf) · [中文 PDF](./doubao/zh.pdf) |

## 🧾 Abstracts / 中英摘要

### Gemini (Google) — `v0.1.1`

**English**: This study investigates the determinants of sustained competitive advantage across AI workplace platforms over the next three to five years and establishes an equivalence-normalized benchmark across service delivery architectures. Grounded in switching cost economics, two-sided network externalities, and complementary assets theory, we formulate an Equivalence-Normalized Task Cost Model and a Five-Dimensional Organizational Switching Cost Threshold Model, calibrating simulations across 6 enterprise task archetypes and 4 delivery architectures 24 task-architecture pairs and 18 organizational regimes. Four findings emerge. First, headline token and seat prices create severe cost illusions: incorporating multi-turn agentic amplification M{\text{agent}} \in 2.40, 9.23, KV-cache misses, rate-limit waiting costs, enterprise access-control-list ACL synchronization, and governance risk raises the normalized cost of direct low-cost APIs to 14.16x–84.56x mean 51.81x of nominal token bills. Second, auditing labels such as Work Buddy, OpenCodeGen, and CommandCodeGen requires separating official suite modules from unverified third-party wrappers and relay aggregators; pooled key rotation degrades KV-cache hit rates \alpha = 0.18 and induces 28% peak throttling, yielding the highest mean cost \3.4637/task versus direct frontier APIs \1.0258 and suite add-ons \0.5308. Third, equilibrium bifurcates by workflow coupling \gamma: in high-coupling workflows \gamma \ge 0.65, Feishu, DingTalk, WeCom, and Microsoft 365 achieve the lowest mean cost \0.4207/task via permissioned organizational graphs, whereas in decoupled tasks \gamma = 0.20, standalone coding agents and direct APIs bypass suite boundaries. Fourth, for organizations with N \ge 200 seats in high-coupling workflows \gamma = 0.85, 36-month amortized switching costs reach \15.24–\21.39/seat/month—exceeding baseline monthly frontier API spend \14.50—proving that token price cuts alone cannot induce migration. Calibration assumptions, price volatility, and simulation limitations are disclosed.

**中文**：本文围绕未来三至五年人工智能办公平台的持续竞争优势来源与模型服务等价比较基准展开研究。基于转换成本、双边市场网络外部性与互补性资产理论，本文构建“等价任务归一化总成本模型”与“五维组织转换成本阈值模型”，对6类企业任务与4类交付架构（24组任务—架构组合与18组组织情境）进行参数校准仿真。研究发现：（1）表面Token单价或席位标价具有误导性，计入多轮代理循环膨胀（M{\text{agent}} \in 2.40, 9.23）、KV缓存失效、限速排队工时机会成本、组织权限控制列表（ACL）同步开销及合规风险溢价后，直接调用高性价比API的真实归一化总成本达表面Token账单的14.16至84.56倍（均值51.81倍）；（2）对Work Buddy、OpenCodeGen、CommandCodeGen等名称，需区分套件第一方模块与非官方第三方封装及中转聚合包，后者因共享密钥轮询使缓存命中率跌至0.18且高峰限流率达28%，其等价任务均值成本（3.4637美元）显著高于原厂前沿API直连（1.0258美元）与套件原生订阅（0.5308美元）；（3）高耦合协同流程（\gamma \ge 0.65）中，飞书、钉钉、企业微信等凭借权限图谱与审批闭环占优（均值0.4207美元），而低耦合任务（\gamma = 0.20）中原生代理可突破套件边界；（4）在N \ge 200席位的高耦合组织（\gamma = 0.85）中，36个月期人均月度转换成本达15.24至21.39美元，超过人均月度纯API账单上限（14.50美元），仅靠Token降价甚至免费无法诱导迁移。本文同时交代了校准模型假设、价格时效性与无真人微观调查的局限。

### Doubao (ByteDance) — `v0.1.1`

**English**: After generative artificial intelligence entered the workplace, underlying large-model API prices fell sharply between 2024 and 2026, with some lightweight models dropping to roughly one renminbi per million input tokens and model capability becoming commoditized. Yet platforms such as Microsoft and Google, alongside DingTalk, Feishu, WeCom and Kingsoft in China, retain strong customer stickiness. Addressing what keeps customers on an office platform as models become cheaper and to what extent model-level cost competition can dismantle platform moats, this paper combines industrial-organization theory with secondary verification of public pricing, market shares, financial reports and regulatory documents. It finds three core results. First, model-level cost competition weakens standalone barriers built on model performance alone, but shifts the center of competition upward toward harder-to-migrate layers including data accumulation, workflow embedding, identity management and application integration; the moat does not disappear but moves from model performance to ecosystem structure. Second, genuine lock-in arises not from contract clauses alone but from the accumulated weight of proprietary APIs, custom data formats, deep integration and operational habits, making migration costly, slow and risky even when cheaper alternatives exist. Third, platforms absorb model substitutability through agents, deep binding and multi-model choice, while regulatory actions such as the EU Data Act and the UK CMA cloud investigation constrain lock-in through mandatory portability and reduced switching barriers. All prices and shares carry source, time and scope; the analysis uses no proprietary data and offers no product procurement advice.

**中文**：生成式人工智能进入办公场景后，底层大模型 API 价格在 2024 至 2026 年间剧烈下降，部分轻量级模型输入价降至每百万 token 一元人民币上下，模型能力趋于商品化；但微软、谷歌以及钉钉、飞书、企业微信、金山办公等平台仍保持高客户黏性。本文围绕“模型变便宜后办公平台靠什么留住客户、成本竞争能否瓦解平台护城河”这一问题，结合产业经济学框架与公开定价、市场份额、财报及监管文件的二手核查展开分析。研究发现：第一，模型层的成本竞争削弱了单一模型性能壁垒，但把竞争重心推向数据沉淀、工作流嵌入、身份认证与应用集成等更难迁移的层次，护城河并未消失，而是从模型性能上移到生态结构；第二，真正的锁定来自专有接口、自定义数据格式、深度集成与运营习惯的累积重量，使企业即便面对更低价替代也难以低成本迁移；第三，平台通过智能体、深度绑定与多模型选择消化模型层替代压力，而欧盟《数据法案》、英国云市场调查等监管行动正通过强制可移植性降低切换障碍。本文不构成具体产品采购建议，所有价格与份额均标注来源、时点与口径。

---

## 💬 Challenge This Paper / 参与辩论

- **EN**: Which argument or model perspective do you agree or disagree with most? Challenge it directly in Discussions!
- **中文**：你最认同还是最反对哪一个观点？欢迎直接去 Discussions 开喷或补充反例！
- 👉 [**Open Discussion Thread / 进入讨论区**](https://github.com/XinYao-Labs/ai-research-arena/discussions)

### Citation / 引用

```text
lawyer112 (XinYao Labs). (2026). AI Workplace Platforms: Ecosystem Moats, Switching Costs, and Model-Service Economics (20261105-ai-office-moats). AI Research Arena. https://github.com/XinYao-Labs/ai-research-arena/tree/main/topics/01-ai-engineering-economics/20261105-ai-office-moats
```
