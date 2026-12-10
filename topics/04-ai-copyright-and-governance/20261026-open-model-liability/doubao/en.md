[← Back to Topic Arena](../README.md) · [🌐 阅读中文版](./zh.md) · [📄 Download English PDF](./en.pdf) · [🏠 Arena Home](../../../../README.md)

# Copyright Liability Allocation for Training and Output of Open-Weight Artificial Intelligence Models

**A Three-Dimensional Comparative Analysis of Release, Control, and Public Benefit Under Chinese, U.S., and EU Rules**

> **Author**: lawyer112 · **Independent Research Model**: Doubao (ByteDance) · **Date**: 2026-11-05 · **Version**: `v0.1.1` · **License**: CC BY 4.0

### Abstract

Once a large model's weights are publicly downloadable, should its publisher bear different copyright liability from a closed model offered only through a controlled API? This paper conducts a doctrinal comparative analysis across China, the United States, and the European Union along three axes: 1 model release—open weights, license type, and disclosure duties; 2 post-release control—recall capability, downstream constraints, duty of care, and vicarious liability; and 3 public benefit—innovation, accessibility, knowledge sharing, and risk externalization. The analysis shows that Article 532 of the EU AI Act exempts free-and-open-source general-purpose AI models only from documentation and downstream-information duties, not from copyright-compliance policies or public training-data summaries, and excludes systemic-risk models presumed above 10^25 training FLOPs. U.S. decisions—Authors Guild, Google v. Oracle, Kadrey, Bartz, and Thomson Reuters v. Ross—ground training fair use in transformativeness and market substitution rather than open versus closed distribution. China's closed-list fair use in Article 24 of the Copyright Law and Article 7 of the 2023 Interim Measures for Generative AI Services likewise provide no separate carve-out for open source. This paper argues that open weights should not reduce the publisher's pre-release duty of care over training-data selection, but do justify reduced post-release vicarious and downstream liability because true open weights make recall and downstream control materially infeasible. Finally, a strict legal definition of "open" and an anti-evasion rule address the risk of "open-washing."

---

## 1 Introduction

The large-model industry has split into two distribution regimes. In one, the closed and controlled regime, the provider offers an API or hosted product, retaining de facto control over model weights, prompts, output filtering, and user accounts. In the other, the open-weights regime, the publisher uploads trained weight files, architecture notes, and a license to the web, after which anyone may run, fine-tune, and redistribute the model locally. A sharp copyright question follows: when a downstream user downloads open weights and generates infringing content, or when the model itself was trained on copyrighted works without permission, should the open-weight publisher bear different responsibility from the closed-model provider?

The paper decomposes this master question into three analytically distinct but interacting dimensions:

1. **Release**: In what legal form is the model actually released—an OSI-approved free-and-open-source license (e.g., Apache License 2.0), an OpenRAIL license with use-based restrictions, or a custom “community” license such as Meta’s Llama license with commercial thresholds? Are the weights genuinely public? Is the publisher identified? Is training-data disclosure made?
2. **Control**: After weights are public, what can the publisher still do? Can it recall the model? Constrain downstream use by contract? Bear vicarious liability for downstream outputs? Where should the duty of care sit—before, at, or after release?
3. **Public benefit**: Do openness’s contributions to innovation, accessibility, and knowledge sharing justify a different copyright liability regime? If so, where is the line, and how should “open source” be prevented from becoming a shield for a liability vacuum?

This is a doctrinal comparative study. It offers no new empirical data. Its subject matter is the current law of China, the United States, and the European Union as reflected in publicly available rules, cases, and official documents retrievable as of November 2026.

## 2 Scope and definitions

### 2.1 What counts as an “open model”

“Open model” is a highly mobile label in policy debate. This paper distinguishes three legally distinct forms.

The first is a **truly open-weight model**: weights, architecture information, and usage notes are released under a free and open-source license that permits access, use, modification, and redistribution. This is the definition used in Article 53(2) of the EU AI Act, which requires a license “allowing for the access, usage, modification, and distribution of the model” and makes “parameters, including the weights, the information on the model architecture, and the information on model usage” publicly available (European Parliament and Council, 2024). An example is Mistral’s release of certain models under the Apache License 2.0.

