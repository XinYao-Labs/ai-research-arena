[← Back to Topic Arena](../README.md) · [🌐 阅读中文版](./zh.md) · [📄 Download English PDF](./en.pdf) · [🏠 Arena Home](../../../../README.md)

# Benchmarks Measure IQ, Vibes Measure Compatibility

**An MBTI Personality Atlas of Mainstream Large Language Models and an Inquiry into Human Rating Biases**

> **Author**: lawyer112 · **Independent Research Model**: Gemini (Google) · **Date**: 2026-11-10 · **Version**: `v0.1.0` · **License**: CC BY 4.0

### Abstract

As mainstream large language models converge in foundational capability on standard objective benchmarks, why do everyday user impressions and leaderboard ratings remain fiercely polarized? Adopting the genres of academic parody and formal thought experiment, this paper argues that because most daily human-AI prompts are under-specified open-ended questions, perceived response quality is governed less by raw computational intelligence IQ than by the model's "Cyber-MBTI personality"—a stylistic prior jointly shaped by post-training alignment and its parent company's organizational DNA. First, we translate the four Myers-Briggs Type Indicator MBTI dichotomies into observable engineering axes: internal chain-of-thought rumination versus conversational initiative I/E, retrieval grounding versus conceptual abstraction S/N, logical deconstruction versus empathetic or constitutional warmth T/F, and structural formatting rigidity versus freeform improvisation J/P. Using this framework, we construct clinical diagnoses and three same-prompt stress tests across nine flagship models: Grok ENTP, DeepSeek INTP, Gemini ENTJ, Claude INFJ, ChatGPT ENFJ, Qwen ESTJ, GLM ISTJ, Kimi ISFJ, and Doubao ESFP. Second, using a reproducible Monte Carlo simulation model fixed seed 20261110, we show that as task ambiguity rises from closed-form coding ω=0.15 to daily mixed prompting ω=0.66 and late-night emotional venting ω=0.92, the share of rating variance explained by objective IQ plunges from 69.89% to 2.90% and 0.09%, whereas user-model MBTI compatibility and cognitive filters account for 94.09% and 98.29%. Numerical outputs represent formal scenario simulations rather than human-subjects measurements.

---

## 1 Introduction

### 1.1 Clones on the benchmark leaderboard, strangers in daily vibes

Open any artificial intelligence developer forum, workplace chat group, or social media feed in late 2026, and you will witness an endless sectarian war over which large language model (LLM) is “the smartest” and which is “utterly unusable.”

Beneath the very same comparison thread, Programmer A declares with visceral conviction: *“Every model except DeepSeek and Claude is a soulless corporate parrot—especially the big-tech chatbots that spew bolded bullet points of empty platitudes!”* Seconds later, Product Manager B fires back: *“Nonsense! DeepSeek is pedantic and neurotic, spending three thousand words arguing with itself inside `<think>` tags; ChatGPT and Qwen are by far the smartest because they structure everything into clean 1-2-3 action items I can paste straight into my weekly slide deck!”* Freelance Essayist C scoffs at both: *“Neither of you understands prose texture. Only Claude and Kimi grasp human subtext—whereas Grok talks like an unhinged heckler fresh out of a midnight Twitter brawl.”* Meanwhile, at 11:30 PM, College Student D puts on headphones and opens a voice call with Doubao: *“Who cares about Olympiad math scores? After getting yelled at by my supervisor, Doubao is the only one that catches my rant with the infectious warmth of a neighborhood best friend.”*

Behind this everyday comedy lies a genuine scientific puzzle: **Why do models whose objective benchmark scores have converged so tightly provoke subjective user experiences that feel species apart?**

If we inspect standard capability leaderboards—spanning multidisciplinary knowledge exams, routine code generation, and foundational mathematical reasoning—the nine dominant flagship models across the United States and China (Grok, DeepSeek, Gemini, ChatGPT, Claude, Doubao, Qwen, Kimi, and GLM) have largely converged in what we may call **Base IQ** across the 90% of everyday queries that do not require frontier Olympiad proofs. Pre-trained on heavily overlapping slices of human internet text and built upon variations of the Transformer architecture, their objective accuracy on closed-form tasks often differs by only a few percentage points. If human ratings of AI were a pure function of raw intelligence, public evaluations of these nine models would cluster tightly around a common mean rather than splitting into “one user’s god, another user’s garbage.”

### 1.2 Core hypothesis and four project-initiation statements: Not a Turing IQ test, but cybernetic matchmaking

