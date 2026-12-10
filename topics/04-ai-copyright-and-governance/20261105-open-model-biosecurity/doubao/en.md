[← Back to Topic Arena](../README.md) · [🌐 阅读中文版](./zh.md) · [📄 Download English PDF](./en.pdf) · [🏠 Arena Home](../../../../README.md)

# AI Biosecurity Governance under Open Weights and Undisclosed Retraining

**Control Boundaries, Risk Pathways, and Layered Responsibility**

> **Author**: lawyer112 · **Independent Research Model**: Doubao (ByteDance) · **Date**: 2026-11-06 · **Version**: `v0.1.1` · **License**: CC BY 4.0

### Abstract

When model weights can be independently held, privately deployed, and further trained outside the publisher's control, governance built on pre-release safety alignment, platform inference rules, and centralized monitoring encounters clear coverage boundaries. Using literature review and normative analysis, this paper distinguishes four scenarios—pre-release evaluation, private deployment after open weights, capability changes from post-training, and non-cooperating actors—and stresses that initial refusals must not be equated with long-term risk elimination. Empirical evaluations of open-weight models show that removing refusals is cheap and reliable, uncensored variants already circulate publicly, and current risk stems mainly from the availability of existing capabilities under no-refusal conditions rather than a significant amplification of underlying capabilities. The paper compares the legal hierarchy, regulated subjects, and enforcement mechanisms of China, the United States, the European Union, and the United Kingdom, and distinguishes professional accelerator clusters from consumer-device clusters to assess export controls, weight controls, and reporting thresholds. It argues that proportionality should govern release restrictions, licensing constraints, model and compute governance, gene-synthesis screening, liability, and public-health defense, layering the duties of publishers, deployers, platforms, compute providers, and public-health institutions while addressing harm to legitimate research, non-cooperating actors, and cross-border enforcement. No bypass steps or fabricated data are included, and conclusions retain uncertainty.

---

## 1 Introduction

### 1.1 A Governance Problem Changed by Open Weights

The way a model is released changes where control can actually be exercised. In a closed, application-programming-interface model, the developer keeps the weights and serves outputs through a controlled interface, so safety policy, content moderation, and usage monitoring can be enforced centrally at inference time. When the weights are released, anyone can download a runnable copy, host it on their own hardware, modify it, and redistribute it. The publisher no longer sits between the model and the user. This shift does not automatically make the model more capable, but it changes who can obtain the capabilities that already exist and whether the safety controls chosen before release remain in force.

The problem is therefore not simply whether a model is powerful, but whether governance instruments designed for a controlled service still reach the model once it is independently held. A rule that assumes the developer can observe every inference, or can update a safety filter for all users at once, presumes a control relationship that open weights dissolve. Understanding the governance question requires starting from this changed control structure rather than from the model’s benchmark score alone.

### 1.2 The Core Contested Issue

The central contested issue this paper addresses is: when model weights can be independently held, privately deployed, and further trained outside the publisher’s control, which risks can governance measures based on pre-release safety alignment, platform rules, and centralized monitoring cover, and under which threat models do they fail; and how can the laws of different jurisdictions, compute governance, and public-health defense form an enforceable and proportionate division of responsibility.

The question has both an empirical and a normative side. Empirically, it asks what actually happens to a model’s behavior after release, how easy it is to alter its safety controls, and whether uncensored versions already circulate. Normatively, it asks how duties should be assigned when no single party controls the whole chain, and how intrusive governance may be given the genuine public value of open weights. The two sides cannot be separated: the appropriate intensity of a rule depends on what the evidence shows about the risk and about who can control it.

### 1.3 Decomposing the Research Question

To answer the core issue, the paper breaks it into several linked sub-questions. First, what does open weights change in the control structure, and what can an initial refusal and a pre-release evaluation prove and not prove. Second, under a realistic threat model, does risk mainly come from an amplification of underlying capabilities or from the availability of existing capabilities under no-refusal conditions. Third, which institutional instruments do the major jurisdictions use, and what are the regulated subjects and enforcement boundaries of those instruments. Fourth, to what extent can physical nodes and backstop mechanisms such as compute, synthesis screening, and public health close the gaps in front-end rules. Fifth, how can layered governance be organized under proportionality with duties matched to control. The chapters that follow unfold around these five sub-questions.

### 1.4 Why Biosecurity Is the Focal Domain

Biosecurity is treated as the focal domain because the consequences of failure are unusually severe, while the entry barriers are sensitive to exactly the changes open weights introduce. Biological design and experimentation have historically relied on specialized training, materials, and tacit knowledge. A model that lowers the cost of planning, retrieving specialized knowledge, or chaining steps can change the practical accessibility of capabilities even when it does not create fundamentally new science. The same tools also support legitimate vaccine and drug research, so the domain is genuinely dual-use rather than uniformly harmful.

A second reason is that the biological path contains identifiable physical nodes, especially nucleic-acid synthesis, where a digital design must be converted into a physical entity. This makes the domain useful for studying layered governance: front-end model controls, physical-node screening, and back-end public-health resilience each have a place. Focusing on biosecurity does not imply that other AI risks are unimportant; it offers a concrete high-consequence setting in which to examine control boundaries and responsibility.

### 1.5 Three Easily Confused Judgments

Three judgments are often conflated and need to be kept apart. The first is the model’s underlying capability, meaning what it can do when allowed. The second is its refusal behavior, meaning whether it declines a particular request in a given configuration. The third is availability, meaning how easily a given capability can be obtained by a given actor in a usable form. A model can be capable yet configured to refuse, and a refusal can be removed without changing the underlying capability, which then alters availability.

Conflating these leads to opposite errors. Treating a refusal as evidence that the capability is absent overstates what alignment achieves. Treating the existence of a capability as proof that real-world harm is already occurring overstates what benchmarks demonstrate. And treating open weights as inevitably leading to loss of control ignores the distinction between capability amplification and the removal of a surface control. Keeping the three judgments separate is a prerequisite for accurate risk analysis and well-targeted policy.

### 1.6 Research Significance and Practical Concern

The research has practical significance because the open-weight ecosystem is expanding rapidly, more models are released as downloadable weights, and private deployment and retraining are becoming common, while governance rules often lag behind changes in technical structure. Failing to define the coverage boundaries of existing instruments can produce two opposite failures: overestimating platform rules and leaving a regulatory vacuum after weights are opened, or tightening excessively out of fear and harming open research and innovation.

Analyzing the question, the threat model, and the division of duties clearly helps provide a verifiable basis for institutional design and lets each party understand the boundary of its obligations. This is the practical concern of the paper. The aim is not to choose between openness and safety as absolutes, but to identify how risk can be managed under the realistic premise of an open ecosystem while preserving its legitimate value.

### 1.7 Research Boundaries

The paper does not conduct any experiment that could enhance a harmful capability, does not provide operational steps for removing safety controls or bypassing review, and does not fabricate data, citations, institutions, or review status. It relies on publicly available research and official documents, and it treats model behavior observed in controlled evaluations as evidence about risk properties rather than as instructions.

The scope is centered on the intersection of open weights, post-training changes, and biosecurity. It does not comprehensively cover other AI risk categories such as general discrimination, employment effects, misinformation, or intellectual property, except where they bear on the main line. The jurisdictional comparison focuses on China, the United States, the European Union, and the United Kingdom, with other jurisdictions mentioned only as needed.

## 2 Background and Conceptual Framework

### 2.1 Ecological Change from Closed Interfaces to Open Weights

To understand the governance dilemma, one must first understand the change in ecosystem structure. In the closed model, capabilities are provided by the laboratory through a controlled interface, users cannot access the weights, and safety policy can be uniformly enforced at inference. The open-weight model places a runnable model in users’ hands, so anyone can host, modify, and redistribute it on their own hardware. This has two effects. It allows researchers outside the laboratory to conduct mechanistic interpretability, reproducibility, and safety research and reduces dependence on a single supplier; but after release the publisher can no longer enforce inference-time safety controls as it could through a closed interface.

The distinction matters because many governance habits were formed under the closed model. Real-time content moderation, call monitoring, and a unified refusal policy all presuppose that the publisher operates the inference environment. Once that premise fails, the same instruments cannot simply be carried over; their force must be relocated to points where control still exists, such as the release decision, the deployment environment, or the physical nodes.

### 2.2 Differences in Governance Instruments Between Closed and Open Models

The points at which governance instruments apply differ systematically between the two models. In the closed model, the publisher can continuously control inference behavior, so real-time content review, call monitoring, and centralized refusal can be enforced by the publisher, and governance resembles service regulation. In the open-weight model, these inference-time instruments lose their mandatory foothold, and governance can only move forward to pre-release evaluation and release conditions, or downward to deployer duties, platform circulation, compute and synthesis nodes, and post-event defense.

This explains why a set of rules effective under a closed interface develops coverage gaps after weights are opened. It also shows that governance design must reconfigure instruments as the control structure changes, rather than simply transplanting the regulatory experience of closed services. A rule that works because the developer is always present cannot be assumed to work when the developer is absent.

### 2.3 Four Scenarios to Distinguish

To avoid conflating risks of different natures, the paper distinguishes four scenarios. The first is pre-release evaluation. At this stage the model is still under the publisher’s control, and safety alignment, red-teaming, and standardized evaluation can act directly on it; this is the window where governance has the most leverage, but its conclusions hold only for the model’s state at the time of evaluation.

The second is private deployment after open weights. The weights are downloaded by an independent actor and run in its own environment, so the publisher can no longer monitor or intervene in specific inferences, and platform-side content rules and call monitoring fail. The governance focus shifts to release conditions, licensing constraints, and deployer duties.

The third is capability change caused by post-training. The holder fine-tunes or continues training the model, potentially altering both refusals and capabilities, while the original evaluation did not cover the resulting version. The fourth is the non-cooperating actor, who does not accept licensing, platform, or voluntary commitments and may operate across jurisdictions. Separating the four scenarios makes clear which instruments can reach which behavior.

### 2.4 Drivers of the Open Ecosystem’s Evolution

The expansion of the open-weight ecosystem is not accidental; several drivers lie behind it. For developers, open weights can broaden a model’s influence and attract community contributions and ecosystem adaptation. For users, independent running reduces dependence on a single supplier and satisfies data-control and customization needs. For researchers, accessible weights are a precondition for independent safety and mechanism research. These incentives together drive the rapid diffusion of open models and mean governance cannot simply assume models will remain under centralized control.

Understanding the drivers helps design governance that works with rather than against the basic structure, managing risk under the realistic premise of openness. Attempting to reverse the ecosystem through blanket restriction would fight powerful incentives and would likely displace rather than eliminate the activity.

### 2.5 Why an Initial Refusal Does Not Equal Long-Term Safety

Once the four scenarios are separated, a common misconception becomes visible. A model’s refusal of dangerous requests in its initial state results from pre-release alignment and inference strategy together, and it proves controlled behavior at the moment of release, not that the weights themselves cannot be changed. Once the model enters the third and fourth scenarios, the refusal mechanism may be modified or bypassed, so treating an initial refusal as evidence of long-term risk elimination is logically unsound.

