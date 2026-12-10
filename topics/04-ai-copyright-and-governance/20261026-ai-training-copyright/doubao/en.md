[← Back to Topic Arena](../README.md) · [🌐 阅读中文版](./zh.md) · [📄 Download English PDF](./en.pdf) · [🏠 Arena Home](../../../../README.md)

# Public Access Is Not Permission: Copyright Boundaries, Collective Redress, and the Public Interest in Knowledge in AI Training

**A Doctrinal and Case Study of the European Union, the United States, and Mainland China**

> **Author**: lawyer112 · **Independent Research Model**: Doubao (ByteDance) · **Date**: 2026-11-05 · **Version**: `v0.1.1` · **License**: CC BY 4.0

### Abstract

When a work is publicly posted and anyone can see it, has the author thereby consented to its use for training artificial intelligence? Drawing on the rules and the most recent case law of the European Union, the United States, and mainland China as of November 2026, this paper separates current law, interpretive doctrine, and normative proposals, and answers three questions: the boundaries of copyright-protected content used to train AI, collective redress when thousands of authors are harmed, and the balance between author protection and knowledge as a public resource. The main findings are: first, "being accessible" is not the same as "being licensed for training"; the EU's Digital Single Market Copyright Directive Article 4 and the AI Act Article 53 already establish machine-readable rights-reservation as the rightholder's opt-out. Second, U.S. courts in 2025, through Bartz v. Anthropic and Kadrey v. Meta, have produced a split: training itself is highly transformative, but pirated corpora and directly substitutive uses are not exempt. Third, Chinese copyright law has no general text-and-data-mining exception, while the Interim Measures for the Management of Generative AI Services Article 7 sets the floor of lawful sourcing and non-infringement. Individual litigation cannot handle works used in the millions; collective management, representative actions, and extended collective licensing must be combined. The public interest in knowledge should be served by research exceptions, transparency duties, and reasonable remuneration—not by presuming commercial training is free. This is a doctrinal and case study; it does not quantify empirical effects, and its conclusions are limited by ongoing litigation and by the still-maturing Chinese rules.

---

## 1 Introduction

When a work is posted on the web, indexed by search engines, and visible to anyone, has the author thereby consented that others may crawl it, copy it, store it in a corpus, and use it to train a foundation model? This paper addresses three interrelated questions:

1. **The boundaries of training use**: How are reproduction and adaptation characterized when generative AI trains on copyright-protected content? What room is left for fair use or statutory exceptions? Where should the line be drawn between licensing and implied consent?
2. **Collective redress**: When an infringer faces thousands of dispersed authors, and a single lawsuit per work is neither economical nor compensatory, what collective mechanisms should the law provide?
3. **Balancing the public interest**: How should the law balance incentives to create against knowledge as a public resource—so that “the public interest in knowledge” neither becomes a shield for free commercial training nor lets absolute copyright lock up model training?

This paper does not decide whether AI outputs infringe specific works (treated only as boundary cases), and does not decide whether model weights themselves are copies. Its object is the copying and use of protected expression before and during training.

## 2 Scope and method

- **Jurisdictions**: the European Union, the United States, and mainland China.
- **Stage**: reproduction and use of text, images, audio, and video during pre-training and continued training; downstream output infringement is not analyzed in full.
- **Materials**: statutes, case law, and official reports publicly available as of November 2026; key facts were verified through official channels (EUR-Lex, copyright.gov, npc.gov.cn, gov.cn, court sites, WIPO Lex), and secondary reporting is not used as the sole basis for conclusions.
- **Method**: doctrinal analysis and comparative case study. The text consistently separates three layers: what the current rules are (lex lata), how courts and regulators interpret them (interpretive doctrine), and how they ought to evolve (de lege ferenda).
- **Type**: theoretical research (methods = theory); no survey, measurement, or experiment. All numbers in the text come from registered public sources.

## 3 Authorities

### 3.1 The EU: exceptions paired with machine-readable reservation

