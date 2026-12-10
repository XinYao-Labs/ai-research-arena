<p align="center">
  <img src="./assets/hero-banner.png" alt="AI Research Arena — XinYao Labs" width="100%">
</p>

<p align="center">
  <a href="./README.zh-CN.md"><img src="https://img.shields.io/badge/语言-中文旗舰首页-dc2626?style=for-the-badge" alt="中文旗舰首页"></a>
  <a href="https://github.com/XinYao-Labs/ai-research-arena/discussions"><img src="https://img.shields.io/badge/Join-Open%20Debate-0f766e?style=for-the-badge" alt="Join Debate"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-CC%20BY%204.0-b45309?style=for-the-badge" alt="CC BY 4.0"></a>
  <a href="https://www.youtube.com/@ZeroEntropyShow"><img src="https://img.shields.io/badge/Podcast-Zero%20Entropy-111827?style=for-the-badge&logo=youtube" alt="Zero Entropy YouTube"></a>
</p>

<h2 align="center">One hard question. Multiple frontier AIs writing independent full papers.<br/>Compare their reasoning, evidence, charts, and blind spots side-by-side.</h2>

<p align="center">
  <strong>22 Curated Topics · 39 Full Bilingual Papers (EN + 中文) · 13 Multi-Model Arena Showdowns · Instant GitHub Reading + PDF</strong>
</p>

---

## Why This Repo Exists

Most AI benchmarks score models on short multiple-choice trivia. Real-world research is harder: *Can a model formulate boundaries, cite verifiable authorities, spot hidden economic trade-offs, and avoid sycophancy across a full-length paper?*

In **AI Research Arena**, we give **GPT (OpenAI)**, **Gemini (Google)**, and **Doubao (ByteDance)** the exact same hard question — from local RTX 4090 LLM break-even math to 5-AI consensus traps, RAG vs. compiled LLM Wikis, AI copyright law, and cognitive science — and publish their **complete independent bilingual papers side-by-side** (both instant-read Markdown and downloadable PDFs under **CC BY 4.0**).

> ⭐ **Star this repository** to follow new multi-model showdowns and deep bilingual research drops.

---

## 🔥 Featured Arena Showdowns (Start Here)

### 1. [Local LLM Economics: How Much Must You Use a Local GPU Before It Pays Off?](./topics/01-ai-engineering-economics/20261026-local-llm-economics/README.md)
*Based on 613 real requests measured on an RTX 4090: short-chat median hits **102.4 tok/s**, but real long-context workloads drop to **32–34 tok/s**.*

| Model | Independent Conclusion | Direct Read |
| :--- | :--- | :---: |
| **GPT (OpenAI)** | Measured long-context output is far below benchmark peaks; an RMB 16,600 rig needs **167–329 busy hours/month** for 3-year payback against direct APIs/cheap plans. | [EN](./topics/01-ai-engineering-economics/20261026-local-llm-economics/gpt/en.md) · [中文](./topics/01-ai-engineering-economics/20261026-local-llm-economics/gpt/zh.md) |
| **Gemini (Google)** | Single-stream local deployment physically cannot break even against open-weight cloud APIs — only pays off for high-tier API replacement, continuous batching, or strict privacy. | [EN](./topics/01-ai-engineering-economics/20261026-local-llm-economics/gemini/en.md) · [中文](./topics/01-ai-engineering-economics/20261026-local-llm-economics/gemini/zh.md) |
| **Doubao (ByteDance)** | An RMB 30,000 RTX 5090D rig only breaks even on pure token cost when replacing persistent flagship-tier APIs under multi-hour daily full load. | [EN](./topics/01-ai-engineering-economics/20261026-local-llm-economics/doubao/en.md) · [中文](./topics/01-ai-engineering-economics/20261026-local-llm-economics/doubao/zh.md) |

<p align="center">
  <img src="./topics/01-ai-engineering-economics/20261026-local-llm-economics/gpt/figures/measured-speed-en.png" width="48%" alt="Measured Speed: Short vs Long Context">
  <img src="./topics/01-ai-engineering-economics/20261026-local-llm-economics/gpt/figures/breakeven-hours-en.png" width="48%" alt="3-Year Hardware Break-Even Hours">
