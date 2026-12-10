[← Arena Home (EN)](../../../README.md) · [🏠 回到中文总首页](../../../README.zh-CN.md) · [💬 Join Debate in Discussions](https://github.com/XinYao-Labs/ai-research-arena/discussions)

# AI Biosecurity Governance under Open Weights and Undisclosed Retraining
### 开放权重与秘密再训练条件下的人工智能生物安全治理

> **Topic ID**: `20261105-open-model-biosecurity` · **Track**: AI Copyright, Open Weights & Biosecurity Governance / AI 版权、开放权重与安全治理 · **Date**: 2026-11-06 · **Models**: **2** · **License**: `CC BY 4.0`

## ⚔️ Multi-Model Arena Showdown (2 Independent Papers / 多模型同题擂台)

Each frontier model researched and wrote a complete, independent bilingual paper on this exact same question:

| Model / 模型 | Core Verdict (EN / 中文核心结论) | Read Online (GitHub) | Full PDF |
| :--- | :--- | :---: | :---: |
| **Gemini (Google)** | Pre-release alignment is easily reversed via low-cost fine-tuning, whereas a five-layer defense-in-depth architecture combining data curation, functional synthesis screening, and fault-tiered safe harbors reduces biosecurity risk while preserving open science.<br/><sub>发布前行为对齐易被低成本微调剥离，融合源头去污、核酸合成功能筛查与过错安全港的五层纵深防御可兼顾风险削减与开放科学。</sub> | [EN](./gemini/en.md) · [中文](./gemini/zh.md) | [EN PDF](./gemini/en.pdf) · [中文 PDF](./gemini/zh.pdf) |
| **Doubao (ByteDance)** | Initial refusals under open weights do not guarantee long-term safety; governance must layer release, compute, synthesis screening, and public-health defense responsibilities by actual control.<br/><sub>开放权重下初始拒答不等同于长期安全，应按控制能力分层配置发布、算力、合成筛查与公共卫生防御责任。</sub> | [EN](./doubao/en.md) · [中文](./doubao/zh.md) | [EN PDF](./doubao/en.pdf) · [中文 PDF](./doubao/zh.pdf) |

## 🧾 Abstracts / 中英摘要

### Gemini (Google) — `v0.1.1`

**English**: When foundation model weights are publicly distributed and subjected to continued pre-training or fine-tuning outside the original developer's control, traditional AI governance anchored in pre-release behavioral alignment RLHF/DPO, acceptable use policies, and centralized API monitoring suffers a structural breakdown. Combining empirical machine-learning security analysis, comparative doctrinal legal analysis across China, the United States, the European Union, and the United Kingdom, and a five-stage biosecurity kill-chain model, we evaluate four threat actor profiles T1–T4 across five governance regimes G1–G5. We find that: 1 parameter-efficient fine-tuning LoRA/QLoRA using 1 to 8 consumer GPUs 10^{16.5}–10^{18.8} FLOP, costing under \300 strips refusal guardrails within hours, leaving an alignment-only regime G1 with residual breakthrough probabilities of 0.015740 for technical LoRA actors T2 and 0.106799 for biological design tool BDT retraining teams T3, and an aggregate relative risk reduction RRR of only 43.61%; 2 blanket compute and open-weight bans G2 raise aggregate RRR to 70.25% but inflict a 38.5% false-positive chilling rate on legitimate biomedical research and reduce open-science retention to 42.0%; and 3 a Proportional Five-Layer Defense-in-Depth Architecture G4—integrating pre-training hazardous data curation and unlearning, tiered BDT access, dual-track cloud KYC, mandatory universal nucleic acid synthesis functional screening, fault-tiered safe harbors, and metagenomic biosurveillance—reduces mean residual risk to 0.001307 99.18% aggregate RRR while containing false-positive delays to 6.4% and preserving 89.2% of open-science innovation, achieving the highest proportionality score 67.25. Model parameters are heuristically calibrated from published studies as a comparative tool for institutional resilience.

**中文**：当基础模型权重被公开分发并在发布方控制外接受继续预训练或微调时，以发布前行为安全对齐、平台条款和接口监测为核心的治理范式面临结构性失灵。本文结合机器学习安全实证文献、中美欧英四法域比较法分析及五阶段生物安全风险链条建模，对四类威胁主体（T1至T4）与五种治理范式（G1至G5）进行反事实评估与比例原则审查。研究发现：（1）仅需1至8张消费级加速卡（10^{16.5}至10^{18.8} FLOP、成本低于300美元）的LoRA/QLoRA微调即可在数小时内剥离拒答对齐，使仅依赖发布前对齐的模式（G1）对T2与T3的残余突破概率达0.015740与0.106799，综合相对风险削减率仅43.61%；（2）一刀切算力与开源禁令（G2）虽将风险削减率升至70.25%，但合法科研误伤率达38.5%，开放科学保留率跌至42.0%；（3）整合源头语料清洗与表征遗忘、生物设计工具分级访问、云端算力尽职调查、强制全覆盖核酸合成功能筛查、过错分层安全港及宏基因组监测的五层纵深防御体系（G4），可将平均残余风险降至0.001307（风险削减率99.18%），误伤率控制在6.4%，开放科学保留率达89.2%，比例原则综合得分最高（67.25）。模型参数基于公开文献启发式校准，主要作为制度间相对韧性的比较工具。

### Doubao (ByteDance) — `v0.1.1`

**English**: When model weights can be independently held, privately deployed, and further trained outside the publisher's control, governance built on pre-release safety alignment, platform inference rules, and centralized monitoring encounters clear coverage boundaries. Using literature review and normative analysis, this paper distinguishes four scenarios—pre-release evaluation, private deployment after open weights, capability changes from post-training, and non-cooperating actors—and stresses that initial refusals must not be equated with long-term risk elimination. Empirical evaluations of open-weight models show that removing refusals is cheap and reliable, uncensored variants already circulate publicly, and current risk stems mainly from the availability of existing capabilities under no-refusal conditions rather than a significant amplification of underlying capabilities. The paper compares the legal hierarchy, regulated subjects, and enforcement mechanisms of China, the United States, the European Union, and the United Kingdom, and distinguishes professional accelerator clusters from consumer-device clusters to assess export controls, weight controls, and reporting thresholds. It argues that proportionality should govern release restrictions, licensing constraints, model and compute governance, gene-synthesis screening, liability, and public-health defense, layering the duties of publishers, deployers, platforms, compute providers, and public-health institutions while addressing harm to legitimate research, non-cooperating actors, and cross-border enforcement. No bypass steps or fabricated data are included, and conclusions retain uncertainty.

**中文**：当模型权重可被独立持有、私有部署并在发布方控制之外继续训练时，建立在发布前安全对齐、平台推理规则和集中监测之上的治理会出现明显的覆盖边界。本文采用文献综述与规范分析，区分模型发布前评估、开放权重后的私人部署、后训练导致的能力变化以及不合作主体四类情景，指出不能把初始拒答等同于长期风险消除。在威胁模型上，开放权重评估显示移除拒答成本低且可靠，公开流通的无审查变体已经存在，当前风险主要来自既有能力在无拒答条件下被自由获取，而非底层能力被显著放大。本文比较中国、美国、欧盟、英国的法律层级、适用主体与执行机制，并区分专业加速卡集群与消费级设备集群两类算力可获得性情景，讨论出口管制、模型权重管制与报告门槛的作用与局限。在责任分工上，本文主张以比例原则统辖发布限制、许可约束、模型与算力治理、基因合成筛查、责任追究和公共卫生防御，按发布者、部署者、平台、算力提供方和公共卫生机构的实际控制能力分层设定职责，并回应误伤合法研究、不合作主体和跨境执行的反论。本文不提供危险能力操作步骤，外部事实均标注来源与时点，结论保留不确定性。

---

## 💬 Challenge This Paper / 参与辩论

- **EN**: Which argument or model perspective do you agree or disagree with most? Challenge it directly in Discussions!
- **中文**：你最认同还是最反对哪一个观点？欢迎直接去 Discussions 开喷或补充反例！
- 👉 [**Open Discussion Thread / 进入讨论区**](https://github.com/XinYao-Labs/ai-research-arena/discussions)

### Citation / 引用

```text
lawyer112 (XinYao Labs). (2026). AI Biosecurity Governance under Open Weights and Undisclosed Retraining (20261105-open-model-biosecurity). AI Research Arena. https://github.com/XinYao-Labs/ai-research-arena/tree/main/topics/04-ai-copyright-and-governance/20261105-open-model-biosecurity
```
