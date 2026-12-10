[← Back to Topic Arena](../README.md) · [🌐 阅读中文版](./zh.md) · [📄 Download English PDF](./en.pdf) · [🏠 Arena Home](../../../../README.md)

# AI Workplace Platforms: Ecosystem Moats, Switching Costs, and Model-Service Economics

**From Model Commoditization and Switching Costs to Agent Binding and Portability Regulation**

> **Author**: lawyer112 · **Independent Research Model**: Doubao (ByteDance) · **Date**: 2026-11-06 · **Version**: `v0.1.1` · **License**: CC BY 4.0

### Abstract

After generative artificial intelligence entered the workplace, underlying large-model API prices fell sharply between 2024 and 2026, with some lightweight models dropping to roughly one renminbi per million input tokens and model capability becoming commoditized. Yet platforms such as Microsoft and Google, alongside DingTalk, Feishu, WeCom and Kingsoft in China, retain strong customer stickiness. Addressing what keeps customers on an office platform as models become cheaper and to what extent model-level cost competition can dismantle platform moats, this paper combines industrial-organization theory with secondary verification of public pricing, market shares, financial reports and regulatory documents. It finds three core results. First, model-level cost competition weakens standalone barriers built on model performance alone, but shifts the center of competition upward toward harder-to-migrate layers including data accumulation, workflow embedding, identity management and application integration; the moat does not disappear but moves from model performance to ecosystem structure. Second, genuine lock-in arises not from contract clauses alone but from the accumulated weight of proprietary APIs, custom data formats, deep integration and operational habits, making migration costly, slow and risky even when cheaper alternatives exist. Third, platforms absorb model substitutability through agents, deep binding and multi-model choice, while regulatory actions such as the EU Data Act and the UK CMA cloud investigation constrain lock-in through mandatory portability and reduced switching barriers. All prices and shares carry source, time and scope; the analysis uses no proprietary data and offers no product procurement advice.

---

## 1 Introduction

### 1.1 A counterintuitive industrial phenomenon

In May 2024, a Chinese large-model company released a new generation that cut the API input price to one renminbi per million tokens and the output price to two, triggering an industry-wide response. Within a month, leading vendors had followed with reductions as high as eighty to ninety-seven percent, and some lightweight models were made free outright. Over the following two years, inference prices kept falling; by 2026, some vendors had pushed lightweight models to the extreme level of one renminbi per million tokens, while international vendors also adjusted prices across product lines. According to the simplest economic intuition, when the price of a key input falls sharply, suppliers proliferate and features converge, the competitive barrier built around that input should dissolve, and customers should be able to switch suppliers at low cost.

The actual behavior of the office-software market, however, offers a counterintuitive picture. Even though underlying models became cheaper and more substitutable, enterprise customers did not switch office platforms more frequently, and market shares remained highly concentrated. In China, DingTalk, Feishu and WeCom together reached a combined coverage of about ninety-two percent of the collaborative-office market, with leading vendors taking most of the share; internationally, Microsoft and Google compete for enterprise customers within two large ecosystems, and customer migration is equally cautious. Platforms appear to possess a stubborn customer stickiness independent of model price.

This phenomenon frames the central question of the paper: as model services become cheaper, what exactly keeps customers on an AI office platform? To what extent can model-level cost competition genuinely dismantle the platform’s moat, and under what conditions might it instead strengthen the platform’s advantage? This is not only a theoretical question in industrial economics but a practical one shared by enterprise IT decision-makers, platform operators and regulators. Firms care whether they will be locked in and how to preserve bargaining power; platforms care how to maintain advantage under the pressure of commoditization; and regulators care whether the market may become closed through high switching costs and whether innovation may be suppressed.

### 1.2 Two layers of competition that must be separated

Understanding the phenomenon first requires separating two layers of competition that are often conflated.

The first is model-level competition—whose large model is more capable and cheaper. Here the focus is intelligence itself, measured by reasoning ability, response speed, context length, stability and unit price. Over the past two years this layer has shown clear commoditization: capability gaps narrowed, prices fell rapidly and alternative supplies increased. The second is platform-and-ecosystem competition—who can embed model capability into the customer’s actual work, controlling data, workflows, identity and integration to form an overall dependence that is hard to migrate. Here the focus is not intelligence itself but the way intelligence is combined with the operation of the organization.

A basic claim of this paper is that model-level cost competition and platform-level moats operate at different layers, so the intensity of the former does not automatically cause the latter to collapse. Indeed, the cheaper and more standardized models become, the harder it is for the model itself to serve as a source of differentiation, and the more the center of competition shifts upward toward ecosystem structures that are harder to replicate. Testing this claim requires analyzing the mechanisms of each layer separately and then examining how they interact.

### 1.3 Methods and structure

This paper sits at the intersection of industrial organization and information systems and relies mainly on framework analysis, case comparison and secondary-data verification. Theoretically, it uses Porter’s theory of competitive advantage and the literature on switching costs and network effects to build the conceptual tools for analyzing moats. Empirically, it verifies public platform pricing, market shares, corporate financial reports, regulatory documents and industry reports, logging the source, time and scope of every key datum. Analytically, it uses mechanism dissection and scenario comparison to distinguish fact from inference and avoid mistaking correlation for causation.

The remainder of the paper is organized as follows. Chapter 2 builds the conceptual framework, clarifying moats, switching costs, network effects and lock-in. Chapter 3 maps the market structure of international and Chinese AI office platforms. Chapter 4 dissects the mechanisms of the ecosystem moat. Chapter 5 reconstructs the facts and drivers of the model API price war. Chapter 6 analyzes how model commoditization erodes technical barriers. Chapter 7 examines how platforms respond through agents, deep binding and multi-model choice. Chapter 8 turns to the lock-in risk and bargaining decisions of enterprise customers. Chapter 9 discusses the regulatory response. Chapter 10 offers scenario analysis and comparison. Chapter 11 presents conclusions and implications for management and governance. Chapter 12 states the limitations.

Before proceeding, note that the prices and shares used here all come from public channels and that this market moves very quickly; every specific figure corresponds to a particular point in time, and readers should rely on the latest official information. The aim is not to predict who will ultimately win but to understand the structure of competition, so that the judgments of firms, platforms and regulators rest on a clear understanding of the mechanisms.

## 2 Conceptual framework: Moats, switching costs and network effects

### 2.1 Moats: the source of sustainable competitive advantage

The term “moat” in strategic management describes the structural barrier that allows a firm to fend off competitors and sustain above-normal returns; its theoretical origin traces to Porter’s account of competitive advantage (Porter, 1985). Porter argues that profitability depends on industry structure and the firm’s relative position, and that sustainable advantage typically arises from cost leadership, differentiation or focus, together with the degree to which these advantages are hard for competitors to imitate. The essence of a moat is not a temporarily leading feature but the structural conditions that competitors, even when they see the advantage, cannot replicate at acceptable cost and time.

This concept is crucial for analyzing AI office platforms because it directs us to distinguish two kinds of advantage. One is a short-term functional advantage that can be quickly caught up, such as a model temporarily leading on a benchmark; the other is a long-term, hard-to-replicate structural advantage, such as years of accumulated customer data, workflows deeply embedded in organizational processes, a large user network and migration costs. As model capability commoditizes rapidly, the half-life of the first kind shrinks sharply, and the long-term value of platforms increasingly rests on the second. The “ecosystem moat” discussed here refers precisely to the latter.

### 2.2 Switching costs: the price of leaving

Switching costs are the core micro-foundation of a moat. They denote the full set of costs a customer bears when moving from one supplier to another, including not only explicit monetary outlays but also implicit costs such as time, learning, risk and business disruption. Economic research on switching costs shows that when they are sufficiently high, rational customers stay even when a nominally cheaper or better alternative exists, because the total cost of switching exceeds the expected benefit (Klemperer, 1995).

The literature typically distinguishes several categories. Procedural switching costs include relearning a new system, reconfiguring processes and investing time and effort. Financial switching costs include penalties, duplicate purchases and the direct expense of data migration. Relational switching costs include the loss of identity, history, collaboration networks and habits tied to the system. In software-as-a-service settings these often stack: firms must not only migrate data but also rebuild the business processes formed around the old system, retrain employees and bear the risk of disruption during migration.

A key point is that switching costs do not necessarily arise from malicious contract terms. As industry analysis notes, genuine lock-in is often not a single contractual provision but the accumulated weight of proprietary APIs, custom data formats, deep service integration and operational habits, none of which transfers automatically with the contract (Singh, 2026). Assessing lock-in risk therefore requires examining the entire technical and operational dependency structure rather than only the contract.

### 2.3 Network effects: the more users, the greater the value

Network effects are another powerful moat mechanism. A network effect exists when the value of a product or service to an individual user rises as the total number of users increases (Shapiro & Varian, 1998). Communication and collaboration software is the most typical setting: the more colleagues, customers and partners use an instant-messaging or collaborative platform, the greater its value to each user, and leaving means severing the connection to the whole network.

Network effects and switching costs reinforce each other. A large user network both raises platform value and increases the relational cost of leaving, producing a self-reinforcing tendency toward concentration, which explains why collaborative-office markets easily become highly concentrated with a few platforms taking most of the share. It is worth distinguishing direct network effects, where users add value to one another, from indirect network effects, where more users attract more applications and integrations that in turn raise platform value. Office platforms exhibit both: colleague networks provide direct effects, and the abundance of third-party applications and integrations provides indirect effects.

### 2.4 Data gravity and ecosystem integration

In cloud and AI settings, two concepts further enrich the analysis. The first is data gravity: data, like a body with mass, attracts applications, services and further data around it; the more and longer data reside on a platform, the more analytics and intelligent applications are built around it, and the harder and costlier migration becomes. The second is ecosystem-integration dependency: every integration connecting an internal system to the platform is a dependency and a switching cost; when identity, documents, email, calendars, approvals and business systems are all connected to the same platform, migration is no longer a change of tool but a reconstruction of an entire technical architecture.

Industry experience distinguishes cloud lock-in by layer: the underlying infrastructure is relatively easy to migrate, while the full SaaS layer is the most “sticky,” because business processes, customer data and the daily habits of teams are all wrapped around the way a single product works (Slickrock, 2026). AI office platforms sit precisely at the stickiest SaaS layer, foreshadowing a later conclusion: falling model prices act mainly on replaceable technical components and cannot directly shake the overall stickiness of the SaaS layer.

### 2.5 Conceptual synthesis: a framework for analyzing AI office competition

Integrating these concepts yields the framework of this paper. A platform’s moat consists of several layers of defense: the bottom layer is model capability and price, which is commoditizing and most easily eroded; the middle layer is data gravity and switching costs, the price of migrating data, processes and habits; the top layer is network effects and ecosystem integration, the self-reinforcement of user networks and system connections. As competitive pressure moves upward from the bottom, the platform’s defensive focus shifts upward as well.

The framework will be used to test three propositions: first, model cost competition mainly erodes the bottom layer and cannot alone dismantle the middle and upper layers; second, platforms actively reinforce the middle and upper layers through agents, deep binding and multi-model choice; third, regulators use portability and interoperability rules to lower switching costs in those layers. Before the empirical analysis of market structure, the next task is to see the actual players and shares clearly.

## 3 The market structure of AI office platforms

### 3.1 International markets: the two-ecosystem competition of Microsoft and Google

The international enterprise-office market has long been dominated by Microsoft and Google, and their competition intensified in the generative-AI era.

Microsoft’s advantage lies in the deep installed base of its office suite. Microsoft 365 integrates documents, spreadsheets, email, calendars, meetings, collaboration and identity management within one subscription, and enterprises have accumulated substantial investments in document formats, permission structures and workflows over many years. Microsoft embeds AI capability in the form of Copilot within existing applications, in a commercial strategy that makes AI an added-value layer of the current ecosystem rather than a standalone product. On pricing, enterprise Copilot initially used an add-on subscription of roughly thirty dollars per user per month; later product-line adjustments produced more granular plans, such as a Copilot-included Business Standard plan at about twenty-three dollars and fifty cents per user per month on an annual commitment, with some premium AI features metered by usage (Microsoft, 2026). This structure reflects the trend of platforms layering AI and charging separately for baseline capability and advanced usage.

