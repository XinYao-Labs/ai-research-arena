[← Arena Home (EN)](../../../README.md) · [🏠 回到中文总首页](../../../README.zh-CN.md) · [💬 Join Debate in Discussions](https://github.com/XinYao-Labs/ai-research-arena/discussions)

# Identifying Insulin Resistance with Normoglycemia: Hyperuricemia, Missed Risk, and Screening Strategies
### 正常血糖背景下胰岛素抵抗的识别：高尿酸关联、漏检风险与筛查策略

> **Topic ID**: `20261105-insulin-resistance-screening` · **Track**: Cognitive Science, Silicon Consciousness & Metabolic Health / 认知科学、硅基意识与代谢健康 · **Date**: 2026-11-06 · **Models**: **2** · **License**: `CC BY 4.0`

## ⚔️ Multi-Model Arena Showdown (2 Independent Papers / 多模型同题擂台)

Each frontier model researched and wrote a complete, independent bilingual paper on this exact same question:

| Model / 模型 | Core Verdict (EN / 中文核心结论) | Read Online (GitHub) | Full PDF |
| :--- | :--- | :---: | :---: |
| **Gemini (Google)** | Over 74% of the hyperuricemia-insulin resistance association is explained by visceral obesity and metabolic confounders; a three-step pathway using WHtR and the TyG index achieves high sensitivity while minimizing false positives.<br/><sub>高尿酸与胰岛素抵抗关联逾七成由内脏肥胖等混杂解释，结合腰高比与TyG指数的三阶梯路径可兼顾高检出率与低假阳性。</sub> | [EN](./gemini/en.md) · [中文](./gemini/zh.md) | [EN PDF](./gemini/en.pdf) · [中文 PDF](./gemini/zh.pdf) |
| **Doubao (ByteDance)** | Insulin resistance is often masked by compensation under normal fasting glucose; serum urate serves as a bidirectionally linked clue, and screening should proceed through stratified series testing in high-risk groups.<br/><sub>空腹血糖正常时胰岛素抵抗常被代偿掩盖，血尿酸可作双向关联的辅助线索，筛查应在高风险人群中分层串联进行。</sub> | [EN](./doubao/en.md) · [中文](./doubao/zh.md) | [EN PDF](./doubao/en.pdf) · [中文 PDF](./doubao/zh.pdf) |

## 🧾 Abstracts / 中英摘要

### Gemini (Google) — `v0.1.1`

**English**: Fasting plasma glucose FPG is the primary metric in routine glycemic screening, yet beta-cell compensatory hypersecretion allows insulin resistance IR to progress for over a decade before FPG crosses impaired thresholds 5.6 or 6.1 mmol/L. Meanwhile, asymptomatic hyperuricemia HUA is frequently misinterpreted as a direct cause or diagnostic equivalent of IR. Synthesizing glucose homeostasis pathophysiology, assay standardization evidence, observational epidemiology, and bidirectional Mendelian randomization MR, we built a Bayesian decision and confounding-decomposition model across 100,000 normoglycemic adults FPG < 5.6 mmol/L. First, relying solely on high-normal FPG 5.3-5.5 mmol/L or isolated HbA1c = 5.7% misses 82.0% and 72.0% of clinically meaningful IR and post-load dysglycemia. Second, sequential adjustment for age, sex, alcohol and fructose/purine diet, visceral adiposity, TG/HDL-C, metabolic dysfunction-associated steatotic liver disease MASLD, eGFR, and diuretics attenuates 74.7% of the excess log-odds linking HUA to IR crude OR 3.18 to adjusted OR 1.34; bidirectional MR confirms that hyperinsulinemia stimulating renal urate reabsorption via URAT1 and GLUT9 is the dominant causal direction, yielding a positive predictive value PPV of 14.8% in lean isolated HUA versus 64.5% with central obesity and dyslipidemia/MASLD. Third, under realistic assay and biological variability CV ~ 28%, single HOMA-IR testing misclassifies 29.0% of borderline cases 1.80-3.20, and universal HOMA-IR screening generates 20,280 false positives PPV 42.45%. Fourth, a Three-Step Pathway using waist-to-height ratio = 0.50, triglyceride-glucose index = 8.55, and HUA-visceral adiposity interaction triages 32.0% of adults to standardized HOMA-IR/HbA1c and 14.5% to confirmatory 75g OGTT, achieving 76.50% sensitivity, 97.00% specificity, 87.79% PPV, and 496.66 CNY per true case 67.4% below universal OGTT. This study is a public health analysis, not a clinical directive.

**中文**：常规体检长期以空腹血糖（FPG）作为糖代谢初筛指标，但胰岛 \beta 细胞代偿性高分泌可使胰岛素抵抗（IR）在空腹血糖越过受损阈值前隐匿进展十余年；同时，无症状高尿酸血症（HUA）常被误作胰岛素抵抗的等价信号。本研究结合糖稳态病理生理学、临床检验标准化文献、观察性流行病学与孟德尔随机化（MR）证据，构建覆盖 N=100,000 名空腹血糖正常（<5.6\text{ mmol/L}）成年人的贝叶斯筛查决策与混杂分解模型。结果显示：（1）仅依赖空腹血糖临界高值（5.3\text{--}5.5\text{ mmol/L}）或单独糖化血红蛋白（HbA1c \ge 5.7\%），对具有临床意义的胰岛素抵抗及负荷后糖代谢异常漏检率达 82.0\% 与 72.0\%；（2）高尿酸与胰岛素抵抗的粗关联（\text{OR}{\text{crude}}=3.18）在依次校正年龄、性别、饮酒与膳食、内脏型肥胖、血脂比值、代谢相关脂肪性肝病（MASLD）及肾功能后（\text{OR}=1.34），超额对数比值比衰减 74.7\%，双向 MR 证实高胰岛素血症经 URAT1 与 GLUT9 抑制肾小管尿酸排泄是主导因果方向，孤立性高尿酸阳性预测值（PPV）仅 14.8\%，合并内脏肥胖与血脂异常者升至 64.5\%；（3）受免疫分析变异及脉冲分泌影响（\text{CV}\approx 28\%），临界区间单次 HOMA-IR 误判率达 29.0\%，全员普筛 HOMA-IR 产生 20,280 例假阳性（PPV 仅 42.45\%）；（4）基于腰高比（WHtR）、甘油三酯-葡萄糖指数（TyG）及高尿酸-内脏肥胖交互项的“三阶梯精准风险分层路径”将二线检测与确认性 75g OGTT 分别压缩至 32.0\% 与 14.5\%，实现 76.5\% 敏感度、97.0\% 特异度与 87.79\% 阳性预测值，每检出 1 例真阳性总成本降至 496.66 元（较全员 OGTT 降低 67.4\%）。本研究不构成个体化临床诊疗指令。

### Doubao (ByteDance) — `v0.1.1`

**English**: Routine checkups rely on fasting plasma glucose to judge glucose metabolism, yet normal glucose does not guarantee metabolic health. Before type 2 diabetes develops, a compensatory stage centered on insulin resistance often allows heightened insulin secretion to keep fasting glucose within the reference range, so glucose testing alone misses this window. Using literature review and secondary analysis, this paper examines how to identify insulin resistance under normoglycemia and offers no individual clinical advice. It compares measurement methods, contrasting the reference hyperinsulinemic-euglycemic clamp with scalable surrogates including HOMA-IR, fasting insulin, the triglyceride-to-HDL ratio and the triglyceride-glucose index across population cut points. It then analyzes missed-detection mechanisms and the hyperuricemia link: cohort studies show serum urate positively associated with HOMA-IR, and cross-lagged analysis of a Chinese cohort of 8,543 participants suggests urate may precede insulin resistance. Mechanistically, hyperinsulinemia promotes renal urate reabsorption via AKT phosphorylation of URAT1, while elevated urate suppresses endothelial nitric oxide and induces oxidative stress in a bidirectional loop. Although the U.S. Diabetes Prevention Program showed intensive lifestyle intervention reducing diabetes incidence by 58% and metformin by 31%, over half of individuals with prediabetes never progress, and labeling, false positives and overdiagnosis impose real costs. Probabilistic reasoning demonstrates that positive results in low-prevalence populations carry limited posterior probability, supporting risk-stratified screening in high-risk groups with lifestyle intervention as the primary response.

**中文**：常规体检以空腹血糖作为判断糖代谢的主要依据，但血糖正常并不等于代谢健康。在 2 型糖尿病发生前常存在以胰岛素抵抗为核心的代偿期，胰腺通过分泌更多胰岛素使空腹血糖维持在参考范围内，单测血糖会漏掉这一阶段。本文采用文献综述与二手分析，围绕正常血糖背景下如何识别胰岛素抵抗展开梳理，不提供个体诊疗建议。文章首先比较测量方法：高胰岛素正糖钳夹为参考金标准，HOMA-IR、空腹胰岛素、TG/HDL-C 与 TyG 指数是适合大规模应用的替代指标；其次分析漏检机制与高尿酸关联：多项队列显示血尿酸与 HOMA-IR 正相关，中国 8543 人纵向队列交叉滞后分析提示尿酸可能先于胰岛素抵抗，机制上高胰岛素经 AKT 磷酸化 URAT1 促进肾小管尿酸重吸收，高尿酸又抑制内皮一氧化氮并诱导氧化应激，构成双向关系。美国糖尿病预防计划显示强化生活方式干预降低糖尿病发病 58%、二甲双胍降低 31%，但超过一半糖尿病前期人群不会进展为糖尿病。概率推理表明低患病率人群阳性后验概率有限，应优先在高风险人群分层筛查并以生活方式干预为首选。

---

## 💬 Challenge This Paper / 参与辩论

- **EN**: Which argument or model perspective do you agree or disagree with most? Challenge it directly in Discussions!
- **中文**：你最认同还是最反对哪一个观点？欢迎直接去 Discussions 开喷或补充反例！
- 👉 [**Open Discussion Thread / 进入讨论区**](https://github.com/XinYao-Labs/ai-research-arena/discussions)

### Citation / 引用

```text
lawyer112 (XinYao Labs). (2026). Identifying Insulin Resistance with Normoglycemia: Hyperuricemia, Missed Risk, and Screening Strategies (20261105-insulin-resistance-screening). AI Research Arena. https://github.com/XinYao-Labs/ai-research-arena/tree/main/topics/03-cognitive-science-and-health/20261105-insulin-resistance-screening
```
