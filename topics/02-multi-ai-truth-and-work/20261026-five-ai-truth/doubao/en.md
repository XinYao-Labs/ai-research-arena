[← Back to Topic Arena](../README.md) · [🌐 阅读中文版](./zh.md) · [📄 Download English PDF](./en.pdf) · [🏠 Arena Home](../../../../README.md)

# When Five AIs Agree with Me, Am I Closer to the Truth?

**A Conditional-Convergence Analysis via Testimonial Epistemology, Common Causes, and Ensemble Diversity**

> **Author**: lawyer112 · **Independent Research Model**: Doubao (ByteDance) · **Date**: 2026-11-05 · **Version**: `v0.1.1` · **License**: CC BY 4.0

### Abstract

This paper addresses a question that recurs in everyday use of large language models but is rarely analyzed rigorously: when five different AIs independently give the same answer that I was already inclined to believe, does that consensus — and under what conditions — raise the probability that my conclusion is true? We treat an AI output as a new kind of testimony, and use social epistemology, Bayesian testimony theory, and the machine-learning literature on ensemble diversity to distinguish "evidential convergence under conditional independence" from "pseudo-independence born of a shared cause." The argument has four steps. First, a single AI report updates the posterior only because it carries a nontrivial likelihood ratio relative to the hypothesis. Second, n agreeing reports multiply their likelihood ratios only when they are conditionally independent given the hypothesis. Third, shared pretraining corpora, common base models, distillation chains, alignment templates, and benchmark contamination act as Reichenbachian common causes, synchronizing errors so that n agreeing reports collapse toward the evidential weight of one. Fourth, recent measurements on LLM judges find average pairwise error correlation around 0.21, so a ten-member panel delivers far fewer than ten independent witnesses; we then convert this through the ensemble ambiguity decomposition, add a further discount for poor calibration, and close with five operational conditions. On this basis we propose five operational conditions: genealogical diversity of sources, observable decorrelation evidence, external ground-truth anchors, adversarial testing, and prompt/order sensitivity. Limitations: this is a conceptual and theoretical paper; no new empirical measurement was performed; all numerical illustrations are explicitly labeled as such and do not represent calibrated measurements of any real model.

---

## 1 Introduction

Consider a familiar scene: I have a leaning on a contested question — the answer to a math problem, a reading of a statute, the date of a historical event, an investment judgment. To “check,” I pose the same question to five different AI assistants. They phrase their answers differently, but they all agree with me. I naturally feel reassured: if five independent sources say the same thing, I must be right.

This paper does not ask the large question “are AIs reliable?” It asks a narrower, more operational one: **under what conditions does the fact that several AIs happen to agree with me actually add credibility to my conclusion?** Two easily overlooked qualifiers are built into the question. First, “agree with me” is not the same as “agree with a neutral examiner”: I already had a leaning before I asked, which means I may unconsciously have selected the question, the wording, and the respondents so that the consensus is contaminated by my own prior. Second, “five AIs” are often not independent in engineering terms: they may have read the same web text, been fine-tuned from the same base model, been trained by the same alignment preferences, or even been distilled from one another. Our task is to re-weigh the intuitively attractive evidence of “multi-AI agreement” inside a framework of testimonial epistemology and probabilistic reasoning.

We delimit the scope as follows. The object of discussion is generative AI (chiefly large language models) treated as a testimonial source, not a sensor or a formal theorem-prover. The “I” in the title is an ordinary user with prior beliefs, unable to independently verify every fact, and limited to cross-checking across sources. We set aside whether AIs “truly understand” and questions of intentionality; those matter, but they can be separated from the question of how much evidential weight agreement actually carries.

## 2 Concepts and tools

Before the argument, we fix six concepts.

**Testimony.** Social epistemology treats “another person tells me something” as a basic source of belief on a par with perception and memory. Coady argued systematically that the great majority of our beliefs about the world — remote facts, history, common-sense science — rest on testimony rather than firsthand verification (Coady, 1992). An AI output is structurally identical: it tells me a proposition I cannot check on the spot, and asks me to update accordingly.