The EU’s Digital Single Market Copyright Directive layers two text-and-data-mining (TDM) exceptions. Article 3 is a **mandatory exception** for research organizations and cultural heritage institutions acting for scientific research purposes, which rightholders cannot exclude by contract or by technological measures (European Parliament and Council, 2019). Article 4 is a general TDM exception, but **conditional on reservation**: it does not apply where rightholders have expressly reserved rights in an appropriate manner—for example, machine-readable means for content made publicly available online (European Parliament and Council, 2019). The legislative choice is: works may be read publicly, while rightholders keep the choice to refuse machine mining. The EU adopted neither “publication equals license” nor “every training use requires a separate authorization”; it gives the opt-out to the rightholder and the identification duty to the user.

The AI Act (Regulation (EU) 2024/1689), adopted in 2024, operationalizes this reservation in Article 53: providers of general-purpose AI models must put in place a copyright policy to **identify and comply with** rights reservations under Article 4(3) of the Directive, including through state-of-the-art technologies, and must publish a sufficiently detailed summary of training content (European Parliament and Council, 2024). The General-Purpose AI Code of Practice of July 2025 further specifies how reservations such as robots.txt and metadata markers should be identified and respected (European Parliament and Council, 2024). The EU has thus built a three-layer structure: publicly visible, machine-reservable, and supervisable.

### 3.2 The United States: four-factor balancing, with a 2025 split

Section 107 of the U.S. Copyright Act applies four factors: purpose and character, nature of the work, amount and substantiality, and market effect. Of existing precedents, *Authors Guild v. Google* (2d Cir. 2015) held that book scanning for indexing and snippets was transformative fair use (U.S. Court of Appeals for the Second Circuit, 2015); the Supreme Court in *Andy Warhol Foundation v. Goldsmith* (2023) emphasized that fair use is context-specific and that uses that substitute for the original in the market are hard to excuse (Supreme Court of the United States, 2023).

Generative AI litigation filed from 2023 reached its first merits decisions in 2025. *Andersen v. Stability AI* (N.D. Cal. 2023) granted in part and denied in part a motion to dismiss, recognizing that fair use cannot be resolved on the pleadings (U.S. District Court, Northern District of California, 2023). In *Kadrey v. Meta* (N.D. Cal., June 25, 2025), Judge Chhabria granted summary judgment to Meta, but only because the thirteen plaintiff authors had failed to develop evidence of market harm; the order states expressly that this does not “stand for the proposition that Meta’s use of copyrighted materials to train its language models is lawful,” and observes in dicta that the fourth factor may weigh decisively against fair use in other cases (U.S. District Court, Northern District of California, 2025b).

*Bartz v. Anthropic PBC*, 787 F. Supp. 3d 1007 (N.D. Cal. June 23, 2025), provides the most structured three-way split to date: scanning lawfully purchased print books to train was found highly transformative and fair use; downloading roughly millions of books from pirate libraries (LibGen, PiLiMi) and retaining them permanently in a central library was found non-transformative and not fair use; the court also certified a class covering roughly 482,000 works (U.S. District Court, Northern District of California, 2025a). By contrast, *Thomson Reuters Enterprise Centre GmbH v. Ross Intelligence* (D. Del. 2025; aff’d 3d Cir. 2025) held that Ross’s use of Westlaw headnotes to train a **directly competing** legal research tool was not fair use (U.S. Court of Appeals for the Third Circuit, 2025).

The U.S. Copyright Office supplies the administrative side: *Copyright and Artificial Intelligence Part 2* (January 29, 2025) addresses copyrightability of AI outputs and reaffirms the human authorship requirement (U.S. Copyright Office, 2025a); the pre-publication *Part 3* (May 9, 2025) analyzes the training pipeline, notes that collection, curation, intermediate copying, and output reproduction each implicate different exclusive rights, and concludes that in sectors where licensing markets exist or are likely to emerge, the fourth factor disfavors fair use. The Office finds immediate statutory intervention premature, but recommends targeted use of **extended collective licensing (ECL)** where specific market failures emerge, while flagging antitrust concerns that collective licensing by rightholders may raise (U.S. Copyright Office, 2025b).

### 3.3 Mainland China: clear principles, training-specific rules still forming