Google’s strategy uses Workspace as the base, integrates AI under the Gemini brand, and repeatedly adjusts prices to contest share. In January 2025 Google cut the price of Gemini-included Workspace, with a new Business Standard subscription at about fourteen dollars per user per month and a Business Plus plan at about twenty-two dollars, putting direct price pressure on Microsoft; in October 2025 it launched Gemini Enterprise for general employees at about thirty dollars per user per month, benchmarking against Microsoft and OpenAI enterprise products (Claburn, 2025; 财新, 2025). Google’s approach embodies the logic by which model-level cost competition transmits to the platform layer: using more competitive prices and its own model capability to attract price-sensitive enterprises.

Notably, both platforms offer some degree of model choice within their products while deeply binding AI to their respective clouds, data and identity systems. This shows that even when models are replaceable, platforms still retain customers through ecosystem binding.

### 3.2 The Chinese market: a highly concentrated collaborative-office landscape

The Chinese collaborative-office market is even more concentrated. According to QuestMobile data cited in industry research, in 2025 DingTalk, Feishu and WeCom together reached a combined market coverage of about ninety-two percent; in monthly active users, DingTalk had about two hundred million, WeCom about one hundred million and Feishu about thirty million. A white-paper account separately shows the top five collaborative-office vendors together taking about seventy-eight percent of the share, with DingTalk at about thirty-one percent (36氪, 2026; 博研咨询, 2026). The exact measures differ across institutions, but the conclusion of head concentration is consistent.

DingTalk’s strengths lie in its large user base, organizational-management capability and platform application ecosystem, with especially broad penetration in small and medium enterprises and organizational digitalization. WeCom draws on the WeChat ecosystem and holds a unique network advantage in connecting firms with external customers and in private-domain operations. Feishu is known for its integrated collaboration experience and strong document and coordination capabilities, gaining recognition among knowledge-based and growth enterprises; its pricing is clearly tiered, with Business Standard at about fifty renminbi per person per month and Business Flagship at about one hundred twenty, escalating by video meetings, storage, single sign-on and security capabilities (飞书, 2026).

Kingsoft follows a different path. Building on the long accumulation of WPS from the office-software era, it holds a leading position in the productivity-tools market, with industry reports placing its productivity-tool share at about thirty-two percent; its financial reports show 2025 revenue of about 5.9 billion renminbi and overseas monthly active devices of about two hundred forty-five million, with overseas paid users growing rapidly (光明网, 2026). Kingsoft embeds AI in document processing and expands incrementally through internationalization, displaying a competitive logic distinct from pure collaboration platforms.

### 3.3 Common features of the market structure

Despite the different markets, the international and Chinese landscapes share several features.

First, high concentration. At home and abroad, a few platforms take most of the market, which is directly related to the network effects and high switching costs of collaboration software and confirms the theoretical expectation of Chapter 2. Second, AI enters as an added-value layer rather than an independent substitute. Platforms generally embed AI in existing suites and charge through add-on subscriptions or tiered plans rather than letting AI products independently replace the original ecosystem, which helps convert model capability into ecosystem stickiness. Third, pricing tends toward layered and hybrid models. Baseline subscriptions, advanced features and usage metering are combined, so platforms both maintain stable revenue and provide entry points for customers with different willingness to pay.

### 3.4 A preliminary answer to the central question

The market structure provides preliminary evidence for the central question: despite the sharp fall in model prices, the market has not moved toward fragmentation and frequent switching but remains highly concentrated. This suggests that model-level cost competition has not directly translated into the free flow of customers, and platform stickiness comes mainly from the ecosystem rather than the model. To confirm this, the next chapter dissects the specific composition of the ecosystem moat.

## 4 The mechanisms of the ecosystem moat

### 4.1 Data accumulation and data gravity

The first layer of the ecosystem moat is the continuous accumulation of data and its gravity effect. Documents, emails, meeting records, approval processes, communication histories and business data that enterprises generate on a platform keep accumulating over time. These data are not merely static storage but become the fuel for AI functions: the platform provides retrieval, summarization, question answering and automation based on the customer’s own data, and the richer the data, the more closely AI output fits the business and the deeper the customer’s dependence.

Data gravity produces a double lock-in here. First, the larger the data scale and the more applications built around it, the more content must be moved and converted in migration; second, AI’s dependence on historical data means that even a stronger new platform cannot immediately provide an equally tailored experience without that history. The model can therefore be replaced, but the temporal dimension and context of data cannot be copied—a barrier that model commoditization cannot directly remove.

### 4.2 Workflow embedding

The second layer is the platform’s embedding in actual workflows. When an organization builds approvals, project management, document collaboration, meetings and customer communication on one platform, the platform changes from a tool into the infrastructure of organizational operation. Workflows are highly contextual, connect across roles and are often customized and refined over long periods, containing a great deal of tacit organizational knowledge.

The cost of migrating workflows is far higher than that of migrating files. Firms must redesign processes, rebuild automation rules, reassign permissions and adapt all relevant employees to new ways of collaborating, while facing business interruption and efficiency loss. As industry analysis stresses, the SaaS layer is stickiest precisely because business processes and team habits unfold entirely around the way one product works (Slickrock, 2026). Falling model prices do not change the migration cost of these processes and therefore cannot shake this layer.

### 4.3 Identity and permission systems

The third layer is the centralized management of identity and permissions. Modern office platforms generally provide single sign-on, unified identity, role permissions and access control, integrating employee accounts, devices, applications and data access in one place. The identity system is the hub of the entire IT architecture, and once an enterprise builds identity authentication on a platform, all internal systems configure trust relationships around it.

Migration of the identity layer carries special risk because it involves access security and compliance. Reconfiguring an identity provider, rebuilding trust relationships and migrating accounts and permissions can cause access interruption or security vulnerabilities through any oversight. This makes identity one of the components least willingly changed and explains why platforms place such emphasis on identity management as the core of the ecosystem.

### 4.4 Application integration and the third-party ecosystem

The fourth layer is broad application integration and the third-party ecosystem. Through open interfaces, application marketplaces and prebuilt connectors, platforms let enterprises connect business systems, industry applications and third-party services within one environment. Every integration is a dependency and a switching cost; when integrations number in the dozens or hundreds, migration means reconstructing the entire connection architecture.

Indirect network effects operate here: the more platform users, the more developers and third-party applications are attracted, and the richer the applications, the stronger the platform’s attraction, forming a positive cycle. This layer of ecosystem is the result of long accumulation, and competitors cannot replicate an integration network of equal breadth in the short term even with a leading model.

### 4.5 Network effects and usage habits

The fifth layer is collaboration networks and usage habits. The connections among internal employees, external customers and partners on one platform constitute a direct network effect, and leaving means severing those connections. At the same time, the muscle memory, operating habits and collaborative tacit understanding employees develop over long use form a relational switching cost; changing platforms requires everyone to relearn, with short-term productivity loss.

### 4.6 The layered structure and mutual reinforcement of the moat

Taken together, the ecosystem moat displays a clear layered structure: data and workflows form the core, identity and integration form the skeleton, and networks and habits form the periphery, each reinforcing and locking in the others. Data support the AI experience, workflows bind organizational operation, identity unifies trust, integration extends the ecosystem boundary, and network effects and habits raise the combined cost of leaving.

This structure explains the central observation: model-level cost competition acts on the bottom, most easily replaceable components, while the main body of the moat lies in the middle and upper layers, whose value does not diminish as model prices fall and instead becomes more prominent after model commoditization. The next chapter turns to the model layer itself, reconstructing the facts and mechanisms of the API price war so as to define precisely the real scope of cost competition.

## 5 Model-service cost competition: the facts and mechanisms of the API price war

### 5.1 The timeline of the price war

The rapid fall in model API prices has been one of the most striking industrial phenomena since 2024, and its key nodes can be reconstructed from public reports.

May 2024 was a turning point. DeepSeek released the V2 model, cutting API prices to an industry low of one renminbi per million input tokens and two for output, which immediately triggered a chain reaction. That month, ByteDance’s Volcano Engine released Doubao, with its main model priced at about 0.0008 renminbi per thousand tokens for enterprises, claiming to be about ninety-nine percent cheaper than the industry average; on May 21, Alibaba Cloud announced that its main Qwen-Long model’s input price would fall to about 0.5 renminbi per million tokens, a reduction of about ninety-seven percent, and within hours Baidu made two of its main ERNIE models free outright, with other vendors following at maximum reductions of eighty to ninety-seven percent and some lightweight models opened for free (36氪, 2024b, 2024a; 光明网, 2024).

Over the following two years, prices kept falling. By 2026, Xiaomi pushed MiMo-Flash to the extreme of one renminbi per million tokens, DeepSeek again cut Flash-series pricing, and vendors such as Zhipu kept lightweight models in the thin-margin range, while international vendors adjusted prices across product lines and very low API quotes appeared for a time (新浪财经, 2026).

### 5.2 From cuts to increases: the reversal of the cycle

Notably, the one-sided decline did not continue linearly. Industry reports in 2026 showed a clear wave of price increases; a tally of pricing across seventeen vendors found more than seventy percent raising prices, and the description “the era of rock-bottom prices ends and the bill starts to speak” became common (36氪, 2025). The reversal has an economic logic: extremely low prices primarily served the strategic goal of seizing the market and attracting developers, and once the industry structure stabilized and compute and operating costs could no longer be covered by subsidies, prices returned to sustainable levels.

This cycle matters for the analysis because it shows that model prices are not an exogenous variable falling monotonically but the joint product of vendor strategy and cost structure. Building a moat analysis on the assumption that models will become infinitely cheap is unreliable; yet even if prices rebound, the substitutability and standardization of the model layer remain significantly higher than those of the ecosystem layer, and this structural judgment is unaffected by short-term price fluctuations.

### 5.3 The techno-economic basis of the price decline

The price war was made possible by a techno-economic basis. First, inference efficiency rose as model-architecture optimization, quantization, compression and inference engineering lowered the compute consumption per token. Second, scale effects allowed large vendors to spread fixed costs through large-scale compute clusters and high utilization. Third, learning curves and competitive pressure made vendors willing to accept short-term thin margins or even losses in exchange for developer ecosystems and market share, treating the API as an entry point that draws customers into the larger ecosystem.

It should be noted that API price cuts are often part of platform strategy: using low-priced models to attract developers and enterprises, then guiding them toward bound cloud services, data tools and office suites. This means that low prices at the model layer are sometimes precisely a means for platforms to expand ecosystem lock-in rather than a force weakening it. This dialectical relationship is an important insight of the paper.

### 5.4 The competitive implications of the price war

Taken together, model cost competition produces two effects in opposite directions.

On one hand, it significantly lowers the threshold for obtaining model capability and weakens the barrier on the single dimension of model performance, giving customers more choices at the model layer and allowing new entrants to obtain strong capability at low cost. On the other hand, it pushes competition and value creation to higher layers: when models are both cheap and converging, differentiation can only come from data, workflows, identity, integration and the agent ecosystem, which are precisely the harder-to-migrate components of the moat.

The real scope of model cost competition is therefore limited and clear: it commoditizes the model itself but does not commoditize the ecosystem built around the model. The next chapter directly analyzes how model commoditization erodes technical barriers and where the boundary of that erosion lies.

## 6 Model commoditization and the erosion of technical barriers, and its boundary

### 6.1 The meaning of commoditization

