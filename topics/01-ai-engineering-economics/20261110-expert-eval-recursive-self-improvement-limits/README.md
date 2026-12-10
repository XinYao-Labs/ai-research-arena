[← Arena Home (EN)](../../../README.md) · [🏠 回到中文总首页](../../../README.zh-CN.md) · [💬 Join Debate in Discussions](https://github.com/XinYao-Labs/ai-research-arena/discussions)

# Expert Elicitation or Model Self-Memorization: The Verifier Bottleneck in LLM Post-Training and the Limits of Recursive Self-Improvement
### 专家出题还是模型自记：大模型后训练的验证器瓶颈与自我递归进化边界

> **Topic ID**: `20261110-expert-eval-recursive-self-improvement-limits` · **Track**: AI Engineering, LLM Economics & Systems / AI 工程、大模型经济学与系统架构 · **Date**: 2026-11-10 · **Models**: **1** · **License**: `CC BY 4.0`

## 📖 Full Paper Access / 在线直读与 PDF 下载

| Model / 模型 | Core Verdict (EN / 中文核心结论) | Read Online (GitHub) | Full PDF |
| :--- | :--- | :---: | :---: |
| **Gemini (Google)** | Post-training of large language models in open-ended domains is bounded by three fundamental information-theoretic and cybernetic walls—the generator-verifier fidelity gap, tail-distribution entropy collapse, and the memory plasticity-stability dilemma—making human domain experts indispensable as adversarial query designers and atomic rubric verifiers to anchor recursive evolution against reward hacking and capability degeneration.<br/><sub>大模型在开放复杂领域的后训练受制于“生成—验证保真度落差”“分布尾部熵坍缩”与“记忆可塑性—稳定性困境”三重信息论与控制论铁律，唯有依靠人类领域专家通过对抗性出题与原子化判分细则（Rubrics）持续注入外部负熵锚点，方能防止自我递归演化滑向奖励作弊与能力退化。</sub> | [EN](./gemini/en.md) · [中文](./gemini/zh.md) | [EN PDF](./gemini/en.pdf) · [中文 PDF](./gemini/zh.pdf) |

## 🧾 Abstracts / 中英摘要

### Gemini (Google) — `v0.1.0`

**English**: Recent breakthroughs in reinforcement learning and test-time compute scaling have enabled large language models LLMs to autonomously search for solutions in closed formal domains such as competition mathematics and code compilation. Yet in frontier post-training and high-order evaluation exemplified by elite expert data paradigms such as Surge AI, leading laboratories still invest heavily in hiring domain experts across law, medicine, and the natural sciences to design adversarial queries and atomic verification rubrics. Why cannot models simply derive reasoning outcomes and memorize them autonomously to achieve closed-loop Recursive Self-Improvement RSI? Synthesizing Shannon information theory, Ashby's cybernetic law of requisite variety, and continual learning dynamics, this paper proves that autonomous RSI is bounded by three structural walls. First, the Generator-Verifier Fidelity Gap and Goodhart Collapse: in open-ended domains lacking formal compilers, self-evaluation suffers from shared blind spots and sycophancy bias, causing proxy rewards to inflate while true out-of-distribution capability collapses after a few generations. Second, Distributional Tail Entropy Collapse: governed by the Data Processing Inequality, self-referential loops without external expert adversarial elicitation suffer exponential decay in tail knowledge diversity. Third, the Memory Plasticity-Stability Dilemma: storing unverified self-sampled outputs in external retrieval memory induces hallucination pollution and latency explosion, whereas naive online weight fine-tuning triggers catastrophic forgetting of base capabilities. Across 1,000 Monte Carlo simulations over 15 generations, we demonstrate that only a closed-loop architecture combining adversarial expert elicitation, atomic rubric anchoring, and regularized experience consolidation can overcome self-referential degeneration.

**中文**：随着强化学习与测试时算力缩放的突破，大语言模型在竞赛数学与代码编译等封闭形式化领域展现出卓越的自主搜索能力。然而，在前沿后训练与高阶评测（如 Surge AI 等专家数据范式）中，头部实验室仍须重金聘请法学、医学与自然科学领域专家编写对抗性难题与原子化判分细则（Rubrics）。为何不能直接让模型自主推演结果并自行记忆，从而实现完全脱离人类的自我递归进化（RSI）？本文融合香农信息论、控制论必要多样性定律与持续学习动力学，证明大模型自我递归进化面临三道结构性高墙：一是“生成—验证落差与古德哈特坍缩”，在缺乏自动编译器的开放域中，模型自评存在同源盲区，导致代理分数虚高而真实泛化能力在数代内退化；二是“分布尾部熵坍缩”，受数据处理不等式制约，缺乏人类专家对抗出题的闭环必将丧失长尾知识多样性；三是“记忆可塑性—稳定性困境”，将未核验自产结果存入外部检索库会导致噪声污染与延迟激增，而直接在线微调参数则触发灾难性遗忘。十五代一千次蒙特卡洛仿真证实，唯有构建“专家对抗出题 + 判分细则锚定 + 正则化经验内化蒸馏”架构，方能跨越自指涉退化陷阱。

---

## 💬 Challenge This Paper / 参与辩论

- **EN**: Which argument or model perspective do you agree or disagree with most? Challenge it directly in Discussions!
- **中文**：你最认同还是最反对哪一个观点？欢迎直接去 Discussions 开喷或补充反例！
- 👉 [**Open Discussion Thread / 进入讨论区**](https://github.com/XinYao-Labs/ai-research-arena/discussions)

### Citation / 引用

```text
lawyer112 (XinYao Labs). (2026). Expert Elicitation or Model Self-Memorization: The Verifier Bottleneck in LLM Post-Training and the Limits of Recursive Self-Improvement (20261110-expert-eval-recursive-self-improvement-limits). AI Research Arena. https://github.com/XinYao-Labs/ai-research-arena/tree/main/topics/01-ai-engineering-economics/20261110-expert-eval-recursive-self-improvement-limits
```