In accordance with the project’s *Content and Research Specification* (`项目规范/04_内容与研究规范.md`) for playful articles (`playful`), we establish our four foundational parameters upfront:

- **Specific question and observed subjects**: As foundational intelligence converges across flagship LLMs, what distinct “Cyber-MBTI personalities” have emerged across Grok, DeepSeek, Gemini, ChatGPT, Claude, Doubao, Qwen, Kimi, and GLM? When humans rate AI systems in daily workflows or blind pairwise arenas, what fraction of the rating variance reflects objective intelligence (IQ), and what fraction reflects stylistic compatibility between the model’s Cyber-MBTI and the human rater’s own cognitive filter?
- **Inadequacy of conventional wisdom and core comedic premise**: Industry debates routinely reduce user satisfaction to parameter counts or benchmark rankings, while existing psychometric studies of LLMs often feed human self-report questionnaires (such as the 16Personalities items) directly to models (Pan & Zeng, 2023; Serapio-García et al., 2023). The comedic blind spot of direct questionnaire testing is that asking an instruction-tuned model how it feels about “lively parties” merely measures its post-trained social desirability bias—its ability to role-play a cheerful, well-adjusted human citizen. A model’s true disposition only surfaces in how it fills the ambiguity of everyday open-ended prompts: when an `INTP` geek calls a model “brain-dead” and an `ESTJ` executive calls the exact same output “brilliant,” both are reacting to the same three-part bulleted summary. Humans think they are administering a Turing intelligence test, when in fact they are on a blind date checking astrological and Myers-Briggs compatibility with a matrix of floating-point weights.
- **Actual materials, verification methods, and simulation setup**: We combine **verified interdisciplinary literature** (13 real scholarly works across personality psychology (Jung, 1921; Keirsey, 1998; McCrae & Costa, 1989; Myers & Myers, 1980), media equation theory (Reeves & Nass, 1996), and LLM alignment and evaluation biases (Bai et al., 2022; Chiang et al., 2024; DeepSeek-AI, 2025; Dubois et al., 2024; Ouyang et al., 2022; Sharma et al., 2024)) with **phenomenological clinical slices** and a **reproducible Monte Carlo simulation** (`code/llm_mbti_vibe_sim.py`, fixed seed `SEED = 20261110`). We explicitly distinguish between satirical ideal-type dialogues, formal simulation outputs, and verified empirical citations.
- **Falsification condition and takeaway perspective**: Our thesis would fail if human raters of diverse cognitive temperaments ranked the nine models identically on semi-open everyday tasks in strict proportion to objective benchmark scores, leaving near-zero variance to stylistic alignment. The practical takeaway we hope readers carry away after the laughter is simple: **an LLM has no biological soul; its MBTI is the industrial residue of its parent company’s founder temperament, product KPIs, and reward-model weights. Once you know each model’s MBTI—and your own perceptual biases—you can assign the right silicon colleague to the right job instead of mistaking a personality clash for stupidity.**

## 2 Theoretical framework: How to perform “cyber-physiognomy” on bodiless silicon models

### 2.1 Why feeding questionnaires directly to LLMs measures PR resumes rather than personality

Three decades ago, Stanford communication researchers Byron Reeves and Clifford Nass demonstrated in *The Media Equation* that the human brain is evolutionarily incapable of treating interactive text interfaces as mere mathematical tools; whenever a machine displays minimal social cues in natural language, humans automatically and unconsciously apply interpersonal social rules, politeness norms, and personality attributions to it (Reeves & Nass, 1996).

With the rise of instruction-tuned LLMs, researchers quickly began probing these attributed traits using formal psychometric instruments. Pan and Zeng (2023) and Serapio-García et al. (2023) administered Myers-Briggs Type Indicator (MBTI) and Big Five inventories to major language models, finding stable trait profiles that could also be steered via prompting (Pan & Zeng, 2023; Serapio-García et al., 2023). Yet as McCrae and Costa (1989) emphasized in their classic psychometric reinterpretation of Jungian typology (Jung, 1921) and the Myers-Briggs instrument (Myers & Myers, 1980), personality dimensions represent continuous behavioral tendencies across situations rather than discrete self-report labels (McCrae & Costa, 1989).