Commoditization is the process by which a product or service, as supply increases, features converge and standardization spreads, loses differentiation and sees prices move toward cost, so suppliers can no longer earn above-normal profits from it. The model layer has displayed typical commoditization over the past two years: multiple vendors offer large models with similar capabilities, open-source models narrow the gap with closed-source ones, standardized API interfaces lower the technical threshold for replacement, and prices fall rapidly under competition.

What commoditization directly weakens is the differentiation barrier based on model performance. When customers can obtain models of similar capability at very low cost, “whose model temporarily leads” is no longer a stable long-term advantage, because the lead is quickly caught up and switching models is technically relatively easy.

### 6.2 Capability convergence and multi-model choice

An important manifestation of model commoditization is that platforms begin to offer multi-model choice. Rather than binding to a single model, office platforms allow customers to switch among different models or make model choice a product feature. The trend has a dual meaning: on one hand, it acknowledges the substitutability of models, and platforms no longer treat “exclusive ownership of a model” as the core selling point; on the other hand, it is also a retention strategy—by letting customers choose models flexibly within the same ecosystem, the platform absorbs the demand to “change models” internally, preventing customers from flowing to competing platforms.

This reveals a key mechanism: the substitutability at the model layer is guided to be absorbed within the ecosystem, which instead consolidates platform-level stickiness. Customers gain the freedom to choose models but not the freedom to leave the platform.

### 6.3 The real boundary of barrier erosion

It is necessary to define precisely what model commoditization erodes and what it does not.

The eroded parts include the temporary lead in model performance, the exclusive value of a single model and the pricing power based on model scarcity. These barriers have a short half-life and can be quickly replicated. The parts not eroded include the temporal accumulation and context of data, customized workflows, identity and permission systems, broad integration networks, collaboration networks and usage habits. These do not depend on a specific model and instead become the more critical sources of differentiation once models are replaceable.

Model commoditization therefore changes the shape of the moat rather than its existence. Platform defense shifts from “I have a stronger model” to “I control your data, processes and connections,” the latter being harder to replicate and harder to weaken directly through technological progress.

### 6.4 The impact on platform strategy

This change pushes the strategic focus of platforms upward. Platforms reduce their dependence on a single model’s performance and instead invest in data tools, agent platforms, integration ecosystems and identity services, treating the model as a replaceable component and the ecosystem as the true product. For customers, this means that when evaluating suppliers they must examine data portability, workflow openness and exit costs rather than only model capability and price.

Under the pressure of model commoditization, the most prominent active response of platforms is a new round of ecosystem building around agents and deep binding. This is the subject of the next chapter.

## 7 Platform responses: Agents, deep binding and multi-model choice

### 7.1 From models to agents: the migration of the competitive focus

As model capability converges and prices fall, platforms shift the competitive focus from “providing models” to “providing agents.” An agent is a software system able to perceive tasks, invoke tools, execute multi-step workflows and autonomously complete goals, and it naturally requires access to enterprise data, applications and business systems. This shift has profound implications for the moat: the model is a replaceable component, whereas the agent must be deeply embedded in a specific working environment, and its value and lock-in effect are far higher than those of the model itself.

The more deeply an agent enters business processes, the more it depends on the identity, data connections and tool invocation the platform provides, and the harder it is for customers to migrate it wholesale to other platforms. The agent strategy is therefore essentially an effort by platforms to rebuild a high-stickiness layer after model commoditization, pulling competition back from replaceable intelligence to the hard-to-migrate ecosystem structure.

### 7.2 The mechanisms of deep binding

Platforms strengthen deep binding through several mechanisms. First, they integrate AI seamlessly with native applications, letting intelligent capability appear directly in documents, email, meetings and collaboration so users need not switch tools, thereby raising the stickiness of usage habits. Second, they build platform-specific tool invocation and automation capabilities, so the services agents invoke run within the same ecosystem. Third, they bundle advanced AI functions with cloud services, storage and identity, forming combined dependencies.

The common effect of these mechanisms is that customers receive not an independently detachable model but an entire working system organized around the platform. As noted earlier, genuine lock-in comes from the accumulated weight of proprietary APIs, custom formats, deep integration and operational habits, and the agent strategy further increases the weight of this accumulation.

### 7.3 The dual nature of multi-model choice

As noted, multi-model choice is an important platform strategy and must be viewed dialectically. For customers it does bring flexibility in choosing different models within the same platform, lowering the risk of being bound to a single model. For platforms, however, it is simultaneously a retention tool: by meeting customer demand for model diversity, it converts the potential “leave the platform to change models” into “stay on the platform and switch models,” thereby turning model-level substitutability into ecosystem-level stickiness.

The spread of multi-model choice therefore does not mean platform lock-in weakens. Whether customers truly retain freedom depends not on whether they can change models within the platform but on whether they can migrate data, processes and agents wholesale out of the platform at low cost, which involves portability and interoperability and is also the focus of regulation.

### 7.4 The internal tension in platform strategy

There is an internal tension in platform responses. On one hand, open model choice and standardized interfaces help attract developers and customers and expand the network; on the other, excessive openness weakens differentiation and lock-in, so platforms have an incentive to retain proprietary deep integration on top of open standards. This balance of “open on the surface, binding at depth” is the key to understanding platform behavior.

The strategic choices of platforms ultimately face the rational assessment of customers and the constraints of regulators. The next chapter turns to enterprise customers, analyzing how they identify lock-in risk, preserve exit options and improve bargaining power.

## 8 Enterprise lock-in risk assessment and bargaining decisions

### 8.1 A framework for assessing lock-in risk

When choosing an AI office platform, enterprises should treat lock-in risk as an evaluation dimension equal to functionality and price. Drawing on the moat layers above, it can be assessed from several angles: whether data are stored in open formats and can be fully exported; whether workflows and automation rules are portable; whether identity authentication rests on open standards; whether agents and integrations depend on proprietary interfaces; and how much time, expense and business interruption migration requires.

The lock-in assessment framework proposed in academic and industry research typically computes dependency through weighted factors, including service costs, data-migration expenses, security and compliance, scalability and technical integration (Research, 2021). Enterprises can use such methods to quantify supplier dependence before procurement rather than discovering high costs at the point of exit.

### 8.2 Exit strategy and data outlets

The key to preserving exit freedom is to agree on exit arrangements at entry. Enterprises should specify in the contract data-export rights, export formats, migration-assistance obligations and the exit transition period, and avoid storing core data in non-migratable proprietary formats. Industry experience widely recommends negotiating exit strategy upfront and ensuring clear data outlets and limits on long-term lock-in clauses (CloudNuro, 2026).

At the technical level, enterprises can adopt a portable architecture, building core data and business logic on open standards so the platform acts more as a replaceable runtime environment, thereby reducing technical coupling in migration.

### 8.3 Multi-platform and diversification strategies

To reduce single-platform dependence, enterprises can pursue multi-platform or hybrid strategies: using different suppliers in different business scenarios, avoiding the concentration of data, identity and processes in one vendor, and preserving integration capabilities with multiple platforms so switching remains practically feasible. This adds some management complexity but significantly raises bargaining power and risk resilience.

### 8.4 The sources of bargaining power

Enterprise bargaining power comes from several sources: the realistic existence of alternative suppliers, controllable migration costs, portable data and processes, and exit clauses retained in the contract. When an enterprise can credibly demonstrate that leaving is feasible, platforms find it harder to extract customer value through price increases or tighter terms. Conversely, once deep binding forms, bargaining power shifts markedly toward the platform.

### 8.5 A full-cost perspective on procurement

When comparing platforms, enterprises should adopt a full-cost perspective, looking not only at explicit subscription prices but also accounting for migration costs, training costs, lock-in risk and possible future price increases. A platform with a lower nominal price but severe lock-in may carry a higher long-term total cost than a slightly pricier but highly portable option. This paper offers no specific procurement advice but emphasizes that decisions should rest on full-cycle, risk-adjusted cost assessment.

Beyond enterprise self-selection, regulators are systematically lowering switching barriers through institutional arrangements. The next chapter discusses the regulatory response.

## 9 Regulatory response: Portability, interoperability and market competition

### 9.1 Why lock-in calls for regulation

High switching costs and network effects can lead to market foreclosure: once customers cannot easily leave, dominant platforms can raise prices, lower innovation incentives and block new entrants, constituting a market failure in the competition-law sense. Even if individual enterprises recognize lock-in, they cannot by themselves change structural technical dependence through negotiation, so regulation is needed to lower switching costs systematically through portability and interoperability rules.

### 9.2 The EU Data Act

The EU Data Act is representative legislation in this direction, imposing portability obligations on cloud and data-processing services, requiring support for customers to migrate data and switch providers conveniently, and restricting contract terms that impede switching (European Union, 2023). Its institutional logic turns data outlets from voluntary supplier commitments into mandatory legal obligations, thereby weakening data lock-in. Together with the data-portability right under the GDPR, the EU builds a framework of migration rights covering both personal and enterprise data.

### 9.3 The UK CMA investigation

The UK Competition and Markets Authority opened a formal investigation into switching barriers in the cloud-services market, examining whether dominant suppliers restrict competition through technical and contractual barriers (Competition and Markets Authority, 2023; Singh, 2026). The significance of such investigation lies in using competition enforcement to identify and correct structural lock-in rather than relying on individual disputes.

### 9.4 Interoperability and open standards

Beyond portability, regulators promote interoperability and open standards, requiring different platforms to connect and exchange data through standard interfaces and reducing dependence caused by proprietary APIs. Open standards lower switching costs at the integration layer, so third-party applications and enterprise systems need not be bound to a single platform.

### 9.5 The balance and limits of regulation

Regulation must balance reducing lock-in against encouraging innovation. Excessive mandates may weaken platforms’ incentives to invest in ecosystems, and compliance costs may be passed to customers; insufficient regulation may allow market foreclosure. Regulation therefore usually focuses on data outlets, switching assistance and open standards rather than directly intervening in platform business models. Moreover, technology evolves faster than rules, and regulatory frameworks need to remain technology-neutral and dynamically adaptive.

Having understood the institutional logic of regulation, the next chapter compares the evolving paths of moats and cost competition under different market conditions through scenario analysis.

## 10 Scenario analysis: three paths of moat evolution

### 10.1 Scenario 1: open standards spread and the moat weakens

The first scenario is one in which open standards and portability rules are widely implemented, the migration costs of data, identity and workflows fall significantly, and models continue to commoditize. Under this condition customers can switch platforms at low cost, competition returns more to functional experience and price, and the structural lock-in of platforms weakens. Its drivers include mandatory portability legislation, mature interoperability standards and the openization of customer architecture. Signals to watch are the degree of automated data migration, the spread of open identity standards and the diffusion of enterprise multi-platform strategies.

### 10.2 Scenario 2: agents bind deeply and the moat strengthens

The second scenario is one in which agents embed deeply in business and platforms strengthen binding through exclusive data connections and tool invocation, so ecosystem lock-in rises rather than falls. Although models are replaceable, the deep coupling of agents with organizational processes makes wholesale migration harder, and competition further concentrates toward ecosystems. Its drivers are the proprietarization of agent platforms, platforms’ continued control over data and identity, and customers’ acceptance of deeper binding in pursuit of automation. Signals are the degree to which core enterprise processes depend on a single platform’s agents and the expansion of proprietary tool-invocation interfaces.

### 10.3 Scenario 3: layered differentiation across customer groups

The third and most likely scenario is market layering: large organizations preserve a high degree of freedom through multi-platform strategies and bargaining power, while small and medium enterprises and resource-constrained customers, due to cost and capability limits, are more inclined to accept the deep binding of integrated platforms, producing a divergence in lock-in degree across customer groups. This scenario combines the first two mechanisms and suggests that regulators need to pay particular attention to the switching capability of vulnerable customers.

### 10.4 Scenario comparison and decision implications