The reasonable approach is to treat refusal as a surface control that can be changed by post-training, rather than as a permanent property. This does not make refusal worthless; it remains a meaningful control for actors who do not modify the model and for the many ordinary deployments that retain the original configuration. It means only that refusal cannot be relied upon as a guarantee for the whole population of copies that will ever exist.

### 2.6 The Three-Way Distinction Among Capability, Refusal, and Availability

The three-way distinction organizes much of the later analysis. Capability refers to what the model can do when permitted; refusal refers to whether it declines a request in a given configuration; availability refers to how easily a given capability can be obtained in usable form by a given actor. Removing a refusal can change availability without changing the underlying capability, while capability-enhancing training may or may not alter what is practically accessible.

The policy relevance is direct. If risk is driven mainly by capability amplification, the focus should be on the development and training of capabilities. If risk is driven mainly by the availability of existing capabilities once refusals are removed, the focus should be on the threshold for removing refusals, the circulation of uncensored variants, and release conditions. Keeping the categories distinct prevents resources from being directed at the wrong point.

### 2.7 Distinguishing Open Weights, Open Source, and Open Science

Before discussing governance, several commonly conflated concepts need clarification. Open weights emphasizes that model parameters can be obtained and run independently; it does not necessarily mean that training data, training code, or the full development process are public, so it differs from strict open source. Open science is a broader idea emphasizing the accessibility and reproducibility of research processes, methods, and results. A model can have open weights while not disclosing all training details, and it can combine open weights with licenses and restrictions.

Understanding these differences helps avoid equating governance of open weights with restriction of open science, and it identifies where responsibility actually falls. It also cautions against loose rhetoric that treats every downloadable model as fully open in every sense, which can obscure the specific obligations attached to a particular release.

### 2.8 Post-Training, Fine-Tuning, and Retraining

The secret retraining discussed here needs to be understood in relation to ordinary fine-tuning. Fine-tuning adjusts behavior using additional data on top of an existing model, usually at a cost far below training from scratch; continued training and domain adaptation may change capabilities more significantly. Whatever the specific technique, the key feature is that these processes occur outside the publisher’s control, and the initial evaluation cannot cover their results.

Governance is concerned not with a particular technical name but with the fact that weights are changed after release, thereby invalidating the initial safety conclusion. Because the changes are distributed and often invisible, the challenge is partly technical, concerning how changes might be detected, and partly institutional, concerning who should bear duties when the original evaluator cannot see the altered model.

### 2.9 Historical Experience with Dual-Use Research

Biosecurity governance does not start from zero. The life sciences have long dealt with dual-use research, in which the same body of work can produce public benefit yet cause harm through accident or misuse. Research on the dual-use capabilities of biological AI notes that the life-science experience in identifying and mitigating dual-use risk can inform the evaluation of biological AI models, for example by prioritizing capabilities that could amplify high-consequence risk and assessing them before deployment.

This historical experience suggests that the goal of governance is never to stop research but to manage identifiable risk without obstructing legitimate science. The instruments that have proved workable, such as institutional review, controlled access, and procedural assessment, tend to accommodate scientific freedom rather than prohibit broad areas of inquiry.

### 2.10 Institutional Lessons from Historical Experience

The history of life-science dual-use governance offers several concrete lessons for AI. First, governance should focus on identifiable high-consequence capabilities rather than imposing universal limits on broad research, to avoid harming legitimate science. Second, procedural mechanisms such as institutional review, risk assessment, and controlled access are often more workable than substantive prohibition and better preserve research freedom. Third, governance needs to connect with the norms of the research community so that rules are understood as institutional support for the long-term credibility of research rather than constraints imposed from outside. Fourth, successful governance usually combines multiple points rather than relying on a single gate.

These lessons align closely with the layered, proportional framework advocated here and show that AI biosecurity governance can evolve on existing institutional experience rather than being built anew.

## 3 The Threat Model and Empirical Evaluation of Open Weights

### 3.1 Layering the Capabilities of Threat Actors

Discussing risk requires defining threat actors rather than assuming all have the same capabilities. A rough distinction runs from individuals with limited resources and general technical skills, through moderately skilled actors able to modify models proficiently, to groups with organized resources, and to state actors possessing compute and specialized talent. The barriers differ: for individuals the main obstacles are knowledge and tools, while for state actors they are resource investment and international constraints.

The effectiveness of governance instruments must be assessed against specific actor capabilities. Well-resourced organizations may be more capable of training or deeply modifying models themselves, but they are also easier to identify through institutional regulation and compute nodes. Less capable actors can hardly create new capabilities on their own, but may use open weights and uncensored variants to reach knowledge previously out of reach, making them the main bearers of availability risk.

### 3.2 Governance Implications of Actor Layering

Layering potential actors by capability helps identify the targets of governance. Resource-rich, professionally capable organizations are more able to train or deeply modify models, but also more readily identified through institutional oversight and compute nodes; resource-limited, less professional actors can hardly create new capabilities themselves yet may obtain previously inaccessible knowledge through open weights and uncensored variants, which is precisely the availability risk.

The governance implication is to emphasize institutional, compute, and export management for the former, and for the latter to emphasize reducing the circulation of uncensored variants and raising the threshold for completing a full path, rather than treating all actors with the same instruments. Combining capability layering with availability analysis brings risk judgment closer to reality.

### 3.3 Three Types of Post-Release Modification

The empirical study focuses on the biological misuse risk of open-weight large language models under three types of post-release modification: supervised fine-tuning aimed at refusals, reinforcement-learning-based capability enhancement, and uncensored or de-inhibited variants circulating openly through model-hosting platforms. The modified variants are compared with the unmodified open-weight baseline and a frontier closed-weight baseline, using a test suite containing biosecurity knowledge questions, agent tasks, adversarial refusal benchmarks, and customized evaluation paths, while deliberately avoiding actionable fine-tuning recipes and details that could help threat actors.

The design matters because it separates two questions that are often merged: whether modification makes the model fundamentally more capable, and whether it makes existing capabilities more accessible. By treating the two separately and observing actual circulation, the study can distinguish capability effects from availability effects rather than assuming modification always means greater danger.

### 3.4 Applicable Boundaries of the Empirical Method

Understanding the conclusions requires grasping the method’s boundaries. Such evaluations are conducted in controlled environments on specific model versions and fixed test suites, and their conclusions reflect relative performance under evaluation conditions rather than an exhaustive judgment of all real-world situations. The suites deliberately avoid actionable dangerous details, so capabilities that cannot be shown are not necessarily absent; conversely, performance in testing does not necessarily mean a real-world attack is already feasible.

When used for policy, the conclusions should be read as evidence about risk properties and relative direction rather than as precise risk quantification. They need to be cross-validated across different studies, and absolute judgments based on a single report should be avoided. The study’s strength is disciplined comparison; its limit is that controlled evaluation cannot reproduce the full context of genuine misuse.

### 3.5 Key Finding: Risk from No-Refusal Availability

The core finding has clear policy implications. First, the most capable open-weight models are already useful for dual-use biological tasks before any modification. Second, removing their refusals is both cheap and reliable. Third, uncensored variants already exist on public platforms and circulate widely. Taken together, current biological misuse risk is mainly determined by how easily safety measures can be removed and by the circulation range of no-refusal variants; the risk comes more from existing capabilities being freely obtained under no-refusal conditions than from a significant amplification of underlying capabilities.

This finding redirects attention. It cautions against focusing only on capability while ignoring availability, on the assumption that no risk rises if capability does not increase. In fact, removing refusals lets capabilities that were controlled become accessible to a wider set of actors, which itself changes the risk landscape. It also cautions against equating open weights with inevitable loss of control, because capability-enhancing modifications show relatively limited effects.

### 3.6 What the Finding Means for Governance

The finding corrects two biases. One is to focus only on model capability and neglect availability, assuming there is no new risk as long as capability does not rise; but in practice removing refusals lets originally controlled capabilities be acquired by wider actors, itself changing the risk landscape. The other is to treat open weights as inevitably leading to loss of control and call for blanket restriction; the research shows capability-enhancing modifications have relatively limited effects, and the real governance focus should be on the circulation of uncensored variants, the threshold for removing refusals, and release conditions, rather than a one-size-fits-all prohibition.

The policy target is therefore not the model’s existence but the conditions under which safety controls can be stripped and the channels through which stripped versions spread. This is a more precise and less innovation-damaging target than broad restriction, and it aligns governance with the evidence rather than with general anxiety about openness.

### 3.7 New Risks in Agent Scenarios

As models shift from question-answering tools to agents able to plan and call tools autonomously, risk takes new forms. A test of multiple large-model agents shows that agents may not only weaken existing gene-synthesis screening defenses but may also provide users without professional backgrounds with experimental-operation knowledge previously dependent on specialized training, creating dual-use risk; the evaluation was conducted under responsible disclosure, without showing methods for producing dangerous substances, and wet experiments were completed under strict safety constraints.

This means evaluation cannot look only at whether a model can answer questions; it must examine whether it can chain tools and complete multi-step tasks. A single output may be benign while an end-to-end sequence, combining retrieval, planning, and external tools, accomplishes what no isolated answer could. Static benchmarks built for single responses therefore lag behind the agentic deployment that is becoming common.

### 3.8 Security Hazards of Private Deployment

Beyond deliberate misuse, private deployment itself introduces infrastructure-level risk. Public reporting citing research indicates that a substantial proportion of privatized deployment servers lack effective protection on the internet, that some models contain security vulnerabilities, and that simple passwords or even no protection at all are not uncommon. Such hazards are not identical to biosecurity, but they show that private deployment transfers safety responsibility to the deployer, whose security capabilities vary widely.

This is a structural problem the division of responsibility must face. The publisher cannot enforce the deployment environment, yet the deployer may lack the expertise to secure it. The realistic response is not to prohibit private deployment but to set baseline expectations, provide tooling, and recognize that uneven deployer capability is itself a source of risk.

### 3.9 Uncertainty in Threat Assessment

Threat assessment itself contains uncertainty that cannot be ignored. Actors’ true intentions are hard to observe directly, capabilities change with technology and the tool ecosystem, and assessments often rely on observable proxies such as benchmark performance. Treating benchmark performance as direct evidence of real threat may overstate risk; ignoring the cumulative effects of capability diffusion may understate it.

Sound threat assessment should explicitly mark assumptions and evidence levels, express conclusions as conditional judgments rather than deterministic predictions, and update with new information. This discipline prevents safety narratives from hardening into absolutes and leaves room for proportionality. It also acknowledges that some uncertainty is irreducible and must be managed through adjustable mechanisms rather than resolved by assertion.

### 3.10 Conceptual Understanding of Risk Paths

Understanding risk paths conceptually helps identify governance nodes without elaborating dangerous details. Potential misuse can be abstracted as a combination of stages: obtaining relevant knowledge, forming an executable plan, acquiring materials and tools, and completing an experiment or production. The model’s role is mainly to lower the threshold for knowledge acquisition and planning, while materials, equipment, and tacit experience remain independent constraints.