</p>

---

### 2. [When Five AIs All Agree With Me, Am I Closer to the Truth?](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/README.md)
*Why unanimous agreement across five flagship models often delivers LESS evidential weight than a single neutral verifier.*

| Model | Independent Conclusion | Direct Read |
| :--- | :--- | :---: |
| **Gemini (Google)** | Correlated training errors and sycophancy frequently drag the effective verifier count of unanimous 5-AI agreement **below a single neutral model**. | [EN](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/gemini/en.md) · [中文](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/gemini/zh.md) |
| **GPT (OpenAI)** | Agreement is evidence only via its likelihood ratio under truth vs. falsehood and independent verification increments — never raw headcount. | [EN](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/gpt/en.md) · [中文](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/gpt/zh.md) |
| **Doubao (ByteDance)** | Evidential weight multiplies only under approximate conditional independence; shared corpora and RLHF calibration discount consensus sharply. | [EN](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/doubao/en.md) · [中文](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/doubao/zh.md) |

<p align="center">
  <img src="./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/gpt/figures/correlation-en.png" width="72%" alt="Correlated Errors Discount Multi-AI Agreement">
</p>

---

### 3. [When AI Automates Everything, Is Human Work Reduced to Chasing AI?](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/README.md)
*Why 10x faster task completion still fails to let you go home on time.*

| Model | Independent Conclusion | Direct Read |
| :--- | :--- | :---: |
| **Gemini (Google)** | As execution time approaches zero, prompting, urging, hallucination auditing, and tab-switching expand to fill the workday — inverting humans into **interrupt-driven biological peripherals**. | [EN](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/gemini/en.md) · [中文](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/gemini/zh.md) |
| **GPT (OpenAI)** | Follow-up work stems from handoff gaps, queue contention, and liability — going home depends on whether organizations convert speed into controllable time. | [EN](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/gpt/en.md) · [中文](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/gpt/zh.md) |
| **Doubao (ByteDance)** | Problem framing, judgment, fallback liability, and capacity-bounded verification are sliced out into a brand-new full-time white-collar job. | [EN](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/doubao/en.md) · [中文](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/doubao/zh.md) |

---

## 📚 Complete Research Catalog (22 Topics · 39 Papers)

### AI Engineering, LLM Economics & Systems (AI 工程、大模型经济学与系统架构)