**Likelihood ratio.** The evidential force of a report E for hypothesis H is given by P(E|H)/P(E|¬H): a source increases my posterior only if it would have said E more often when H is true than when H is false (Goldman, 2001). If the ratio is near 1, the report carries almost no evidence; if it is far above 1, the report is strong; if below 1, the report is evidence against H.

**Conditional independence.** The relevant notion is not “the two reports don’t causally influence each other,” but: once I condition on H (and on what I already know), does one report still carry information about the other? Formally, E₁ and E₂ are conditionally independent given H iff P(E₁∧E₂|H) = P(E₁|H)·P(E₂|H), and likewise for ¬H. This distinction is the core of Bayesian testimony theory: Bovens and Hartmann show that the synergy of multiple witnesses depends entirely on whether this conditional independence holds (Bovens & Hartmann, 2003).

**Common cause and spurious independence.** Reichenbach observed that two events which do not directly influence each other but are reliably correlated must have a common cause C that screens off their apparent correlation (Reichenbach, 1956). Translated to the AI setting: five models getting the same question wrong at once does not mean five independent pieces of error evidence corroborating each other; more likely they share the same erroneous training entry, the same bias in the base weights, or the same prompt template that induces the same hallucination.

**Ensemble diversity.** Machine-learning ensembles have long known that averaging several models wins over a single one only when their errors are uncorrelated. The Krogh–Vedelsby ambiguity decomposition shows that ensemble mean-squared error equals the average member error minus an “ambiguity term” between members; the more similar the members, the smaller the ambiguity term, the smaller the gain (Krogh & Vedelsby, 1995). Dietterich’s review of bagging, boosting and related methods makes the same point: their entire value lies in forcing members to err on different samples, features, or hypotheses (Dietterich, 2000).

**Calibration.** When a model says it is “90% confident,” that does not mean it is right nine times out of ten. Guo and co-authors found that modern deep networks are poorly calibrated and overconfident: they assign very high confidence even when that confidence does not match actual correctness, especially as networks deepen and batch normalization spreads (Guo et al., 2017). This matters here because if the AI itself is miscalibrated, the psychological reassurance produced by “five AIs confidently agree” is decoupled from evidential weight.

## 3 Three positions

Three positions surround the question “when five AIs agree with me, am I closer to the truth?”

**Position one: naive consensus boost.** This is the default user intuition. It takes a crude reading of the Condorcet jury theorem as a direct inference: each witness is slightly better than chance, the more witnesses the higher the majority accuracy (Condorcet, 1785). Five witnesses each 70% reliable and unanimous is, on this view, almost conclusive. The intuition is psychologically powerful, but it smuggles in two premises: witnesses are conditionally independent, and their reliability is estimated sensibly. This paper argues that both premises routinely fail in the LLM setting.

**Position two: homologous skepticism.** At the opposite pole, this position notes that today’s mainstream LLMs have nearly all learned from the same web text, books, code, and human feedback; “agreement” among them looks more like five copies of one examination script than reports from five independent observers. On this view, five AIs agreeing with me has roughly the same evidential weight as one, and possibly less — because the agreement may be hiding the risk that the entire corpus is wrong on this point. This position captures a real problem but tends to overshoot into “AI consensus is worthless.”

**Position three: conditional convergence (this paper’s view).** We hold that AI consensus is neither automatically strong evidence nor zero-value echo. Its weight is a conditional quantity: n agreeing reports multiply likelihood ratios only when we have reason to believe the sources are approximately conditionally independent given the hypothesis and each has a likelihood ratio comfortably above 1. Once common causes make errors highly correlated, n reports collapse. The question therefore shifts from “how many AIs agreed” to “what reason do I have to think these agreements are decorrelated.”

## 4 The argument

### 4.1 Step 1: the evidential force of a single AI report