The three scenarios are not mutually exclusive but depend on the interaction of technology, strategy and regulation. For enterprises, regardless of the scenario, preserving data portability, avoiding deep binding in proprietary formats and retaining exit options are robust strategies. For regulators, the focus is to prevent lock-in from evolving in an adverse direction through portability and interoperability, especially protecting customers with weak bargaining power. For platforms, long-term competitiveness is more likely to rest on the network value of an open ecosystem than on pure lock-in rents.

Scenario analysis provides a dynamic perspective for the final conclusion. The next chapter synthesizes the whole paper to present conclusions and implications for management and governance.

## 11 Unit economics and total cost of ownership of model services

### 11.1 Why unit economics must be unpacked

To understand the sustainability of the model price war and its effect on the platform moat, one cannot stop at list prices but must unpack the unit economics of model services—the cost structure of providing a unit of inference—and the total cost of ownership of using a platform. This analysis helps distinguish strategic low prices from sustainable costs and avoids mistaking short-term subsidies for a long-term equilibrium.

### 11.2 The composition of inference costs

Model-service costs have several components. Compute costs, including the purchase or rental of accelerators such as GPUs and data-center power and cooling, are the main variable cost of inference, and their unit level changes with chip efficiency, utilization and model optimization. Fixed costs include model research and development, training investment, platform building and personnel, which must be spread across large volumes of calls. Operating costs include bandwidth, storage, reliability assurance and security compliance.

The mechanism by which unit inference costs fall with scale and efficiency is precisely the supply-side basis of the price war: quantization, distillation, batching and inference optimization lower per-token compute consumption, while high utilization spreads fixed costs. But these declines have physical and engineering boundaries and cannot continue indefinitely, which also explains the 2026 return of prices to sustainable levels.

### 11.3 The asymmetry of fixed and marginal costs

Model services exhibit a typical high-fixed-cost, low-marginal-cost structure. Training and R&D investment is large, while the marginal cost of an additional call is relatively low. Two consequences follow: vendors have strong incentives to cut prices to expand usage and spread fixed costs; and when multiple vendors bear similar high fixed costs and compete in a commoditized market, prices are pushed toward marginal cost, making fixed costs hard to recover and driving industry consolidation. Together with network effects this points toward market concentration, further supporting the structural judgment about moats.

### 11.4 The total cost of ownership for enterprises

For enterprise customers, total cost of ownership extends well beyond subscription fees. It includes explicit subscription and usage charges; migration and implementation costs; employee training; integration development; and the lock-in-driven risks of future price increases and exit costs. Incorporating these, the actual cost structure differs greatly from the price quote alone.

An important analytical conclusion is that falling model API prices mainly lower the “intelligence capability” component of total cost of ownership, while implementation, integration, training and migration costs are relatively rigid and may even rise as agents become more complex. The reduction in total cost from model price cuts is therefore smaller than the decline in token quotes, which explains from a cost perspective why customers do not migrate easily when models become cheaper.

### 11.5 The meaning of cost analysis for moat judgment

Unit economics and total-cost analysis strengthen the core argument at two levels. For vendors, high fixed costs and commoditized competition drive concentration and ecosystem competition, and models alone cannot sustain profits. For customers, rigid non-model costs and migration costs form the economic basis of stickiness. The next chapter examines how the rise of open-source models further changes the landscape.

## 12 The rise of open-source models and its impact on platform structure

### 12.1 The capability catch-up of open-source models

Open-weight large models rapidly narrowed the gap with closed-source frontier models over the past two years, enabling enterprises to obtain models of similar capability under open licenses and to deploy and fine-tune them independently. This change reinforces model-layer commoditization: customers no longer must rely on closed-source APIs, the ways of obtaining models become more diverse, and the pricing power of closed-source models is continuously constrained by open-source alternatives.

### 12.2 The mechanism by which open source constrains prices

Open-source models provide a computable cost reference: enterprises can compare the cost of calling a closed-source API with the total cost of self-deploying an open-source model, thereby setting a de facto ceiling on closed-source prices. This constraint is an important external driver of the price war and a competitive force preventing model prices from staying long above sustainable levels.

### 12.3 The dual impact of open source on platforms

The impact of open source on office platforms is dual. It weakens platforms’ exclusive hold on models, and customers can in principle connect open-source models to any working environment, lowering entry barriers at the model layer. Yet open source does not automatically provide data, workflows, identity and integration, and enterprises self-deploying open-source models still bear operations, tuning and application-development costs, which mature platforms precisely provide. Open source therefore weakens model barriers but may make platform ecosystem value more prominent—when models are freely available, the genuinely scarce capability is organizing models into the business.

### 12.4 The combined strategy of open source plus platform

In practice, more enterprises adopt a combination of “open-source models plus platform capability”: using open-source models for scenarios they can control autonomously and platforms for integration, identity, collaboration and agent management. This combination lowers model dependence while exploiting ecosystem convenience, a compromise balancing cost, autonomy and efficiency that also echoes the multi-platform strategy.

### 12.5 Business models and governance of open-source ecosystems

Open source does not mean an absence of business logic; vendors typically earn revenue through managed services, enterprise support, toolchains and ecosystem integration, again directing value from model weights toward services and ecosystems. At the same time, the open diffusion of open-source models raises new problems of security, compliance and responsibility allocation that require governance, which resonates with other topics in this project such as the biosecurity governance of open models.

## 13 Comparative platform ecosystems and governance models in China, the US and Europe

### 13.1 The US: market primacy and ex post enforcement

The US model is characterized by market drive and innovation priority, with relatively little ex ante constraint on platform business models and reliance mainly on competition-law ex post enforcement and agency regulation. Its advantage is large innovation space and fast ecosystem evolution, at the cost that lock-in and concentration are often examined only after they form, and customer portability guarantees are relatively limited. In this environment platform moats form more through market competition and ecosystem expansion.

### 13.2 The EU: rules first and portability guarantees

The EU model is characterized by rules first and rights protection, setting ex ante portability, interoperability and competition obligations through the Data Act, GDPR, AI Act and digital-market rules to actively lower switching costs. Its advantage is strong institutional constraint on lock-in, at the cost of higher compliance costs and possible effects on innovation pace. The shape of moats in the EU is therefore more shaped by open standards.

### 13.3 China: industrial policy combined with platform regulation

The Chinese model combines industrial policy, platform regulation and a concentrated market, both promoting the industrial development of collaborative office and digitalization and regulating through data-security, personal-information-protection and platform-governance rules. The market is highly concentrated on leading platforms, while regulators continuously intervene in data security, interconnection and user rights. In this model platform ecosystems are large and strongly sticky, while the interconnection orientation of regulation places some constraint on lock-in.

### 13.4 A logical comparison of the three models

The three models reflect different trade-offs among innovation, competition and protection: the US trusts the market more, the EU trusts rules more, and China emphasizes coordinated industrial development and regulation. They shape different moat strengths and switching costs, but all face the same structural problem: network effects and high switching costs naturally tend toward concentration, and society needs to balance the efficiency of concentration against the risk of lock-in.

### 13.5 Cross-domain implications for enterprises and platforms

For enterprises operating across borders or regions, different governance models mean different portability guarantees and compliance requirements, and platform choice needs to be combined with regional rules. For platforms, understanding the differences helps design ecosystem strategies acceptable to regulators and customers.

## 14 Data assets, data flywheels and data sovereignty

### 14.1 Data as the core asset of platforms

Against model commoditization, data replaces models as the core asset of platforms. The customer data, interaction data and business data platforms hold determine the fit of AI functions and the execution capability of agents. Unlike replaceable models, data possess temporal irreversibility: historical data cannot be regenerated in the short term, and long accumulation forms a natural first-mover advantage.

### 14.2 The data-flywheel mechanism

Platforms self-reinforce through a data flywheel: more users produce more data, more data train and optimize a better AI experience, and a better experience attracts more users, further increasing data. This positive feedback stacks with network effects to form a powerful centralizing force. The lock-in of the data flywheel does not depend on model performance and therefore remains effective as models become cheaper, strengthening even as AI’s dependence on data deepens.

### 14.3 Data quality and domain knowledge

The value of data lies not only in quantity but in quality, structure and domain context. High-quality business data, annotated professional knowledge and organization-specific process data are harder to obtain than general data and provide stronger differentiation. This explains why platforms invest heavily in data governance, knowledge management and industry templates, tools that both improve customer experience and deepen data accumulation.

### 14.4 Data sovereignty and customer control

As data value rises, data sovereignty becomes a focus of bargaining between customers and platforms. Enterprises care whether their data can be used by platforms for training, whether they can be fully recovered, and how storage location and access rights are arranged. Regulators strengthen customer control over data through data-protection and portability rules, constraining platforms from using customer data unilaterally. Enterprises should specify data ownership, scope of use and post-exit data return and deletion in the contract.

### 14.5 The relationship between data governance and moats

Data-level analysis shows that model cost competition cannot weaken the value of data assets and instead makes data barriers more critical. The moats platforms build around data flywheels and data governance are more durable than model performance.

## 15 Agent economics and the reshaping of organizational processes

### 15.1 The cost and value structure of agents

The economic nature of agents differs from model calls. Models are billed by token, while agents execute complete tasks, often requiring multi-round reasoning, tool invocation and system access, and their cost is a combination of compute, integration and reliability assurance. Their value appears as replacing or augmenting manual processes, shortening task cycles and reducing labor input. Evaluating agents requires comparing end-to-end task costs with labor costs rather than looking only at model unit prices.

### 15.2 Reliability, errors and governance costs

The more autonomous agents become, the more important reliability and error control are. Erroneous agent operations can cause business loss, data errors or compliance risk, so supervision mechanisms, permission boundaries, human review and rollback capabilities are needed, and these governance costs form an important part of total agent ownership cost. Platforms that provide mature reliability and governance tools gain differentiation and further deepen customer dependence.

### 15.3 The reshaping of organizational processes by agents

Agents are not merely tools but drive process restructuring: standardized, automatable tasks are taken on by agents, and human roles shift toward supervision, judgment and exception handling. This change requires organizations to redesign processes, permissions and positions, and the reshaped processes deeply bind the agent platform supporting them, so migration means redesigning the entire way the organization operates, extending lock-in from the technical to the organizational layer.

### 15.4 Ecosystem lock-in of agent platforms

Agent platforms typically provide development frameworks, tool connectors, identity integration and management consoles, and the more agents an enterprise builds on them, the more process assets and connections accumulate and the higher migration costs become. This is the high-stickiness platforms deliberately build after model commoditization and the concentrated expression of the upward shift of the moat.

### 15.5 Principles for evaluating agent value

Enterprises should evaluate agents by end-to-end task value and reliability rather than demonstration effects; include governance and supervision costs; avoid single binding of core processes without exit standards; and require agents built on portable standards and open interfaces.

## 16 How industry and scenario differences shape the moat

### 16.1 Knowledge-intensive industries

In knowledge-intensive settings such as consulting, law, technology and R&D, documents, retrieval, analysis and collaboration are core work, and the value of platform data accumulation and workflow embedding is highest, with the deepest agent applications. Such industries are sensitive to AI capability but also most dependent on historical knowledge and context, and the platform data-flywheel effect is significant with strong customer stickiness.

### 16.2 Regulated industries

In regulated industries such as finance, healthcare and government, compliance, security, audit and data sovereignty requirements are very high, and platform identity management, permission control, audit logs and compliance capabilities become key decision factors. Customers value reliability and compliance certification over model price, and once validated and embedded in processes, the compliance cost and risk of migration are very high, forming strong lock-in. Regulatory strictness instead raises entry barriers and strengthens the moats of certified platforms.

### 16.3 Manufacturing and frontline settings

In frontline settings such as manufacturing, retail and logistics, platform competition focuses on field collaboration, task scheduling, device connectivity and mobile office, with workflows deeply coupled to specific business systems. Integration dependence and industry knowledge form barriers, general platforms require industry adaptation, and vertical capabilities and ecosystem connections become sources of differentiation.