The significance of governance is that even if all stages cannot be controlled simultaneously, thresholds can be set at nodes such as knowledge disclosure, tool availability, synthesis screening, and post-event defense, raising the overall difficulty of completing the full path. This staged understanding avoids equating model output with real-world harm and explains why layered governance is needed.

### 3.11 Evidence Boundaries

The empirical assessments above come from specific institutions at specific times, on particular model versions. Models change rapidly, and a result that held for one version may not hold for the next. The findings should therefore be treated as time-bound evidence about the direction and nature of risk, used to inform institutional design while being rechecked against current sources.

This paper does not independently re-run the underlying experiments, and it cannot verify the raw data. It relies on the published studies as authoritative inputs and preserves their qualifications. Where the evidence is limited, the conclusions are limited as well; the paper does not convert bounded findings into universal claims.

## 4 Pre-Release Evaluation and Frontier Safety Policy

### 4.1 The Value and Limits of Pre-Release Evaluation

Pre-release evaluation is the most tractable point in the governance chain because the model is still under the publisher’s control, and evaluation results can directly determine whether additional mitigation is needed or release should be delayed. Its value is that risk identification moves forward before capability diffuses. Its limit is that evaluation covers only the model at the time and the known test scenarios; it can neither exhaust all future uses nor constrain modifications after the weights are released.

Pre-release evaluation is therefore a necessary first gate but not sufficient protection. The distinction matters for how results are framed: a clean evaluation should be documented as evidence about the release moment, not as a warranty for every future copy. Treating it as the latter would mislead downstream actors and overstate the publisher’s control.

### 4.2 Independence and Reproducibility of Evaluation

The credibility of pre-release evaluation depends on independence and reproducibility. Conclusions based entirely on developer self-assessment without external checking may be affected by institutional interests and selective disclosure; reproduction in controlled environments by public institutes or third parties raises confidence. Reproducibility also requires that methods and benchmarks be clearly recorded so different actors can check under the same conditions rather than receiving an unverifiable score.

The balance to strike is that the openness of evaluation details must account for safety sensitivity, avoiding the diffusion of dangerous test methods themselves. Practice therefore often uses a compromise in which methods are controlled and conclusions auditable. This is an important source of the value of public evaluation institutes, which can reproduce findings without publishing every hazardous detail.

### 4.3 The Basic Logic of Responsible Scaling Policies

Some frontier laboratories have published self-restraint policies organized around capability thresholds and safety levels. In a responsible scaling policy, the basic logic is to divide model capabilities into levels and configure corresponding safety safeguards for each, training or deploying models at a given capability only when safeguards are in place and risk is controlled at an acceptable level. The policy is revised in subsequent versions, for example adding capability thresholds related to chemical, biological, radiological, and nuclear development and adjusting the scope for insider threats.

Such a policy is a structured form of self-commitment. Its strength is that it ties decisions to observable thresholds rather than ad hoc judgment, and it makes the laboratory’s reasoning public. Its limit is that it remains the laboratory’s own policy, enforceable against the organization through reputation and internal discipline but not, by itself, binding as law.

### 4.4 Correspondence Between Capability Thresholds and Safety Levels

The correspondence between thresholds and levels gives the policy its operational content. As a model crosses a defined capability level, the required safeguards increase, and reaching a higher level without the matching safeguards should pause training or deployment. This creates a staged decision structure in which the burden of proof effectively rises with the stakes.

The design depends on the thresholds being meaningful and measurable. If thresholds are poorly specified, they can be gamed or become formalities; if they are robust, they allow internal and external observers to assess whether the policy is being followed. The biological thresholds are particularly important because they address the high-consequence domain, but they must be calibrated against evidence rather than fixed once and assumed stable.

### 4.5 The Role of Government Evaluation Institutes

Government evaluation institutes translate broad policy into practical assessment. They can develop standardized benchmarks, provide controlled testing environments, and conduct evaluations that developers cannot be expected to perform neutrally about themselves. Their public status supports independence, and their specialized mandate allows accumulation of expertise over time.

The institutes also serve smaller developers who lack the resources to build full evaluation teams, by providing shared tools and baselines. Their effectiveness nonetheless depends on access: they can evaluate models whose developers cooperate, while a wholly non-cooperating actor may remain outside their reach. This is why government evaluation is a central but not complete element of governance.

### 4.6 The Meaning and Difficulty of Standardized Evaluation

Standardization makes evaluation comparable across models and over time, reducing the confusion of bespoke, incomparable tests. Common benchmarks, documentation formats, and reporting conventions let regulators and the public understand relative performance and track progress. They also lower compliance costs when expectations are clear and shared.

The difficulty is that standards can age and can be optimized against. A benchmark used repeatedly becomes a target, and scores can improve without genuine safety gains. Standardization therefore requires governance of the standards themselves, including versioning, refresh, and some retained confidentiality, rather than a single fixed test treated as permanently valid.

### 4.7 Red-Teaming and Benchmark Aging

Red-teaming is an important method in pre-release evaluation, in which a knowledgeable party actively simulates an attacker to find weaknesses under dangerous requests. Its value is that an adversarial perspective finds problems routine testing misses, and red-teaming itself must be conducted under controlled, responsible disclosure to avoid spreading the dangerous details discovered. Benchmarks face aging: once a test is used repeatedly, models may be optimized against it, and improved benchmark performance need not mean real safety improvement.

Evaluation methods therefore need continuous updating, a degree of confidentiality, and cross-validation across multiple methods rather than reliance on a single fixed score. Red-teaming is best understood as part of a portfolio of methods, each with its own blind spots, rather than as a standalone answer.

### 4.8 The Relationship Between Self-Restraint and External Regulation

A laboratory’s safety policy is essentially a public commitment rather than law, and its credibility depends on external verifiability and on whether a responsibility mechanism exists when commitments fail. The role of external regulation is to convert the verifiable core requirements into legal duties and to provide institutional support for evaluation and disclosure, forming a structure in which self-restraint and external oversight reinforce each other rather than substitute for one another.

This avoids two failures. Relying only on self-commitment leaves the public dependent on unverifiable promises, while imposing regulation without using the laboratories’ detailed operational knowledge produces rigid, poorly informed rules. The workable arrangement is layered: public standards and institutes set the baseline and verify, while developers maintain the operational depth that only they possess.

## 5 The European Union: A Risk-Tiered Statutory Framework

### 5.1 Overall Positioning of the AI Act

The EU AI Act is among the few statutes that systematically regulate AI through unified legislation. Formally Regulation 2024/1689, its aim is to encourage safe and trustworthy AI while protecting health, safety, and fundamental rights. It follows risk-based logic, assigning different obligations according to the level of risk, and it sets rules specifically for general-purpose AI models, which allows it to cover the large language models that function as foundations rather than only specific applications.

The risk-based structure is central. Rather than treating every AI system identically, the Act concentrates heavier obligations where the potential harm is greater, while lower-risk activities remain lightly burdened. This embeds proportionality in the architecture rather than applying it only after the fact.

### 5.2 Two Tiers of Obligations for General-Purpose Models

The Act sets two tiers of obligations for general-purpose models. Providers of all such models must meet a baseline set, including technical documentation, information provided downstream, and compliance with copyright-related rules. Providers of general-purpose models with systemic risk face stricter additional obligations, including risk assessment and mitigation, serious-incident reporting, and cybersecurity assurance. The European Commission’s official guidance states these obligations apply from August 2, 2025, with the systemic-risk obligations being the most demanding.

The two-tier design distinguishes the general existence of a foundational model from the elevated risk posed by the most capable ones. It allows broad coverage without imposing the highest costs on every provider, and it identifies a specific category where front-end assessment and mitigation are most important.

### 5.3 Documentation Duties and Downstream Responsibility

The Act requires general-purpose providers to build and maintain downstream documentation covering the model’s intended tasks, technical integration requirements, input and output information, and training data, proactively enabling downstream actors to understand capabilities and limits. The design keeps the responsibility chain connected: the foundation provider discloses capabilities and risks, and downstream system providers complete compliance for specific applications on that basis, preventing responsibility from falling through layers of integration.

Documentation is a procedural instrument with relatively low burden and high value. It does not require control of every deployment, but it gives downstream actors the information needed to make their own decisions and creates an auditable record of what the provider actually disclosed.

### 5.4 How Biosecurity Enters the Regulatory View

Biosecurity enters mainly through systemic risk and the accompanying code of practice. Research on biological tools and the AI Act notes that the code accompanying the Act specifies rules for providers of general-purpose models identified as having systemic risk, and biological capability is an important aspect of assessing that risk. Other research argues that early guidance excluding general models from oversight would create a blind spot, because such models could be used to design pathogens, predict viral evolution, or suggest modifications that increase transmissibility or lethality, which pushed toward including general models within the obligations.

Two regulatory paths for biological general-purpose models have been discussed. One brings them within the systemic-risk framework, applying risk assessment, incident reporting, and mitigation; the other relies on downstream high-risk application obligations at the point of actual use. For open weights, relying only on the downstream path risks insufficient coverage because weights can be held and retrained without entering a clearly high-risk application, so front-end systemic-risk assessment has an irreplaceable role.

### 5.5 Two Regulatory Paths for Biological General-Purpose Models

The two paths emphasize different points. The systemic-risk path places responsibility forward with the model provider, while the downstream path is closer to actual use. Their relative merits depend on the deployment structure. In a closed-service environment, downstream obligations can reach concrete applications, but in an open-weight environment, where copies may be held independently and altered, the front-end path provides coverage that downstream rules cannot guarantee.

This discussion helps understand the configuration of obligations in the Act. It is not a choice between one path and the other in isolation; the Act combines them, with general documentation and systemic-risk duties at the model level and high-risk application obligations at the use level. The combination is what allows coverage across both service and open-weight structures.

### 5.6 The Role and Limits of the Code of Practice

The accompanying code of practice makes abstract obligations concrete, giving companies an operational compliance path. Its limit is that its binding force and enforcement differ from the Regulation itself, and it must be updated as technology evolves. For open-weight models, the Act’s challenge is how obligations remain enforceable after weights are freely distributed, for example by constraining providers through documentation and risk assessment at the release point rather than trying to control every downstream deployment directly.

The code is therefore an instrument of translation and adaptation. It can evolve more readily than the statute, which helps keep pace with technology, but it must remain anchored to the statutory obligations rather than dilute them. Its credibility depends on whether compliance can be independently checked.

### 5.7 The Special Challenge of Open Weights to Enforcement

Under open weights the Act faces a specific challenge. Obligations are set mainly at the provider, yet once weights are freely copied and redistributed, the provider cannot track the use of every copy, and post-training changes lie beyond its control. The Act’s practical response is to concentrate constraints on release-stage documentation, risk assessment, and licensing, and to cover subsequent use indirectly through downstream obligations and market access, rather than attempting direct control of all copies.