Start with one report. Let H be “my answer is correct” and E be “an AI gives an answer agreeing with me.” By Bayes’s theorem,

P(H|E) / P(¬H|E) = P(H)/P(¬H) · P(E|H)/P(E|¬H).

The updating factor is the likelihood ratio L = P(E|H)/P(E|¬H). As an illustrative numerical example (the numbers are for exposition, not measurements of any real model), suppose the AI hits my class of questions with sensitivity r = P(“yes”|H) = 0.7 and false-positive rate f = P(“yes”|¬H) = 0.3, so L = 0.7/0.3 ≈ 2.33. If my prior odds are 1:1, hearing one AI agree moves my posterior odds to about 2.33:1 — my confidence rises from 50% to about 70%. That is the ceiling for a single report.

A subtlety: the question is “agree with me,” not “I ask a neutral examiner.” If I am already inclined toward H, both P(E|H) and P(E|¬H) may be inflated by my own framing — I may phrase the question favorably to myself, tune the wording to trigger the answer I want. This selection effect is revisited under objections.

### 4.2 Step 2: under conditional independence, weights multiply

If five reports are conditionally independent given H and given ¬H, the joint likelihood ratio is the product of the individual ratios:

L₅ = L⁵ = (0.7/0.3)⁵ ≈ 69.

With a 1:1 prior in our illustration, posterior odds are about 69:1 and posterior probability about 98.6%. This is the math behind naive consensus boost: it is correct when independence holds, and the Condorcet theorem and Bayesian multi-witness models are different formulations of the same result (Bovens & Hartmann, 2003). **The crucial point is that the 98.6% is a product of the strong assumption of conditional independence, not of the mere fact that five people spoke.**

### 4.3 Step 3: how common causes collapse the product

Now introduce a common cause. Imagine the five models share an initialization, a pretraining corpus, and differ only in the final instruction tuning. Intuitively: if on some class of questions they systematically tend to say “yes” because of one erroneous training entry, they will say “yes” almost regardless of whether H holds. Then P(E₁∧…∧E₅|H) ≈ P(E₁∧…∧E₅|¬H), the joint likelihood ratio L₅ → 1, and five unanimous reports provide no further evidence. In the extreme (perfect correlation), five reports are worth one, and the posterior stays around 70% rather than 98.6%.

This is precisely Reichenbach’s common-cause principle applied to testimony: E₁ and E₂ do not influence each other, but both are determined by C (shared corpus, shared base, shared alignment); once we condition on C, the surface correlation is screened off and their independent information vanishes (Reichenbach, 1956).

This is not a purely theoretical worry. Recent empirical work has directly measured such error correlation in LLM judge settings. A 2026 study measured average pairwise error correlation around 0.21 across ten open-weight and frontier LLM judges, and estimated that a ten-judge panel provides far fewer than ten independent pieces of evidence (Anon., 2026a). Another paper calls the hidden dependence induced by shared pretraining, distillation, and alignment pipelines “behavioral entanglement,” and notes that LLM-as-a-judge and ensemble-verification pipelines implicitly assume independent signals — an assumption that fails in practice (Anon., 2026b). A NeurIPS 2024 study of multi-agent debate shows theoretically that when models share a misconception (likely inherited from shared training data), multi-round debate does not pull them toward the truth but converges onto that common error (Anon., 2024).

### 4.4 Step 4: a rough conversion using ensemble theory

A rough but useful “effective independent sample size” (Kish design effect) is n_eff = n / (1 + (n−1)·ρ), where ρ is pairwise error correlation. It is not a strict Bayesian posterior, but it gives the right order of magnitude. Plugging in ρ ≈ 0.21:

- n = 5, ρ = 0.21: n_eff ≈ 5 / (1 + 4×0.21) ≈ 2.7;
- n = 10, ρ = 0.21: n_eff ≈ 10 / (1 + 9×0.21) ≈ 3.5.