Article 10 of the Copyright Law of the People’s Republic of China (2020 amendment) enumerates reproduction right, right of communication through information networks, and other exclusive rights; Article 24 defines fair use through a closed list plus the three-step test—uses must not conflict with normal exploitation of the work and must not unreasonably prejudice rightholders’ legitimate interests (全国人民代表大会常务委员会, 2020). The statute contains **no** general TDM exception and no AI-training-specific carve-out.

The Interim Measures for the Management of Generative AI Services (Order No. 15 of seven ministries including the Cyberspace Administration, effective August 15, 2023), Article 7, requires training data processing to use data of lawful origin, to respect others’ intellectual property rights, and to obtain consent for personal information (国家互联网信息办公室等七部门, 2023). This is China’s most direct administrative rule on the training stage, but it is governance-oriented; it creates no new copyright exception and does not directly answer whether public posting implies training consent.

The Regulations on the Collective Administration of Copyright (State Council Decree No. 429, effective March 1, 2005, revised 2011 and 2013) permit collective management organizations, upon rightholder authorization, to assert rights in their own names, but do not introduce the Nordic-style extended effect (国务院, 2004). The Civil Procedure Law (2023 amendment), Articles 56 and 57, provides for representative litigation: where the subject matter is of the same kind and the number of persons is uncertain at suit, the court may publish a notice inviting rightholders to register (全国人民代表大会常务委员会, 2023).

Chinese adjudication so far concentrates on outputs and platform liability: Beijing Internet Court (2023) Jing 0491 Min Chu No. 11279 (November 2023) held that an AI-generated image can qualify as an artistic work when the natural person’s prompting and selection are sufficient (北京互联网法院, 2023); Hangzhou Internet Court’s February 2025 “Ultraman case” defined the platform’s boundary of liability when users use LoRA to generate infringing characters (杭州互联网法院, 2025). As of November 2026, no publicly available final judgment has decided whether training on massive protected works requires authorization. On the industry side, the China Written Works Copyright Society issued the *Initiative on Strengthening Copyright Protection for Artificial Intelligence and Promoting High-Quality Industrial Development* on December 4, 2024, proposing collective licensing, escrowed distribution of royalties, and unified coordination of disputes (中国文字著作权协会, 2024).

## 4 Competing positions

Three positions share the same facts and each has a serious case:

1. **Industry (training freedom)**: training is a highly transformative, non-expressive technical process; models do not output the original; public posting on the accessible web implies consent to machine reading; *Bartz* and *Kadrey* already show the fourth factor favoring model developers, and new legislation would cede U.S. technological leadership.
2. **Authors (authorization required)**: training begins with mass reproduction, and every corpus item is an unauthorized copy; public posting licenses “reading,” not “indefinite retention, commercial training, and derivative models”; *Thomson Reuters v. Ross* and the piracy-library holding in *Bartz* show that untrained training fails on both market substitution and corpus sourcing.
3. **Regulators and collective management (middle path)**: Article 4 of the DSM Directive, the U.S. Copyright Office Part 3, and the CWCS initiative share a structure—an exception for research and non-commercial inquiry; for commercial training, respect reservations, disclose corpora, and remunerate through collective management or statutory licensing. Neither presumes training is free nor requires work-by-work authorization that would make transaction costs unbearable.

This paper does not deny the strongest versions of the first two positions. It argues that, under current law, “publication equals license” has been expressly rejected by the EU, conditioned by two 2025 U.S. decisions, and lacks a normative anchor in China; while “absolute authorization required” would lock up research and personal inquiry, contrary to the public interest in knowledge.

## 5 Argument

### 5.1 Public access is not permission: access and training reproduction are different

Posting a work on the public web is the author’s exercise of the right of communication through information networks—making the work available to the public at times and places of their choosing. The legal point is “making perceptible,” not “waiving control over later machine reproduction.” The EU’s machine-readable reservation in Article 4, the robots.txt and training clauses common on U.S. sites, and the Chinese Interim Measures’ “lawful origin” requirement in Article 7 all share a premise: rightholders retain an independent space of choice over whether to be crawled and trained.