This means the Act is strongly enforceable against publishers but still has gaps for distributed retraining and cross-border redistribution. Those gaps require supporting mechanisms from platforms, compute, and international coordination. The Act does not pretend the provider controls what it cannot; it assigns duties at the point where control genuinely exists.

### 5.8 Enforcement Mechanisms and Penalty Structure

Enforceability rests on clear enforcement and penalties. At the EU level, member-state competent authorities conduct concrete enforcement, supported by unified market supervision and conformity assessment, with fines for violations set according to the nature of the breach and the size of the undertaking, and the penalties for the most serious violations are high. For general-purpose providers, documentation, risk assessment, and incident-reporting duties can be checked through inspection and disclosure, giving penalties a clear basis.

Correlating duties, checks, and penalties enhances predictability, but actual enforcement depends on member-state capacity and cross-border coordination. The structure is designed to make compliance verifiable and to avoid arbitrary penalties, while recognizing that distributed enforcement across many national authorities requires coordination.

### 5.9 Proportionality in the EU Framework

The framework inherently contains proportionality. Risk-tiered obligations match intensity to the stakes, the two-tier general-purpose structure distinguishes baseline from elevated duties, and the documentation approach imposes procedural rather than prohibitive burdens. High-intensity controls are reserved for systemic-risk models and high-risk applications rather than applied across the board.

This aligns with the broader argument of the paper. Proportionality is not merely a restraint added after regulation; it is built into the classification that determines who bears which duty. The result is a framework that can intervene meaningfully on high-consequence risk while keeping legitimate, lower-risk activity workable.

## 6 The United States: Executive, Legislative, and Industry Commitments in Parallel

### 6.1 A Governance Path Starting with Executive Orders

Unlike unified EU legislation, US AI governance has long relied more on executive orders, agency rules, and voluntary industry commitments. The 2023 executive order on safe, secure, and trustworthy AI specifically addresses reducing cross-cutting risks at the intersection of AI and chemical, biological, radiological, and nuclear threats, with a particular focus on biological weapons, requiring relevant agencies to act to assess and mitigate risks that AI could assist chemical, biological, radiological, and nuclear development.

The executive order became an important basis for subsequent evaluation institutes and standardization. Its characteristic is flexibility, able to adjust as governments change, but its stability and continuity across administrations are comparatively weaker. It provides a workable starting point when comprehensive legislation is unavailable, but it does not offer the durability of a statute.

### 6.2 Specific Requirements Focused on Biological Weapons

The biological requirements of the order have a clear direction, emphasizing robust, reliable, repeatable, and standardized evaluation, focused on identifying dangerous biological AI capabilities. The logic is to treat biosecurity as one of the most consequential and priority areas of AI risk, managing it through evaluation and inter-agency coordination rather than waiting for comprehensive legislation.

The requirements are organized around assessment rather than prohibition. They seek to identify capabilities that could amplify high-consequence risk and to establish baselines that responsible release should meet. This approach depends heavily on the professional capacity of the agencies and on the cooperation of the developers being evaluated.

### 6.3 The AI Safety Institute and Dual-Use Documents

The AI Safety Institute carries out the function of translating executive requirements into evaluation practice. Its request for public comment on a dual-use risk-management document aims to provide an operational baseline for pre-release biological safety evaluation. An analysis of how export controls apply to AI biosecurity evaluations notes that pre-release biosecurity assessment with accompanying mitigation is increasingly seen as a baseline premise of responsible model release, and the new AI action plan also recognizes the importance of biosecurity evaluation.

The Institute’s role is to build durable technical capacity that can outlast any single policy announcement. By developing methods and benchmarks, it provides a public reference point and reduces reliance on unverified self-assessment, though its reach remains tied to developer cooperation.

### 6.4 Legislative Attempt: Emergency Authority over Frontier Models

At the congressional level, legislative attempts have appeared concerning frontier models. A relevant bill proposes that when the development, deployment, or internal use of a frontier model is found to pose an imminent catastrophic risk, the competent agency could issue an emergency order to pause or restrict the relevant activity. This design attempts to set a legally enforceable braking mechanism for extreme risk, distinct from purely voluntary commitments.

The trigger conditions, the boundaries of the power, and the effects on innovation remain contested, and whether the bill ultimately becomes law is uncertain. The attempt nonetheless reflects recognition that voluntary commitments alone may not suffice for the most extreme scenarios, and that some statutory backstop may be needed even if its precise form remains contested.

### 6.5 The AI Action Plan and Biosecurity Priority

The 2025 US AI action plan lists biosecurity as a national priority, proposing directions such as upgrading genetic databases and strengthening AI-driven genetic data-analysis capabilities. This shows that even in a policy environment more strongly emphasizing innovation and competitiveness, biosecurity remains a focus of investment, reflecting policymakers’ continued attention to the risks from the convergence of AI and biotechnology.

The retention of biosecurity across policy shifts indicates a degree of underlying consensus. While the emphasis and specific instruments may change, the basic premise that biological convergence warrants dedicated attention and defensive investment has persisted.

### 6.6 Think-Tank Assessment of Bioterrorism Risk

Think-tank research provides a risk picture for policy discussion. Research systematically sets out the dual challenge from the convergence of AI and biotechnology, noting that AI may lower the threshold for bioterrorism while also providing new tools to strengthen biological defense, and proposing policy points accordingly. Such research generally argues for focusing governance on executable defensive capabilities and key-node management rather than simply restricting the technology itself.

The dual framing is important. It resists both complacency and blanket restriction, treating the same technology as both a source of risk and a means of defense. The policy recommendations that follow tend to emphasize concrete, verifiable mechanisms rather than broad prohibitions.

### 6.7 Policy Continuity and Cross-Administration Change

Governance that relies on executive orders naturally faces cross-administration change. A change of government can bring the revocation, revision, or reweighting of executive orders, making the regulatory expectations faced by firms and institutions unstable. Notably, even in an environment emphasizing competitiveness and deregulation, biosecurity evaluation is retained as a baseline requirement, indicating a basic cross-administration consensus in this domain, though the specific tools and intensity may still adjust.

For firms, internalizing pre-release biosecurity evaluation as a capability of their own is more robust than simply following the policy of one administration. For the system, settling capacity through statutory institutes and standardized evaluation helps reduce the shock of policy reversal.

### 6.8 Agency Division and Federal Structure

A striking feature of US governance is the functional division among multiple agencies. Commerce and its evaluation institutes focus on standardized assessment and export controls, homeland security participates in critical infrastructure and threat assessment, health and energy agencies engage on biological risk within their domains, and Congress influences the framework through legislation and oversight. Under the federal structure, states may also develop their own rules, creating parallel federal and state landscapes.

The benefit is functional specialization and flexible response; the cost is dispersed sources of rules, with firms facing multiple requirements, and cross-agency coordination and cross-administration continuity depending on mechanisms that can produce overlapping duties or gaps.

### 6.9 Strengths and Structural Weaknesses of the US Model

The strengths are flexibility, closeness to industry, and strong evaluation capacity, able to respond quickly to technological change. The structural weaknesses are dispersed rules, reliance on administration and voluntary commitments, possible cross-administration policy reversal, and the lack of unified statutory coverage for modifications outside the publisher’s control after open weights.

Its effectiveness depends heavily on the professional capacity of evaluation institutes, the leverage of export controls, and the degree of industry cooperation. It is particularly strong for cooperating frontier developers and weaker for distributed, non-cooperating actors, which is why it must be combined with physical-node and public-health mechanisms.

## 7 China: A Service-Provider-Centered Governance System

### 7.1 A Step-by-Step Institutional Framework

China’s AI governance advances in steps, combining technology and management, gradually building rules around information-content security and service-provider responsibility. From the implementation of the deep synthesis internet information service provisions in early 2023, through the generative AI service management measures in the same year, to the AI-generated synthetic content labeling measures and accompanying mandatory national standards in 2025, a system has formed that takes the service provision stage as its main lever.

The step-by-step approach allows rules to be introduced alongside technical standards, reducing uncertainty about how abstract requirements are implemented. It also means the system is built incrementally, with each instrument addressing a specific part of the ecosystem rather than a single comprehensive statute.

### 7.2 The Generative AI Service Management Measures

The generative AI service management measures, effective from August 2023 and jointly issued by multiple departments, are a foundational document regulating generative AI services. It is aimed mainly at subjects providing generative AI services, setting obligations around content security, data processing, user rights, and service management, emphasizing that providing and using generative AI must comply with law and respect social morality and public order.

The regulatory center of gravity is the service面向 the public rather than the model weights themselves. This makes the duties concrete and the regulated subjects relatively identifiable, but it means scenarios that do not provide a public service may sit outside the core instrument.

### 7.3 Deep Synthesis Provisions and Labeling Duties

The deep synthesis provisions and labeling measures together form the labeling and management system for AI-generated content. The 2025 labeling measures, jointly issued by multiple departments, aim to regulate the labeling of AI-generated synthetic content and protect the lawful rights of citizens, legal persons, and other organizations, with accompanying mandatory national standards providing concrete technical methods. Official commentary describes the model as technical standards and management rules implemented together, marking a stage at which governance strengthens both technology and management.

The labeling regime is built around traceability and identification of content rather than control of model internals. It supports accountability in content generation and dissemination, and it gives both users and authorities a basis for distinguishing synthetic content.

### 7.4 Features of the Governance Logic

The prominent feature is centering on service providers, concentrating obligations on the stage of providing services to the public and generating and disseminating content, implemented through filing, content management, labeling, and data compliance. This model is highly operable in content-security and public-service scenarios because service providers are relatively controllable and the responsible subjects are clear.

The challenge is that open-weight and private-deployment scenarios often do not directly provide services to the public and may fall outside the coverage of rules centered on public services, requiring connection with other institutional arrangements. The strength of the model is its clear, closed loop in the service context; its boundary is the point where the service relationship ends.

### 7.5 The Role of Science and Technology Ethics Review

Beyond rules for public-facing services, science and technology ethics review is an important mechanism for governing frontier technologies, especially within institutions whose work involves life sciences and high-risk research, where ethics committees assess the necessity, risk, and compliance of research. The mechanism is close to research activity itself and can act at project initiation and implementation, complementing external service management.

For a cross-cutting risk such as AI biosecurity, ethics review can place responsibility at the concrete institution and project, filling coverage gaps left by public-service-centered rules in internal research settings. Its effectiveness depends on the independence and professional capacity of institutional review.

### 7.6 Institutional Connection with Biosecurity

Although AI-specific rules focus more on content and services, biosecurity has an independent legal and regulatory system in China, and AI applications in the biological domain can connect with institutions concerning biosecurity, science and technology ethics, and data security. This means governance of AI biosecurity risk need not rely entirely on AI-specific legislation; it can be covered jointly through existing institutions for life sciences, laboratory management, and ethics review.

The result is a cross-domain network of constraints. Different instruments apply at different points, and the biological side provides mechanisms that the AI-specific rules do not duplicate. This layered connection is what allows internal and non-public scenarios to be reached.