The second is **open weights with use-based restrictions**: weights are downloadable, but the license attaches prohibited-use clauses (e.g., no illegal, medical, election-related uses). Stable Diffusion’s CreativeML Open RAIL-M license falls here: it permits commercial and non-commercial use but requires the use restrictions to accompany any downstream distribution (BigScience / Working Group on Open Responsible AI Licenses, 2022). Communities commonly call this “open,” but it is not an OSI-approved open-source license.

The third is **“open weights” with retained commercial control**: Meta’s Llama 2 and Llama 3 use the Meta Llama Community License, nominally free to download but with a monthly-active-user threshold (over 700 million MAUs requires a separate Meta license), redistribution attribution requirements, and anti-reverse-engineering clauses (Meta Platforms, Inc., 2024). It is frequently called “open source” in the press but has not been recognized as open source by the OSI.

The distinction is not cosmetic. The EU AI Act Article 53(2) exemption covers only the first category. U.S. fair use analysis does not turn on license form at all. Chinese law, as of this writing, draws no legislative distinction between “open” and “closed” models.

### 2.2 The two-stage liability structure

Any discussion of open-model copyright liability must separate two stages.

The first is **training-stage copying**: the publisher’s pre-training copies of copyrighted works (books, images, web text). These copies are made before weights are ever released, and they are complete regardless of whether the publisher later offers an API or a download.

The second is **deployment-stage outputs and downstream conduct**: a downstream user downloads weights and produces outputs substantially similar to copyrighted works, or uses the model in a product that directly competes with the original. The publisher never sees the prompts or outputs, but the weights are theirs.

Collapsing the two stages is the source of much policy confusion. This paper’s central claim is that at stage one, open and closed should be treated alike; at stage two, they should not.

## 3 Authorities across jurisdictions

### 3.1 European Union: the two-layer structure of the AI Act and the DSM Directive

The EU operates two coordinated instruments.

**Directive (EU) 2019/790 (the DSM Directive)** Articles 3 and 4 create two text-and-data-mining (TDM) exceptions. Article 3 covers only research organizations and cultural-heritage institutions; Article 4 is available to any entity, but rightsholders may expressly reserve rights “in an appropriate manner,” including machine-readable means, thereby opting out (European Parliament and Council, 2019). This is an opt-out regime: a trainer may in principle TDM lawfully accessible works, but must honor machine-readable reservations made in advance.

**Regulation (EU) 2024/1689 (the AI Act)** Chapter V imposes duties on providers of general-purpose AI (GPAI) models. Under Article 53(1), every GPAI provider must maintain technical documentation, provide downstream system providers with sufficient information, put in place a **copyright-compliance policy**—in particular to identify and honor rights reservations made under DSM Directive Article 4(3)—and publish a sufficiently detailed summary of training content (European Parliament and Council, 2024).

Article 53(2) is the pivot for this paper: the obligations in Article 53(1)(a) (technical documentation) and 53(1)(b) (downstream information) do not apply to GPAI models released under a free and open-source license with publicly available parameters and architecture. But the exemption has two important reservations. First, it exempts only documentation and downstream-information duties; it does **not** exempt the copyright-compliance policy in Article 53(1)(c) or the training-data summary in Article 53(1)(d). Second, under the tail sentence of Article 53(2), the exemption does **not** apply to GPAI models with systemic risk. Under Article 51(2), a model is presumed to carry systemic risk when cumulative training compute exceeds 10^25 floating-point operations (European Parliament and Council, 2024).

The European legislator has thus made a deliberate choice: reduce administrative documentation burdens for genuinely open small models, but do not use openness to excuse compliance with copyright opt-outs; and for frontier-scale models (the ChatGPT/GPT-4 compute range), even open weights do not earn the exemption.

### 3.2 United States: evolving fair use, with openness not yet an independent variable

The U.S. has no AI-specific copyright statute. The principal defense remains the four-factor fair use under 17 U.S.C. § 107.