### 16.4 The divergence between SMEs and large enterprises

Large enterprises have multi-platform, self-build and bargaining capabilities with relatively controllable lock-in; small and medium enterprises have limited resources and weak IT capacity and prefer integrated, out-of-the-box platforms, depending more deeply on a single supplier and being more exposed to lock-in and price increases. This divergence calls for differentiated treatment in regulation and platform policy to protect the switching capability of vulnerable customers.

### 16.5 Theoretical implications of scenario differences

Industry analysis shows that moat strength and composition vary with scenario: the greater the dependence on data and knowledge, the higher the compliance requirements and the deeper the process coupling, the stronger platform stickiness, while model price generally carries limited weight in these decisions. This again confirms from a scenario perspective the core judgment that model cost competition has limited effect and ecosystem barriers dominate.

## 17 Game-theoretic analysis of platform competition and customer decisions

### 17.1 The game structure between platforms and customers

The platform-customer relationship can be modeled as a dynamic game under incomplete information. Customers cannot fully observe future prices, service and lock-in at entry, while platforms have incentives to promise openness and low prices during acquisition and adjust terms after dependence forms. Anticipating this, customers demand credible commitments such as contract exit clauses, open standards and data outlets to constrain ex post platform behavior.

### 17.2 The credibility of commitments

The core insight of game theory is that only credible commitments influence behavior. Unilateral platform promises are not binding; genuinely credible are contractual migration obligations, technical architectures based on open standards and regulator-mandated portability rules. This explains why both enterprises and regulators emphasize institutionalizing openness and exit rather than relying on platform goodwill.

### 17.3 The competitive game among platforms

Competition among platforms is likewise strategic. Price cuts, model choice and ecosystem openness are both means of contesting customers and strategic responses to rivals. Under high fixed costs and network effects, competition tends toward concentration, with a few platforms gaining advantage through ecosystem scale, and a pure model price war is hard to sustain, consistent with the price cycle and consolidation judgments above.

### 17.4 Repeated games and reputation constraints

In long-term repeated transactions, reputation becomes a mechanism constraining platforms: a platform that abuses lock-in and harms customer interests affects future acquisition and market trust. But reputation constraints weaken in highly concentrated markets where customer exit is difficult, so competition law and portability rules are needed as supplements rather than relying on self-discipline.

### 17.5 Management implications of game analysis

For enterprises, game analysis emphasizes changing the strategic position through credible exit arrangements and open architecture, avoiding loss of bargaining power after lock-in forms. For regulators, it shows that the role of institutions is to change game rules and make customer exit threats credible, thereby constraining ex post opportunism.

## 18 The impact of technological evolution on future competition

### 18.1 Long-term trends in inference cost

Continuing improvement in inference efficiency is the technical basis for falling model prices, but cost declines have boundaries and there is layering between frontier capability and low-cost models. The future landscape may show a two-tier structure of “frontier high-capability models” alongside “low-cost standardized models”: the former serve complex tasks and high-value scenarios, while the latter support large-scale, routine intelligence. Platforms need to cover both, and customers match different-cost models to tasks.

### 18.2 The rise of on-device and edge computing

The development of on-device and edge inference lets some intelligent capability run locally, reducing reliance on the cloud and changing data flows and privacy structures. This may weaken pure cloud lock-in, but edge capability still needs to combine with platform identity, collaboration and management systems, and platforms are bringing edge capability into the ecosystem through device-cloud integrated architectures, so it changes the distribution of capability rather than necessarily the ecosystem-dominant relationship.

### 18.3 New paradigms and technical-route uncertainty

AI technical routes continue to evolve rapidly, and new architectures and training paradigms may change current cost and capability structures. This uncertainty means any moat judgment based on current technology must remain open, and the long-term advantage of platforms is more likely to come from adaptive ecosystems and organizational capability than from binding specific technology. Avoiding deep lock-in to a single technical route and preserving architectural elasticity is a robust strategy.

### 18.4 The dialectical relationship between technological evolution and moats

Overall, technological progress may lower some barriers (models, edge) while creating new high-stickiness layers (agents, data, device-cloud management). Moats do not disappear with progress but migrate with the value center. Understanding this helps avoid the simple judgments that “technology inevitably dismantles platforms” or “platform lock-in is unshakable.”

## 19 Customer retention mechanisms and lifecycle management

### 19.1 The economics of acquisition and retention

The economics of subscription platforms depend heavily on customer lifetime value. The cost of acquiring a new customer is usually significantly higher than retaining an existing one, so platforms have strong incentives to raise retention through product stickiness and switching costs. This helps explain why platforms design data accumulation, workflow embedding and ecosystem integration, mechanisms that are both sources of customer value and tools for retention.

### 19.2 Product mechanisms of retention

Platforms raise retention through multiple product mechanisms: letting data and history accumulate continuously and raising migration costs; concentrating daily workflows in one environment and reducing switching needs; binding collaboration relationships through network effects; and enhancing usage habits through personalized, intelligent experience. These stack to form the micro-realization of the moat.

### 19.3 The deepening of lock-in over the lifecycle

Across the customer lifecycle, lock-in often deepens over time: early on, data and processes are few and migration relatively easy; as years of use increase, data, integration, customization and habits accumulate and switching costs rise nonlinearly. Preserving exit options is therefore most important early, while long-term customers more need contract and regulatory guarantees.

### 19.4 Churn management and its reverse use by customers

Platforms manage customer departure through churn warning and retention mechanisms, while customers can rationally use the process to secure better terms when signaling migration intent. But genuine bargaining power still depends on whether exit is practically feasible rather than negotiation skill alone, returning to the importance of portability and open architecture.

## 20 Financial analysis of the platform business model

### 20.1 The stability and value of subscription revenue

SaaS subscription revenue is predictable and recurring, and capital markets typically assign it high valuations, incentivizing platforms to prioritize retention and expanded customer value over short-term sales. Model capability is packaged into subscriptions and added-value layers as a component of stable revenue rather than sold once as a commodity.

### 20.2 Platform cost structure and scale effects

Platforms bear high R&D and fixed costs, but marginal service costs are low, and as customer scale expands fixed costs are spread and margins improve. This scale effect, together with network effects, drives market concentration and explains why platforms can absorb short-term low prices at the model layer and support them through overall ecosystem profitability.

### 20.3 Value layering and usage metering

Platforms generally use a hybrid model of baseline subscription plus advanced features plus usage metering, both securing stable revenue and capturing incremental income from high-value customers and high-load scenarios. The layered Copilot pricing and metering of agents and advanced AI usage are expressions of this financial logic.

### 20.4 How financial logic shapes competitive behavior

The financial structure determines competitive behavior: under pressure from model commoditization, platforms sustain revenue growth by raising retention, expanding ecosystems and deepening binding rather than relying on model premiums. This confirms from a financial perspective the upward shift of the moat and ecosystem dominance.

## 21 The strategic choice between ecosystem openness and closure

### 21.1 The trade-off between openness and closure

Platforms face a fundamental trade-off. Opening interfaces, supporting standards and offering multi-model choice help attract developers, expand networks and gain customer trust; but excessive openness weakens differentiation and lets rivals free-ride. Closure strengthens lock-in and profits but may trigger regulatory intervention and customer caution. In practice platforms mostly adopt a hybrid of “open on the surface, binding at depth,” retaining proprietary integration and data capability atop standard interfaces.

### 21.2 Openness as a competitive strategy

Openness itself can be a competitive strategy: challenger platforms attract customers locked into dominant platforms through open standards and lower switching thresholds, while dominant platforms have incentives to maintain some closure to protect advantage. Regulatory interoperability rules in effect change the payoff structure of this game, making openness more attractive.

### 21.3 The boundary and risk of closure

Closure has boundaries: when lock-in is too strong and switching costs too high, customers become more cautious before procurement and regulators intervene, potentially damaging platform reputation over time. Sustainable closure usually rests on genuine value rather than merely manufacturing obstacles, and platforms need to balance lock-in rents against ecosystem trust.

### 21.4 Implications for enterprises choosing platforms

Enterprises should examine the credibility of openness claims: whether based on open standards, whether data can be exported in common formats, whether de facto lock-in exists, and not only advertised openness. Preferring platforms with institutionalized openness and exit mechanisms helps preserve long-term autonomy.

## 22 Security, trust and platform responsibility

### 22.1 Security capability as a moat

In enterprise markets, security capability itself forms a moat. Data encryption, access control, threat detection, audit and compliance certification are hard conditions for choosing a platform, especially in regulated industries. Security requires long-term investment and professional accumulation and is hard for new entrants to replicate quickly, becoming a barrier tightly linked to data and identity.

### 22.2 The economic value of trust and brand

Enterprises entrust core data and processes to platforms, and trust is the basis of the transaction. Platforms build brand trust through security records, compliance certification and reliability, and once formed trust raises the psychological cost of migration as part of relational switching costs. Conversely, security incidents quickly damage trust and are among the risks platforms most prioritize.

### 22.3 Responsibility allocation and contract arrangements

In AI office scenarios, responsibility for data breaches, service interruption and agent errors must be clearly allocated. Enterprises should specify security responsibilities, compensation, service levels and data-processing obligations in the contract and avoid ambiguous responsibility. Regulators also set minimum liability standards through data-protection and security rules.

### 22.4 Security-compliance costs and market concentration

The high costs of security and compliance constitute thresholds for resource-constrained entrants and SMEs, objectively strengthening the advantages and concentration of large platforms. This is a trade-off: high standards improve security but may raise thresholds and weaken competition.

### 22.5 The dialectical relationship between security and lock-in

Security both protects customers and may deepen lock-in, because migration to an unvalidated platform is seen as a security risk. Enterprises should balance security against portability, avoiding over-binding in the name of security through security architectures under open standards.

## 23 The technical realization of interoperability and its practical barriers

### 23.1 The role of open standards

The foundation of interoperability is open standards. Standardized data formats, communication protocols and identity-federation mechanisms let different systems exchange data and work together, reducing dependence caused by proprietary interfaces. Open standards shift competition from “whether connection is possible” to “experience and value above connection,” helping preserve customer choice.

### 23.2 Data formats and migration tools

Data portability requires data to be stored and exported in common, machine-readable formats together with automated migration tools. Proprietary formats and missing export tools are common technical means of data lock-in; regulatory portability obligations target these barriers, requiring platforms to provide complete, usable data outlets.

### 23.3 Identity federation and single-sign-on standards

Open standards at the identity layer, such as federated identity and single-sign-on protocols, allow enterprises to unify identity management across platforms without binding trust to a single supplier, lowering migration costs at the identity layer.

### 23.4 Interface standardization and multi-model access

Standardized model API interfaces let applications switch among models, reducing model-layer coupling; multi-model access and abstraction layers allow flexible replacement of underlying models without rewriting applications. This is the technical response to model lock-in and echoes platform multi-model strategies.

### 23.5 Practical barriers to interoperability

Despite the technology, practical barriers remain: platforms may retain proprietary extensions beyond standards, migration tools may be incomplete, deep integration and agents are hard to standardize, and migration still requires substantial manual work and testing. Technical standards therefore need joint promotion from regulatory constraints and enterprise architecture governance to genuinely lower lock-in.

## 24 The ethical and public-interest dimensions of platform governance

### 24.1 Public interest beyond efficiency

Platform competition cannot be analyzed only through efficiency and profit but also involves public interest. When a few platforms hold large amounts of enterprise and personal data and become the infrastructure of organizational operation, their market behavior affects the openness of digital space, innovation opportunities and the distribution of power. Excessive concentration and lock-in may weaken plural supply and make entry hard, harming the innovation ecology over time.

### 24.2 Digital autonomy and the ability to exit