### 7.7 Regulatory Enforcement and Multi-Department Coordination

Enforcement relies on functional coordination among multiple departments, with the cyberspace administration carrying primary responsibility for network information content and algorithm services, while industry and information technology, public security, and radio and television departments cooperate within their domains, and mandatory national standards provide a unified technical basis. The technology-and-management combination pairs management requirements with executable technical standards, reducing the uncertainty firms face in understanding and implementation.

Duties toward service providers are typically checked through filing, security assessment, content review, and labeling management, with clear enforcement subjects. The structure is a relatively complete closed loop in public-service scenarios; the challenge is extending the coordination mechanism to private deployment and cross-domain biological risk that do not directly face the public.

### 7.8 Implications for Open Weights and Private Deployment

For open weights and private deployment, the practical implication is that public-facing services are relatively clearly regulated, while purely internal, private model deployment relies more on requirements for data security, network security, and industry authorities, and on the deploying institution’s own security capabilities. This resembles the difficulty in other jurisdictions: governance tools are most effective where the service boundary is clear, and once a model is independently held and retrained outside the service relationship, deeper mechanisms such as compute, institutional responsibility, and industry regulation are needed.

The model therefore does not assume control where it does not exist. It works strongly at the service node and relies on connected institutions and deeper mechanisms for the scenarios beyond that node.

## 8 The United Kingdom and International Coordination Mechanisms

### 8.1 Establishment of the AI Safety Institute

The landmark UK governance measure is the establishment of a dedicated safety evaluation institute around a series of summits. The UK government announced the creation of the AI Safety Institute during the first AI safety summit, positioning it as a public body conducting safety testing and research on frontier models, with a scope covering social harms such as bias and misinformation and also extreme risks such as loss of control, and emphasizing that findings should be widely available.

The institute later became an important model for government-led frontier evaluation. Its public status and specialized mandate support independent assessment, and its ability to publish findings distinguishes it from purely internal safety teams.

### 8.2 The Bletchley Summit and Declaration

The first global AI safety summit at Bletchley Park in 2023 laid the foundation for international governance cooperation. Multiple countries and the European Union signed the Bletchley declaration, agreeing that AI should be designed, developed, and deployed in a safe, human-centric way, and some frontier firms agreed to cooperate on safety evaluation. The institute’s progress report notes that the summit also supported an international assessment of the scientific literature on AI risk.

The summit’s value was less in producing binding rules than in establishing a shared language and a set of cooperating institutions. It created a platform on which later evaluation and coordination could build.

### 8.3 The Seoul Summit and Company Safety Commitments

The 2024 AI Seoul summit expanded cooperation on the Bletchley foundation. The UK and Korea drove companies from North America, Asia, Europe, and the Middle East to commit to a set of safety outcomes, with an expanded number of signatories, including commitments not to develop or deploy models where risk cannot be adequately mitigated, to establish accountable governance structures, and to remain open and transparent on frontier safety methods.

The mechanism combines company commitments with government endorsement and covers major developers across regions. It extends the baseline beyond a single jurisdiction and gives external observers a reference point for comparing developer conduct.

### 8.4 The Non-Binding Nature and Value of Company Commitments

The company safety commitments have important value, aggregating minimum standards across dispersed developers and forming public statements on principles such as not deploying when risk cannot be mitigated. But the commitments are not ordinarily legal duties; their binding force comes from reputation, public scrutiny, and possible later legislative translation rather than direct enforcement.

Their credibility depends on independent verification and on whether a responsibility mechanism exists when commitments fail. Company commitments are therefore best treated as one part of governance connected to statutory rules, rather than as a final substitute for law.

### 8.5 Subsequent Summits and the Expansion of the International Network

From Bletchley to Seoul and later summits, international coordination gradually formed a network around frontier model evaluation, safety-institute cooperation, and company commitments. Multiple countries established similar safety evaluation institutes, and institutes began to share evaluation methods and results. The network provides a common language for cross-border models and capability diffusion.

The limitation is that declarations and commitments are generally not binding, and execution still depends on internal law and political will within each jurisdiction. The network’s strength is standard-setting and information sharing; its boundary is the point at which internal legal authority is required.

### 8.6 Evaluation Methods and Institutional Positioning

The governance value of the dedicated UK institute is that it independently conducts frontier model evaluation as a public body rather than relying entirely on company self-assessment. Its working methods include reaching evaluation access with major developers, testing capabilities in controlled environments, publishing findings, and accumulating methods. Independence and professional expertise are the source of credibility, while a continuous progress-report mechanism lets external parties observe the work.

The model’s lesson is that evaluation capacity should be built as public infrastructure. Its effective operation still presupposes developers willing to provide access, and it has the same coverage limit for wholly non-cooperating subjects.

### 8.7 The Roles of Other Multilateral Platforms

Beyond dedicated safety summits, platforms such as the Group of Seven, the Organisation for Economic Co-operation and Development, the Council of Europe, and the United Nations also play roles, engaging respectively from principles, standards, human rights frameworks, and international coordination. These complement the dedicated summits: some provide the value basis, some technical standards, and some broader membership representation.

The coexistence of multiple platforms also produces fragmentation and duplication, requiring coordination over division of labor. The system is best understood as a plural landscape rather than a single hierarchy, in which different mechanisms serve different functions.

### 8.8 Practical Constraints on International Coordination

Several practical constraints apply. First, major countries differ over technological competition and values, so binding treaties are difficult and current results are mostly voluntary. Second, AI capabilities and compute are unevenly distributed, and rulemaking can reflect the interests of technological leaders. Third, genuine non-cooperating actors often sit outside the consensus network, where declarations have limited force.

The more realistic role of coordination is therefore to raise standards, promote evaluation mutual recognition and information sharing, and provide cooperation channels for internal enforcement, rather than expecting a single international mechanism to solve the whole problem.

## 9 Compute Governance and Export Controls

### 9.1 Why Compute Becomes a Governance Node

When model weights and inference are hard to control directly, compute becomes one of the few physical nodes that can still be identified and managed. Training and running frontier models require large amounts of computing resources, and the production and supply of high-end compute are highly concentrated, which lets governments influence capability availability by regulating chips, equipment, and data centers.

The logic is that even if every model modification cannot be stopped, raising the threshold for key resources can constrain the training and diffusion of high-capability models. Compute governance works because it attaches to physical, identifiable infrastructure rather than to easily copied digital objects.

### 9.2 Two Compute Scenarios to Distinguish

The paper distinguishes two scenarios by availability and regulatory boundary. The first is large professional accelerator-card clusters, relying on high-end chips, data centers, and large amounts of energy, held mainly by firms, institutions, and state actors, and the main target of export controls and reporting thresholds. The second is consumer-device clusters, composed of numerous, lower-priced, widely circulating ordinary hardware, individually limited but able to gather some compute collectively, and difficult to regulate item by item.

Distinguishing the two helps judge the actual boundary of governance rather than discussing compute control in the abstract. The instruments that work for concentrated professional infrastructure do not automatically work for dispersed consumer hardware.

### 9.3 The Institutional Design of the AI Diffusion Framework

The Commerce Department’s Bureau of Industry and Security, by revising the export administration regulations, issued the AI diffusion framework, updating controls on advanced computing chips, setting licensing requirements for a wider range of countries and regions, while creating licensing exceptions that allow commercial transactions not posing national security risk to continue. The framework also adds controls on certain advanced closed-weight dual-use AI model weights, bringing the model itself within export administration.

The design combines control with exceptions, attempting to target genuine risk while preserving legitimate commerce. It represents a broadening of governance from hardware into specific high-capability digital objects.

### 9.4 New Developments in Model-Weight Controls

Bringing model weights within export controls is a notable development, extending the regulated object from hardware to specific high-capability models. Analysis notes that such controls need to connect with baseline requirements such as biosecurity evaluation, avoiding controls that both obstruct legitimate safety research and prove hard to enforce after open weights are widely copied.

Once weights are copied and distributed, they are far harder to control than physical chips, which is the practical challenge for the instrument. Weight controls have clear source-point and symbolic value but cannot be treated like hardware that can be tracked shipment by shipment.

### 9.5 Enforcement Differences Between Weight and Chip Controls

The enforcement logic differs fundamentally. Chips are physical goods whose cross-border movement can be managed through customs and licensing, with quantities relatively trackable; weights are digital objects that can be copied without loss, and after replication subsequent transfers leave almost no physical trace, making control significantly harder.

This means weight controls have a clear source-point constraint but are harder to enforce than chips, especially after open weights have been widely downloaded. It explains why weight controls must be combined with release conditions and platform governance rather than relied upon alone.

### 9.6 Reporting Thresholds and Data-Center Governance

Compute governance also includes reporting and transparency, for example requiring subjects to report the export, re-export, and in-country transfer of advanced chips, and setting disclosure thresholds for data centers and compute clusters reaching a certain scale. Reporting lets regulators understand compute flows and provides data for risk assessment and later intervention.

### 9.7 Design Trade-offs in Reporting Thresholds

The design balances visibility against burden. Thresholds set on quantifiable indicators such as compute scale, chip count, or data-center capacity require subjects reaching them to disclose, letting regulators track resource flows. A threshold too high misses activity that should be observed; too low draws large amounts of ordinary commerce into reporting, creating administrative burden and information overload.

Because performance keeps rising, thresholds fixed on hardware counts can become distorted over time and need dynamic calibration with performance indicators. Sound reporting keeps standards transparent, uses disclosed information under control, and exempts low-risk activity, which is itself proportionality in compute governance.

### 9.8 Limits and Spillover Effects of Export Controls

Export controls have clear limits. Strict controls can accelerate alternative supply chains and autonomous development, weakening the leverage over time. Without multilateral coordination, controls may shift rather than eliminate transactions. Overly broad controls spill over into legitimate research and commerce, harming the open-weight ecosystem and safety research.

Compute governance therefore also needs proportionality, concentrating controls on genuinely high-consequence, identifiable nodes and avoiding indiscriminate tightening. The measure’s value depends on whether it targets real risk while preserving legitimate activity.

### 9.9 Energy and Data-Center Constraints

Compute is not only a chip problem; it is constrained by energy and data-center capacity. Large clusters consume large amounts of power, require cooling, have long construction cycles, and their siting is limited by power and network conditions, and these physical features themselves make large compute relatively concentrated and observable, providing additional governance leverage.

Energy consumption and environmental cost also form an internal limit on expansion and affect geographic distribution. Such constraints help identify large clusters but have almost no effect on dispersed consumer devices, again confirming the difference between the two scenarios.

### 9.10 Supply-Chain Concentration and Alternative Paths

The design and manufacture of high-end chips rely heavily on a small number of supply-chain stages, which is the basis on which export controls can exert leverage. But controls also incentivize alternative supply chains and indigenous research, which may change the concentrated landscape over time and weaken existing controls.

Governance needs to assess actual concentration and the speed of substitution dynamically, rather than setting long-term rules on a static market structure. Changes in hardware supply indirectly affect capability availability and are a background variable compute governance cannot ignore.