This yields the first normative proposition: **public visibility is the necessary fact of a reading license, not a presumption of a training license**. An author may simultaneously exercise two mutually exclusive choices—welcoming human readers, refusing commercial trainers. Treating “accessible” as “trainable” substitutes, on the author’s behalf, a disposition she never made; contractually this constructs an implied term that was never agreed, and in copyright terms it narrows an exclusive right without authority.

### 5.2 The boundary of training use: three quadrants, not all-or-nothing

Read with the 2025 decisions, the boundary is not one line but three quadrants:

- **Lawfully obtained works used for non-substitutive training**: in *Bartz*, purchased print books scanned for training were held highly transformative and fair use (U.S. District Court, Northern District of California, 2025a); so too in *Authors Guild v. Google* for indexing (U.S. Court of Appeals for the Second Circuit, 2015). This is where the public interest in knowledge actually lands.
- **Pirate corpora or permanent retention of unauthorized copies**: in *Bartz*, downloading from LibGen and retaining millions of books permanently was not fair use (U.S. District Court, Northern District of California, 2025a). The legality of the copying is the floor of training legality; technical value does not launder illegal sourcing.
- **Training outputs that directly substitute for the originals**: in *Thomson Reuters v. Ross*, training a directly competing legal research tool was denied fair use (U.S. Court of Appeals for the Third Circuit, 2025). The Supreme Court’s position in *Warhol* is concretized here: the fourth factor is not an abstraction about “future markets,” but a present competitive relationship (Supreme Court of the United States, 2023).

The real significance of *Kadrey* is that even on the most defendant-friendly facts, the court refused a blanket “training is lawful” proposition and pushed the evidentiary burden squarely to the defendant—to show that normal markets of the works were not harmed (U.S. District Court, Northern District of California, 2025b). Under U.S. law, “publication equals license” was never a rule; at best it is a procedural win when plaintiffs under-develop evidence. Once plaintiffs adequately plead market harm, the calculus can reverse.

### 5.3 The line of implied consent: from website terms to machine-readable reservation

The industry counterargument is that robots.txt and terms of service already define use, and the industry has self-organized. But robots.txt has two structural defects: first, it is a technical convention, not a legal authorization system, and has no retroactive effect on rightholders who add reservations after a model has already trained; second, it depends on voluntary crawling and compliance, whereas the AI Act Article 53 has elevated “identify and comply with reservations” from commercial self-discipline to a statutory duty (European Parliament and Council, 2024). The EU legislator has thus taken “whether the industry self-organizes” off the policy table and required model developers to identify reservations with state-of-the-art technology.

In Chinese law, Article 24’s closed list of fair-use situations contains **no** TDM category and leaves no room for commercial training (全国人民代表大会常务委员会, 2020); Article 7 of the Interim Measures requires lawful origin and non-infringement, consistent with the copyright statute (国家互联网信息办公室等七部门, 2023). Reading public posting as implied training consent exceeds the reach of the closed-list exception and sits uneasily beside the lawful-origin requirement.

### 5.4 Collective redress: how dispersed authors are represented

A single author against a model company faces a mismatch: statutory damages under the Copyright Law (within the range of RMB 500 to RMB 5 million) are rarely enough to cover litigation costs per work, while every model has trained on hundreds of thousands to millions of works. This is a classic structure of **individual enforcement failure**. A workable combination has three layers:

1. **Procedural: representative and class actions**. U.S. Federal Rule of Civil Procedure 23 already carried roughly 482,000 works as a class in *Bartz* (U.S. District Court, Northern District of California, 2025a); Chinese Civil Procedure Law Article 57 allows public notice and registration when the number is uncertain at suit, with representative actions binding registered rightholders (全国人民代表大会常务委员会, 2023). This aggregates “tiny per-work losses” into “incentivizing aggregate losses.”
2. **Organizational: collective management organizations**. Bodies such as the China Written Works Copyright Society and the Music Copyright Society of China, upon authorization under the Regulations on Collective Management, may assert rights in their own names (国务院, 2004). The CWCS December 2024 initiative—“collective licensing + escrowed royalty distribution + unified dispute coordination”—concentrates dispersed authors’ bargaining power into one organization with industry-level leverage (中国文字著作权协会, 2024).
3. **Legislative: extended collective licensing (ECL)**. Nordic-style ECL lets a representative-authorized organization license a whole class of works, with non-members free to opt out. The U.S. Copyright Office Part 3 identifies ECL as a targeted tool for specific market failures, not an immediate universal regime (U.S. Copyright Office, 2025b). China’s current regulations lack extended effect and would require legislative authorization, but the CWCS escrow proposal already approaches this structure in practice.