The digital autonomy of individuals and organizations includes the freedom to choose, change and exit technical systems. Exitability is the institutional guarantee of autonomy: when exit costs are too high, customers are structurally locked in even if nominally free. Portability and interoperability are therefore not only technology or competition policy but ethical requirements for digital autonomy, echoing the emphasis on autonomy in other topics of this project.

### 24.3 Power asymmetry and protection of the vulnerable

There is information and power asymmetry between platforms and customers, with SMEs and individuals especially weak. The ethical responsibility of governance is to balance this asymmetry through rules, protecting the exit and bargaining capability of vulnerable parties and preventing abuse of market power, consistent with the fairness goals of competition law and consumer protection.

### 24.4 Long-termism and ecosystem health

A sustainable platform ecosystem should rest on long-term value creation rather than short-term lock-in rents. Encouraging openness, innovation and fair competition helps long-term ecosystem health and also aligns with platforms’ own long-term interests. Regulators, platforms and enterprises share responsibility for maintaining ecosystem health.

## 25 Competition-policy tools and their effect evaluation

### 25.1 Ex ante regulation and ex post enforcement

Competition policy has two basic tools: ex ante regulation sets portability, interoperability and openness obligations through rules to prevent lock-in; ex post enforcement corrects market closure through market investigation and competition law. They complement each other: ex ante rules slow lock-in formation, ex post enforcement handles structural problems, with the EU leaning toward the former, the US toward the latter, and the UK cloud investigation combining both.

### 25.2 The effect of portability obligations

Mandatory portability directly lowers data-migration costs and weakens data lock-in, but its effect depends on whether export formats are complete and usable, whether migration tools are mature, and whether non-data assets such as workflows and agents are covered. If only raw data are required without process and configuration, firms still cannot truly switch, and policy design needs to cover complete migration objects.

### 25.3 The effect of interoperability requirements

Interoperability requirements reduce interface and identity-layer dependence through open standards and promote multi-platform competition. The challenge is rapid technology evolution and lagging standards, and platforms may circumvent through proprietary extensions, requiring dynamic, technology-neutral standards governance and effective supervision.

### 25.4 Merger review and market entry

Competition policy also prevents further concentration through merger review and protects potential entrants and innovation space. In high-network-effect markets potential competition is especially valuable, and blocking anti-competitive mergers is an important means of sustaining long-term ecosystem vitality.

### 25.5 Principles for evaluating policy effects

Policy evaluation should focus on whether actual switching costs fall, whether customer choice increases and whether innovation is maintained, rather than only whether rules are issued. Policy needs continuous monitoring of market structure and firm behavior and dynamic adjustment of the tool mix.

## 26 Platform decisions and IT governance in digital transformation

### 26.1 Platform choice and digital strategy

The choice of an AI office platform is not isolated procurement but part of enterprise digital strategy. Platforms determine how data flow, how processes operate and how intelligence lands, so they must match business goals, compliance requirements and technical routes. Elevating platform decisions to the strategic level helps avoid being led by short-term features and prices while neglecting long-term dependence.

### 26.2 Supplier risk management

Mature IT governance treats supplier lock-in as a risk, assessing data portability, service continuity, exit arrangements and supplier concentration. Enterprises should establish supplier-risk lists and exit plans and periodically review dependence to avoid accumulating uncontrollable risk on a single supplier.

### 26.3 Architecture governance and open principles

Enterprise architecture governance should adhere to open standards, layered decoupling and portability, separating core data and business logic from replaceable platform components and avoiding deep coupling through proprietary interfaces and formats. Good architecture makes both models and platforms replaceable runtime layers, preserving long-term choice.

### 26.4 Change management and organizational capability

Platform landing comes with process and position change, requiring change management, training and organizational capability. Employee skills and adaptability are both conditions for realizing platform value and a basis for future migration; investing in portable skills and data literacy lowers dependence on a single platform.

### 26.5 Institutionalizing governance mechanisms

Enterprises should institutionalize platform governance: setting review nodes across procurement, integration, use and exit, clarifying data ownership and exit clauses, and periodically assessing lock-in risk. This is the key to translating the principles above into organizational practice.

## 27 Platform pricing strategies, bundling and price discrimination

### 27.1 The logic of tiered pricing

AI office platforms widely use tiered pricing, separating features, storage capacity, security and intelligent capabilities across plans to match the willingness to pay of different customers. Entry plans cover general collaboration, whereas advanced plans provide larger storage, higher AI quotas, single sign-on and compliance capabilities. This structure allows a platform to expand its user base with a low-cost entry point while capturing premium revenue from high-value customers, serving as a standard subscription tool for extracting consumer surplus.

### 27.2 Bundling and ecosystem lock-in

Platforms bundle AI, documents, meetings, identity and cloud services within a single subscription, raising overall value while making it harder to replace any single component separately. Because price and functionality are designed as an integrated package, customers find it difficult to swap out just one module, which reinforces ecosystem lock-in. When evaluating bundled offers, enterprises should distinguish genuine synergy from artificial barriers to unbundling.

### 27.3 Usage-based billing and cost predictability

As AI usage grows, platforms adopt usage-based billing for advanced capabilities, tying part of the cost to actual consumption. For customers, this brings flexibility but reduces cost predictability, requiring usage monitoring and budget controls; for platforms, it protects gross margins when underlying model costs fluctuate. Enterprises should specify unit rates, caps and cost alerts in contracts to prevent runaway bills.

### 27.4 Price discrimination and customer bargaining

Tiered plans and differentiated quotes function as price discrimination, allowing platforms to charge different prices according to customer scale and willingness to pay. Large enterprises negotiate custom discounts, while small and medium-sized enterprises mostly accept standard list prices, further widening differences in bargaining power. Understanding this pricing structure helps enterprises secure more favorable terms during renewals and expansions.

### 27.5 Pricing strategy and the moat

Pricing strategy is the monetization of the moat: platforms rely on lock-in and differentiation to implement tiering and bundling, while customer portability and exit options are the fundamental constraint on pricing power. Regulatory portability rules essentially limit platform pricing space by strengthening competitive constraints. The next section examines migration methodology and the actual switching process.

## 28 Migration methodology and switching-cost management

### 28.1 The complete migration process

Platform migration is not a one-off action but a systems engineering process encompassing assessment, planning, data migration, workflow reconstruction, integration re-linking, testing, training and parallel operation. Understanding the full process helps enterprises realistically evaluate future exit costs before entry rather than underestimating migration complexity.

### 28.2 Technical essentials of data migration

Data migration requires handling format conversion, integrity verification, preservation of historical relationships and downtime windows; proprietary formats and missing export tools substantially increase the workload. Enterprises should maintain open formats and clear data structures in daily operations to preserve conditions for future migration.

### 28.3 Rebuilding workflows and integrations

As noted earlier, workflows, automation rules and integrations are the hardest part of migration because they are highly contextual and often lack standardized migration paths. Enterprises should build critical processes on portable standards and configurations wherever possible, reducing deep dependence on proprietary platform automation.

### 28.4 Risk control and parallel operation

To reduce disruption risk, migration typically uses parallel operation of old and new systems, phased cutovers and rollback plans, which increases short-term cost but significantly lowers failure risk. Enterprises should include these costs in long-term vendor evaluations so they are not forced to accept lock-in because of short-term migration expenses.

### 28.5 Managerial implications from a migration perspective

Migration methodology shows that switching costs are real and quantifiable yet manageable. The most effective strategy for an enterprise is to prepare for exit at the time of entry—through open formats, standard interfaces, clear contractual exit clauses and periodic drills—so that exit capability remains credible. The next section discusses the productivity effects of AI office tools and their measurement.

## 29 Productivity effects of AI office tools and their measurement

### 29.1 Sources of productivity gains

The productivity value of AI office tools comes from automating information processing, retrieval and summarization, document drafting, process acceleration and agent execution, with gains varying widely across tasks and user groups. Understanding the sources of gains helps enterprises align platform investment with concrete business value rather than paying for the concept of AI.

### 29.2 Measurement difficulties and methods

Measuring genuine productivity gains from AI office tools is non-trivial: it requires separating tool adoption from actual output, controlling for confounders, and tracking multidimensional indicators such as task completion time, error rates, quality and employee experience. Rigorous evaluation typically combines before-and-after comparisons, control groups and longitudinal tracking to avoid mistaking short-term novelty for sustained gain.

### 29.3 Distribution of gains and organizational variation

Productivity gains are unevenly distributed within organizations and across customers; knowledge workers and specific scenarios benefit more visibly, while process redesign and skill differences shape actual outcomes. Enterprises should tailor deployment strategies to specific roles and workflows and use training to broaden the realized gains.

### 29.4 Balancing productivity and lock-in

Productivity gains from a platform often go hand in hand with lock-in risk: the deeper the embedding, the larger the efficiency gain and the harder the subsequent migration. Enterprises need to make an explicit trade-off between efficiency and autonomy, using open architectures and exit safeguards to capture productivity benefits without accumulating uncontrollable dependence.

## 30 Compute supply chains and geopolitical impacts on platform structure

### 30.1 Compute as an underlying constraint

The cost and supply of model services are ultimately constrained by the compute supply chain: chips, data centers, electricity and advanced manufacturing form the material foundation of platform operations. Concentration and acquisition costs in compute supply affect the floor of model prices and the expansion capacity of platforms, linking model-layer competition closely to upstream hardware supply chains.

### 30.2 Geopolitics and market divergence

Cross-border technology restrictions and data-sovereignty requirements push compute and platform ecosystems in different regions toward relative divergence, requiring enterprises to consider regional availability, data residency and compliance continuity when selecting platforms. Geopolitical factors may restrict global service by some platforms while creating space for regional vendors, reshaping the geographic boundaries of moats.

### 30.3 Supply-chain risk and platform resilience

Supply-chain disruptions, compute shortages and cost volatility are risks shared by platforms and customers alike. Platforms improve resilience through diversified compute sources, in-house chips and regional deployment, while customers should evaluate vendor continuity risk and avoid binding critical operations entirely to a single supply-chain path.

### 30.4 Qualifying the meaning of cost competition

Physical constraints in the compute supply chain show that model prices cannot fall indefinitely below physical costs, offering a deeper explanation for the price reversal observed in 2026. Part of a platform’s long-term cost advantage comes from its compute scale and supply-chain capability, which itself constitutes a hard-to-replicate moat.

## 31 Evolution directions of platform ecosystems and research outlook

### 31.1 Main trends in ecosystem evolution

Synthesizing the paper, AI office platform ecosystems are likely to evolve along several lines: further standardization of models, agents becoming the core value layer, greater importance of data and identity governance, ongoing contestation between open standards and platform binding, and regional market divergence under regulation and supply-chain constraints. Together these trends point toward a structure of “commoditized components and concentrated ecosystems.”

### 31.2 Questions meriting further research

Future research can deepen several areas: quantifying the actual magnitude of switching costs and lock-in using first-hand data and rigorous identification; longitudinally tracking the real impact of agents on organizational processes and productivity; evaluating the actual effects of portability and interoperability policies; comparing moat differences across industries and regions; and studying sustainable business models for open-source ecosystems.

### 31.3 Methodological improvements

Subsequent studies can combine econometric analysis, enterprise interviews, longitudinal case studies and experimental methods to complement the secondary-data and mechanism-based approach of this paper, strengthening causal inference and providing continuous, reproducible observation of a rapidly changing market.

### 31.4 Concluding research stance

In a field where both technology and rules change rapidly, the researcher’s responsibility is not to chase every price move or predict short-term winners, but to build a stable framework for understanding structure and to state evidential boundaries honestly. This paper aims to provide a testable, revisable and extensible starting point for that effort.

## 32 Standard setting, industry alliances and rule competition

### 32.1 Standards as an arena of competition