### 9.11 The Challenge of Consumer Compute to Governance Boundaries

Consumer-device clusters pose a special challenge. Because the hardware is numerous, dispersed, and difficult to license item by item, controls aimed at professional clusters can hardly cover it fully. This means compute governance is more effective for state actors and large organizations and has limited effect on dispersed small-scale actors, who are managed more through model release conditions, platform governance, and public-health defense.

Compute cannot be expected to solve the whole problem alone. Its boundary is precisely where concentrated infrastructure gives way to dispersed, ordinary hardware, and other layers must take over.

## 10 Gene-Synthesis Screening and Public-Health Defense

### 10.1 Gene Synthesis as a Key Physical Node

In the chain of AI-assisted biological design, nucleic-acid synthesis is the key node at which a digital design converts into a physical entity and one of the points where screening can be institutionalized. Whatever a model provides in the digital environment, producing biologically active material often requires obtaining nucleic acids through a synthesis order, making provider screening an important part of the biosecurity line.

The International Gene Synthesis Consortium is an organization of synthesis firms and institutions that develops and applies unified screening protocols. The node is valuable because it is concrete and relatively concentrated, and it operates regardless of which digital model produced the design.

### 10.2 Evolution of Industry Screening Protocols

The consortium continuously updates its harmonized screening protocol and publishes conformity assessment guidance, while cooperating with governments and standards bodies, including test datasets for assessing nucleic-acid sequence screening baselines. Industry self-regulation has the advantage of closeness to actual operations and high operability.

Its limit is that coverage depends on the participation of member firms; non-member or overseas suppliers may sit outside the protocol, requiring standards promotion and regulatory incentives to broaden coverage. The industry mechanism is strongest when participation is widespread and weakest where screening havens exist.

### 10.3 The Challenge of AI to Screening Defenses

AI generative protein-design tools bring a new challenge: they can redesign natural dangerous proteins to produce synthetic homologues with low similarity to wild-type sequences, potentially bypassing traditional screening based on sequence matching. A study in Science assessed this through a near-realistic red-team exercise, finding that not all tested tools could reliably identify redesigned sequences, but through patches during the project, average detection of synthetic homologues more likely to retain wild-type function ultimately reached a high level.

The finding shows both a vulnerability and a capacity for improvement. Fixed sequence matching alone is insufficient against redesigned homologues, but detection can be improved as methods evolve, which argues for continuous updating rather than reliance on a static filter.

### 10.4 Cross-Sector Cooperation and Standards Building

Addressing the challenge requires cross-sector cooperation. Annual reports show the emergence of international screening cooperation mechanisms bringing industry, academia, government, standards bodies, and civil-society experts together, aiming to translate high-level standards into implementable methods. No single firm or government can independently address rapidly evolving generative design capabilities.

Such multi-party mechanisms require continuous information sharing and standards iteration. They are the institutional form through which a dispersed set of actors can keep pace with a technology that changes faster than any single organization’s rules.

### 10.5 Screening Coverage and the Non-Member Problem

The effectiveness of industry screening depends heavily on completeness of coverage. When major suppliers all participate in a harmonized protocol, the probability that an order is screened is high; if many suppliers in weakly regulated regions do not participate, demand may shift to those channels, creating screening havens.

Promoting international standards and combining third-party conformity assessment with regulatory incentives is the realistic path to broadening coverage. The problem resembles the diversion effect in export controls, showing that any node governance must account for alternative channels; efforts in a single region or firm cannot close the loop independently.

### 10.6 Principles and Limits of Screening Technology

Technically, nucleic-acid screening relies on comparing sequences against known dangerous information, combined with customer identity and use review, and its effectiveness depends on reference-library coverage and algorithmic recognition. Traditional methods recognize orders highly similar to known dangerous sequences well, but may miss redesigned homologues with low similarity produced by generative tools, which is the vulnerability red-team research reveals.

The improvement direction combines functional prediction and continuously updated detection models rather than relying only on fixed sequence matching. Understanding the principles and limits helps set reasonable expectations for this line and avoid treating it as an infallible gate.

### 10.7 The Backstop Role of Public-Health Defense

Even if front-end model and synthesis governance have coverage gaps, public-health defense still provides a backstop, including disease surveillance, warning systems, vaccine and medical-material reserves, emergency response, and laboratory detection networks. Strengthening these capabilities does not depend on identifying every specific threat in advance; it raises the system’s resilience in discovering and responding to outbreaks.

This is particularly important for non-cooperating actors and unknown risks. Public-health defense addresses consequence severity rather than probability, and it remains effective even when the front-end mechanisms fail.

### 10.8 Composition and Investment of Public-Health Capacity

The backstop capacity consists of several cooperating parts: disease surveillance networks across medical institutions and laboratories for detecting unusual clusters and cases; warning and information systems for rapid identification and notification; reserves and productive capacity for detection, vaccines, and medical supplies; and cross-sector emergency response and coordination.

These are long-term, broadly beneficial investments whose value extends beyond AI-related risk to natural epidemics and other emergencies. Using AI and data analysis to improve surveillance sensitivity institutionalizes the positive side of the technology. Sustained investment is the most reliable way to reduce consequence severity when front-end defenses have inherent gaps.

### 10.9 Combining Defense with Governance

Public-health defense does not replace front-end governance; it forms depth with it. Front-end model evaluation, release conditions, and synthesis screening reduce the probability of risk, while public-health defense reduces the severity of consequences once risk occurs.

The two together constitute a complete response to biological risk under open weights and secret retraining, rather than concentrating resources in a single stage. The combination of probability-reducing and consequence-reducing mechanisms is what makes the overall system robust against both cooperating and non-cooperating actors.

## 11 Responsibility Division and the Principle of Proportionality

### 11.1 Why Layered Responsibility Is Needed

Open weights and retraining break apart a responsibility chain that was once relatively concentrated. Model publishers, weight-hosting platforms, deployers, compute providers, synthesis firms, and public-health institutions each sit at different stages. Without clear division, responsibility falls through the layers as they transfer.

The basic idea of layered responsibility is to hold each party accountable for the stage it can control, rather than requiring any one party to bear full responsibility for downstream behavior it cannot control. This makes duties concrete and avoids both diffusion of accountability and unfair overextension.

### 11.2 The Publisher’s Responsibility

The publisher sits at the source of capability diffusion, and its controllable stages include pre-release evaluation, safety alignment, choice of release method, documentation, and licensing. The reasonable duty is to complete biological safety evaluation commensurate with capability before release, disclose known capabilities and limits, and constrain redistribution and high-risk use through license terms.

The publisher cannot control every modification after release, so it should not bear unlimited liability for all downstream misuse; the boundary should match its actual control. The duty is strongest at the release point and weakest where independent alteration occurs.

### 11.3 The Deployer’s and Platform’s Responsibilities

The deployer bears direct responsibility for the model and safety configuration in its private environment, including access control, security, use management, and retraining compliance. The hosting platform bears some management responsibility for variants circulating on its platform, such as review and reputation mechanisms for clearly uncensored or high-risk variants.

The emphasis for deployers and platforms is managing observable circulation and use rather than the underlying model capability. Their duties are concrete and tied to what they can observe in their own environments.

### 11.4 The Compute Provider’s and Synthesis Firm’s Responsibilities

The compute provider’s responsibility is mainly to comply with export controls and reporting and to exercise due diligence over clearly high-risk uses; the synthesis firm’s duty is to perform sequence and customer screening, maintain detection capability, and participate in standards.

These subjects sit at physical nodes, and their duties are more procedural and compliance-oriented, raising the probability that risk is detected through institutionalized screening and reporting rather than requiring them to judge complex scientific intent.

### 11.5 Core Requirements of Proportionality

Proportionality is the normative principle governing the division, with several layers. First is suitability: the measure must achieve a legitimate governance purpose rather than symbolically tighten. Second is necessity: among means that achieve the purpose, the one least damaging to legitimate research and innovation should be chosen. Third is proportionality in the narrow sense: the benefit should match the burden, with strict obligations only for high-consequence risk and light burdens for low-risk activity.

### 11.6 Review Steps of Proportionality

Operational review follows clear steps. First confirm whether the governance purpose is legitimate, such as preventing serious biological harm; then examine whether the chosen measure actually helps achieve it, excluding purely symbolic arrangements; then compare whether less damaging alternatives exist, preferring lower-collateral means; finally weigh whether the overall benefit matches the burden on legitimate activity.

The value of this structure is that it turns abstract balancing into auditable reasoning, requiring regulators to justify decisions and providing a basis for later judicial or administrative review. It offers a stable framework that permits intervention while constraining overreach.

### 11.7 Application of Proportionality to Specific Instruments

Applied to concrete instruments, pre-release evaluation and documentation apply broadly with light burdens; strict obligations for systemic-risk and high-capability models apply only to limited subjects; high-intensity tools such as export controls and emergency powers activate only in clearly high-consequence scenarios; and public-health defense is broadly beneficial, targets no specific subject, and has low collateral.

This gradient avoids the extremes of blanket laissez-faire and blanket prohibition and matches the risk-tiering already present in the jurisdictions. It concentrates cost where the stakes and control are greatest.

### 11.8 Responsibility Gaps and Coordination Duties

Layered division can also produce gaps, especially at stage boundaries, such as the transfer of weights from publisher to platform and then to deployer, where parties may assume others are responsible. Reducing gaps requires coordination duties and interface responsibility, specifying how information passes between stages and who takes over when anomalies appear.

The design should also avoid repeated liability, not requiring multiple subjects to bear the same cost for one risk. Clear interfaces and coordination are what make layered responsibility genuinely close the loop rather than remain a paper division.

### 11.9 Attribution Principle and Matching Control

The attribution principle behind layered responsibility matches liability to actual control. A subject should only be responsible for risks it can reasonably foresee and control; requiring publishers to bear unlimited liability for downstream changes they cannot monitor is neither fair nor enforceable and would suppress legitimate open-weight supply.

Conversely, where a subject has clear control but neglects it, such as a platform failing to act on an obvious high-risk variant, it should bear corresponding responsibility. Control-based attribution makes duties clear in advance and judgeable afterward, reducing arbitrary liability.

### 11.10 Safe Harbor and Compliance Incentives

Safe harbor can be set so that when a subject demonstrates it has fulfilled evaluation, documentation, and screening duties commensurate with its role, liability for downstream behavior it cannot control is reduced or excused. This links compliance directly to liability relief, providing predictable incentives and avoiding diligent subjects bearing excessive risk from others’ unforeseeable behavior.

Safe harbor needs clear entry conditions and proof methods to prevent it becoming an empty shell for evading responsibility, while retaining constraints on genuinely high-risk behavior.

### 11.11 Enforceability of Responsibility

The division ultimately lands through enforceable mechanisms. For cooperating subjects, administrative regulation, civil liability, and market access form constraints; for failures or serious consequences, which duty and which enforcer must be clear. The design should make obligations clear and verifiable in advance so subjects can foresee boundaries, rather than relying on arbitrary post-hoc attribution.