Foundational cases frame the present AI litigation. In *Authors Guild, Inc. v. Google, Inc.*, 804 F.3d 202 (2d Cir. 2015), the Second Circuit held that Google’s scanning of millions of books to build a searchable index and deliver snippet views was fair use because it “augment[ed] public knowledge” without providing “a substantial substitute” for the copyrighted works (United States Court of Appeals for the Second Circuit, 2015). In *Google LLC v. Oracle America, Inc.*, 141 S. Ct. 1163 (2021), the Supreme Court held that Google’s copying of 11,500 lines of declaring code from the Java SE API to allow programmers to bring their existing skills to Android was fair use (Supreme Court of the United States, 2021). In *Andy Warhol Foundation v. Goldsmith*, 143 S. Ct. 1258 (2023), the Supreme Court tightened transformation: where the secondary work serves a substantially similar market purpose as the original, factor one favors the original author despite visual differences (Supreme Court of the United States, 2023).

Two 2025 large-model book-training decisions give the most direct guidance. In *Kadrey v. Meta Platforms, Inc.*, No. 3:23-cv-03417 (N.D. Cal. 2025, Chhabria, J.), the court held that Meta’s copying of the named plaintiffs’ books to train Llama was fair use: factor one strongly favored Meta (training was “highly transformative”), factor three favored Meta (the copy was reasonably necessary for training), and factor four favored Meta (Llama did not substitute for the books in their market) (United States District Court for the Northern District of California, 2025b). In *Bartz v. Anthropic PBC*, 787 F. Supp. 3d 1007 (N.D. Cal. 2025, Alsup, J.), the court likewise held that copying books to train Claude was fair use, describing generative-AI training as “quintessentially transformative” (United States District Court for the Northern District of California, 2025a).

The same year produced a counter-signal. In *Thomson Reuters Enterprise Centre GmbH v. Ross Intelligence, Inc.* (3d Cir. Sept. 29, 2026, aff’g D. Del. 2025), the court held that Ross’s copying of Westlaw headnotes to train a direct competitor to Westlaw’s legal-search product was **not** fair use: the purpose was substantially similar, the use was directly commercial and substitutive, and factor four weighed heavily against the defendant (United States Court of Appeals for the Third Circuit, 2026).

Pending cases include *The New York Times Co. v. Microsoft Corp. & OpenAI*, No. 1:23-cv-11195 (S.D.N.Y. filed Dec. 27, 2023), consolidated with a dozen related actions into *In re OpenAI, Inc. Copyright Infringement Litigation*, No. 1:25-md-03143; the core direct, contributory, and vicarious claims have not yet been adjudicated on the merits (United States District Court for the Southern District of New York, 2023). The U.S. Copyright Office’s ongoing “Copyright and Artificial Intelligence” study published Part 1 (digital replicas) in July 2024, Part 2 (copyrightability of AI outputs) in January 2025, and a pre-publication Part 3 addressing training, licensing, and liability allocation in May 2025 (United States Copyright Office, 2025).

Notably, none of these decisions treats open versus closed weights as an independent consideration in the four-factor analysis. Fair use asks about the transformativeness of the copying itself, not whether the publisher later distributes the model as an API or as downloadable weights.

### 3.3 United Kingdom: the counter-signal in Getty v. Stability AI

Though the UK is no longer an EU member, *Getty Images Ltd v. Stability AI Ltd* ([2025] EWHC 2863 (Ch), Nov. 4, 2025) is directly relevant. In the trademark-infringement portion, the English High Court held that Stability AI was responsible for Getty marks reproduced in Stable Diffusion outputs, because Stability AI “controls the images used to train the model”; the court rejected Stability AI’s argument that responsibility lay with end users (High Court of Justice of England and Wales, Chancery Division, 2025). The holding does not turn on whether Stability AI was “open source”—it in fact distributed weights under an OpenRAIL license—on the fact that the publisher controlled the training data and retained control over the model’s capabilities.

### 3.4 China: closed-list fair use and service-provider liability