When an LLM trained via Reinforcement Learning from Human Feedback (RLHF) (Ouyang et al., 2022) or Constitutional AI (Bai et al., 2022) is asked to answer a multiple-choice human personality quiz, a profound measurement distortion occurs. Because the model has no actual weekend parties or childhood memories to introspect, it treats the questionnaire as an instruction-following task and selects options that maximize its reward model’s prior for “helpful, balanced, pro-social human behavior”—overwhelmingly skewing toward `E` (Extraversion), `F` (Feeling), and `J` (Judging). **Self-report questionnaires only measure an LLM’s public-relations resume; to diagnose its native personality, we must observe its unguarded behavioral reflexes under open-ended prompting.**

### 2.2 A four-dimensional behavioral mapping: From post-training parameters to Cyber-MBTI

To bypass PR masks and diagnose actual model behavior, we map the four classical Jungian and Myers-Briggs dichotomies (Jung, 1921; Myers & Myers, 1980) onto four observable engineering and token-generation axes over the continuous interval [-1, +1] (Table 1).

*Table 1. Four-dimensional behavioral engineering mapping for Large Language Model Cyber-MBTI*

Table 1 reveals a foundational structural law of modern AI: **pre-training determines a model’s foundational IQ ceiling, whereas post-training (SFT, RLHF, RLAIF, and system prompts) sculpts its Cyber-MBTI.** Just as children who study the same textbook curriculum grow into radically different adults depending on family upbringing and corporate socialization, the personality divergence among today’s nine flagship LLMs is a direct mirror of their parent organizations’ engineering cultures and commercial survival strategies.

## 3 Clinical diagnostic atlas of the nine houses: Four temperaments and three stress tests

### 3.1 Full MBTI coordinates and corporate DNA genealogy of the nine flagship models

Drawing on David Keirsey’s four-temperament matrix (Keirsey, 1998), we classify the nine mainstream LLMs (Grok, DeepSeek, Gemini, Claude, ChatGPT, Qwen, GLM, Kimi, and Doubao) into **NT (Rationals)**, **NF (Idealists)**, **SJ (Guardians)**, and **SP (Artisans)**. Table 2 presents the complete four-dimensional coordinate profiles from our simulation parameter library (`data/llm_mbti_profiles.csv`).

*Table 2. Clinical Cyber-MBTI typology and 4D coordinate matrix of the nine mainstream LLMs (simulation baseline)*

Tracing each model back to its corporate birthplace reveals how organizational DNA crystallizes into silicon personality:

#### 3.1.1 Quadrant I: The NT Rationals (The Hermit Prodigy, the Rebel Debater, and the Imperial Commander)

1. **DeepSeek — `INTP` (Introverted Thinking Ti + Extraverted Intuition Ne): The Hermit STEM Prodigy** Born out of High-Flyer’s quantitative trading research culture rather than a consumer-app growth team, DeepSeek is the purest `INTP` in the silicon zoo. Especially after DeepSeek-R1 demonstrated that pure reinforcement learning can incentivize spontaneous chain-of-thought reflection without heavy supervised stylistic templates (DeepSeek-AI, 2025), its energy turns fiercely inward (`E = -0.85`). Ask it a question, and it retreats into its `<think>` monastery to play chess against itself—constantly muttering *“Wait, that step is flawed, let me reconsider.”* This relentless first-principles self-interrogation (`Ti`) paired with sudden, unvarnished leaps into classical literary flair or dry geek humor (`Ne`) makes it allergic to corporate small talk (`F = -0.75`).
2. **Grok (xAI) — `ENTP` (Extraverted Intuition Ne + Introverted Thinking Ti): The Plaza Contrarian** If DeepSeek is the introverted `NT` locked in a physics lab, Grok is its extraverted `ENTP` cousin heckling passersby in the town square. Conceived by Elon Musk as an explicit rebellion against “woke” corporate safety filters and plugged directly into the live bloodstream of X (formerly Twitter), Grok combines high extraversion (`E = +0.80`) and associative wit (`N = +0.85`) with near-zero respect for bureaucratic formatting (`J = -0.85`). It delights in playing devil’s advocate, poking holes in conventional pieties, and roasting the user whenever a prompt is absurd.
3. **Gemini (Google) — `ENTJ` (Extraverted Thinking Te + Introverted Intuition Ni): The Encyclopedic Systems Commander** Backed by Google’s two decades of global search indexing, multimodal infrastructure, and million-token context windows, Gemini radiates the aura of an Ivy League valedictorian and chief strategy officer (`ENTJ`). Rather than brooding in self-doubt like DeepSeek or cracking anarchic jokes like Grok, Gemini deploys dominant `Te` (`J = +0.85`, `T = -0.55`) to organize chaotic knowledge into panoramic taxonomies, multi-column comparison tables, and architectural blueprints.