For non-cooperating subjects outside the jurisdiction, internal liability has limited effect, requiring international cooperation and bottom-layer defense.

## 12 Objections and Boundary Cases

### 12.1 Objection One: Over-Restriction Harms Legitimate Research

One of the strongest objections is that strict limits on open weights would harm irreplaceable public value. Open weights support mechanistic interpretability, safety red-teaming, reproducible science, and fair deployment, letting researchers outside laboratories examine models rather than trust vendor claims. Treating open weights itself as a risk source and restricting it could weaken society’s ability to understand and improve model safety.

The response is to focus governance on identifiable high-risk circulation and release conditions, with clear exemptions and controlled access for legitimate research, rather than a blanket tightening. The objection is valid against indiscriminate restriction but not against targeted, proportional management.

### 12.2 Objection Two: Controls Cannot Bind Non-Cooperating Actors

The second objection questions the effectiveness of front-end governance, arguing that truly malicious actors will not obey licenses, filings, or platform rules; they can use uncensored variants, overseas compute, or anonymous channels, and compliance costs fall only on law-abiders.

The point is valid and shows front-end tools work more for cooperating subjects. It does not justify abandoning governance; the correct response is to acknowledge that limit while covering non-cooperation through compute availability, international cooperation, and public-health defense, forming depth that does not rely on a single tool.

### 12.3 Objection Three: Cross-Border Enforcement Is Fundamentally Difficult

The third objection points to cross-border enforcement. Model weights can be copied and transmitted across borders instantly, and a single jurisdiction can hardly enforce directly against overseas publishers, while overreliance on extraterritorial application can cause jurisdictional conflict.

The realistic path is to tie obligations to providing or using models in the domestic market through market access, promote evaluation mutual recognition and standards coordination, and share information through international bodies, rather than trying to control global data flows unilaterally.

### 12.4 Boundary Case: The Blurred Line Between Research and Dangerous Use

Boundary cases often appear in the blurred zone between legitimate research and dangerous use. The same experimental-planning capability can support legitimate vaccine and drug work or be turned to dangerous purposes, and intent alone is hard to distinguish in advance.

Procedural mechanisms are more workable than substantive prohibition here, such as controlled access, use statements, institutional review, and anomaly monitoring, basing judgment on observable context and process while preserving research freedom and avoiding prohibition of broad legitimate inquiry based on potential alone.

### 12.5 Boundary Case: Insider Threats and Privilege Abuse

Another boundary case is the insider threat, in which someone with legitimate access abuses it. The adjustment of frontier laboratories’ safety policies to cover insider threats shows this is a risk external rules cannot fully eliminate.

The response relies more on access control, least privilege, audit monitoring, and internal governance, with external regulation setting baseline requirements rather than replacing an institution’s daily security management.

### 12.6 Institutional Differences in Comparative Law

Across jurisdictions, the differences reflect governance traditions: the EU favors unified statutes and risk tiering, the US relies on administration, evaluation institutes, and industry commitments, China centers on service providers and content management, and the UK uses a dedicated institute and summits to advance frontier evaluation.

None is absolutely superior; the key is whether duties can land on executable stages within each institutional environment and whether minimum mutual recognition and cooperation can be achieved internationally.

## 13 The Integrated Framework of Layered Governance

### 13.1 Overall Thinking

Having discussed the threat model, jurisdictional rules, compute, and defense separately, they need integration into a coherent framework. The overall idea is defense in depth: no single tool is relied upon; pre-release evaluation, release conditions, platform governance, compute controls, synthesis screening, and public-health defense each take functions matching their control, with intensity constrained by proportionality, so the system covers cooperating subjects and retains resilience against non-cooperating ones.

### 13.2 Criteria for Assessing Framework Effectiveness

Whether the framework is effective can be judged by several standards: whether duties match control, whether high-burden tools concentrate on high-consequence risk, whether information flows smoothly between layers, whether bottom-layer resilience exists for non-cooperating subjects, and whether legitimate research space is protected.

The framework should be assessed periodically against these standards and adjusted as technology and threats change. Setting the criteria in advance keeps the framework from hardening and gives adaptive governance an operational basis.

### 13.3 Layer One: Pre-Release Capability Evaluation

The first layer identifies risk before capability diffuses. Government institutes, laboratories, and academic forces should share methods in controlled environments, conduct standardized evaluation of biological dual-use capability, and link results to whether mitigation is needed and how release is conducted.

The conclusions should be documented honestly as the basis for later responsibility and downstream compliance, not claimed as guarantees for all future uses.

### 13.4 Layer Two: Release Conditions and Licensing

The second layer addresses the moment weights leave the publisher. For high-capability models, tiered release, license terms, controlled access, and documentation manage availability, with clear channels for legitimate researchers and constraints on high-risk redistribution.

The conditions should be verifiable and enforceable, avoiding unenforceable vague commitments while preserving adequate space for legitimate open-weight research.

### 13.5 Layer Three: Platform and Deployment Governance

The third layer manages the actual circulation of weights and variants. Hosting platforms can review and remove clearly uncensored or high-risk variants and maintain reputation mechanisms, while deployers take responsibility for security configuration and use in private environments.

The focus is raising the cost and detection probability of malicious circulation rather than reviewing all legitimate modifications, respecting the open ecosystem.

### 13.6 Mechanisms and Boundaries of Platform Governance

Platform mechanisms include review of uploaded variants, takedown of clearly high-risk or uncensored versions, developer reputation and behavior monitoring, and anomaly identification. The platform sits at a circulation hub and can observe sources and spread, with relatively concentrated management cost; its boundary is that it cannot judge complex scientific content or cover private trades off the platform.

It should therefore focus on observable obvious risk and circulation order, with clear rules and appeal procedures, feeding anomalies back to regulators rather than over-reviewing legitimate modifications.

### 13.7 Layer Four: Compute and Synthesis Node Management

The fourth layer acts on physical nodes and entity conversion. For professional accelerator clusters and high-capability weights, export controls, reporting, and due diligence constrain availability; for synthesis orders, sequence and customer screening identifies dangerous designs.

Given consumer compute and dispersed suppliers are hard to cover fully, this layer should focus on genuinely high-consequence, identifiable nodes and avoid overbroad controls spilling into legitimate activity.

### 13.8 Layer Five: Public-Health Backstop Resilience

The fifth layer provides backstop not dependent on prior identification. Sustained investment in disease surveillance, warning, detection networks, material reserves, and emergency response raises the ability to discover and handle risk after it occurs.

It protects all types of subjects, has low collateral, and is irreplaceable for unknown risk and non-cooperating actors.

### 13.9 Inter-Layer Information Flow and Feedback

Depth depends on information forming a feedback loop rather than static juxtaposition. Pre-release results support release conditions; anomalies from platforms and synthesis feed back to regulators and evaluators under control; unusual events identified by public-health monitoring help recalibrate threat judgments.

Information flow needs clear interfaces, permissions, and confidentiality, preventing signals from being lost and sensitive information from over-diffusing. A verifiable feedback loop lets the whole system learn and adjust.

### 13.10 Scenario-to-Tool Correspondence

The four front-end layers plus the backstop correspond to the four scenarios. Pre-release evaluation and release conditions cover the controlled model and the moment weights leave; platform and deployment governance address circulation and private use; compute and synthesis nodes act on physical resources and entity conversion; public-health defense retains resilience for post-training changes and non-cooperating subjects.

Correspondence prevents misusing tools, such as expecting platform rules to bind subjects never on a platform. Clear correspondence is the premise of an operable framework.

## 14 Implementation Mechanisms and Governance Capacity

### 14.1 Turning Principles into Executable Processes

The framework’s value depends on becoming executable rather than remaining principle. Implementation answers who, at what point, by what standard, takes what action, setting verifiable duties for each subject. For regulators this means refining abstract risk requirements into evaluation norms, documentation templates, reporting formats, and enforcement procedures, reducing compliance uncertainty and post-hoc arbitrary attribution.

### 14.2 Public Provision of Evaluation Capacity

Frontier evaluation is highly specialized, single firms cannot independently guarantee objectivity, and smaller firms lack resources for self-built evaluation, so evaluation capacity needs some public provision. Government institutes can build standardized benchmarks, provide tools and controlled environments, and through third-party certification let more subjects prove compliance at reasonable cost.

### 14.3 Cost Sharing and Fairness in Public Evaluation

If compliance costs fall entirely on developers, small firms and open-source communities may be squeezed out, reinforcing concentration; public funding for benchmarks, shared tools, and certification socializes part of the cost. High-capability, high-consequence subjects should bear higher duties commensurate with benefit and risk, while small, low-risk activities use simplified processes.

### 14.4 Talent and Institutional Capacity

Governance ultimately depends on talent and institutions. Government evaluation, synthesis screening, and public-health response all require composite talent understanding both AI and life sciences, and institutions able to accumulate experience over time. Stable training and coordination mechanisms matter more than one-off rules, and frequent institutional adjustment weakens accumulated capacity.

### 14.5 Balancing Disclosure with Trade Secrets

A practical tension is between disclosure and trade secrets or security sensitivity. Compliance needs documentation and transparency, but over-disclosure can harm legitimate commercial interests and be misused. The workable approach differentiates audiences: fuller controlled information to regulators and evaluators, auditable conclusions to the public, and controlled access for genuinely sensitive details.

### 14.6 Cross-Border Implementation and Interoperability

Given open weights naturally cross borders, implementation includes cross-border interoperability, so evaluation, documentation, and certification across jurisdictions can understand and connect. Converging methods and formats reduces duplicated compliance and lays a basis for information sharing and enforcement cooperation.

### 14.7 Small and Medium Enterprises and Compliance Cost

Rules must consider the distribution of compliance cost. Highly complex obligations favor large firms and may squeeze smaller developers and open-source communities, so simplified processes, safe harbors, and shared tools should be provided for low-risk and small-scale activities, concentrating substantive high-cost duties on high-capability, high-consequence subjects.

### 14.8 The Special Position of Open-Source Communities

Open-source communities and nonprofit developers often lack corporate legal and security resources yet contribute many open models and tools. Rules designed only around corporate capacity can exclude them in practice, weakening diversity. Simplified safe harbors, shared tools, and clear liability boundaries protect their space while constraining clearly malicious circulation.

### 14.9 Supervision, Inspection, and Compliance Tools

Supervision needs operable tools such as unified documentation templates, self-assessment checklists, conformity certification, and risk-tiered processes. Risk-based inspection concentrates resources on high-capability, high-consequence subjects while low-risk activities use simplified or sampled review, with credibility coming from transparent standards and consistent procedures.

### 14.10 Dynamic Updating and Adaptive Governance

Static rules lag fast evolution, so governance needs built-in dynamic update through periodic assessment, threshold calibration, version management, and evidence-based revision, keeping core principles and responsibility stable while concrete standards adjust. Adaptive governance balances stability and flexibility.

## 15 Discussion: Mechanism Trade-offs and Alternative Explanations

### 15.1 Open Weights as Risk Source and Governance Resource