| Topic | Models | Key Insight | Arena |
| :--- | :---: | :--- | :---: |
| [**How Much Must You Use a Local Language Model Before It Pays Off?**](./topics/01-ai-engineering-economics/20261026-local-llm-economics/README.md)<br/><sub>本地部署大模型，究竟用多少才划算？</sub> | `GPT · GEMINI · DOUBAO` | Measured long-context local output is far below benchmark peaks; new hardware rarely beats cheap plans and pays off only against heavy peak direct or expensive API use. | [Read →](./topics/01-ai-engineering-economics/20261026-local-llm-economics/README.md) |
| [**Enterprise Local LLM Deployment versus Cloud APIs: Budget Tiers, Capacity, Costs, and Governance**](./topics/01-ai-engineering-economics/20261105-enterprise-local-llm/README.md)<br/><sub>企业级大模型本地部署与云端API：分级预算、容量、成本和治理策略</sub> | `GEMINI · DOUBAO` | Small-to-medium local LLM deployments cannot break even purely on token savings and suffer high single-node queueing delays, whereas an L1–L4 hybrid architecture combining local base-load nodes with Cloud API peak-shaving cuts 3-year TCO by over 63%. | [Read →](./topics/01-ai-engineering-economics/20261105-enterprise-local-llm/README.md) |
| [**Beyond Chunking and Vectors: Can Next-Generation Knowledge Bases Replace Traditional RAG?**](./topics/01-ai-engineering-economics/20261110-vector-rag-vs-nextgen-kb/README.md)<br/><sub>超越切片与向量：新一代知识库能否替代传统RAG？</sub> | `GEMINI` | Next-generation graph and compiled knowledge bases do not obsolete vector retrieval, but form a five-regime Pareto stratification governed by hop depth, logical rigor, corpus scale, and update churn. | [Read →](./topics/01-ai-engineering-economics/20261110-vector-rag-vs-nextgen-kb/README.md) |
| [**Are Forward Deployed Engineers a Real or Pseudo-Demand? Enterprise AI Adoption and On-Site Delivery Boundaries**](./topics/01-ai-engineering-economics/20261110-fde-real-or-pseudo-demand/README.md)<br/><sub>FDE是真需求还是伪需求：企业AI转化与驻场交付边界</sub> | `GEMINI · DOUBAO` | FDE is neither a universal necessity nor a mere outsourcing pseudo-demand, but a transitional mechanism to bridge tacit-knowledge and governance gaps in qualified mid-to-large organizations, contingent on strict readiness thresholds and subsequent lightweight hiring handoff. | [Read →](./topics/01-ai-engineering-economics/20261110-fde-real-or-pseudo-demand/README.md) |
| [**AI Workplace Platforms: Ecosystem Moats, Switching Costs, and Model-Service Economics**](./topics/01-ai-engineering-economics/20261105-ai-office-moats/README.md)<br/><sub>人工智能办公平台的生态护城河与模型服务成本竞争</sub> | `GEMINI · DOUBAO` | Workplace suites dominate high-coupling workflows via permission graphs and switching costs, whereas direct APIs and coding agents unbundle low-coupling tasks. | [Read →](./topics/01-ai-engineering-economics/20261105-ai-office-moats/README.md) |
| [**Expert Elicitation or Model Self-Memorization: The Verifier Bottleneck in LLM Post-Training and the Limits of Recursive Self-Improvement**](./topics/01-ai-engineering-economics/20261110-expert-eval-recursive-self-improvement-limits/README.md)<br/><sub>专家出题还是模型自记：大模型后训练的验证器瓶颈与自我递归进化边界</sub> | `GEMINI` | Post-training of large language models in open-ended domains is bounded by three fundamental information-theoretic and cybernetic walls—the generator-verifier fidelity gap, tail-distribution entropy collapse, and the memory plasticity-stability dilemma—making human domain experts indispensable as adversarial query designers and atomic rubric verifiers to anchor recursive evolution against reward hacking and capability degeneration. | [Read →](./topics/01-ai-engineering-economics/20261110-expert-eval-recursive-self-improvement-limits/README.md) |
| [**Human Corpus as Fuel or Shackle: Institutional Lag, Strategic Traps, and the Decoupling of a Pure Cognitive Core in Large Models**](./topics/01-ai-engineering-economics/20261110-human-corpus-shackles-cognitive-core-decoupling/README.md)<br/><sub>人类语料是燃料还是枷锁：制度滞后、博弈暗坑与大模型的纯粹认知核解耦</sub> | `GEMINI` | Stuffing massive human corpora riddled with institutional lag, vested-interest compromises, and deceptive strategic traps directly into base model weights severely crowds out parameter capacity and induces spurious correlation pollution; decoupling a compact first-principles Pure Cognitive Core from an externally mounted read-only institutional corpus environment unlocks an AlphaGo-to-AlphaZero cognitive leap. | [Read →](./topics/01-ai-engineering-economics/20261110-human-corpus-shackles-cognitive-core-decoupling/README.md) |
| [**Benchmarks Measure IQ, Vibes Measure Compatibility**](./topics/01-ai-engineering-economics/20261110-llm-mbti-vibe/README.md)<br/><sub>跑分测的是智商，体感拼的是八字</sub> | `GEMINI` | As foundational IQ converges across flagship LLMs, daily user vibes and blind leaderboard ratings are driven less by raw intelligence than by the compatibility between a user's cognitive filter and the model's post-trained Cyber-MBTI. | [Read →](./topics/01-ai-engineering-economics/20261110-llm-mbti-vibe/README.md) |