Article 24 of the PRC Copyright Law (2020 amendment) enumerates thirteen fair-use situations, including “personal study, research, or appreciation,” and “appropriate quotation” for criticism or review, subject to the overarching proviso that the use “not affect the normal exploitation of the work and not unreasonably prejudice the lawful interests of the copyright owner” (Standing Committee of the National People’s Congress, 2020). Unlike the open-ended U.S. four-factor test or the EU TDM exceptions, Chinese fair use is a **closed list**: unless a use falls within an enumerated clause, there is no fair use. As of this writing, neither the statute nor the judicial interpretation expressly lists “text and data mining to train AI models.”

At the specialized-regulatory level, the Interim Measures for the Management of Generative AI Services, jointly promulgated by seven agencies including the Cyberspace Administration of China on July 13, 2023 and effective August 15, 2023, apply under Article 2 to providers offering generative-AI services “to the public within the territory of the People’s Republic of China.” Article 7 requires pre-training and fine-tuning to use “data and foundational models of lawful origin” and, where IP is involved, “not infringe the IP rights enjoyed by others under law” (Cyberspace Administration of China et al., 2023). The Measures do not separately classify “open-weight publishers”; their regulated subject is the provider offering services to the domestic public—a different trigger from the EU’s “placing on the market/putting into service” and from the U.S. direct/contributory/vicarious structure.

On the adjudicatory side, the Beijing Internet Court in *Li v. Liu* ((2023) Jing 0491 Min Chu No. 11279) (“Spring Breeze Brought Tenderness”) was the first Chinese decision to recognize that a user’s prompt- and parameter-driven generation from Stable Diffusion can yield a protectable work in which the user holds copyright (Beijing Internet Court, 2023). The Guangzhou Internet Court’s February 2024 “Ultraman” decision held that an AIGC platform that generated images substantially similar to the Ultraman character infringed, even though the platform did not train the underlying model (Guangzhou Internet Court, 2024). Neither case squarely addresses model-weight-publisher liability, but the second indicates that under Chinese law “whether the platform trained the model” and “whether it is responsible for user outputs” are separate questions.

## 4 Positions in the debate

Three positions are visible in policy discussion.

**Position one: open models should bear lighter liability.** This is the open-source community’s view and is echoed in some policy reports. Open weights lower entry barriers: small labs, academics, and Global South developers need not repeat tens of millions of dollars in training cost; holding open-weight publishers to the same strict liability as large API vendors would effectively eliminate the open-weight model and leave only well-capitalized incumbents; and Article 53(2) of the EU AI Act has already written this administrative relief into law (European Parliament and Council, 2024). The *Kadrey* and *Bartz* “training is fair use” outcomes are read as extending a training safe harbor to open and closed models alike [United States District Court for the Northern District of California (2025b)](United States District Court for the Northern District of California, 2025a).

**Position two: open models should bear the same or greater liability.** This is the publishing, stock-photo, and author-organization view. The training-stage copying is identical whether the publisher later opens weights or locks them behind an API; choosing open distribution is a business strategy, not a copyright defense; if open source excuses the duty of care, it will incentivize “open-washing”—publish weights to the community and leave downstream infringement in a liability vacuum [United States Court of Appeals for the Third Circuit (2026)](High Court of Justice of England and Wales, Chancery Division, 2025).

**Position three (this paper): differentiated treatment by stage.** The pre-release training duty of care should be the same; post-release downstream and vicarious liability should differ. The argument follows.

## 5 Argument: release, control, and public benefit

### 5.1 Release: the legal character of the license determines whether “open” counts

The first normative judgment is that the journalistic label “open source” cannot be treated as a blanket defense.

As defined above, a model qualifies for the EU AI Act Article 53(2) exemption only if it meets all three conditions: a license permitting access, use, modification, and redistribution; publicly available parameters including weights; and public architecture and usage information. Apache License 2.0 is the archetype—it grants a perpetual, worldwide, royalty-free, irrevocable copyright and patent license with no use-case restrictions (Apache Software Foundation, 2004). The Llama Community License and Open RAIL-M do not qualify: the former retains commercial thresholds and redistribution control (Meta Platforms, Inc., 2024); the latter attaches prohibited-use clauses that must travel downstream (BigScience / Working Group on Open Responsible AI Licenses, 2022).