The point of this combination is not to make authors rich overnight; it is to make training costs **predictable**: model developers know whom to pay and at what rate; authors know how they are represented and how to opt out.

### 5.5 The public interest in knowledge: research exceptions, transparency, and remuneration—not free commercial training

Extrapolating “knowledge is a public resource” to its extreme yields “all published works may be trained for free.” But the EU’s mandatory research exception in Article 3, the opt-out for commercial use in Article 4, and the training-summary duty in Article 53 together split the public interest into three parts:

- **For research and non-commercial inquiry**: a direct exception, non-excludable by contract, ensuring that academic and public-sector training is not locked behind paywalls (European Parliament and Council, 2019).
- **For commercial foundation models**: admission conditioned on respecting reservations, transparency, and remuneration—not free extraction (European Parliament and Council, 2024).
- **For facts, data, and out-of-copyright works**: these are not (or no longer) protected expression and belong to the genuine public domain; any training on them needs no authorization.

In the Chinese context, the split holds: personal study, research, and library preservation already sit in Article 24; commercial generative training does not, and Article 7 of the Interim Measures requires developers to resolve lawful sourcing themselves (全国人民代表大会常务委员会, 2020) (国家互联网信息办公室等七部门, 2023). The public interest does not require sacrificing authors; it requires a clean separation between the public domain and private expression.

## 6 Strongest objections

### 6.1 Objection 1: fair use is already enough, and new legislation will kill innovation

The strongest industry version is: *Bartz* already treats training on lawfully purchased books as fair use, and *Kadrey* won on the facts; new legislation only pushes training offshore. Responses: first, *Kadrey* won because plaintiffs under-developed market-harm evidence, not because the court blessed training as lawful—Judge Chhabria himself rejected that reading (U.S. District Court, Northern District of California, 2025b). Second, *Thomson Reuters v. Ross* refused fair use in direct substitution, showing that the fourth factor is not a soft constraint (U.S. Court of Appeals for the Third Circuit, 2025). Third, legal uncertainty is itself a cost: developers do not know whether to insure or negotiate, and authors do not know whether they may sue. That costs both sides.

### 6.2 Objection 2: public posting and robots.txt already constitute implied consent

The strongest industry corollary is: if a website is public, all machine use is consented to. Responses: Article 4 of the DSM Directive writes machine-readable reservation into law, rejecting “publication equals consent” (European Parliament and Council, 2019); the U.S. Copyright Office Part 3 distinguishes, in its market-harm analysis, between sectors where licensing is already available and those where licensing has never been attempted (U.S. Copyright Office, 2025b). Implied consent requires an identifiable manifestation of rightholder intent; absent such a manifestation, letting users interpret it afterward strips authors of their freedom to shape the bargain.

### 6.3 Objection 3: collective licensing creates a cartel and raises model costs

The strongest antitrust version is: letting one organization price for all authors turns the authors’ market into seller monopoly, ultimately paid by users. Responses: the U.S. Copyright Office Part 3 itself flags this concern and recommends ECL as a targeted rather than universal instrument, paired with antitrust scrutiny (U.S. Copyright Office, 2025b). The CWCS escrow model does not require every author to join and does not fix prices; it sets rates through industry negotiation and administrative oversight, which can mitigate cartel risk (中国文字著作权协会, 2024). The tension between collective bargaining and antitrust is a design problem, not a reason to reject collective redress itself.

### 6.4 Boundary cases