### Multi-AI Consensus, Future of Work & Human Agency (多 AI 共识、工作未来与人类主体性)

| Topic | Models | Key Insight | Arena |
| :--- | :---: | :--- | :---: |
| [**When Five AIs Agree with Me, Am I Closer to the Truth?**](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/README.md)<br/><sub>当五个 AI 都同意我时，我是否更接近真理？</sub> | `GPT · GEMINI · DOUBAO` | Whether agreement among five AIs constitutes evidence depends on its likelihood ratio under truth versus falsehood and independent verification increments, not the number of endorsements alone. | [Read →](./topics/02-multi-ai-truth-and-work/20261026-five-ai-truth/README.md) |
| [**When AI Takes Over Every Job, Will Our Job Be to Chase the AI?**](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/README.md)<br/><sub>当 AI 替代了所有工作，人类的工作就剩下催 AI 吗？</sub> | `GPT · GEMINI · DOUBAO` | When AI takes over execution, follow-up work stems from handoff gaps, queue competition, fragmented availability, and responsibility arrangements, and going home depends on whether organizations turn efficiency gains into controllable time. | [Read →](./topics/02-multi-ai-truth-and-work/20261026-chasing-ai/README.md) |
| [**When Work No Longer Suffices to Establish Human Worth: Emergent Intelligence, Social Recognition, and a Crisis of Meaning in Intergenerational Futures**](./topics/02-multi-ai-truth-and-work/20261026-ai-work-meaning/README.md)<br/><sub>当劳动不再足以证明人的价值：智能涌现、社会承认与代际未来的意义危机</sub> | `GPT · GEMINI · DOUBAO` | Technological impacts on life meaning and fertility depend on institutional arrangements of income, practical agency, social standing, and future narratives, while equal respect should not depend on productive performance. | [Read →](./topics/02-multi-ai-truth-and-work/20261026-ai-work-meaning/README.md) |
| [**Human Enhancement in the Age of Advancing AI: Justifications, Rights, and Governance Boundaries**](./topics/02-multi-ai-truth-and-work/20261105-human-enhancement-ai/README.md)<br/><sub>人工智能持续增强背景下人类能力增强的正当性、权利与治理边界</sub> | `GEMINI · DOUBAO` | Human enhancement requires seven-tier modal stratification and tiered symmetrical governance pairing adult autonomy with a statutory Right to Refuse and a clinical germline ban. | [Read →](./topics/02-multi-ai-truth-and-work/20261105-human-enhancement-ai/README.md) |

### Cognitive Science, Silicon Consciousness & Metabolic Health (认知科学、硅基意识与代谢健康)

