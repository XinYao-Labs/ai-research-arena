[← Arena Home (EN)](../../../README.md) · [🏠 回到中文总首页](../../../README.zh-CN.md) · [💬 Join Debate in Discussions](https://github.com/XinYao-Labs/ai-research-arena/discussions)

# Are Forward Deployed Engineers a Real or Pseudo-Demand? Enterprise AI Adoption and On-Site Delivery Boundaries
### FDE是真需求还是伪需求：企业AI转化与驻场交付边界

> **Topic ID**: `20261110-fde-real-or-pseudo-demand` · **Track**: AI Engineering, LLM Economics & Systems / AI 工程、大模型经济学与系统架构 · **Date**: 2026-11-10 · **Models**: **2** · **License**: `CC BY 4.0`

## ⚔️ Multi-Model Arena Showdown (2 Independent Papers / 多模型同题擂台)

Each frontier model researched and wrote a complete, independent bilingual paper on this exact same question:

| Model / 模型 | Core Verdict (EN / 中文核心结论) | Read Online (GitHub) | Full PDF |
| :--- | :--- | :---: | :---: |
| **Gemini (Google)** | FDE is neither a universal necessity nor a mere outsourcing pseudo-demand, but a transitional mechanism to bridge tacit-knowledge and governance gaps in qualified mid-to-large organizations, contingent on strict readiness thresholds and subsequent lightweight hiring handoff.<br/><sub>FDE并非普适真需求或纯外包伪需求，而是跨越特定中型组织隐性知识与治理鸿沟的过渡性机制，其成立取决于客户准入条件与后续轻量雇佣交接。</sub> | [EN](./gemini/en.md) · [中文](./gemini/zh.md) | [EN PDF](./gemini/en.pdf) · [中文 PDF](./gemini/zh.pdf) |
| **Doubao (ByteDance)** | FDE is neither a panacea nor mere outsourcing but a transitional real demand with strict readiness thresholds: short on-site sprints plus lightweight internal handoff win only in qualified mid-sized organizations, while unready small firms face a pseudo-demand.<br/><sub>FDE既非万能解药也非纯外包，而是有严格准入阈值的过渡性真需求：达标中型机构短期驻场加内部轻量接盘才占优，小微未就绪机构则为伪需求。</sub> | [EN](./doubao/en.md) · [中文](./doubao/zh.md) | [EN PDF](./doubao/en.pdf) · [中文 PDF](./doubao/zh.pdf) |

## 🧾 Abstracts / 中英摘要

### Gemini (Google) — `v0.1.0`

**English**: Enterprise adoption of generative artificial intelligence remains widely trapped in "pilot purgatory." While large enterprises have already initiated internal AI transformation, medium-sized enterprises suffer from an absorptive capacity gap because internal domain staff lack AI engineering literacy, and small firms lack upgrade budgets, resulting in macroscopically inefficient conversion. Against this backdrop, the "Forward Deployed Engineer" FDE on-site delivery model—pioneered by Palantir and widely adopted by OpenAI and vertical AI vendors—has sparked intense debate over whether it represents a real structural necessity or a low-margin outsourcing pseudo-demand. Drawing on absorptive capacity theory, transaction cost economics, and O-Ring production functions, we develop a parametric techno-economic and organizational simulation model across five firm-size tiers, four staffing paths, and a six-dimension law firm readiness matrix all cost, hour, and adoption parameters are explicitly labeled illustrative engineering-economic scenarios rather than random-sample survey estimates. Our results demonstrate that: 1 for 15-person micro firms and 45-person commission-based law firms, FDE deployment yields 3-year Net Present Values NPVs of -975.14k CNY and -1,270.80k CNY, underperforming off-the-shelf SaaS +218.02k and +649.43k CNY and constituting a pseudo-demand; 2 for qualified 100-person integrated medium firms, direct in-house AI team building yields -2,540.03k CNY NPV due to hiring adverse selection, whereas a two-stage "FDE 0-to-1 sprint plus internal lightweight Legal Knowledge Engineer handoff" achieves +6,667.34k CNY NPV, confirming a core real demand; 3 law firm on-site engagements require passing six readiness gates R1\text{–}R6 \ge 0.60, as any single bottleneck triggers O-Ring collapse; and 4 supply-side cross-client platform reusability must exceed 55%–85% to escape the low-margin IT outsourcing trap.

**中文**：生成式人工智能在企业端的落地普遍陷入“试点炼狱”。大型企业已启动内部智能化，中型企业受困于内部人员缺乏AI工程化与业务转化的吸收能力，小微企业则缺乏升级预算，导致宏观转化效率低下。在此背景下，源自Palantir并被OpenAI等广泛采用的“前线部署工程师”（FDE）驻场模式引发争议。本文结合吸收能力理论、交易成本经济学与O型环互补生产函数，构建覆盖五类规模企业、四种用人路径与律师事务所六维准入条件的参数化仿真模型（全部成本、工时与采纳率均为明确标注的工程与组织经济学情景参数，非抽样调查统计）。研究表明：（1）对15人小微企业与45人纯提成制律所，FDE驻场三年净现值（NPV）分别为-97.51万元与-127.08万元，劣于通用SaaS，属典型“伪需求”；（2）对100人达标中型一体化机构，直接自招全栈AI团队因逆向选择导致NPV为-254.00万元，而“FDE短期攻坚+内部轻量级法律知识工程师接盘”实现+666.73万元NPV，属结构性“真需求”；（3）律所驻场须满足治理分摊、业务密度、数字语料、合伙人赋权、合规隔离与接盘岗位六维准入阈值，任一维度低于0.60将触发短板坍塌；（4）供给侧跨客户平台复用率须突破55%—85%，方能脱离低毛利外包泥潭。

### Doubao (ByteDance) — `v0.1.0`

**English**: Forward Deployed Engineers FDEs are celebrated in one strand of industry narrative as the silver bullet that closes the "last mile" of enterprise artificial intelligence adoption, and dismissed in another as low-margin bespoke outsourcing. This paper rejects both extremes and characterizes the FDE as a transitional real demand governed by strict entry thresholds. It first builds a unified framework from the productivity J-curve of general purpose technologies, absorptive capacity, transaction cost economics, the O-ring complementary production function, and the theory of tacit knowledge. It then incorporates the confidentiality duties of lawyers, the hallucination rates of commercial legal artificial intelligence, and the special constraints of high-compliance on-site work, and constructs a reproducible techno-economic simulation using only the Python standard library with a fixed random seed. For four organizational tiers—large, mid-sized, small, and micro—the model computes the three-year net present value of four paths: buying generic software, building an in-house team, full-time FDE residency, and FDE foundation-building followed by lightweight internal handoff. It also measures six-dimensional readiness, the personday break-even point, the hiring substitution threshold, and supply-side reuse margins. The simulation shows that qualified mid-sized organizations obtain a robustly positive net present value only under the short-residency-plus-internal-handoff combination, whereas unready small and micro organizations face negative net present values under every path, constituting a pseudo-demand. All monetary figures are explicitly assumed simulation outputs rather than real statistics; the boundaries of applicability, parameter sensitivity, and limitations are addressed in the text.

**中文**：前线部署工程师（Forward Deployed Engineer，FDE）被一部分产业叙事奉为打通企业人工智能落地“最后一公里”的万能解药，又被另一部分观点贬低为低毛利的定制外包。本文不接受这两个极端，而是把 FDE 界定为一种具有严格准入阈值的过渡性真需求。研究先以通用目的技术生产率 J 曲线、吸收能力、交易成本、O 型环互补生产函数与隐性知识理论搭建统一框架，再结合律师保密义务、商业法律人工智能幻觉率与高合规驻场的特殊约束，构建仅用标准库、固定随机种子、可复现的技术经济仿真模型。模型对大、中、小、微四类机构，分别核算采购通用软件、自建团队、FDE 全程驻场、FDE 筑基加内部轻量接盘四条路径的三年净现值，并测度六维就绪度、驻场人天盈亏平衡、雇佣替代阈值与供给侧复用毛利率。模拟结果显示：达标中型机构只有在短期驻场加内部接盘的组合下获得稳健正净现值，而未就绪的小微机构在任何路径下净现值均为负，构成伪需求。本文全部货币数字均为显式假设的模拟结果，不代表真实统计；结论的适用边界、参数敏感性与局限在正文专门交代。

---

## 💬 Challenge This Paper / 参与辩论

- **EN**: Which argument or model perspective do you agree or disagree with most? Challenge it directly in Discussions!
- **中文**：你最认同还是最反对哪一个观点？欢迎直接去 Discussions 开喷或补充反例！
- 👉 [**Open Discussion Thread / 进入讨论区**](https://github.com/XinYao-Labs/ai-research-arena/discussions)

### Citation / 引用

```text
lawyer112 (XinYao Labs). (2026). Are Forward Deployed Engineers a Real or Pseudo-Demand? Enterprise AI Adoption and On-Site Delivery Boundaries (20261110-fde-real-or-pseudo-demand). AI Research Arena. https://github.com/XinYao-Labs/ai-research-arena/tree/main/topics/01-ai-engineering-economics/20261110-fde-real-or-pseudo-demand
```