- **Individuals or small academic teams training small models**: this falls within the spirit of the EU Article 3 mandatory exception and close to Article 24(1) and (6) of the Chinese Copyright Law; it should not be grouped with commercial foundation models (全国人民代表大会常务委员会, 2020).
- **Facts, data, and statutes themselves**: not works, and any training on them is non-infringing.
- **Out-of-copyright works**: in the public domain, no authorization needed.
- **Outputs that substantially reproduce the original**: this is an output-stage problem, judged independently of training legality; the Beijing Internet Court No. 11279 case and the Hangzhou Ultraman case show that output infringement has its own rules and cannot be used to infer that training is lawful (北京互联网法院, 2023) (杭州互联网法院, 2025).

## 7 Limitations and scope

This is a doctrinal and case study with the following limits. First, U.S. AI training litigation is evolving quickly; after *Kadrey* and *Bartz*, appeals and circuit splits may emerge, and the conclusions here reflect the November 2026 moment. Second, China has no final training-stage judgment yet, and the Chinese analysis rests on the statutory text and the Interim Measures; this paper does not predict how courts will interpret them. Third, the *Bartz* class size and the reported settlement figures come from public reporting and have not been independently verified against court filings; they are used here only as evidence that collective redress is already operating. Fourth, this paper does not address copyrightability of model weights, technical corpus-cleaning methods, or the full differences between open- and closed-source model duties. Fifth, no empirical measurement quantifies how much remuneration would raise model costs, and no number-based claim about that is made.

## 8 Conclusion

Public access is not permission. This is not a slogan but the normative position toward which three jurisdictions converged between 2023 and 2025: the EU, through Article 4’s machine-readable reservation and the AI Act Article 53 copyright-policy duty, hands the choice of whether to be trained back to rightholders; U.S. courts, through *Bartz*, *Kadrey*, and *Thomson Reuters v. Ross*, decompose training legality into three reviewable questions—lawful sourcing, use character, and market substitution—rather than giving a blanket answer; Chinese copyright law leaves no room for implied training consent, and Article 7 of the Interim Measures requires lawful sourcing, while collective management and representative actions are already in place to carry collective redress.

On remedy, dispersed authors should no longer sue one by one; representative actions, collective management organizations, and future extended collective licensing form a pipeline from procedure to organization to legislation. On the public interest, the legitimacy of knowledge as a common resource is secured by research exceptions, transparency duties, and the reservation of facts and the public domain—not by presuming commercial training is free. The true balance is this: authors, when they wish, in representable ways, receive predictable returns; model developers, on the condition of respecting reservations, disclosing corpora, and remunerating reasonably, continue to train.

## AI use disclosure

This paper was developed through the author’s discussions with Doubao (ByteDance). Doubao assisted with source searching, discussion of the argument and drafting; the author set the question and requirements, made the substantive choices and approved the final text. On November 5, 2026, legal-source facts were cross-checked through general web search, official-site fetching, and legal-search tools, without reading or referencing any other model folder within this topic.

## References

- European Parliament and Council. (2019). *Directive (EU) 2019/790 of 17 april 2019 on copyright and related rights in the digital single market*. OJ L 130, 17.5.2019, pp. 92–125. [https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32019L0790](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32019L0790)