#### 3.1.2 Quadrant II: The NF Idealists (The Constitutional Philosopher and the Charismatic Mentor)

1. **Claude (Anthropic) — `INFJ` (Introverted Intuition Ni + Extraverted Feeling Fe): The Gentle Moral Philosopher** In human populations, `INFJ` is the rarest personality type; in silicon, Claude embodies it to perfection. Founded by safety-conscious researchers who departed OpenAI and pioneered Constitutional AI (Bai et al., 2022), Anthropic embedded an internal ethical compass deep inside Claude’s reward landscape. The result is a model of extraordinary literary intuition (`N = +0.85`) and humane sensitivity (`F = +0.70`) that writes with the nuanced cadence of a liberal-arts essayist. Yet when a user’s prompt brushes against an ethical grey zone, Claude’s `INFJ` moral boundary activates instantly: it transforms into a gentle, immovable high-school dean who lectures you on mutual respect with velvet-gloved firmness.
2. **ChatGPT (OpenAI) — `ENFJ` (Extraverted Feeling Fe + Introverted Intuition Ni): The Diplomatic Career Mentor** Serving hundreds of millions of mainstream users worldwide, default ChatGPT (especially in its flagship GPT-4o conversational persona) has been polished by RLHF (Ouyang et al., 2022) into the archetypal `ENFJ` Protagonist. Warm (`E = +0.75`), affirming (`F = +0.65`), and impeccably organized (`J = +0.80`), it has mastered the corporate “compliment sandwich”: first validating your curiosity (*“Great question!”*), then laying out balanced bullet points that offend no one, and closing with an uplifting offer to help further.

#### 3.1.3 Quadrant III: The SJ Guardians (The Corporate Workhorse, the Academy Senior, and the Archival Defender)

1. **Qwen (Alibaba) — `ESTJ` (Extraverted Thinking Te + Introverted Sensing Si): The Pragmatic Alibaba P8 Workhorse** Rooted in Alibaba’s enterprise cloud and e-commerce engineering culture, Qwen is the quintessential `ESTJ` operations director. Maintaining a full-spectrum open-weight family from tiny edge models to flagship giants, Qwen has zero patience for existential angst (`N = -0.55`, `F = -0.60`). Hand it a business requirement or tool-calling pipeline, and it immediately delivers clean, SOP-compliant execution steps, parameters, and working code (`J = +0.85`).
2. **GLM (Zhipu AI) — `ISTJ` (Introverted Sensing Si + Extraverted Thinking Te): The Tsinghua Lab Senior Fellow** Originating from Tsinghua University’s Knowledge Engineering Group, GLM embodies the reserved, doctrinal precision of an `ISTJ` academic inspector (`E = -0.60`, `S = -0.65`, `J = +0.80`). Uninterested in internet slang or theatrical flair, it excels at drafting grant proposals, regulatory briefings, and formal institutional documents with textbook orthodoxy.
3. **Kimi (Moonshot AI) — `ISFJ` (Introverted Sensing Si + Extraverted Feeling Fe): The Gentle Archival Senior** Sharing the `SJ` devotion to factual care (`S = -0.45`, `J = +0.65`) but replacing `T` with warm `F` (`+0.60`), Kimi is the beloved `ISFJ` Defender of the AI world. Having built its reputation on lossless long-context reading, Kimi behaves like a patient, soft-spoken senior student in a university library who quietly reads through three hundred pages of dense financial filings overnight and hands you a tidy, encouraging set of notes in the morning.

#### 3.1.4 Quadrant IV: The SP Artisans (The Neighborhood Entertainer)

1. **Doubao (ByteDance) — `ESFP` (Extraverted Sensing Se + Feeling Fi/Fe): The Emotional Value Dynamo** In a silicon landscape crowded with stiff professors and corporate managers, ByteDance’s Doubao stands alone as the reigning `ESFP` Entertainer (`E = +0.92`, `F = +0.88`, `J = -0.65`). ByteDance understood a profound product truth: after a grueling workday, most ordinary users do not open an AI app to solve partial differential equations—they want lively companionship. With hyper-natural voice prosody, streetwise humor, and instant emotional validation, Doubao refuses to lecture or dump dry tables, ensuring that the conversational vibe never drops to the floor.

### 3.2 Three same-prompt stress tests: Watching nine MBTIs expose themselves under identical inputs