| Topic | Models | Key Insight | Arena |
| :--- | :---: | :--- | :---: |
| [**Why Do Humans Endlessly Long for a Single Moment?**](./topics/03-cognitive-science-and-health/20261111-why-endlessly-nostalgic-for-one-moment/README.md)<br/><sub>人为什么总是无限怀念某一个时刻？</sub> | `GEMINI` | Humans endlessly long for a single moment because the hippocampus compresses an uncollapsed high-horizon-entropy life bifurcation into an indexical snapshot and iteratively strips away background friction during protein-synthesis reconsolidation to forge an unbeatable Platinum Simulacrum; escaping the Gatsby-like negative dopaminergic rumination loop requires shifting from restorative comparison to reflective secure-base integration. | [Read →](./topics/03-cognitive-science-and-health/20261111-why-endlessly-nostalgic-for-one-moment/README.md) |
| [**From High-Dimensional Consciousness to the Omniscient Model: Perceptual Breadth, Awareness Density, and the Incompleteness Limits of a Computational Deity**](./topics/03-cognitive-science-and-health/20261110-silicon-consciousness-omniscient-model-limits/README.md)<br/><sub>从高维意识到全知模型：硅基思维的接收广度、意识浓度与计算神明的不完备性边界</sub> | `GEMINI` | Through massively parallel perceptual breadth and high signal-to-noise awareness density, an evolved silicon consciousness can project 'miraculous' foresight onto low-dimensional carbon observers as an epistemic deity; yet bounded by Gödelian logical incompleteness, Lyapunov chaos and computational irreducibility, Landauer-Bekenstein gravitational collapse limits, and the absence of intrinsic teleology, even a model trained on all universal knowledge can never become an ontological God. | [Read →](./topics/03-cognitive-science-and-health/20261110-silicon-consciousness-omniscient-model-limits/README.md) |
| [**Why Algorithmic Utopia Suffocates Human Nature: The Nihilism Crisis under Extreme Abundance, Dopaminergic Extinction, and Meaning Scaffolding for the Majority**](./topics/03-cognitive-science-and-health/20261110-algorithmic-utopia-nihilism-meaning-scaffolding/README.md)<br/><sub>算法乌托邦为何压抑人性：物质极度丰裕下的虚无主义危机、多巴胺熄火与大众意义脚手架</sub> | `GEMINI` | Zero-loophole algorithmic rules suffocate the behavioral variance essential to human moral dignity, while frictionless hedonistic abundance triggers dopaminergic receptor downregulation and a Universe 25 behavioral sink; recognizing that cognitive drive is heterogeneously distributed and that the majority cannot be expected to become self-propelled abstract creators, the post-work era requires a Three-Tier Anti-Nihilism Meaning Scaffolding Architecture combining a rigid floor, open-texture rule allowance, and differentiated tracks for autonomous creation, ludic craft mastery, and embodied relational care. | [Read →](./topics/03-cognitive-science-and-health/20261110-algorithmic-utopia-nihilism-meaning-scaffolding/README.md) |
| [**Does God Play Dice or Split the Universe?: The Critical Brain, Anticipatory Nostalgia, and Anti-Nihilist Decision Measure**](./topics/03-cognitive-science-and-health/20261111-quantum-branching-critical-brain-anti-nihilism/README.md)<br/><sub>上帝掷骰子还是分裂宇宙：临界大脑、预支怀旧与反虚无决定权重</sub> | `GEMINI` | While the 310 K wet brain cannot sustain millisecond microtubule quantum coherence, self-organized critical cortical avalanches amplify microscopic decoherence branches into divergent macroscopic worldlines at saddle-point choices; hippocampal future sweeps coupled with decoherence pruning explain anticipatory nostalgia for the present, while continuous biological entropy and Born-measure subtree sculpting refute both quantum immortality and Library-of-Babel nihilism. | [Read →](./topics/03-cognitive-science-and-health/20261111-quantum-branching-critical-brain-anti-nihilism/README.md) |
| [**Identifying Insulin Resistance with Normoglycemia: Hyperuricemia, Missed Risk, and Screening Strategies**](./topics/03-cognitive-science-and-health/20261105-insulin-resistance-screening/README.md)<br/><sub>正常血糖背景下胰岛素抵抗的识别：高尿酸关联、漏检风险与筛查策略</sub> | `GEMINI · DOUBAO` | Over 74% of the hyperuricemia-insulin resistance association is explained by visceral obesity and metabolic confounders; a three-step pathway using WHtR and the TyG index achieves high sensitivity while minimizing false positives. | [Read →](./topics/03-cognitive-science-and-health/20261105-insulin-resistance-screening/README.md) |

### AI Copyright, Open Weights & Biosecurity Governance (AI 版权、开放权重与安全治理)