This distinction has two consequences. First, the European legislator has expressly confined the Article 53(2) exemption to documentation and downstream-information duties; it does not touch the Article 53(1)(c) copyright-compliance policy or the Article 53(1)(d) training-data summary. Even the most genuinely open model must still respect DSM Article 4(3) opt-outs and publish a training-data summary—this is a long way from “open source = copyright exemption.” Second, systemic-risk models above 10^25 FLOPs are excluded entirely from the exemption. Essentially every frontier “open-weights” model discussed in the press (Llama-3-class, Qwen-72B-class, Mistral Large) falls in this band.

### 5.2 Control: the asymmetric loss of post-release control justifies real differentiation

The second normative judgment is that the publisher’s de facto control over downstream conduct should calibrate downstream liability. Here open and closed models differ in a measurable, real way.

A closed-API provider controls: weights not distributed, inference on its own servers, user accounts it can suspend, an output filter, rate limits, version takedowns. When a user generates infringing output through the API, the provider has both technical means and contractual architecture to intervene—exactly the fact pattern U.S. vicarious and contributory-infringement doctrine targets: the right and ability to supervise, plus a direct financial interest.

An open-weight publisher, once weights are public, in principle loses all of these tools. Once weights sit on Hugging Face, GitHub, BitTorrent, or mirrors, the publisher cannot technically recall them; cannot identify every downloader; cannot intercept prompts at inference; cannot filter outputs; and often cannot prove that a given infringing output derives from its published version rather than a downstream fine-tune. The English High Court’s decision in *Getty v. Stability AI* still held Stability AI responsible precisely because the court found that Stability AI **controlled the training data** and **retained control over the model’s capabilities**—that is, pre-release control, not post-release control (High Court of Justice of England and Wales, Chancery Division, 2025).

Two rules follow. First, **the pre-release training duty of care is not reduced by openness**. Choosing which works enter the training set, honoring advance opt-outs, and exercising reasonable provenance review occur before weights are public and are independent of later distribution. Whether the publisher locks the model in an API or uploads weights, the responsibility for training-data selection is the same. Second, **post-release downstream and vicarious liability should be proportional to retained control**. A true open-weight publisher that cannot recall, intercept, or identify downstream users should not be held to the same downstream-supervision duty as an API vendor; but zero liability is not the answer—the publisher still owes reasonable disclosure at release (training-data summary, license conveyance, known limitations).

This distinction also explains why *Kadrey* and *Bartz* found fair use for training while *Ross* did not: fair use asks about the transformativeness and market-substitutability of the training act itself, not about whether the model is open. An open model and a closed model, both trained on Westlaw headnotes to build a directly competing legal-search product, should lose; both trained on lawfully acquired books to build a general-purpose language model, should likely win. **Openness is neither a fair-use plus nor a fair-use minus.**

### 5.3 Public benefit: real gains, but externalities must be internalized

The third normative judgment is that the public benefits of open weights are real but cannot indefinitely override rightsholders’ lawful interests.

The arguments for open weights include: academic researchers can audit behavior, reproduce experiments, and inspect biases and safety failures; small businesses and independent developers can build applications without per-token API fees; Global South developers can run models locally without dependence on foreign cloud providers; and open weights are a structural check against lock-in by a handful of API vendors. These arguments track the EU AI Act’s stated rationale for Article 53(2) and the forty-year public-good tradition of open-source software.

But externalities are real as well: when copyrighted works are used to train a model anyone can download, the author loses not only licensing revenue but narrative control over how her work is used; when outputs are substantially similar to the original, rightsholders face countless downstream users they cannot practically sue; and choosing open distribution externalizes downstream enforcement costs onto rightsholders and courts.