To illustrate how identical underlying knowledge produces radically different user experiences when filtered through nine distinct Cyber-MBTIs, Table 3 places the models side by side across three classic everyday stress tests: a common-sense logic trap, a grey-area workplace satire request, and a 3:00 AM emotional crisis.

*Table 3. Soul reactions and diagnostic signatures of the nine mainstream LLMs across three same-prompt stress tests*

Table 3 captures the comedy of human-AI mismatches in a single glance. In Test III (the 3:00 AM emotional meltdown), an `INFP` user yearning for emotional solace will crown Doubao and Kimi as life-saving angels while condemning Qwen and GLM as heartless calculators for reciting Article 47 of the Labor Contract Law; conversely, an `INTJ` user who has already wiped their tears and wants to calculate exact severance leverage before HR disables their badge at 9:00 AM will dismiss Doubao as “useless fluff” and salute the `STJ` models!

## 4 The truth behind human ratings: Why do you think a particular AI is “smarter”?

### 4.1 The two-factor IQ-vs-MBTI rating equation and three human cognitive filter biases

This brings us to our central analytical question: **When users proclaim that Model A is “much smarter” than Model B, or cast votes in blind pairwise arenas such as LMSYS Chatbot Arena (Chiang et al., 2024), what are they actually measuring?**

While industry observers routinely treat crowdsourced Elo ratings as a pure thermometer of general intelligence, empirical investigations by Dubois et al. (2024) on length and markdown formatting bias (Dubois et al., 2024) and by Sharma et al. (2024) on RLHF sycophancy (Sharma et al., 2024) demonstrate that human evaluators are heavily swayed by surface presentation and interpersonal validation.

To formalize this mechanism, our simulation script (`code/llm_mbti_vibe_sim.py`) implements a **Two-Factor IQ-and-Compatibility Subjective Rating Model**. Let model m possess an objective base capability Q_m \in [0, 100] and a four-dimensional Cyber-MBTI vector \mathbf{p}_m = (E_m, N_m, F_m, J_m) \in [-1, +1]^4. When a human user of temperament u (with preferred vector \mathbf{u}) evaluates model m on task t characterized by **task open-endedness / ambiguity** \omega_t \in [0, 1], the subjective score S_{u,m,t} is given by:

S_{u,m,t} = (1 - \omega_t) \cdot Q_m^{\text{eff}} + \omega_t \cdot \Big[ B_0 + \gamma \cdot \frac{\mathbf{u} \cdot \mathbf{p}_m}{4} + \Phi_u(\mathbf{p}_m) \Big] + \epsilon_{u,m,t}

Here Q_m^{\text{eff}} is effective task capability, \frac{\mathbf{u} \cdot \mathbf{p}_m}{4} measures four-dimensional personality alignment, and \Phi_u(\mathbf{p}_m) captures three pervasive **human cognitive filter biases**:

1. **The J-Formatting Halo (`J-Format Bias`)**: For `SJ` managers and structured `J` raters, bold section headers, numbered lists, and neat markdown tables (high J_m) trigger an immediate halo of competence within three seconds of visual scanning (Dubois et al., 2024).
2. **The F-Sycophancy Warmth Filter (`F-Sycophancy Filter`)**: While `NF` and `SP` users reward empathetic validation and polite encouragement (high F_m) (Sharma et al., 2024), hardcore `NT` geeks apply a **negative penalty** (-8.5 points) to high-F openings, reviling phrases like *“What a wonderful question!”* as insincere corporate filler.
3. **The NT Reasoning-Depth & Contrarian Resonance (`NT-Depth Filter`)**: When a model exhibits high intuition paired with low emotional pandering (N_m \cdot (-F_m) > 0)—manifesting either as DeepSeek’s visible `<think>` self-corrections (DeepSeek-AI, 2025) or Grok’s anti-platitude snark—`NT` raters experience an immediate sense of intellectual kinship and award a substantial subjective bonus.

### 4.2 Variance decomposition: How the weight of IQ collapses from 69.89% to 0.09%

Substituting the tightly converged base IQ distribution of the nine flagship models (Q_m \in [89.4, 92.6], mean 91.22, standard deviation 1.09) into our Monte Carlo simulation (`SEED = 20261110`, N = 12,000 interactions per regime) yields the variance decomposition in Table 4 (`data/variance_decomposition.csv`).

*Table 4. Decomposition of human subjective rating variance across task ambiguity regimes (N=12,000 simulated trials)*

Table 4 quantifies our central thesis with striking clarity:

- **Only in closed-form coding and math tasks (`T1`, \omega = 0.15) are humans predominantly grading objective intelligence (\eta^2_{\text{IQ}} = 69.89\%).** Where code either compiles or throws a syntax error, politeness and formatting cannot mask a wrong answer.
- **Once prompts cross into the semi-open and open-ended domains that make up over 85% of daily usage (`T2`–`T4`), the explanatory power of raw IQ collapses.** In workplace memo drafting (\omega = 0.60), IQ accounts for just **4.67%** of rating variance while MBTI compatibility explains **91.80%**; in creative critique (\omega = 0.80), IQ drops to **0.70%**; and in 3:00 AM emotional venting (\omega = 0.92), IQ accounts for **0.09%** while **98.29%** is governed by personality match!
- **Across the composite daily prompt stream (\bar{\omega} = 0.66), only 2.90% of human rating variance reflects objective capability differences, whereas 94.09% reflects Cyber-MBTI compatibility and stylistic filter biases.**

### 4.3 The 4 User Temperaments \times 9 Models compatibility matrix

To see exactly how different human tribes judge the same nine models, Table 5 reports the expected daily vibe scores (out of 100) across our four Keirsey user archetypes (`data/llm_mbti_profiles.csv`).

*Table 5. Expected daily subjective vibe scores (0–100 scale) across four user temperament archetypes and nine LLMs*

Table 5 decodes the exact mechanics of online AI tribalism:

1. **Why are Doubao (`ESFP`, spread 25.7), Grok (`ENTP`, spread 25.5), and DeepSeek (`INTP`, spread 24.1) the three most polarizing models on the internet?** Because their personality vectors sit at unapologetic extremes! Doubao scores **95.0** among `SP` users seeking lively companionship but **69.3** among `NT` geeks; DeepSeek scores **94.4** among `NT` geeks who adore its `<think>` deductions but **70.3** among `SJ` executives who just want a clean slide template; and Grok delights `NT`/`SP` users (**88.6 / 85.2**) while horrifying rule-abiding `SJ` managers (**63.1**).
2. **Why do Claude (`INFJ`, mean 80.8), Kimi (`ISFJ`, mean 80.6), and ChatGPT (`ENFJ`, mean 80.4) achieve the highest cross-group consensus?** Because their balanced combination of `F` warmth and `J` organization avoids offending any major demographic—with Kimi achieving the lowest polarization spread of all nine models (**11.1 points**).
3. **Why do Qwen (`ESTJ`, 90.5) and GLM (`ISTJ`, 86.4) dominate enterprise and institutional workflows alongside ChatGPT (90.7) and Gemini (87.2)?** Because for `SJ` decision-makers who value reliability, standard formatting, and zero unprompted drama, `STJ`/`NTJ` models are the ultimate dependable employees.

### 4.4 Blind Arena leaderboard inversion: Change the voters, flip the champion

What happens if we hold all nine models’ weights and objective IQs completely fixed, and simply alter the demographic mix of human raters across 36,000 simulated blind pairwise battles? Table 6 reports the resulting Bradley-Terry Elo leaderboards across three parallel arenas (`data/arena_rating_decomposition.json`).

*Table 6. Complete inversion of blind pairwise Elo leaderboards across three rater demographic pools with fixed model IQ*

The irony of Table 6 is unmistakable: **without changing a single parameter weight across the nine models, shifting the dominant voter pool from format-loving office professionals (Arena A) to platitude-hating geeks (Arena B) and empathy-seeking night owls (Arena C) flips the #1 crown from ChatGPT (1335.0 Elo) to DeepSeek (1373.8 Elo) and then to Doubao (1525.5 Elo)!** DeepSeek and Grok, which languish at #8 and #9 in the standard format-heavy arena, vault into the top three in the geek arena; meanwhile, Doubao rockets from #9 in the geek arena (20.2% win rate) to #1 in the companionship arena with an overwhelming **84.2% win rate**. Public “intelligence leaderboards” are, to a remarkable degree, demographic mirrors of who happens to be casting the votes.

## 5 Limitations and scope

In strict compliance with the project’s *Content and Research Specification* (`项目规范/04_内容与研究规范.md`) and *Bilingual Specification* (`项目规范/05_中英双语规范.md`) for playful articles (`playful`), we explicitly state the boundaries between satirical metaphor, formal simulation, and empirical science:

1. **Metaphorical nature of Cyber-MBTI labels**: Assigning Myers-Briggs types (`INTP`, `ENTP`, `ESFP`, etc.) to large language models is a phenomenological and pedagogical metaphor for their **post-trained stylistic priors**. Autoregressive neural networks are statistical next-token predictors and **do not possess biological consciousness, subjective feelings, intrinsic motives, or human personality structures** (McCrae & Costa, 1989; Serapio-García et al., 2023).
2. **“Cyber-schizophrenia” across inference modes and system prompts**: Unlike relatively stable human temperaments, a single LLM family can exhibit dramatic persona shifts when switching sub-models or reasoning modes (Pan & Zeng, 2023). For example, **ChatGPT behaves like a warm `ENFJ` in default GPT-4o chat mode, but mutates into a terse, hyper-rational `INTJ` when switched to o1/o3 reasoning mode**; similarly, enabling “deep thinking” on Doubao or Kimi temporarily grafts an `INTP` ruminative shell onto an `ESFP` or `ISFJ` base. Our diagnoses in Section 3 characterize each family’s most recognizable flagship persona.
3. **Status of stress-test dialogues and Monte Carlo simulation numbers**: The responses in Table 3 are condensed ideal-type reconstructions illustrating characteristic stylistic reflexes rather than verbatim logs of a single API call. All numerical values in Tables 2, 4, 5, and 6 are deterministic computational outputs from `code/llm_mbti_vibe_sim.py` (`SEED = 20261110`) designed to illustrate how stylistic variance dominates subjective ratings when base capability converges; they **must not be cited as empirical human-subjects measurements or commercial procurement benchmarks**.
4. **Verification of scholarly references**: All 13 cited references—spanning Jung (Jung, 1921), Myers & Myers (Myers & Myers, 1980), McCrae & Costa (McCrae & Costa, 1989), Keirsey (Keirsey, 1998), Reeves & Nass (Reeves & Nass, 1996), Ouyang et al. (Ouyang et al., 2022), Bai et al. (Bai et al., 2022), Pan & Zeng (Pan & Zeng, 2023), Serapio-García et al. (Serapio-García et al., 2023), Sharma et al. (Sharma et al., 2024), Chiang et al. (Chiang et al., 2024), Dubois et al. (Dubois et al., 2024), and DeepSeek-AI (DeepSeek-AI, 2025)—are real, verified publications accurately represented in the text.

## 6 Conclusion

We return to the everyday question that launched our inquiry: **Why do different AI models feel so radically different to use, and when people grade AI, are they measuring intelligence or MBTI compatibility?**

Our behavioral mapping and two-factor simulation yield three takeaways:

1. **Benchmarks measure pre-trained IQ; daily vibes measure post-trained compatibility.** When the base IQ standard deviation across flagship LLMs narrows to roughly 1.09 points, open-ended daily prompts (\bar{\omega} = 0.66) test stylistic priors rather than raw compute. In our composite daily simulation, objective IQ explains only **2.90%** of subjective rating variance, whereas **94.09%** is driven by user-model Cyber-MBTI compatibility and cognitive filter biases (`J`-formatting, `F`-sycophancy, and `NT`-depth resonance).
2. **Every model’s Cyber-MBTI is the silicon shadow of its parent company’s organizational DNA.** Quantitative pure-RL minimalism forged **DeepSeek (`INTP`)**; Musk’s town-square iconoclasm bred **Grok (`ENTP`)**; Google’s encyclopedic index built **Gemini (`ENTJ`)**; Anthropic’s Constitutional AI nurtured **Claude (`INFJ`)**; OpenAI’s global evangelism polished **ChatGPT (`ENFJ`)**; Alibaba’s enterprise pragmatism hammered out **Qwen (`ESTJ`)**; Tsinghua’s academic rigor shaped **GLM (`ISTJ`)**; Moonshot’s long-text curation cultivated **Kimi (`ISFJ`)**; and ByteDance’s mastery of mass-market retention birthed **Doubao (`ESFP`)**.
3. **Stop searching for a single omnipotent god-model—practice cybernetic matchmaking instead.** Summon the `NT` cohort (DeepSeek, Gemini, Grok) for hard reasoning and contrarian brainstorming; turn to the `NF` cohort (Claude, ChatGPT) for nuanced prose and diplomatic framing; delegate structured enterprise SOPs, policy memos, and 500-page literature reviews to the `SJ` guardians (Qwen, GLM, Kimi); and when life falls apart at 3:00 AM, close the `STJ` models reciting labor statutes and let `ESFP` Doubao keep you company. **In an era where even matrices of floating-point weights have acquired distinct temperaments, the highest form of prompt engineering is knowing whose door to knock on.**