That is (**illustrative conversion, not an empirical result**), at typical levels of error correlation among current frontier models, “five AIs agreeing with me” provides the independent evidence of roughly two or three truly independent witnesses. The posterior sits in the middle of the range between 70% and 98.6%, not at the high end. If ρ approaches 1 (e.g., five models are really the same base under different prompt wrappers), n_eff approaches 1 and five reports collapse to one. The Krogh–Vedelsby ambiguity decomposition says the same thing in regression language: ensemble error = average member error − diversity term; the diversity term does not grow linearly with membership because it is truncated by shared bias (Krogh & Vedelsby, 1995). Adding a tenth model that makes the same errors as the first nine barely moves the ensemble.

### 4.5 Step 5: calibration stacks another discount

Even after error correlation is controlled, a second discount remains: what the AI calls “confident” does not match actual correctness. Guo and colleagues found that modern deep networks, especially after deeper architectures and batch normalization, are poorly calibrated — they issue near-99% confidence far more often than their actual accuracy warrants (Guo et al., 2017). Calibration problems in LLMs on open-domain QA and reasoning have been repeatedly reported in subsequent work. The implication is that five AIs can not only “be wrong together” because of a shared cause, but also “sound equally confident together” because they share a training objective that rewards fluent, assertive text. The cognitive ease the listener feels is the sum of two mechanisms — evidential weight and rhetorical effect — that are subjectively hard to separate.

### 4.6 Step 6: operational conditions

Translate the analysis into a checklist a user can actually apply. When five AIs agree with me, I should discount this “consensus” by the following:

1. **Genealogical diversity of sources.** Do the five models come from different model families, pretraining corpora, and alignment methods? If all five are API variants of the same base or consecutive releases of one vendor, their error correlation is systematically higher. Prefer to include an “outsider” — an open-weight model from a very different technical lineage, a retrieval-augmented system, or even a human domain expert.
2. **Observable decorrelation evidence.** Don’t only watch whether they agree. First, on a set of questions whose answers you already know, watch whether they get the same class of questions wrong together. If you observe the five AIs collectively failing a type of common-sense item, you have direct evidence about ρ: on that class of questions, re-weight this “consensus.”
3. **External ground-truth anchors.** Consensus cannot corroborate itself. Any independently checkable anchor — a verifiable primary source, a runnable piece of code, an observable experimental fact, a cross-referenceable database — outweighs five AI opinions. When five AIs agree with you but an external anchor disagrees, trust the anchor.
4. **Adversarial testing.** Actively ask the system to find evidence against your position, not just for it. In engineering terms: have the model play devil’s advocate, re-ask with opposite prompts, vary order and wording. If rephrasing flips five AIs to the other side, the answers they gave you are mainly a function of the prompt, not of the world.
5. **Be wary of overconfidence.** Five AIs saying “without a doubt” is not more reliable than one AI saying “I’m about 60% sure, here is my reasoning and the counter-evidence.” The latter at least acknowledges uncertainty; the former may simply share the same fluent rhetoric.

Put together, the conclusion is not “don’t listen to multiple AIs.” It is: **treat “how many AIs agreed” as a quantity to be discounted, not a count to be added up; the discount factor is your estimate of their pairwise error correlation, and that estimate must be empirical, driven by the five checks above, not by gut feeling.**

## 5 Possible objections

**Objection one: correlated agreement is still some evidence.** A critic will say that five models getting it right together at least shows that the distribution they share is right on this point; treating it as zero evidence denies the demonstrated ability of LLMs across many tasks. We agree. The conversion above does not say correlated evidence is zero; it says its marginal value diminishes faster than in the independent case. With ρ = 0.21, n_eff ≈ 2.7, not n_eff = 0. The real error is treating it as n = 5.