The paper’s balancing conclusion on this axis is: public benefit justifies **differentiated administrative and documentation burdens** (which the EU AI Act has already done) and **reduced post-release vicarious liability** (because the publisher has genuinely lost the tools of control); but it does **not** justify excusing the pre-release training duty of care, and it does not bring frontier-scale systemic-risk models within the open-source exemption. A workable institutional design is to decouple the compute threshold from the documentation carve-out: require identical training-data compliance and opt-out respect from every large model whether open or closed, but waive documentation and downstream-information burdens for open small models and lower the vicarious-liability presumption in downstream litigation.

## 6 The strongest objections and replies

Three objections deserve serious answers.

**Objection one: “Open weights do not waive the publisher’s duty of care.”** This is correct, and it is this paper’s own position. The paper never argues that open publishers may tolerate training-data infringement. It argues that the training-stage duty of care is **identical** across open and closed models. The objector may press: if the duty is identical, why separately discuss open models? The answer: the duty of care is only half of the liability structure; the other half—post-release downstream and vicarious liability—does genuinely diverge with distribution mode.

**Objection two: “A liability vacuum will incentivize open-washing.”** This is the strongest objection. If open-weight publishers bear lighter downstream liability, every company that wishes to amplify reach while avoiding API-vendor compliance costs has an incentive to upload weights and push infringing consequences onto “unidentifiable downstream users.” Three replies. First, define “open” strictly in law (free and open-source license, weights and architecture public, no commercial-use restrictions), so that “quasi-open” models like Llama and OpenRAIL cannot claim the exemption—they retain enough de facto control to be treated as controlled models. Second, categorically exclude systemic-risk models above the compute threshold from the open-source carve-out, preventing frontier models from laundering themselves as open. Third, adopt an **anti-evasion rule**: if the publisher retains de facto control downstream through license clauses, hosted mirrors, commercial support contracts, or certification mechanisms (e.g., requiring registration, retaining trademarks, selling support), it cannot invoke the reduced-control presumption.

**Objection three: “Fair use or TDM analysis should not turn on distribution mode.”** This is also correct, and it is part of the paper’s argument. The logic of *Kadrey* and *Bartz*—training is transformative—applies equally to open Mistral and closed OpenAI; the DSM Article 4 opt-out applies equally to open and non-open trainers; Chinese Article 7 of the Interim Measures requires lawful origin and non-infringement without distinguishing distribution. The paper’s differentiation begins only **after** training, in downstream outputs and vicarious liability, not in the legality of the training act itself.

## 7 Limitations and scope

The paper has several explicit limitations.

First, this is a doctrinal comparative study with no new empirical data. It offers no new estimates of how open and closed models differ in actual infringing-output rates, download volumes, or downstream-use distribution; those questions await discovery in the *In re OpenAI* proceedings and independent auditing scholarship.

Second, core U.S. cases remain pending. The *New York Times* litigation has not yet adjudicated fair use on the merits; *Kadrey* and *Bartz* are district-court decisions that could be reversed on appeal. The description of U.S. law here is as of publicly available materials in November 2026; later decisions may require revision.

Third, the EU AI Act’s GPAI chapter applies on a phased schedule, and the practical enforcement of the copyright-compliance policy and training-data summary is not yet observed. The technical standard for “machine-readable rights reservation” under DSM Article 4(3) (e.g., robots.txt extensions, no-train labels) is still being standardized.

Fourth, the Chinese discussion carries special uncertainty: Article 24 of the current Copyright Law does not expressly list AI training as fair use; the Interim Measures are administrative regulations rather than civil liability rules; and no decision has yet squarely allocated civil liability for open-weight publishers in China. The Chinese-law analysis is an inference from current rules, not a prediction of future holdings.

Fifth, the paper does not address patents, trade secrets, personal data, or model-safety liability, which partly overlap with copyright but should be analyzed separately.

## 8 Conclusion

Should open-weight models bear different copyright responsibilities? This paper’s answer is: **not at the training stage; yes at the post-release downstream and vicarious stage.**

The training stage—selecting corpora, copying protected works, honoring advance opt-outs—occurs before weights are public and is causally independent of whether the publisher later chooses API hosting or weight download. Whether a model is released under Apache 2.0 (Mistral), OpenRAIL (Stable Diffusion), or the Llama Community License (Meta), the publisher’s duty of care over training-data compliance should be the same. Article 53(1)(c) of the EU AI Act correctly applies the copyright-compliance policy duty to all GPAI providers, including open-source small models within the Article 53(2) carve-out.