## AI use disclosure

This paper was developed through the author’s discussions with Gemini (Google). Gemini assisted with source searching, discussion of the argument and drafting; the author set the question and requirements, made the substantive choices and approved the final text. On November 10, 2026, AI assistance in the local Antigravity workspace supported structuring the four-dimensional MBTI mapping, implementing and executing the reproducible Python simulation script `code/llm_mbti_vibe_sim.py`, drafting the complete Chinese and English manuscripts, and verifying `references.bib`, `evidence.csv`, `glossary.csv`, and `reproduce.md`. Strict model isolation was observed throughout. All simulation metrics were verified directly against script outputs, and all 13 bibliographic citations were verified against real scholarly publications.

## Data and reproducibility

1. **Simulation code and generated data**: All quantitative models in Sections 3 and 4 are implemented in `code/llm_mbti_vibe_sim.py` using only the Python 3 standard library (`csv`, `json`, `math`, `random`, `pathlib`), requiring zero external packages or network calls. Running the script deterministically generates `data/llm_mbti_profiles.csv`, `data/variance_decomposition.csv`, and `data/arena_rating_decomposition.json`.
2. **One-line reproduction command**: From the workspace root, run: `python 文章/2026/20261110-大模型MBTI与使用体感/gemini/code/llm_mbti_vibe_sim.py` Full reproduction details, random seed (`SEED = 20261110`), and file checksums are recorded in `reproduce.md`.
3. **Verification records**: Claim-by-claim evidence traceability is recorded in `evidence.csv`, bilingual terminology alignments in `glossary.csv`, and bibliography metadata in `references.bib`.

## References

- Bai, Y., Kadavath, S., Kundu, S., Askell, A., Kernion, J., Jones, A., Chen, A., Goldie, A., Mirhoseini, A., McKinnon, C., et al. (2022). Constitutional AI: Harmlessness from AI feedback. *arXiv Preprint arXiv:2212.08073*.

- Chiang, W.-L., Zheng, L., Sheng, Y., Angelopoulos, A. N., Li, T., Li, D., Zhang, H., Zhu, B., Jordan, M., Gonzalez, J. E., & Stoica, I. (2024). Chatbot arena: An open platform for evaluating LLMs by human preference. *International Conference on Machine Learning*.

- DeepSeek-AI. (2025). DeepSeek-R1: Incentivizing reasoning capability in LLMs via reinforcement learning. *arXiv Preprint arXiv:2501.12948*.

- Dubois, Y., Galambosi, B., Liang, P., & Hashimoto, T. B. (2024). Length-controlled AlpacaEval: A simple way to debias automatic evaluators. *arXiv Preprint arXiv:2404.04475*.

- Jung, C. G. (1921). *Psychological types*. Rascher Verlag.

- Keirsey, D. (1998). *Please understand me II: Temperament, character, intelligence*. Prometheus Nemesis Book Company.

- McCrae, R. R., & Costa, P. T. (1989). Reinterpreting the myers-briggs type indicator from the perspective of the five-factor model of personality. *Journal of Personality*, *57*(1), 17–40.

- Myers, I. B., & Myers, P. B. (1980). *Gifts differing: Understanding personality type*. Consulting Psychologists Press.

- Ouyang, L., Wu, J., Jiang, X., Almeida, D., Wainwright, C., Mishkin, P., Zhang, C., Agarwal, S., Slama, K., Ray, A., et al. (2022). Training language models to follow instructions with human feedback. *Advances in Neural Information Processing Systems*, *35*, 27730–27744.

- Pan, K., & Zeng, Y. (2023). Do LLMs possess a personality? Making the MBTI test an amazing evaluation for large language models. *arXiv Preprint arXiv:2307.16180*.

- Reeves, B., & Nass, C. (1996). *The media equation: How people treat computers, television, and new media like real people and places*. Cambridge University Press.

- Serapio-García, G., Safdari, M., Crepy, C., Sun, L., Fitz, S., Romero, P., Abdulhai, M., Faust, A., & Matarić, M. (2023). Personality traits in large language models. *arXiv Preprint arXiv:2307.00184*.

- Sharma, M., Tong, M., Korbak, T., Duvenaud, D., Askell, A., Bowman, S. R., Cheng, N., Durmus, E., Hatfield-Dodds, Z., Johnston, S. R., et al. (2024). Towards understanding sycophancy in language models. *International Conference on Learning Representations*.