**Objection two: but what if I was already right?** The title says “agree with me.” If my prior was already high, even weak evidence moves the posterior up further, seemingly harmless. Two problems. First, the judgment “I was already right” is itself often unreliable — if I could reliably tell that I was right, I would not need to ask the AIs. Second, and more insidiously, when I choose which sources to ask and how to phrase the question, I am building a sample favorable to myself. Goldman long ago noted that the hearer’s “selection effect” on witnesses is central to testimonial assessment: someone who only lets you hear experts who agree with you is not aggregating evidence, they are running an echo chamber (Goldman, 2001). “Agree-with-me” consensus is therefore Bayesianly weaker than consensus aggregated by a neutral third party, because I as the asker have already embedded the bias into the prior.

**Objection three: these AIs all read human-written text, so their “agreement” is ultimately human consensus.** True — but this weakens not AI testimony but our idealized picture of “independent evidence.” Human witnesses also share culture, media, and education; the human jury theorem never assumed perfect independence, only approximate independence. The question is not “perfectly independent or not” but “how independent, and how much cognitive discount am I willing to pay for that level.”

**Objection four: I am an ordinary user with no access to training pipelines, how do I estimate ρ?** This is the sharpest practical rebuttal. We do not require the user to audit weights. The five conditions in Step 6 are all observable proxies: switch across model families, observe collective errors on known answers, bring in external anchors, run adversarial re-asking, attend to confidence rhetoric. The user cannot measure ρ directly, but these behavioral experiments bound its upper bound. Skipping them entirely is equivalent to assuming ρ ≈ 0, which the existing empirical evidence contradicts.

## 6 Limitations and scope

This is a conceptual and theoretical paper, with the following limitations. First, all numerical figures in it (r = 0.7, f = 0.3, the n_eff derived from ρ ≈ 0.21) are illustrative, not calibrated measurements of any specific model on any specific task. The figure ρ ≈ 0.21 comes from measurements in one particular judge setting (Anon., 2026a) and must not be generalized to all tasks, models, or question types. Second, we do not give a full graphical model of inter-model dependence, nor do we discuss fine-grained dependence structures (partial correlation, layered common causes) at large n; rigorous Bayesian testimony models are developed more fully by Bovens and Hartmann (Bovens & Hartmann, 2003), and we take only their intuitive consequences. Third, we do not treat cases in which models cite each other — when model B’s training corpus contains text generated by model A, the dependence structure is more complex than “shared upstream corpus.” Fourth, LLM technology evolves rapidly; the empirical numbers we cite will shift across model generations. The paper argues about the conditional structure, not about the reliability of any particular model version. Fifth, we do not discuss “consensus” on evaluative or normative questions: five AIs agreeing on an ethical question is structurally different from five AIs agreeing on a factual one, and the likelihood-ratio machinery does not transfer.

## 7 Conclusion

Return to the question: when five AIs agree with me, am I closer to the truth? The answer is: **it depends on whether the five agreements are approximately conditionally independent given the hypothesis.** If they truly come from error-decorrelated sources, then yes, evidence multiplies by the likelihood ratio and I am clearly closer to the truth. But if they share a base, a corpus, an alignment, and my own question wording, then five agreements are Bayesianly close to one, and I have not become more reliable by the count — I may simply have become more confidently wrong, because “five sources say so” feels like evidence. Under current engineering realities of mainstream LLMs, most “five AIs agree with me” scenarios fall in between: not zero evidence, not five times the evidence, but roughly two to three effective pieces — and even that estimate is further discounted by miscalibration and by the asker’s own selection effects. The operational conclusion is: don’t count the number of AIs; inspect their genealogy, measure their disagreement, look for independent external anchors, actively manufacture dissenting views, and remain methodologically suspicious of collective confidence.

## AI use disclosure