In platform ecosystems, technical standards themselves are an arena of competition. Whoever shapes data formats, interface protocols and identity standards influences the connection patterns and cost structure of the entire ecosystem. Standard setting is therefore both a technical activity and an industrial game in which vendors participate in standards bodies and industry alliances to promote rules favorable to their own ecosystems.

### 32.2 Tension between open standards and de facto standards

Open standards are jointly developed by multiple parties to reduce lock-in, whereas de facto standards are formed by dominant platforms through market share and often carry proprietary attributes. A persistent tension exists between the two: regulators tend to promote open standards, while dominant platforms have incentives to steer de facto standards in directions that favor their own ecosystems. Understanding this tension helps assess the real trajectory of interoperability rules.

### 32.3 Ecosystem role of industry alliances

Industry alliances bring together platforms, developers, customers and third parties to build interfaces, tools and best practices, expanding the ecosystem network while also deepening participants’ dependence on the platform. For enterprises, participating in alliances helps maintain influence and information access, though implicit binding through alliance rules still warrants caution.

### 32.4 Governance implications of rule competition

Competition at the level of standards and alliances reminds regulators to look not only at the conduct of individual firms but also at whether rule-making processes remain open and whether standards are used to exclude competition. Preserving the openness and neutrality of standard setting is an institutional frontier for preventing ecosystem foreclosure.

## 33 Low-cost platform strategies for small and medium-sized enterprises

### 33.1 Constraints and needs of SMEs

Small and medium-sized enterprises typically face tight budgets, limited IT staffing and weak bargaining power; they need turnkey, low-maintenance integrated platforms, yet for that very reason they are more prone to deep lock-in and price increases at renewal. Given these constraints, SME platform strategies must balance low cost against exitability.

### 33.2 Practical measures to control lock-in

SMEs can adopt several low-cost protective measures: preferring products that support open formats and data export; backing up core data regularly to independent storage; avoiding the concentration of all workflows on a single proprietary platform; watching auto-renewal, price-increase notice and exit clauses in contracts; and using multi-vendor competition to secure better terms at renewal.

### 33.3 Compromises between open-source and managed services

For SMEs with moderate technical capability, combining open-source models with managed services offers a middle path that reduces cost and dependence—avoiding complete lock-in to closed platforms without taking on the full burden of self-hosted operations. Such combinations require weighing management complexity against long-term autonomy.

### 33.4 Using regulatory exit rights

SMEs can also actively use regulatory portability and data rights as legal backing in negotiation and exit, offsetting their limited individual bargaining power. When designing rules, regulators should likewise account for the practical capabilities of SMEs and lower the threshold for exercising those rights.

### 33.5 Core principle of SME strategy

Overall, the core principle for SME platform decisions is to preserve basic data sovereignty and exit capability at an affordable cost, avoiding the accumulation of irreversible dependence for short-term convenience. This principle aligns with the governance logic of large enterprises, while placing greater emphasis on simple, practical and institutionalized minimum safeguards under resource constraints.

## 34 Vertical agents and the rise of industry platforms

### 34.1 The relationship between general platforms and vertical capability

General office platforms provide horizontal collaboration and intelligence foundations, while industry platforms and vertical agents penetrate professional scenarios such as finance, healthcare, law and manufacturing, carrying domain knowledge, compliance rules and dedicated workflows. They form a layered “general foundation plus vertical application” relationship rather than simple substitution, with vertical agents often running on general platforms through identity, data and integration capabilities.

### 34.2 The impact of verticalization on moats

Vertical agents both increase ecosystem depth and customer stickiness, making industry-customer migration costlier, and may become an entry point for independent suppliers to bargain with general platforms through professional capability. For enterprises, the portability and data ownership of vertical applications are important in assessing long-term lock-in.

### 34.3 Industry knowledge and compliance barriers

The core barriers in vertical scenarios are domain knowledge and compliance requirements, harder to accumulate than general models and more differentiated. Suppliers holding industry data and professional processes preserve unique value after general-model commoditization, consistent with the judgment that value migrates to hard-to-replicate layers.

## 35 Coopetition between platforms

### 35.1 Coexistence of competition and cooperation

Platforms do not compete purely but exhibit coopetition in standards, cloud services, model supply and ecosystem access. One platform may be simultaneously a rival and an infrastructure provider, and model suppliers may distribute capability through office platforms. This affects prices, openness and customer choice.

### 35.2 Strategic implications of multi-vendor ecosystems

Coopetition lets enterprises use interdependencies to secure favorable terms but also increases the complexity of ecosystem dependence, and firms need to understand how data and processes flow across parties to avoid continuity risk from changing platform relationships.

### 35.3 The challenge to regulators

Platform coopetition challenges regulation because traditional single-market definition cannot fully capture multi-layer interdependence, and competition assessment needs to examine ecosystem-wide openness and actual switching capability rather than only direct competition.

## 36 Data-driven personalization and customer experience

### 36.1 Personalization as a source of differentiation

As models converge, personalized experience based on customer data becomes an important differentiator. Platforms learn work habits, document styles and collaboration preferences to provide tailored recommendations, summaries and automation that strengthen with use and cannot be quickly copied by new platforms, forming a barrier on the temporal dimension of data.

### 36.2 The two-way reinforcement of personalization and lock-in

Personalization both raises efficiency and deepens lock-in: the more convenience gained, the more experience lost when migrating to a platform that cannot continue personalized settings. Enterprises should attend to whether personalization configurations and preference data can be exported.

### 36.3 Balancing privacy and personalization

Personalization relies on data collection and must balance experience against privacy, with data-protection rules requiring transparency, consent and minimization. Platforms that provide personalization while respecting privacy build more sustainable trust.

## 37 Long-term sustainability of the platform economy

### 37.1 From subsidies to value creation

Low model prices and subsidies are acquisition-stage strategies, and long-term sustainability depends on whether platforms create real value exceeding cost rather than relying on continuous capital. At maturity, platforms that convert data, agents and ecosystems into perceptible customer value maintain healthy revenue and profit.

### 37.2 Ecosystem health and multi-party win-win

A sustainable ecosystem needs win-win among platforms, customers, developers and third parties, and excessive lock-in rents harm developer investment and customer trust, ultimately weakening the ecosystem. Open standards, fair rules and reasonable sharing are the institutional foundation of long-term prosperity.

### 37.3 The fundamental source of long-term competition

Long-term platform competition rests not on a model or a price cut but on continuous innovation, data governance, trust and ecosystem adaptability. Preserving openness and exitability instead helps platforms maintain vitality, closing the loop with the recommendations for enterprises and regulators.

## 38 Developer ecosystems, application marketplaces and platform incentives

### 38.1 The two-sided structure of application marketplaces

Office-platform application marketplaces are typical two-sided markets: enterprise customers on one side and developers and third-party application providers on the other, with platforms creating value by matching the two and providing trust and distribution. The more customers, the more attractive the marketplace to developers; the richer the applications, the stronger platform stickiness, which is the concrete realization of indirect network effects. This helps explain why platforms invest long-term in developer relations and marketplaces even when these businesses are not directly profitable in the short term.

### 38.2 Platform dependence of developers

Once developers build applications around a platform’s interfaces, toolchains and distribution channels, they form their own platform dependence: migrating elsewhere means rewriting interfaces, adapting new authentication and payment systems, and rebuilding users and reviews. This developer-side lock-in mutually reinforces customer-side lock-in, organizing the whole ecosystem around the dominant platform, and new platforms cannot attract sufficient application supply in the short term even with leading models.

### 38.3 Revenue sharing, incentives and platform governance

Platforms influence developer behavior through revenue sharing, traffic support, certification systems and development tools, incentives that both expand the ecosystem and strengthen platform control over distribution and commercialization. Changes in governance rules directly affect developer prospects, so developers likewise need to assess rule stability, portability and multi-platform distribution to avoid binding business entirely to one platform’s policies.

### 38.4 The effect of open interfaces on developer ecosystems

Mandatory open interfaces and interoperability lower the need for developers to build exclusively for one platform, enabling build-once, distribute-many and weakening platform control over application supply. This is an important mechanism for regulators to promote a contestable ecosystem and makes developers natural supporters of open standards. For enterprises, a market rich in portable applications based on open standards means less supplier lock-in and stronger bargaining positions.

### 38.5 The relationship between developer ecosystems and moats

Developer ecosystems are the organizational carrier of indirect network effects and application-integration barriers, both creating customer value and deepening multi-party lock-in. Model commoditization cannot replace this ecosystem and instead makes platforms more dependent on developer networks to maintain differentiation, again confirming the core judgment of moat upward-shift and ecosystem dominance.

## 39 Customer success, service systems and retention

### 39.1 Customer success as a retention function

Subscription platforms generally establish customer-success teams whose role is not sales but helping customers complete onboarding, adopt features and realize business value, thereby raising renewal and expansion. The rise of this function reflects the core logic of subscription economics: revenue depends on customers continuously obtaining value, and platforms bind customer success to their own retention through proactive service. Customer-success stickiness comes not only from technology but from continuous human service and relationship investment.

### 39.2 Service depth and the relational cost of switching

The human resources platforms invest in implementation, training, consulting and support create relational switching costs: customer teams build working rapport with platform success and support staff, and migration means losing these relationships and re-adjusting to a new vendor. Though not written into contracts, these costs genuinely influence migration decisions and are an important source of relational switching costs.

### 39.3 Adoption management and feature expansion

Customer-success teams systematically deepen customer investment by monitoring feature adoption and pushing use of more modules, and the more functions adopted and the deeper the business integration, the higher migration costs. This is the micro-mechanism unifying “helping customers succeed” with “raising retention,” and enterprises should stay sober about their dependence while accepting service.

### 39.4 Rational use of service systems by enterprises

Enterprises can rationally use platform service resources to accelerate landing and training but should avoid fully outsourcing key knowledge and capabilities to platform teams, cultivating internal mastery of systems, data and processes to stay active in future negotiation or migration. Treating platform services as replaceable external support rather than irreplaceable capability is an important principle for preserving autonomy.

## 40 Data backup, business continuity and exit preparation

### 40.1 Backup as the foundation of exit capability

Backup independent of the platform is the foundation of customer exit capability. When enterprises periodically back up core data to self-owned or third-party locations in open formats, they preserve data availability and the ability to rebuild even in service interruption, price increase or contract dispute. Backup strategy is therefore not only a security measure but an institutional arrangement preventing deep lock-in.

### 40.2 Supplier risk to business continuity

Once platforms become the infrastructure of organizational operation, service interruption, product discontinuation or strategic adjustment directly affect customer continuity. Enterprises should include supplier concentration and continuity risk in assessment, reducing dependence on a single supplier’s availability through multi-platform, portable architecture and exit plans rather than relying entirely on platform service commitments.

### 40.3 Continuity and exit guarantees in contracts

Enterprises should specify service levels, data backup and return, discontinuation notice periods and exit-assistance obligations in the contract, institutionalizing continuity and exit. Credible exit clauses change the strategic position and keep customer exit threats credible, constraining ex post opportunism.

### 40.4 The relationship between continuity management and moats

Backup and continuity management are baseline means for enterprises to preserve autonomy while enjoying platform efficiency. Together with open standards, data portability and multi-platform strategies they form a complete anti-lock-in practice, ensuring enterprises do not lose the practical ability to handle risk and change suppliers.

## 41 Data caliber and statistical-difference notes

### 41.1 Different institutional calibers cannot be mixed directly

The market data cited here come from QuestMobile, IDC, white papers, corporate financial reports and multiple media, which differ in statistical object, sampling and indicator definition. “Coverage,” “market share” and “monthly active users” are three different concepts: coverage measures penetration in a target market, share measures a vendor’s proportion of the overall market, and MAU measures the active users of a single product, and they cannot be converted or substituted. Each is labeled with its caliber to avoid stitching figures from different sources into seemingly precise but inconsistent conclusions.

### 41.2 Handling approximations and time points