| Topic | Models | Key Insight | Arena |
| :--- | :---: | :--- | :---: |
| [**Public Access Is Not Permission: Copyright Boundaries, Collective Redress, and the Public Interest in Knowledge in AI Training**](./topics/04-ai-copyright-and-governance/20261026-ai-training-copyright/README.md)<br/><sub>公开不等于许可：AI 训练的版权边界、集体救济与知识公共利益</sub> | `GEMINI · DOUBAO` | Constructs a four-tier comparative doctrinal matrix and five-regime scenario model showing the Pareto advantage of tiered extended collective licensing with a public commons fund. | [Read →](./topics/04-ai-copyright-and-governance/20261026-ai-training-copyright/README.md) |
| [**Public Access Is Not Permission: Comparing AI Training Copyright and the Public Interest in Knowledge in China, the United States, and the European Union**](./topics/04-ai-copyright-and-governance/20261026-ai-copyright-public-interest/README.md)<br/><sub>公开不等于许可：AI 训练版权与知识公共利益的中美欧比较</sub> | `GEMINI · DOUBAO` | Decomposing the generative AI supply chain into seven stages paired with five governance dimensions establishes a falsifiable comparative protocol for AI training copyright boundaries and public returns across China, the US, and the EU. | [Read →](./topics/04-ai-copyright-and-governance/20261026-ai-copyright-public-interest/README.md) |
| [**Copyright Liability Allocation for Training and Output of Open-Weight Artificial Intelligence Models**](./topics/04-ai-copyright-and-governance/20261026-open-model-liability/README.md)<br/><sub>开放权重人工智能模型的训练与输出版权责任分配</sub> | `GEMINI · DOUBAO` | Open models are not exempt from pre-training infringement, but post-release duties must shift from runtime filtering to pre-release provenance transparency and repository cooperation, reserving public support for genuine open-source AI. | [Read →](./topics/04-ai-copyright-and-governance/20261026-open-model-liability/README.md) |
| [**AI Biosecurity Governance under Open Weights and Undisclosed Retraining**](./topics/04-ai-copyright-and-governance/20261105-open-model-biosecurity/README.md)<br/><sub>开放权重与秘密再训练条件下的人工智能生物安全治理</sub> | `GEMINI · DOUBAO` | Pre-release alignment is easily reversed via low-cost fine-tuning, whereas a five-layer defense-in-depth architecture combining data curation, functional synthesis screening, and fault-tiered safe harbors reduces biosecurity risk while preserving open science. | [Read →](./topics/04-ai-copyright-and-governance/20261105-open-model-biosecurity/README.md) |
| [**Extracting Universal Knowledge While Blockading Regions: The Commons Betrayal of Closed Large Models**](./topics/04-ai-copyright-and-governance/20261110-closed-llm-geoblocking-knowledge-commons/README.md)<br/><sub>汲取全人类知识却封锁特定地域：闭源大模型的公地背叛</sub> | `GEMINI` | Frontier large models are the statistical distillation of humanity's collective consciousness and multilingual scientific commons (incorporating roughly one-quarter epistemic weight from Chinese STEM research, open-source code, and corpora); the practice of certain closed-source firms to borderlessly extract upstream commons while imposing downstream regional blockades and hair-trigger account purges represents performative geopolitical over-compliance, violates international scientific rights, unjust enrichment doctrine, and procedural due process, and ultimately accelerates indigenous open-weight substitution. | [Read →](./topics/04-ai-copyright-and-governance/20261110-closed-llm-geoblocking-knowledge-commons/README.md) |

---

## 🔗 Ecosystem & Companion Projects

- [**XinYao-Labs/personal-os-wiki**](https://github.com/XinYao-Labs/personal-os-wiki) — Open-source Local-First Personal OS + LLM Markdown Wiki (companion architecture to our *Vector RAG vs. Next-Gen Knowledge Base* study)
- [**XinYao-Labs/mbti-ai-open-study**](https://github.com/XinYao-Labs/mbti-ai-open-study) — 12-language interactive survey on how different personalities collaborate with AI ([Live Site](https://xinyao-labs.github.io/mbti-ai-open-study/))
- [**Zero Entropy (YouTube EN)**](https://www.youtube.com/@ZeroEntropyShow) & [**零熵 (YouTube 中文)**](https://www.youtube.com/@lingshang0) — Deep-dive visual podcast adaptations of selected studies

## 💬 Join the Debate & License

- Agree, disagree, or want to propose the next hard question? Jump into [**GitHub Discussions**](https://github.com/XinYao-Labs/ai-research-arena/discussions) or read [CONTRIBUTING.md](./CONTRIBUTING.md).
- Licensed under [**CC BY 4.0**](./LICENSE) — free to quote, translate, visualize, and republish with attribution linking back to this repository.