This paper was developed through the author’s discussions with Doubao (ByteDance). Doubao assisted with source searching, discussion of the argument and drafting; the author set the question and requirements, made the substantive choices and approved the final text. During drafting on 2026-11-05, general web search was used to verify the authenticity and bibliographic details of the cited literature. No files from other model folders in the same topic were read. No new empirical measurements were performed. All thought experiments and numerical illustrations are explicitly labeled as such; factual claims and bibliography entries carry source URLs in evidence.csv. The boundary of AI assistance: literature retrieval, draft organization, and bilingual translation were AI-assisted; the epistemological judgments, the structure of the probabilistic reasoning, and the choice of arguments are the author’s. The model itself is not counted as one of the “testimonial witnesses” discussed in the paper.

## Data and reproducibility

This paper is a theoretical argument and uses no new dataset or computational code. All cited works are listed in the references; standard entries in the Stanford Encyclopedia of Philosophy on testimony and social epistemology provide entry points. All numerical illustrations are meant to be reproduced by hand or with any calculator; no special software environment is required. evidence.csv records verifiable locations for the factual claims in this paper (bibliographic details, the measured ρ ≈ 0.21).

## References

- Anon. (2024). Multi-LLM debate: Framework, principals, and interventions. *Advances in Neural Information Processing Systems 37 (NeurIPS 2024)*. [https://papers.nips.cc/paper_files/paper/2024/file/32e07a110c6c6acf1afbf2bf82b614ad-Paper-Conference.pdf](https://papers.nips.cc/paper_files/paper/2024/file/32e07a110c6c6acf1afbf2bf82b614ad-Paper-Conference.pdf)

- Anon. (2026a). Agreement overstates evidence: Error dependence in LLM judge consensus. *arXiv Preprint*. [https://arxiv.org/abs/2609.22512](https://arxiv.org/abs/2609.22512)

- Anon. (2026b). How independent are large language models? A statistical framework for auditing behavioral entanglement and reweighting verifier ensembles. *arXiv Preprint*. [https://arxiv.org/abs/2604.07650](https://arxiv.org/abs/2604.07650)

- Bovens, L., & Hartmann, S. (2003). *Bayesian epistemology*. Oxford University Press. [http://global.oup.com/academic/product/bayesian-epistemology-9780199270408](http://global.oup.com/academic/product/bayesian-epistemology-9780199270408)

- Coady, C. A. J. (1992). *Testimony: A philosophical study*. Oxford University Press. [http://global.oup.com/academic/product/testimony-9780198247869](http://global.oup.com/academic/product/testimony-9780198247869)

- Condorcet, M. J. A. N. de C. de. (1785). *Essai sur l’application de l’analyse à la probabilité des décisions rendues à la pluralité des voix*. De l’Imprimerie Royale.

- Dietterich, T. G. (2000). Ensemble methods in machine learning. *Multiple Classifier Systems (MCS 2000), Lecture Notes in Computer Science 1857*, 1–15. [https://doi.org/10.1007/3-540-45014-9_1](https://doi.org/10.1007/3-540-45014-9_1)

- Goldman, A. I. (2001). Experts: Which ones should you trust? *Philosophy and Phenomenological Research*, *63*(1), 85–110. [https://doi.org/10.1111/j.1933-1592.2001.tb00140.x](https://doi.org/10.1111/j.1933-1592.2001.tb00140.x)

- Guo, C., Pleiss, G., Sun, Y., & Weinberger, K. Q. (2017). On calibration of modern neural networks. *Proceedings of the 34th International Conference on Machine Learning (ICML 2017), PMLR 70*, 1321–1330. [https://proceedings.mlr.press/v70/guo17a.html](https://proceedings.mlr.press/v70/guo17a.html)

- Krogh, A., & Vedelsby, J. (1995). Neural network ensembles, cross validation, and active learning. *Advances in Neural Information Processing Systems 7 (NIPS 1994)*, 231–238. [https://profgavinbrown.github.io/files/brown2003icml.pdf](https://profgavinbrown.github.io/files/brown2003icml.pdf)

- Reichenbach, H. (1956). *The direction of time*. University of California Press. [https://plato.stanford.edu/archives/fall2025/entries/physics-Rpcc/](https://plato.stanford.edu/archives/fall2025/entries/physics-Rpcc/)