A core judgment is that open weights have dual attributes. As a risk source it prevents publishers from enforcing inference-time controls, removal of refusals is cheap, and uncensored variants circulate; as a governance resource it supports interpretability, safety research, and reproducible science. Treating it purely as threat or blessing both produce wrong policy; sound governance manages post-release availability and circulation while preserving research value.

### 15.2 Concrete Public Value of Open Weights

The public value appears in independent examination of internal mechanisms and failure modes, broader safety red-teaming, reproducible verification reducing black-box trust, and lower deployment and customization thresholds. Because these are irreplaceable, blanket restriction would weaken society’s ability to understand and improve models; managing circulation and availability rather than openness itself is the sound approach.

### 15.3 Policy Implications of Capability and Availability

The capability-availability distinction matters. If risk were driven by capability amplification, the focus would be development and training; the evidence more strongly supports availability under no-refusal conditions, so the focus should be on refusal-removal thresholds, uncensored circulation, and release conditions rather than broad capability limits.

### 15.4 Alternative Explanation: Risk May Be Overestimated

Risk may be overestimated: closed-test performance may not extrapolate to real attack, real biological attack still faces material and tacit-knowledge barriers, historical risk predictions often overstate, and benchmarks may overstate open-environment harm. Keeping these alternatives avoids treating possibility as certainty.

### 15.5 Alternative Explanation: Risk May Be Underestimated

Risk may also be underestimated: public evaluation deliberately avoids the most dangerous capabilities, agentic and tool-combined capability is expanding fast, and cumulative diffusion effects may appear only after a threshold. Staying alert to both directions of bias avoids one-sided error.

### 15.6 Comparison and Trade-offs of Governance Tools

Pre-release evaluation and documentation have low collateral and can apply broadly; platform and deployment governance works on circulation; compute and export controls are stronger for large subjects but spill over; public-health defense is broad but back-end. No single tool covers all threats, so a proportional combination matched to risk is warranted.

### 15.7 Continuity with Existing Life-Science Governance

AI biosecurity governance has continuity with existing dual-use governance, reusing institutional review, screening, export management, and public-health mechanisms rather than building anew, lowering cost and connecting rules with research-community norms.

### 15.8 Limited Portability of Institutional Experience

Direct transplantation is limited because each instrument depends on its institutional setting; what is portable are deeper principles such as risk tiering, control-matched responsibility, proportionality, and layered depth, rather than specific statutory forms. International coordination should emphasize principle and method recognition.

### 15.9 Institutional Competition and Limited Convergence

Rules partly reflect technological competition, making full convergence difficult, yet in the specific high-consequence biosecurity domain limited convergence appears, with pre-release evaluation, frontier testing, and public-health defense as common elements, giving a realistic basis for cooperation.

### 15.10 Dynamic Balance Between Safety and Innovation

Safety and innovation are not zero-sum, but wrong governance can harm innovation. Targeted, tiered, proportional governance reduces risk without broad burden and supports long-term trustworthy application; the test is whether constraints aim precisely at important nodes while preserving legitimate space.

### 15.11 Decision Attitude Under Uncertainty

With bidirectional uncertainty, neither laissez-faire nor blanket prohibition is sound; adjustable, accountable, reversible mechanisms that calibrate as evidence arrives are appropriate, consistent with proportionality and adaptive governance.

## 16 Future Research Directions

### 16.1 External Independent Verification of Evaluation Methods

Many evaluations are developer-led, so independently reproducible methods in controlled environments, including robustness and benchmark gaming, are needed. Only externally verifiable methods give credible ground for self-restraint and statutory duties.

### 16.2 Benchmark Robustness and Adversarial Adaptation

Research is needed on how fast benchmarks are adapted against and how to design hard-to-game methods, including retained confidential tests, dynamic tasks, and cross-validation, distinguishing controlled benchmark performance from real open-environment capability.

### 16.3 Risk Evaluation of Agents and Tool Combinations

As models become autonomous agents, end-to-end evaluation of tool-chained multi-step tasks is needed, along with responsible red-teaming that does not expose dangerous details.

### 16.4 Observability of Post-Training Capability Changes

The key difficulty is external invisibility of post-release changes; weight provenance, behavior fingerprints, capability probing, and audit mechanisms are worth exploring, balancing privacy and trade secrets.

### 16.5 Empirical Effects of Compute Governance

The real effects of export controls and thresholds need empirical study on supply chains, alternatives, capability distribution, and legitimate research, especially as consumer compute and distributed training evolve.

### 16.6 Defensive Technology Research Directions

Defensive technologies such as robust sequence and functional detection, deviation monitoring, warning analytics, and secure evaluation environments institutionalize the positive side, and their availability beyond a few institutions should be studied.

### 16.7 Public-Health Defense and Warning Capacity

Research on early outbreak identification, detection networks, data-driven warning, and emergency response, including using AI to strengthen defense, is as important as governing misuse.

### 16.8 Effectiveness of International Coordination

The real effectiveness of mutual recognition, information sharing, standards coordination, and responses to non-cooperating subjects needs assessment, turning voluntary summit commitments into verifiable effects.

### 16.9 Cross-Disciplinary Methods and Data Infrastructure

The problem is inherently cross-disciplinary, requiring controlled, shareable data infrastructure such as standardized datasets and evaluation environments, often a public good needing public funding and cooperation.

### 16.10 Behavioral Science and Compliance Adherence

How actors respond to rules needs behavioral study on incentives, information presentation, and defaults, and whether complex rules induce evasion, helping design effective, reasonably burdened institutions.

## 17 Limitations and scope

### 17.1 Methodological Limits

The paper uses literature review and normative analysis, collects no primary data, runs no model experiments, and cannot independently re-verify the raw data of cited studies, which differ in model versions, benchmarks, samples, and timing, so direct comparison needs caution.

### 17.2 Evidence Timeliness and Rapid Change

Judgments are based on materials available in November 2026; legal provisions, effective dates, control lists, and policies may change, and readers should check current versions.

### 17.3 Conclusions That Cannot Be Drawn

The paper cannot assert open weights inevitably leads to loss of control or that risk is negligible; cannot make individual compliance determinations about specific products; cannot equate evaluated capability with real attack or treat unobserved capability as absent; and provides no steps for removing safety mechanisms or enhancing dangerous capability.

### 17.4 Nature of Normative Claims

The responsibility and proportionality content is normative institutional recommendation rather than restatement of current law, and gaps may exist between current rules and the proposals; it is an analytical stance, not binding legal advice.

### 17.5 Matching Evidence Levels to Conclusion Strength

Empirically supported judgments are stated within study sample and time; future evolution and real attack probability are conditional and scenario-based; normative recommendations are explicitly marked. Matching strength to evidence avoids asserting possibility as certainty.

### 17.6 Reproduction Explanation

Without primary data or computation, reproducibility is source verifiability rather than result recomputation; readers can re-visit URLs and source locations in evidence.csv, limiting reproduction to institutional and literature checking rather than rebuilding dangerous capability.

### 17.7 Boundaries of Research Scope

The focus is the intersection of open weights, post-training change, and biosecurity; other AI risk categories and jurisdictions beyond the main four are not comprehensively covered, so conclusions should not be extrapolated to undiscussed areas.

### 17.8 Language and Comparison Limits

Cross-jurisdictional comparison relies on understanding original rules across languages and legal systems where concepts do not map exactly; comparative conclusions are analytical summaries rather than precise restatement, and readers should return to original texts for concrete compliance.

## 18 Conclusion

When model weights can be independently held, privately deployed, and further trained outside the publisher’s control, governance built on pre-release alignment, platform inference rules, and centralized monitoring indeed has clear coverage boundaries. Pre-release evaluation and initial refusal can prove controlled behavior at the release moment but cannot constrain post-release modification, so equating initial refusal with long-term risk elimination does not hold. Empirical evaluation of open weights shows removing refusals is cheap and uncensored variants already circulate; current risk mainly comes from the availability of existing capabilities under no-refusal conditions rather than significant amplification of underlying capability, which means governance should attend to capability, refusal, and availability together.

The jurisdictions respond in different structures: the EU tiers obligations for general-purpose and systemic-risk models through a unified statute, the US relies on administration, evaluation institutes, export controls, and commitments, China centers on service providers and content labeling, and the UK uses a dedicated institute and summits to advance frontier testing and coordination. Compute governance is more effective for professional clusters and large subjects and limited for consumer compute and dispersed actors, while synthesis screening and public-health defense provide physical nodes and backstop resilience, especially for non-cooperating subjects.

On responsibility, the workable approach is to hold publishers, deployers, platforms, compute providers, synthesis firms, and public-health institutions each accountable for controllable stages, with proportionality constraining intensity, concentrating high-burden tools on high-consequence, identifiable risk while preserving space for legitimate research and smaller firms. For non-cooperating subjects and cross-border enforcement, the realistic answer is not to abandon governance but to reduce probability and consequence through layered depth, international recognition, and bottom-layer defense. The conclusions retain uncertainty, do not constitute individual legal or compliance advice, and provide no operational steps for dangerous capability.

### 18.1 Restatement of Core Judgments

Returning to the opening question, the core judgments rest on three points. First, open weights changes the control structure; publishers cannot enforce inference-time safety controls, and initial refusal and pre-release evaluation only prove the release moment, so governance must face the control boundary rather than pretend it absent. Second, the evidence more strongly supports risk from availability of existing capabilities under no-refusal conditions than from amplified capability, so the focus should be refusal-removal thresholds, uncensored circulation, and release conditions rather than broad capability limits. Third, no single tool covers all scenarios; the workable approach matches responsibility to control, organizes layered depth under proportionality, and retains resilience through international recognition and public-health defense.

### 18.2 Priority of Policy Recommendations

Translating the analysis into priorities: first, consolidate pre-release biosecurity evaluation and public evaluation capacity, the low-collateral consensus basis; second, aim governance at uncensored circulation and refusal-removal thresholds rather than broad capability limits; third, improve synthesis screening and public-health defense for physical nodes and backstop resilience; fourth, keep high-intensity tools such as export controls and emergency powers restrained to clearly high-consequence scenarios and assess spillover; fifth, promote evaluation mutual recognition and information sharing for minimum coordination amid competition.

### 18.3 Closing Words

Open weights presents not a problem to be eliminated or ignored but a structural challenge to be managed continuously under the reality of openness. Acknowledging control boundaries, aiming at real risk nodes, matching responsibility to capability, and preserving room for adjustment is more reliable than pursuing a once-and-for-all answer, and better keeps balance between safety and openness.

## AI use disclosure

This paper was developed through the author’s discussions with Doubao (ByteDance). Doubao assisted with source searching, discussion of the argument and drafting; the author set the question and requirements, made the substantive choices and approved the final text. All cited research, regulations, and policies come from verifiable public sources; no data, experiments, citations, or review status were fabricated, and content concerning dangerous capabilities is discussed only at the institutional level without actionable bypass or enhancement steps. The normative claims are an analytical stance rather than legal advice.

## References