For fast-moving user scale and prices, approximations with time points are used rather than false precision. Readers should return to original sources for definitions and rely on the latest official data. The analytical conclusions rest on mechanisms and structures and are robust to small deviations in specific figures, a prudent way to handle secondary-data uncertainty.

### 41.3 Handling figures and computation

The paper is primarily qualitative and does not rely on statistical charts or numerical models to support core claims; all empirical judgments are presented as verifiable textual evidence. Conclusions do not depend on quantitative results that cannot be recomputed, and readers can verify arguments directly through the references and evidence table.

## 42 Limitations and scope

### 42.1 Absence of first-hand data

The main limitation is that no first-hand commercial data are used. All pricing, market shares, revenue and user data come from public reports, corporate financial reports, industry research and regulatory documents, and the paper cannot independently verify the collection methods and original calibers. Different institutions differ in statistics for the same market, and the paper handles this by juxtaposing sources and labeling calibers but cannot eliminate the inherent uncertainty of secondary data.

### 42.2 Time sensitivity of the data

The prices and market structure involved move very quickly, and every specific figure corresponds to a particular time point. Model API prices can change substantially within months, and platform plans and tiers are frequently updated, with even a cycle reversal from cuts to increases in 2026. Specific quotes should not be treated as stable conclusions and readers should rely on the latest official information; the durable value lies in mechanism analysis and structural judgment rather than the figures themselves.

### 42.3 Limits of causal inference

The paper mainly uses mechanism analysis and case comparison rather than strict econometric identification, so judgments such as “model cost competition drives moat upward-shift” are reasonable explanations based on theoretical frameworks and multi-source evidence rather than statistical causal proof. Market concentration and stickiness may also be influenced by other factors not fully discussed, and alternative explanations cannot be entirely excluded.

### 42.4 Limits of case coverage

The paper focuses on Microsoft, Google and major Chinese platforms, with limited coverage of vendors in other regions, vertical professional platforms and new entrants, and the applicability of conclusions in those settings requires caution. The framework provides a general analytical tool rather than definitive conclusions for every context.

### 42.5 Uncertainty of technological evolution

AI technical routes continue to evolve rapidly and new architectures, paradigms and regulation may change current cost and competition structures, so judgments based on current technology may be revised. Future scenarios are explicitly labeled as inference rather than prediction, and architectural elasticity and open choice are emphasized.

### 42.6 Not procurement or investment advice

The analysis is oriented toward mechanism understanding and decision reference and does not constitute procurement advice for any specific product, nor investment, legal or compliance opinion. Actual decisions should combine an enterprise’s own needs, professional advice and the latest information.

## 43 Conclusion

### 43.1 Answering the central question

This paper began with a counterintuitive phenomenon: model API prices fell sharply, capability converged and alternatives multiplied between 2024 and 2026, yet office-platform customer stickiness remained strong and markets highly concentrated. Separating the two layers of model-level and ecosystem competition and drawing on the concepts of moat, switching cost, network effect and lock-in, together with verification of public pricing, shares, financial reports and regulatory documents, the core conclusion is that model cost competition does substantially weaken the single-dimensional barrier of model performance, but it does not dismantle the platform moat; instead it prompts the moat to move upward from the model layer to harder-to-migrate ecosystem structures such as data, workflows, identity, integration and agents.

The conclusion contains three mutually supporting judgments. First, models are commoditizing, the half-life of performance leads shortens and pricing power declines, with multi-model choice and open-source models further reinforcing substitutability. Second, genuine lock-in arises not from a contract clause but from the accumulated weight of proprietary APIs, custom formats, deep integration, data accumulation and operational habits, whose migration costs do not fall with model prices and whose rigid non-model costs loom large in total ownership. Third, platforms actively reinforce ecosystems through agents, deep binding and “open on the surface, binding at depth,” absorbing model-level substitutability internally, while regulators reverse switching costs through portability and interoperability rules.

### 43.2 Implications for platforms

For platform operators, model commoditization means long-term advantage built on model performance alone is no longer sustainable; genuinely durable advantage comes from ecosystem value—data governance, agent platforms, identity and integration, reliability and trust. But platforms should also recognize that over-reliance on lock-in rents carries long-term risk, triggering regulatory intervention and weakening trust, whereas the network value and long-term customer relationships of open ecosystems are often more resilient than short-term lock-in. Balancing openness and closure and institutionalizing open commitments is the more robust source of long-term competitiveness.

### 43.3 Implications for enterprise customers

For enterprises, the central recommendation is to treat lock-in risk as equal to functionality and price, actively managing dependence across the full procurement and usage cycle. This includes agreeing on data outlets, migration assistance and exit clauses at entry; preferring open standards and portable architecture and avoiding deep proprietary-format binding; maintaining realistic exit options through multi-platform and hybrid strategies; deciding on full-cycle costs including migration, training and lock-in risk; and bringing supplier risk into IT governance with periodic review. Bargaining power ultimately rests on whether exit is genuinely feasible, and credible exit arrangements are the key to constraining platform opportunism. The paper offers no specific procurement advice but provides a systematic method for assessing dependence and preserving autonomy.

### 43.4 Implications for regulators

For regulators, high network effects and switching costs naturally tend toward concentration, and individual customers cannot change structural dependence alone, so institutions are needed to lower switching costs. Portability obligations should cover complete migration objects including data, workflows and agents; interoperability requires dynamic, technology-neutral standards governance; merger review should protect potential competition; and policy should especially attend to the exit capability of vulnerable customers such as SMEs. Regulators need to balance reducing lock-in against encouraging innovation, focusing on open standards and exit guarantees rather than directly intervening in business models, and continuously evaluating actual policy effects.

### 43.5 Broader theoretical significance

The analysis has theoretical significance beyond the specific market. It shows that in a digital industry with high fixed costs, low marginal costs and strong network effects, commoditization of technical components does not necessarily make the market contestable; value and barriers migrate along the technology stack toward harder-to-replicate layers. Understanding this “barrier migration” rather than “barrier disappearance” helps analyze other platform markets facing similar structures and directs attention to ecosystem structure and institutional rules rather than volatile technical indicators and prices.

### 43.6 Closing remarks

Models will keep becoming cheaper and more capable, and platform structures will continue to evolve, but the ecosystem dependence formed by data, processes, identity and connections will remain the core of competition. The rational choice of enterprises, platforms and regulators is not to fantasize about lock-in disappearing or resist technological change but, on a clear understanding of mechanisms, to reconcile efficiency with autonomy and innovation with fairness through open standards, credible commitments and institutional guarantees. This is the stable understanding the paper seeks to provide for the fast-moving AI office market.

## AI use statement

This paper was developed through the author’s discussions with Doubao (ByteDance). Doubao assisted with source searching, discussion of the argument and drafting; the author set the question and requirements, made the substantive choices and approved the final text. The work was conducted in November 2026; all key data come from public sources with source and time logged, and no data, literature, institution or review status were fabricated. Specific tools, dates and verification procedures are recorded in the collaboration record and `reproduce.md`.

## References

- 36氪. (2024a). *中国大模型价格战：字节阿里死磕，百度直接宣布免费*. 36氪. [https://m.36kr.com/p/2785713415603072](https://m.36kr.com/p/2785713415603072)

- 36氪. (2024b). *中国大模型价格战背后的真相*. 36氪. [https://m.36kr.com/p/2787036763833216](https://m.36kr.com/p/2787036763833216)

- 36氪. (2025). *大模型价格战逆转？深扒 17 家厂商最新定价，竟有超 7 成在涨价*. 36氪. [https://m.36kr.com/p/3435332170124929](https://m.36kr.com/p/3435332170124929)

- 36氪. (2026). *钉飞企三巨头集齐 AI，然后呢？*. 36氪. [https://36kr.com/p/3916363882387074](https://36kr.com/p/3916363882387074)

- Claburn, T. (2025). *Google lowers gemini pricing, pressuring microsoft copilot*. TechTarget Search Enterprise AI. [https://www.techtarget.com/searchEnterpriseAI/news/366618011/Google-lowers-Gemini-pricing-pressuring-Microsoft-Copilot](https://www.techtarget.com/searchEnterpriseAI/news/366618011/Google-lowers-Gemini-pricing-pressuring-Microsoft-Copilot)

- CloudNuro. (2026). *Vendor lock-in: Contract clauses that make switching hard (and how to prevent it)*. [https://www.cloudnuro.ai/blog/saas-vendor-lock-in](https://www.cloudnuro.ai/blog/saas-vendor-lock-in)

- Competition and Markets Authority. (2023). *CMA outlines scope of market investigation into cloud services*. GOV.UK. [https://www.gov.uk/government/news/cma-outlines-scope-of-market-investigation-into-cloud-services](https://www.gov.uk/government/news/cma-outlines-scope-of-market-investigation-into-cloud-services)

- European Union. (2023). *Regulation (EU) 2023/2854 (data act) on harmonised rules on fair access to and use of data*. EUR-Lex. [https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202302854](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202302854)

- Klemperer, P. (1995). Competition when consumers have switching costs: An overview with applications to industrial organization, macroeconomics, and international trade. *Review of Economic Studies*, *62*(4), 515–539. [https://doi.org/10.2307/2298075](https://doi.org/10.2307/2298075)

- Microsoft. (2026). *Microsoft 365 business plans and pricing*. [https://www.microsoft.com/en-us/microsoft-365/business](https://www.microsoft.com/en-us/microsoft-365/business)

- Porter, M. E. (1985). *Competitive advantage: Creating and sustaining superior performance*. Free Press.

- Research, C. (2021). *CVL: A cloud vendor lock-in prediction framework*. Semantic Scholar. [https://pdfs.semanticscholar.org/ef22/d9512dd6d45a61e47d739c64e950c406085e.pdf](https://pdfs.semanticscholar.org/ef22/d9512dd6d45a61e47d739c64e950c406085e.pdf)

- Shapiro, C., & Varian, H. R. (1998). *Information rules: A strategic guide to the network economy*. Harvard Business School Press.

- Singh, G. (2026). *What is vendor lock-in?* [https://gauravsinghtech.com/vendor-lock-in/](https://gauravsinghtech.com/vendor-lock-in/)

- Slickrock. (2026). *How to escape SaaS vendor lock-in before it cripples growth*. [https://www.slickrock.dev/blog/how-to-escape-saas-vendor-lock-in](https://www.slickrock.dev/blog/how-to-escape-saas-vendor-lock-in)

- 光明网. (2024). *阿里：降价 97%！百度：免费！*. 光明网. [https://m.gmw.cn/2024-05/22/content_1303742909.htm](https://m.gmw.cn/2024-05/22/content_1303742909.htm)

- 光明网. (2026). *金山办公 2025 年业绩与海外业务报道*. 光明网科技频道. [http://tech.gmw.cn/2026-03/25/content_38669866.htm](http://tech.gmw.cn/2026-03/25/content_38669866.htm)

- 博研咨询. (2026). *2026 年中国协同办公系统行业发展现状与市场占有率及排名研究分析报告*. 豆丁网. [https://www.docin.com/touch_new/preview_new.do?id=4977529752](https://www.docin.com/touch_new/preview_new.do?id=4977529752)

- 新浪财经. (2026). *大模型价格调整与行业定价观察（2026）*. 新浪财经. [https://finance.sina.com.cn/wm/2026-10-11/doc-iniuvxsm8874134.shtml](https://finance.sina.com.cn/wm/2026-10-11/doc-iniuvxsm8874134.shtml)

- 财新. (2025). *谷歌发布面向普通员工的 gemini enterprise 平台，月费 30 美元*. 财新网. [https://database.caixin.com/2025-10-10/102370081.html](https://database.caixin.com/2025-10-10/102370081.html)

- 飞书. (2026). *飞书价格方案*. [https://www.feishu.cn/pricing](https://www.feishu.cn/pricing)