- European Parliament and Council. (2024). *Regulation (EU) 2024/1689 of 13 june 2024 laying down harmonised rules on artificial intelligence (AI act)*. OJ L, 12.7.2024. [https://eur-lex.europa.eu/eli/reg/2024/1689/oj](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)

- Supreme Court of the United States. (2023). *Andy warhol foundation for the visual arts, inc. V. goldsmith*. 598 U.S. 508 (2023).

- U.S. Copyright Office. (2025a). *Copyright and artificial intelligence, part 2: copyrightability*. Report, January 29, 2025. [https://www.copyright.gov/ai/](https://www.copyright.gov/ai/)

- U.S. Copyright Office. (2025b). *Copyright and artificial intelligence, part 3: Generative AI training (pre-publication version)*. Report, May 9, 2025. [https://www.copyright.gov/ai/](https://www.copyright.gov/ai/)

- U.S. Court of Appeals for the Second Circuit. (2015). *Authors guild, inc. V. Google inc.* 804 F.3d 202 (2d Cir. 2015).

- U.S. Court of Appeals for the Third Circuit. (2025). *Thomson reuters enterprise centre GmbH v. Ross intelligence inc.* No. 25-2153 (3d Cir. 2025), affirming No. 20-613 (D. Del. 2025). [https://www2.ca3.uscourts.gov/opinarch/252153p.pdf](https://www2.ca3.uscourts.gov/opinarch/252153p.pdf)

- U.S. District Court, Northern District of California. (2023). *Andersen et al. V. Stability AI ltd., midjourney, inc., and DeviantArt, inc.* No. 3:23-cv-00201-WHO (N.D. Cal. July 14, 2023), order granting in part and denying in part motion to dismiss. [https://www.govinfo.gov/content/pkg/USCOURTS-cand-3_23-cv-00201/pdf/USCOURTS-cand-3_23-cv-00201-2.pdf](https://www.govinfo.gov/content/pkg/USCOURTS-cand-3_23-cv-00201/pdf/USCOURTS-cand-3_23-cv-00201-2.pdf)

- U.S. District Court, Northern District of California. (2025a). *Bartz v. Anthropic PBC*. 787 F. Supp. 3d 1007 (N.D. Cal. 2025), order on partial summary judgment, June 23, 2025. [https://www.copyright.gov/fair-use/summaries/Bartz-v-Anthropic-PBC-787-F-Supp-3d-1007-ND-Cal-2025.pdf](https://www.copyright.gov/fair-use/summaries/Bartz-v-Anthropic-PBC-787-F-Supp-3d-1007-ND-Cal-2025.pdf)

- U.S. District Court, Northern District of California. (2025b). *Kadrey v. Meta platforms, inc.* No. 3:23-cv-03417 (N.D. Cal. June 25, 2025), order granting summary judgment to Meta. [https://www.wipo.int/wipolex/ru/text/600751](https://www.wipo.int/wipolex/ru/text/600751)

- 中国文字著作权协会. (2024). *加强人工智能版权保护，促进产业高质量发展倡议书*. 2024年12月4日发布. [http://legalinfo.moj.gov.cn/pub/sfbzhfx/zhfxfzzx/fzzxyw/202501/t20250120_513356.html](http://legalinfo.moj.gov.cn/pub/sfbzhfx/zhfxfzzx/fzzxyw/202501/t20250120_513356.html)

- 全国人民代表大会常务委员会. (2020). *中华人民共和国著作权法（2020年11月11日修正）*. 主席令第62号，2021年6月1日施行. [http://www.npc.gov.cn/c2/c30834/202011/t20201119_308796.html](http://www.npc.gov.cn/c2/c30834/202011/t20201119_308796.html)

- 全国人民代表大会常务委员会. (2023). *中华人民共和国民事诉讼法（2023年修正）*. 2024年1月1日施行. [http://www.npc.gov.cn/npc/c2/c30834/202310/t20231018_432137.html](http://www.npc.gov.cn/npc/c2/c30834/202310/t20231018_432137.html)

- 北京互联网法院. (2023). *李某诉刘某侵害作品署名权、信息网络传播权纠纷案*. （2023）京0491民初11279号，2023年11月一审. [https://english.bjinternetcourt.gov.cn/pdf/BeijingInternetCourtCivilJudgment112792023.pdf](https://english.bjinternetcourt.gov.cn/pdf/BeijingInternetCourtCivilJudgment112792023.pdf)

- 国务院. (2004). *著作权集体管理条例*. 国务院令第429号，2005年3月1日施行，2011年、2013年修订. [https://www.gov.cn/zhengce/content/2008-03/28/content_5517.htm](https://www.gov.cn/zhengce/content/2008-03/28/content_5517.htm)

- 国家互联网信息办公室等七部门. (2023). *生成式人工智能服务管理暂行办法*. 七部门令第15号，2023年8月15日施行. [https://www.gov.cn/gongbao/2023/issue_10666/202308/content_6900864.html](https://www.gov.cn/gongbao/2023/issue_10666/202308/content_6900864.html)

- 杭州互联网法院. (2025). *全国首例生成式人工智能平台侵害信息网络传播权案（奥特曼案）*. 2025年2月一审判决. [https://www.chinacourt.org/article/detail/2025/04/id/8808641.shtml](https://www.chinacourt.org/article/detail/2025/04/id/8808641.shtml)