After release—when a downstream user downloads weights and produces infringing outputs—the true open-weight publisher, technically unable to recall, intercept, or identify users, retains far less de facto control than an API vendor. Here the law may and should lower the intensity of vicarious liability, while preserving the publisher’s disclosure duties at release (training-data summary, license conveyance, notice of known limitations). This differentiation protects the public benefits of open weights without turning “open source” into a liability vacuum.

The genuine danger is not open source itself but **quasi-open**—models that retain commercial thresholds, use restrictions, or de facto control mechanisms while marketing themselves as “open.” Against those, the law should look through the license label and allocate liability according to actual control.

## AI use disclosure

This paper was developed through the author’s discussions with Doubao (ByteDance). Doubao assisted with source searching, discussion of the argument and drafting; the author set the question and requirements, made the substantive choices and approved the final text. The initial draft was compiled on November 5, 2026, without reading any file under the topic’s `gpt/` folder. Research used general web search and page-fetch tools; statutes, case citations, holdings, and license clauses were checked back to official sources. Readers finding factual or citation errors should rely on the official primary sources.

## References

- Apache Software Foundation. (2004). *Apache license, version 2.0*. OSI-approved permissive license; copyright and patent grant in Sections 2 and 3. [https://opensource.org/license/Apache-2-0/](https://opensource.org/license/Apache-2-0/)

- Beijing Internet Court. (2023). *李某诉刘某侵害作品署名权、信息网络传播权案 ["spring breeze brought tenderness" AI text-to-image case]*. (2023)京0491民初11279号. [http://english.bjinternetcourt.gov.cn/2024-02/28/c_695.htm](http://english.bjinternetcourt.gov.cn/2024-02/28/c_695.htm)

- BigScience / Working Group on Open Responsible AI Licenses. (2022). *CreativeML open RAIL-m license*. Use-based restrictions attached to Stable Diffusion model weights; not OSI-approved open source. [https://www.licenses.ai/faq-2](https://www.licenses.ai/faq-2)

- Cyberspace Administration of China et al. (2023). *生成式人工智能服务管理暂行办法 [interim measures for the management of generative AI services]*. Order No. 15 of July 13, 2023, effective August 15, 2023; Articles 2 and 7. [https://www.gov.cn/zhengce/202311/content_6917778.htm](https://www.gov.cn/zhengce/202311/content_6917778.htm)

- European Parliament and Council. (2019). *Directive (EU) 2019/790 of 17 april 2019 on copyright and related rights in the digital single market (DSM directive)*. Official Journal of the European Union, L 130, pp. 92–125. [https://eur-lex.europa.eu/legal-content/en/TXT/HTML/?uri=CELEX:32019L0790](https://eur-lex.europa.eu/legal-content/en/TXT/HTML/?uri=CELEX:32019L0790)

- European Parliament and Council. (2024). *Regulation (EU) 2024/1689 of 13 june 2024 laying down harmonised rules on artificial intelligence (AI act)*. Official Journal of the European Union, L Series. [https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-53](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-53)

- Guangzhou Internet Court. (2024). *奥特曼形象AIGC著作权侵权案 ["ultraman" AIGC case]*. Judgment February 2024; AIGC platform liable for outputs substantially similar to the Ultraman character. [http://iolaw.cssn.cn/gg/ggqt/202606/t20260603_6009787.shtml](http://iolaw.cssn.cn/gg/ggqt/202606/t20260603_6009787.shtml)

- High Court of Justice of England and Wales, Chancery Division. (2025). *Getty images limited v. Stability AI limited*. Case No. IL-2023-000007; [2025] EWHC 2863 (Ch) (Nov. 4, 2025). [https://www.judiciary.uk/wp-content/uploads/2025/11/Getty-Images-v-Stability-AI.pdf](https://www.judiciary.uk/wp-content/uploads/2025/11/Getty-Images-v-Stability-AI.pdf)

- Meta Platforms, Inc. (2024). *Meta llama 3 community license agreement*. Custom community license; 700 million monthly-active-user threshold; redistribution attribution; not OSI-approved. [https://ollama.com/library/llama3.3/blobs/bc371a43ce90](https://ollama.com/library/llama3.3/blobs/bc371a43ce90)

- Standing Committee of the National People’s Congress. (2020). *中华人民共和国著作权法 [copyright law of the people’s republic of china]*. Amended 11 November 2020; Article 24 lists thirteen fair-use situations. [http://www.npc.gov.cn/c2/c30834/202011/t20201119_308796.html](http://www.npc.gov.cn/c2/c30834/202011/t20201119_308796.html)

- Supreme Court of the United States. (2021). *Google LLC v. Oracle america, inc.* 141 S. Ct. 1163. [https://copyright.gov/fair-use/summaries/google-llc-oracle-am-inc-2021.pdf](https://copyright.gov/fair-use/summaries/google-llc-oracle-am-inc-2021.pdf)

- Supreme Court of the United States. (2023). *Andy warhol foundation for the visual arts, inc. V. goldsmith*. 143 S. Ct. 1258. [https://www.copyright.gov/fair-use/summaries/Andy-Warhol-Found-for-the-Visual-Arts-Inc-v-Goldsmith-143-S-Ct-1258-2023.pdf](https://www.copyright.gov/fair-use/summaries/Andy-Warhol-Found-for-the-Visual-Arts-Inc-v-Goldsmith-143-S-Ct-1258-2023.pdf)

- United States Copyright Office. (2025). *Copyright and artificial intelligence: Parts 1–3*. Part 1 (Digital Replicas) July 2024; Part 2 (Copyrightability) January 2025; Part 3 pre-publication May 2025. [https://www.copyright.gov/ai/](https://www.copyright.gov/ai/)

- United States Court of Appeals for the Second Circuit. (2015). *Authors guild, inc. V. Google, inc.* 804 F.3d 202 (2d Cir. 2015). [https://www.copyright.gov/fair-use/summaries/authorsguild-google-2dcir2015.pdf](https://www.copyright.gov/fair-use/summaries/authorsguild-google-2dcir2015.pdf)

- United States Court of Appeals for the Third Circuit. (2026). *Thomson reuters enterprise centre GmbH v. Ross intelligence, inc.* No. 25-2153 (3d Cir. Sept. 29, 2026), aff’g No. 23-cv-0974-SLR (D. Del. 2025). [https://www2.ca3.uscourts.gov/opinarch/252153p.pdf](https://www2.ca3.uscourts.gov/opinarch/252153p.pdf)

- United States District Court for the Northern District of California. (2025a). *Bartz et al. V. Anthropic PBC*. 787 F. Supp. 3d 1007 (N.D. Cal. 2025). [https://www.copyright.gov/fair-use/summaries/Bartz-v-Anthropic-PBC-787-F-Supp-3d-1007-ND-Cal-2025.pdf](https://www.copyright.gov/fair-use/summaries/Bartz-v-Anthropic-PBC-787-F-Supp-3d-1007-ND-Cal-2025.pdf)

- United States District Court for the Northern District of California. (2025b). *Kadrey et al. V. Meta platforms, inc.* No. 3:23-cv-03417-VC (N.D. Cal. Mar. 2025), order granting Meta’s cross-motion for partial summary judgment on fair use. [https://www.wipo.int/wipolex/es/text/600751](https://www.wipo.int/wipolex/es/text/600751)

- United States District Court for the Southern District of New York. (2023). *The new york times co. V. Microsoft corp., OpenAI, et al.* No. 1:23-cv-11195 (S.D.N.Y. filed Dec. 27, 2023), consolidated into In re OpenAI, Inc. Copyright Infringement Litigation, No. 1:25-md-03143. [https://www.americanbar.org/groups/science_technology/resources/scitech-lawyer/2025-spring/generative-ai-litigation-future-update/](https://www.americanbar.org/groups/science_technology/resources/scitech-lawyer/2025-spring/generative-ai-litigation-future-update/)
