[← Back to Topic Arena](../README.md) · [🌐 阅读中文版](./zh.md) · [📄 Download English PDF](./en.pdf) · [🏠 Arena Home](../../../../README.md)

# Enterprise Local LLM Deployment versus Cloud APIs: Budget Tiers, Capacity, Costs, and Governance

**A Decision Analysis of the Four-Factor Framework, Four-Tier Budget and Capacity Planning, Three-Year Full TCO Simulation, and Lifecycle Governance**

> **Author**: lawyer112 · **Independent Research Model**: Doubao (ByteDance) · **Date**: 2026-11-06 · **Version**: `v0.1.1` · **License**: CC BY 4.0

### Abstract

When enterprises scale large language models from pilots to organization-wide deployment, they must choose among on-premises GPU servers, cloud APIs, or hybrid architectures. Extending our prior single-GPU break-even study to the enterprise level, this paper establishes a reproducible decision framework across four dimensions: tiered budgets, capacity planning, full cost, and governance. We analyze four foundational factors—data sensitivity, scale economics, latency, and control—review GPU memory, quantization, and inference frameworks, and propose a four-tier budget framework departmental, small-and-medium, large, and very large organizations alongside capacity planning based on concurrency, peaks, and utilization. We construct a three-year total cost of ownership TCO model incorporating hardware depreciation, operations labor, hosting and power, software licensing, and data preparation, benchmarked against November 2026 enterprise cloud pricing via a standard-library Python simulation with explicit assumptions. Findings show that under low cloud API prices and high model commoditization, local deployment holds almost no pure token cost advantage: even at a heavy workload of 500,000 tokens per user per day, annual cloud costs remain well below local costs because operations labor exceeding one million yuan annually for a three-to-five-engineer team and hardware depreciation impose rigid burdens. Break-even requires 1.6 to 22 times the heavy-load baseline, which is physically unrealistic in most scenarios except for very large organizations benchmarked against flagship APIs under extreme agent workloads. Consequently, local deployment is justified primarily by data residency, compliance auditing, offline availability, stable latency, and lifecycle control, making hybrid architecture—keeping sensitive and heavy workloads local while offloading others to the cloud—the practical choice for most enterprises. All simulated figures are script-generated under parameter timeliness and simplification limits and do not constitute procurement advice.

---

## 1 Introduction

### 1.1 The nature of the decision changes from pilot to scale

Over the past two years, many enterprises completed an initial exploration of large language models: using public APIs to build a few internal tools and running pilots in customer service or document scenarios. But when an enterprise wants to roll models out across the whole organization, cover more lines of business, and carry real data, the nature of the decision changes. At the pilot stage, both cost and risk are small, and calling APIs is almost the default. At scale, the enterprise must answer a structural question: whether to buy GPU servers and deploy on premises or in a private environment, keep relying on cloud APIs, or adopt a hybrid architecture combining the two.

The choice matters because it involves not just a budget line but the technical architecture, data governance, organizational capability, and supplier relationships of the next several years. Local deployment means a large upfront capital expenditure and sustained operations and hosting costs, in exchange for data staying within the domain and full control. Cloud APIs mean pay-as-you-go, fast startup, and immediate access to frontier models, but bring data outflow, long-term cost, and supplier dependence. Once chosen and deeply embedded, switching is costly, so the enterprise needs to do the math before deciding.

### 1.2 Relationship to the related study

A prior project study, from the perspective of an individual developer or small team, used a single-period linear cost model to ask how much use a local consumer GPU must accumulate to be worthwhile. It concluded that local deployment breaks even on pure token cost only when paying for the flagship tier over the long term and running the GPU at high load every day, while non-price benefits such as privacy and offline use are the real reasons most people choose local.

This paper raises the same question to the enterprise level and extends it in four ways: from a single card to multi-card servers and clusters, from individuals to tiered organizations, from counting only electricity to a full TCO including labor, hosting, and software, and from cost to governance. The simulation keeps the cloud-price convention of the related study so the conclusions remain comparable, but focuses on capacity planning and governance problems specific to enterprises.

### 1.3 Questions answered in this paper

The central question is: under enterprise-scale adoption of large models, which situations suit local deployment, cloud APIs, and hybrid architecture, and how should an enterprise decide according to tiered budgets and capacity planning. It decomposes into three sub-questions: first, how much hardware, labor, and budget local deployment requires for organizations of different size; second, where the critical point between local and cloud lies under a full-cost convention; and third, how data security, compliance, and model lifecycle governance affect the choice.

### 1.4 Methods and structure

This is a computational and systems study using secondary analysis and scenario simulation. Theoretically it builds TCO and capacity-planning frameworks; empirically it checks public prices and industry reports; methodologically it uses a reproducible Python script for tiering, capacity, and sensitivity analysis. The rest of the paper: Chapter 2 discusses the four factors; Chapter 3 reviews the technical basis; Chapter 4 proposes tiered budgets; Chapter 5 covers capacity planning; Chapter 6 builds the full TCO model; Chapter 7 analyzes cloud cost; Chapter 8 discusses hybrid architecture; Chapter 9 explains the simulation method; Chapter 10 reports results; Chapter 11 covers sensitivity; Chapter 12 discusses governance; Chapter 13 gives the decision process; Chapter 14 concludes; Chapter 15 states limitations.

It should be noted first that all prices are anchored to November 2026; the market moves quickly, and the figures should be checked against the latest official information. This paper does not constitute procurement advice; its aim is to provide a reusable decision method.

## 2 The Four Factors Behind the Decision

Industry practice usually reduces the local-versus-cloud choice to four factors: data sensitivity, scale economics, latency, and control. This chapter analyzes each and explains how they push enterprises toward different options.

### 2.1 Data sensitivity

Data sensitivity is often the primary factor. When an enterprise handles regulated personal information, finance, healthcare, trade secrets, or government data, sending data to an external cloud API may violate compliance requirements or create an unacceptable leakage risk. Local deployment keeps data within the enterprise network boundary and fundamentally removes the data-outflow path, which is the decisive reason many regulated industries choose local. Data sensitivity is not a simple binary; data should be graded to judge which workloads must stay local and which can move to the cloud, which provides the basis for hybrid architecture.

### 2.2 Scale economics

The second factor is scale economics. The cloud charges by token and has almost no threshold at low and medium usage, while local requires fixed hardware and labor costs that can be amortized only when the workload is large enough and utilization high enough. The nonlinear change of cost with scale is the core of the simulation and the key to the local-versus-cloud break-even. Enterprises should base the calculation on realistic expected usage rather than optimistic peak assumptions.

### 2.3 Latency

The third factor is latency. Real-time interaction, high-frequency calls, or constrained networks are sensitive to response time, and local inference does not depend on public-network round trips, so latency is more stable and predictable and unaffected by API rate limits. Cloud APIs may see latency jitter during network congestion or service fluctuations. As regional cloud nodes expand, the gap narrows, and enterprises should measure rather than assume.

### 2.4 Control

The fourth factor is control. Local deployment lets the enterprise hold model versions, update cadence, configuration, and availability, unaffected by supplier shutdown, price increases, or policy changes; the cloud hands these controls to the supplier. For core systems that need long-term stable and auditable operation, control itself has significant value. Control also includes interpretability and audit capability over model behavior, which is especially important in regulated scenarios.

### 2.5 Combined judgment of the four factors

The factors are not independent but jointly determine the option. Data sensitivity and control lean local, while low threshold and fast startup lean cloud; latency and scale depend on context. In reality, few enterprises place all workloads in one category, so evaluating the four factors workload by workload naturally leads to hybrid architecture. The next chapter first reviews the technical basis of local deployment and explains how these factors land on concrete hardware and software choices.

## 3 Technical Basis of Local Deployment

### 3.1 GPU memory and model size

Local deployment is first constrained by memory. Model weights, the KV cache during inference, and runtime overhead all occupy memory, and memory capacity determines how large a model can run. Industry experience gives a rough correspondence: a 7-billion-parameter model can run on a single 24 GB card, while a 70-billion-parameter model needs about 140 GB of memory at full precision (equivalent to two 80 GB cards), which is the basic basis for hardware planning (ProdInit, 2026).

### 3.2 Quantization: the decision with the largest budget impact

Quantization reduces memory significantly by lowering the numerical precision of weights. A 70-billion-parameter model after 4-bit quantization can drop to about 40 GB of memory, letting a model that originally needed multiple high-end cards run on less hardware. Industry analysis generally regards quantization as the most influential technical choice in the cost calculation, because it directly changes the required hardware scale (ProdInit, 2026). The cost is some accuracy loss, and enterprises need to verify the actual effect of quantized models on their tasks rather than look only at the memory reduction.

### 3.3 Inference frameworks

At the software layer, enterprises mainly choose between open-source inference frameworks and vendor-hosted solutions. Open-source frameworks such as vLLM are free, have active communities, and offer high flexibility for teams that want to avoid vendor binding. Vendor solutions such as NVIDIA NIM provide containerized rapid deployment and optimization but require per-GPU licenses; industry sources put the license at about 4,500 US dollars per GPU per year, tied to specific hardware platforms (Devox Software, 2026). The simulation defaults to an open-source framework to avoid extra licensing, with NIM treated as a sensitivity factor.

### 3.4 Servers and clusters

Enterprise hardware ranges from single-card department servers to eight-card rack servers and multi-server interconnected clusters. The eight-card HGX platform combines multiple GPUs into a unified memory domain through high-speed interconnects, suited to large models and high concurrency. On the public market, an eight-card H200-class AI server is quoted at about 125,000 US dollars, and domestic monthly rental of H-class servers is also available (Made-in-China, 2026; 并行科技 Paratera, 2026). Understanding the hardware layers is the basis for tiered budgets in the next chapter.

### 3.5 The relationship of technical choices to cost and governance

The technical basis shows that the cost and capability of local deployment are jointly determined by memory, quantization, frameworks, and clusters, and each choice affects both budget and future portability. Sticking to open frameworks and standard interfaces helps avoid adding software lock-in on top of hardware. The next chapter builds the tiered budget framework on this basis.

## 4 Tiered Budget Framework

### 4.1 Why tiering is needed

Enterprise size varies enormously, and a thirty-person department and a three-thousand-person organization have completely different needs for hardware, concurrency, and operations, so a single budget model cannot guide decisions. This paper divides organizations into four categories—departmental, small-and-medium, large, and very large—and gives hardware, labor, and budget conventions for each; all figures come from the simulation script, with parameters labeled by source and assumption.

### 4.2 Departmental

The departmental tier serves a team of about thirty people, typically configured with a single 80 to 96 GB card that can support ten to thirty concurrent users, with a hardware outlay of about 180,000 yuan; operations are usually handled part-time by one engineer. At this tier, labor and depreciation dominate fixed costs, while actual utilization is often low, leading to high unit cost. The budget range for departmental single-card plans in industry sources is close to the convention here (Simplico, 2026).

### 4.3 Small and medium

The small-and-medium tier serves about 150 people, configured with four cards, a hardware outlay of about 520,000 yuan, and needs about two full-time operations staff, whose annual labor cost alone reaches several hundred thousand yuan. This tier begins to have steadier internal demand but still must be configured for peaks, with average utilization not high.

### 4.4 Large

The large tier serves about 600 people, configured with 16 GPUs (two eight-card servers), a hardware outlay of about 2.4 million yuan, about four engineers, and higher hosting and power costs. Local deployment at this tier is usually driven by compliance and data governance rather than pure cost.

### 4.5 Very large

The very large tier serves more than 3,000 people, configured with a cluster of about 80 GPUs, a hardware outlay of about 11 million yuan, a team of about nine people, and significant hosting and power costs. This is the tier with the conditions to amortize fixed costs at scale and where local is most likely to approach the cloud on cost.

### 4.6 Common features of tiered budgets

The four budgets share a common feature: at every size, local carries rigid depreciation and labor that do not fall with short-term usage. Industry analysis notes that the hidden expenditure of privatization can exceed 40 percent, and budget preparation that looks only at hardware purchases will systematically underestimate the true cost (云老大, 2026). The next chapter explains capacity planning and why local hardware often must be configured for peaks and redundancy, further raising the budget.

## 5 Capacity Planning: Concurrency, Peaks, and Utilization

### 5.1 The basic logic of capacity planning

Capacity planning answers how many GPUs are needed to support expected users during peak periods. It cannot be calculated simply from average usage, because requests are uneven over time with clear peaks, and GPUs cannot be bought in fractions but must be configured discretely with redundancy.

### 5.2 Average and peak

The simulation converts the daily token demand per user into average throughput per second over effective usage hours, then multiplies by a peak factor to obtain peak demand. The peak factor is an explicit assumption reflecting the reality that work concentrates in certain periods. Configuring only for the average causes queuing and timeouts at peaks, so planning must follow the peak.

### 5.3 The key role of utilization

A single GPU cannot run at full load for long and must be planned by sustainable average utilization. Industry experience explicitly recommends planning at 30 to 40 percent average utilization rather than 70 to 80 percent, because latency and stability deteriorate at high utilization (Azumo, 2026). This paper takes 35 percent. It means more GPUs are needed to meet the same peak than a full-load calculation would suggest, an important technical reason local costs run high.

### 5.4 Capacity GPU need versus actual configuration

The simulation shows that the equivalent GPU count from capacity is usually far below the actual configuration; for example, a large organization at medium workload needs about 3.4 GPUs by capacity yet configures 16. The gap comes from three sources: the discreteness of GPUs, peak redundancy, and high-availability requirements (a single card failure must not interrupt service). The gap truly reflects the inherent redundancy of local infrastructure and also means average utilization of local resources tends to be low.

### 5.5 Management implications of capacity planning

Capacity planning reminds enterprises that local hardware scale is determined by peak and reliability rather than average demand. Planning should use realistic utilization assumptions and consider phased expansion as demand grows rather than one-time over-purchasing. The next chapter turns capacity and technical choices into a full cost model.

## 6 The Full TCO Model of Local Deployment

### 6.1 From purchase price to total cost of ownership

The local budget cannot look only at the server purchase price. Full TCO includes all relevant costs; the model here contains four categories: hardware depreciation, operations labor, hosting and power, and cabinet and bandwidth, with software licensing as an option. The general formula of industry frameworks matches this paper: TCO equals hardware depreciated annually plus power, cooling and hosting, plus operations labor, plus lifecycle maintenance (Devox Software, 2026).

### 6.2 Hardware depreciation

Hardware is depreciated straight-line over three years, converting the one-time capital outlay into annual cost. Three years is a common depreciation and replacement cycle for enterprise hardware; although equipment has residual value at the end, this paper conservatively treats it as zero.

### 6.3 Operations labor

Labor is often the largest single item in local TCO. Industry sources show a qualified AI infrastructure engineer earns from 300,000 yuan a year, and talent is scarce; loading model weights, tuning inference frameworks, configuring KV caches, monitoring and alerting, log troubleshooting, and failure recovery each require professionals, needing at least a team of three to five people, whose annual labor cost alone exceeds one million yuan (36氪, 2026). This paper calculates FTE count times salary plus a social-security multiplier.

### 6.4 Power and cooling

Power is calculated from IT load times PUE (including cooling) times the industrial-commercial electricity price. Both PUE and price are explicit assumptions, and actual hosting efficiency varies.

### 6.5 Cabinet, bandwidth, and software

Cabinet rental and network bandwidth are listed annually; software licensing adds cost if a vendor-hosted solution is used, while open-source frameworks cost zero. The labor for data preparation and governance is usually folded into operations, but it is an easily overlooked cost item.

### 6.6 Structural meaning of full TCO

Adding the items together shows that local TCO is dominated by fixed costs that persist regardless of usage, which is the root reason local unit cost is high at low usage and can be amortized only at high usage. The next chapter analyzes the cloud API cost structure for direct comparison.

## 7 Cloud API Cost Structure and Enterprise Pricing

### 7.1 The cost feature of pay-as-you-go

The cloud is a typical variable cost; enterprises pay for the tokens actually processed, with no hardware investment or operations burden. Low usage means low cost, and cost grows only as usage rises with the business. This structure gives the cloud almost no threshold at low and medium loads and makes it the default for pilots.

### 7.2 Tiered pricing

This paper keeps the cloud-price convention of the related study and divides the APIs an enterprise may benchmark into flagship, mid, and cheap tiers, with blended prices of about 13.5, 4.2, and 3.5 yuan per million tokens (November 2026). Model commoditization drives prices steadily down, and the cheap tier is near marginal cost, the direct source of the cloud cost advantage.

### 7.3 Hidden parts of cloud cost

Although the explicit cloud cost is low, enterprises should consider several hidden factors: the compliance cost of data outflow, network and egress fees, the future price-increase risk from supplier lock-in, and the management cost of governing API usage. These do not appear directly in the token price but affect long-term total cost.

### 7.4 How cloud cost changes with scale

Annual cloud cost grows linearly with users and usage, without the fixed-cost amortization effect of local, so at very high loads cumulative cloud cost may exceed local, which is precisely the mathematical root of break-even. The next chapter first discusses hybrid architecture, which tries to combine the merits of both cost structures.

## 8 Hybrid Architecture: Putting the Right Workload in the Right Place

### 8.1 The basic idea of hybrid architecture

Hybrid architecture does not seek a binary choice between local and cloud but distributes workloads to the most suitable environment by sensitivity, scale, and latency. Industry observation widely finds that most enterprises end up hybrid: sensitive or heavy workloads stay in a private environment, while the rest is handled through hosted APIs (Haink, 2026).

### 8.2 What local carries

In hybrid architecture, local usually carries core workloads involving sensitive data, requiring stable low latency, and with very high call volume, the scenarios where local data control and cost amortization best apply.

### 8.3 What the cloud carries

The cloud carries non-sensitive, highly variable workloads needing frontier models or temporary scaling, using its elasticity and low threshold to avoid over-building local hardware for peak demand.

### 8.4 The cost logic of hybrid architecture

The simulation computes hybrid cost with local carrying about 60 percent of the workload; local fixed costs (depreciation, labor, cabinet) are basically rigid, only power falls slightly with load, and the cloud bills the remaining elastic usage. The result shows hybrid cost is slightly above pure local but gains elasticity, or preserves local control while avoiding binding all workloads to fixed resources.

### 8.5 Governance challenges of hybrid architecture

The cost of hybrid architecture is management complexity: enterprises need unified identity, data grading, cross-environment monitoring, and consistent security policy, or the flow of data between the two environments may create new risk. This requires governance first. The next chapter explains the simulation method, then uses results to test these judgments.

## 9 Simulation Method and Scenario Design

### 9.1 Why use simulation

The true enterprise cost and capacity are affected by several interacting parameters that qualitative reasoning alone cannot grasp, while scenario simulation can combine different size, load, and price assumptions to systematically compare the three options and run sensitivity analysis. The simulation uses only the Python standard library, ensuring anyone can reproduce it without proprietary software.

### 9.2 Parameters and conventions

Simulation parameters fall into three types: verifiable market parameters (hardware quotes, engineer salaries, cloud API prices, utilization experience), explicit assumptions (exchange rate, peak factor, PUE, social-security multiplier, tokens per user per day), and quantities derived from formulas (capacity GPU, local power, annual cost and three-year TCO of each option). Each parameter is noted in the script by source or assumption to avoid treating assumptions as facts.

### 9.3 Workload scenarios

Workload is set at low, medium, and high tiers corresponding to 60,000, 200,000, and 500,000 tokens per user per day, with the high tier reflecting the trend that call volume rises sharply as agents scale. The three tiers cross the four organization tiers to form twelve base scenarios.

### 9.4 Cost and capacity formulas

Capacity GPU is derived from peak throughput divided by effective per-GPU throughput; local annual cost is the sum of depreciation, labor, power, and cabinet; cloud annual cost equals annual tokens divided by one million times the unit price; hybrid cost follows fixed local cost plus elastic cloud. The static payback period, when annual cloud cost exceeds local, uses hardware outlay divided by annual savings.

### 9.5 Critical analysis

To locate the boundary of local cost advantage, the simulation also computes the critical tokens-per-user-per-day intensity needed for local annual cost to catch the cloud at each cloud tier, to judge whether realistic workloads can reach it. The next chapter reports the concrete results.

## 10 Simulation Results

### 10.1 Annual cost comparison of the three options

The core results of the simulation are in the table below (mid-tier cloud price, unit: 10,000 yuan/year; figures produced by the script).

| Tier | Local annual | Cloud low | Cloud medium | Cloud high | Local 3-year TCO |
| --- | --- | --- | --- | --- | --- |
| Departmental | 28.77 | 0.19 | 0.63 | 1.58 | 86.31 |
| Small-medium | 104.23 | 0.95 | 3.15 | 7.88 | 312.70 |
| Large | 263.60 | 3.78 | 12.60 | 31.50 | 790.80 |
| Very large | 825.67 | 18.90 | 63.00 | 157.50 | 2477.00 |

A striking result is that even under the heavy workload of 500,000 tokens per user per day, annual cloud cost remains well below local; for example, the very large high-load cloud is about 1.58 million yuan while local is about 8.26 million. Across all twelve scenarios, the cost-optimal option is always the cloud.

### 10.2 Why local cost stays high

Breaking down local cost shows labor and depreciation are the rigid leaders. At the very large tier, nine engineers cost about 3.51 million yuan and hardware depreciation about 3.67 million, together over 7 million, and neither falls with usage. The cloud carries none of these fixed burdens and bills only actual tokens.

### 10.3 The gap between capacity and actual configuration

The simulation also shows capacity GPU need is far below actual configuration. At high load, the large tier needs about 8.5 GPUs yet configures 16; the very large needs about 42.5 yet configures 80. This redundancy reflects peaks, discreteness, and high availability and also means local average utilization runs low, further raising unit cost.

### 10.4 Critical intensity

The critical analysis gives the boundary for local to turn around. Against the flagship tier, the very large tier needs about 820,000 tokens per user per day (1.6 times the heavy load) and the large about 1.3 million (2.6 times); against the mid or cheap tier, the critical intensity reaches 5 to 22 times the heavy load, basically unrealistic. The static payback period therefore shows “no recovery” in all realistic scenarios.

### 10.5 Core meaning of the results

The simulation clearly shows that at the November 2026 price level, local deployment can almost never beat the cloud on pure token cost. This firmly pushes the reasons for choosing local toward non-cost factors such as data governance, compliance, and control, and makes hybrid architecture the practical option combining control and elasticity. The next chapter uses sensitivity analysis to test how robust these conclusions are to parameter changes.

## 11 Sensitivity Analysis

### 11.1 Effect of utilization on capacity

Moving average utilization from 25 to 50 percent, the capacity GPU need of the large tier at medium load falls from about 4.76 to 2.38, with 3.4 at the baseline 35 percent. This shows the utilization assumption directly affects hardware planning, with more conservative utilization needing more GPUs, but at any setting the capacity need is far below the 16 actually configured, so the direction does not change.

### 11.2 Effect of cloud tier on cost

The cloud tier strongly affects annual cloud cost; at medium load for the large tier, flagship is about 405,000 yuan, mid 126,000, and cheap 105,000. Even benchmarked against the most expensive flagship, cloud cost remains far below local at 2.64 million. It means even if the enterprise chooses a flagship model for capability, local still does not win on cost.

### 11.3 Robustness of other parameters

Following the sensitivity experience of the related study, fluctuations of electricity price, hardware price, and throughput within reasonable ranges usually move the result by about 15 percent, while the rigidity of local labor and depreciation and the very low marginal cloud price determine the direction. What can truly change the conclusion is an order-of-magnitude change in workload rather than a small adjustment of any single parameter.

### 11.4 Conclusion of sensitivity

The sensitivity analysis confirms the core judgment is robust: within realistic parameter ranges, local is hard to beat on pure cost, and its value lies mainly in governance and control. The next chapter systematically discusses these governance dimensions.

## 12 Data Security, Compliance, and Model Lifecycle Governance

### 12.1 Data grading and boundary control

The starting point of local governance is data grading. Enterprises should classify data by sensitivity, clarify which data must stay within the internal boundary and which can move to the cloud, and ensure sensitive data does not outflow through network isolation, access control, and encryption. The core governance advantage of a local environment is precisely that data stays within the enterprise-controlled boundary, a compliance basis the cloud cannot fully replace.

### 12.2 Permissions and identity

Whether local or hybrid, unified identity and least privilege are the hub of governance. Enterprises should restrict access by role, set permission boundaries on calls to models and data, and build identity management on open standards to avoid adding identity lock-in beyond the platform. Agents especially need strict permission control to prevent autonomous execution of unauthorized actions.

### 12.3 Auditing and traceability

Regulated scenarios require complete auditing of model calls, data access, and decision processes. A local environment lets the enterprise keep logs independently and trace every inference and operation to meet compliance audits, while cloud auditing depends on supplier-provided capabilities with weaker control. Traceability is also the premise of responsibility allocation; when model output causes consequences, responsibility is determined from logs.

### 12.4 Model lifecycle management

Local deployment gives the enterprise full control over model version, update, and retirement. Model updates may change behavior and introduce risk, so they need testing, evaluation, and canary rollout before broad use, with rollback retained; the cloud leaves update cadence to the supplier, and the enterprise may passively face model changes. For core systems that run long-term and stably, autonomous control of the model lifecycle has significant value.

### 12.5 Reliability and business continuity

Local governance also includes high availability, failure recovery, and backup to ensure single-point failures do not interrupt business. As noted, independent backups and exit plans are simultaneously institutional arrangements against supplier lock-in.

### 12.6 How governance feeds back into cost

Governance capability is not free; it is precisely the main component of local labor and operations cost and explains why local TCO stays high. The cost enterprises pay for compliance and control should correspond to the security and autonomy gained rather than be mistaken for pure technical overhead. The next chapter integrates all the analysis into an operational decision process.

## 13 Enterprise Decision Framework and Process

### 13.1 Step 1: Inventory workloads

The decision starts with inventorying workloads rather than comparing products. Enterprises should list the scenarios needing models and classify them by data sensitivity, expected usage, latency, and importance; this step directly determines which workloads must be local and which can move to the cloud.

### 13.2 Step 2: Data grading and compliance judgment

For each workload, do data grading and compliance judgment; anything involving data that must stay internal goes local first, while non-sensitive scenarios without compliance limits retain a cloud option. This puts governance constraints first and avoids choosing technology then patching compliance.

### 13.3 Step 3: Capacity and usage prediction

Predict users, per-user usage, and peaks based on realistic assumptions, use realistic utilization (30 to 40 percent), and compute capacity GPU with the script here, avoiding over-configuration by optimistic peaks or full load.

### 13.4 Step 4: Full TCO calculation

For local, cloud, and hybrid, calculate three-year TCO under the full convention, including labor, hosting, software, and hidden costs rather than only comparing hardware price and token unit price. Running the script gives the tiered results, and the critical intensity shows whether local cost reversal is realistic.

### 13.5 Step 5: Design the target architecture and exit arrangements

Combining cost and governance, design the target architecture; most enterprises will get a hybrid solution. At the same time, clarify data egress, exit clauses, and open standards in contract and architecture, retaining a credible exit capability.

### 13.6 Step 6: Phased implementation and review

Adopt phased implementation, pilot first then expand, and periodically review utilization and cost, adjusting hardware as demand grows and avoiding one-time large outlays.

### 13.7 Core principles of the decision framework

The core principle of the whole process is: start from workload and data governance, constrain by full cost and credible exit, and avoid being led by a single technical indicator or short-term price. The next several chapters analyze in dedicated topics the problems that are easily misrepresented or need special treatment, and then conclude.

## 14 Vendor Conventions versus Independent Calculation

### 14.1 Why vendor reports need caution

Enterprises encounter many TCO reports from hardware vendors and service providers that often give figures strongly favoring local deployment, but their conventions and assumptions need independent review. Understanding the difference between vendor and independent calculation is the premise of avoiding marketing material.

### 14.2 Typical conclusions of vendor reports

One hardware-oriented TCO report concludes that at high utilization local deployment breaks even within four months with a per-million-token cost advantage up to 17 times (Lenovo Press, 2026). Another independent study covering 54 deployment scenarios gives a break-even range from 18 months to 9 years, a huge spread (PremAI, 2026). The difference lies mainly in assumptions rather than arithmetic.

### 14.3 Source one: benchmark

Vendor reports often compare local with more expensive vendor-hosted services rather than the cheapest commoditized API, which magnifies local advantage; this paper benchmarks all three tiers and finds local still does not win in most realistic scenarios even against flagship. The benchmark choice directly determines the direction.

### 14.4 Source two: utilization

Vendor reports usually assume hardware runs at high utilization for long to amortize fixed cost, but industry experience recommends planning average utilization at 30 to 40 percent because high utilization sacrifices latency and stability. Moving utilization from 80 to 35 percent multiplies local unit cost.

### 14.5 Source three: labor and software

Vendor reports sometimes understate or omit operations labor, software licensing, and hidden costs, which are precisely the big items of local TCO. This paper fully counts a team of three to five costing over a million and NIM licensing, yielding a more conservative conclusion.

### 14.6 Source four: time window

Conclusions such as four-month break-even usually build on a specific short-term high-load window, ignoring utilization fluctuation, model replacement, and idle risk over the three-year depreciation cycle. The independent study’s longest nine-year payback better reflects low-utilization reality.

### 14.7 The methodological stance of independent calculation

This paper does not assume local or cloud is better but makes all assumptions explicit so enterprises can insert their own parameters. When citing vendor reports, enterprises should demand disclosure of utilization, benchmark, labor, and software conventions and independently recompute with the script rather than accept the conclusion. That is the value of a reproducible method over marketing material.

## 15 The Legal and Contract Dimension of Supplier Lock-in

### 15.1 Lock-in is not only technical

Supplier lock-in is usually understood as technical migration difficulty, but it is equally a legal and contract problem. Contract clauses determine the exit ability at price increases, shutdown, or disputes, so exit arrangements should be written clearly before signing rather than discovered at migration.

### 15.2 Data portability and exit clauses

Enterprises should specify data ownership, export format and period, and the return and deletion obligations at termination, ensuring data can be fully retrieved. Open, standard export formats are key; proprietary formats in fact raise migration cost.

### 15.3 Price-adjustment and service-change clauses

Cloud contracts should set notice periods and limits on price adjustment to prevent unilateral increases, and watch model shutdown and interface change clauses, which may force passive migration. Although local has no external price increase, model and software lifecycles remain vendor-influenced.

### 15.4 Service levels and responsibility

Service-level agreements set availability, failure response, and compensation; enterprises should watch liability caps and disclaimers to avoid lacking remedy when key business is interrupted. Audit rights and compliance evidence clauses are equally important for regulated enterprises.

### 15.5 External regulatory constraints on lock-in

As the related project study observes, regulators are examining lock-in in cloud markets, and market investigations and data legislation may lower switching cost and strengthen portability. Enterprises can use these external rules to negotiate better exit terms.

### 15.6 Exit ability as a governance asset

Credible exit ability is both contract clauses and architecture (open standards, independent backups) and institutional arrangements (periodic migration drills). Enterprises should treat it as a continuously maintained governance asset rather than a one-time contract review. The next chapter discusses network and security architecture.

## 16 Network, Security, and High-Availability Architecture

### 16.1 Network segmentation and zero trust

The security architecture of local and hybrid environments builds on network segmentation and zero trust. Enterprises should segment model services, data storage, and management networks, distrust internal traffic by default, authenticate and authorize every access, and limit lateral movement to reduce the impact after a single point is breached.

### 16.2 Data encryption

Encryption covers both in transit and at rest: service communication uses encrypted transport, stored data and model weights are encrypted, and keys are managed by the enterprise. The local advantage is that keys and data stay under enterprise control without external key management.

### 16.3 Model and prompt-injection protection

Large models introduce specific security risks, especially prompt injection and data leakage. Enterprises should filter input and output, limit the tools and data a model can access, desensitize sensitive output, and sandbox agent actions to prevent induced unauthorized operations.

### 16.4 High availability and redundancy

High availability removes single points of failure: multi-instance deployment of key components, GPU redundancy, load balancing, and automatic failover. This also explains why actual GPU configuration is well above capacity need, partly reserved for high availability.

### 16.5 Disaster recovery and backup

Disaster recovery sets recovery goals, backs up data and configuration regularly, and keeps backups in isolated environments to prevent ransomware from destroying both primary and backup. Recovery plans need periodic drills.

### 16.6 Boundary security in hybrid environments

In hybrid architecture, the connection between local and cloud is the security focus, using dedicated links, encrypted channels, and clear data-flow policy to prevent data losing control across environments. The complexity of security architecture is a governance cost the hybrid option must count. The next chapter turns to the economics of open-source ecosystems and software licensing.

## 17 Economic Analysis of Open-Source Ecosystems and Licensing

### 17.1 The cost advantage of an open-source inference stack

Adopting an open-source inference framework avoids per-GPU vendor licensing, which is substantial at cluster scale. At about 4,500 US dollars per GPU per year, an 80-GPU cluster would pay over 2.5 million yuan a year in licensing, enough to change the TCO comparison. The open-source stack reduces this to zero at the cost of relying more on internal team capability.

### 17.2 Open source is not zero cost

The software is free, but using it is not costless. Deployment, tuning, security maintenance, and version upgrades all need engineers, and this labor is already counted in TCO. The choice between open source and vendor is essentially a trade-off between external licensing and internal labor and risk.

### 17.3 The economics of open-weight models

Beyond inference frameworks, open weights carry economic meaning: enterprises can run the model on their own hardware, avoid continuous per-token payment, and hold the model version, consistent with the related study’s judgment that open weights make local feasible. But the capability and safety of open-weight models need self-evaluation.

### 17.4 Compliance details of license agreements

Open source does not mean unconstrained; licenses differ on commercial use, redistribution, and derivatives, and enterprises should review the terms of models and software to avoid compliance risk. Some “open” models carry usage limits or commercial clauses needing legal confirmation.

### 17.5 Avoiding double lock-in

Sticking to open-source frameworks and open weights helps avoid adding software and model lock-in beyond the hardware platform, preserving future migration flexibility. This matches the governance logic of open standards and exit ability. The next chapter discusses institutionalizing cost governance.

## 18 FinOps: Institutionalizing Cost Governance

### 18.1 Why FinOps is needed

Model cost changes dynamically with usage, and both cloud per-token billing and local resource utilization need continuous visibility, allocation, and optimization. FinOps turns cost governance from a one-time budget into a continuous process across engineering, finance, and business, avoiding cost runaway or idle resources.

### 18.2 Cost visibility and allocation

The first step is cost visibility, aggregating cost by team, application, and workload and allocating shared local infrastructure and cloud fees to actual users so cost responsibility is clear. Without allocation, teams lack motivation to optimize and over-occupy resources.

### 18.3 Utilization monitoring

For local GPUs, continuous utilization monitoring is key because low utilization directly raises unit cost. The simulation shows actual local configuration far exceeds capacity need; if utilization stays low in reality, expansion should be postponed or scale reassessed rather than continually buying hardware.

### 18.4 Budgets and alerts

Set budgets and usage alerts to intervene at abnormal growth; for the cloud, prevent runaway agent loops or unoptimized calls causing surprise bills; for local, fold depreciation and labor into annual budgets so hidden costs are not ignored.

### 18.5 Continuous optimization

FinOps is a continuous optimization loop: periodically review instance and model choices, quantization, caching, and call patterns, and dynamically move workloads between local and cloud. Hybrid architecture provides room for this.

### 18.6 Aligning cost and value

The goal is not simply to cut cost but to align cost with business value, investing in high-value scenarios and cutting low-utility spending, which requires combining cost data with business outcomes. The next chapter first looks at concrete situations across industries, then concludes.

## 19 Deployment Situations by Industry

### 19.1 Finance

Finance handles large amounts of regulated customer data and transaction information with strict compliance, and data staying within the domain is often a hard constraint, so local or private deployment is favored, with the cloud used mainly for non-sensitive peripheral scenarios. The high demands of finance on latency, auditing, and traceability also strengthen local control value.

### 19.2 Healthcare

Medical data is sensitive personal information protected by specialized rules, and local deployment helps meet data localization and privacy; but medical institutions usually lack strong operations teams, so hosted private cloud or hybrid may be more realistic than fully self-built. This paper gives no individual medical advice and discusses only deployment governance.

### 19.3 Manufacturing

Manufacturing cares about confidentiality of industrial knowledge, design drawings, and process data, and local deployment keeps this data internal while supporting on-site low-latency applications; factory network conditions and offline needs also make local or edge more suitable.

### 19.4 Government

Government scenarios require high data sovereignty and autonomous control, usually favoring local and private environments with network isolation, auditing, and stable operation, and cloud options must meet strict compliance and admission requirements.

### 19.5 Retail and internet

Retail and internet data sensitivity is more layered; customer-facing high-concurrency, volatile scenarios suit cloud elasticity, while parts involving user privacy and core business data need governance, and hybrid architecture is common.

### 19.6 Common features of industry situations

Industries differ, but the decision logic is the same: first set boundaries by data sensitivity and compliance, then choose architecture by scale and latency, and finally verify with full TCO. Industry mainly changes the weight of factors rather than the method. The next chapter discusses how to measure workload.

## 20 Workload Measurement and Forecasting

### 20.1 The risk of assumed usage

The key input to the simulation is tokens per user per day, and this parameter is most easily set by guesswork. Over-optimistic assumptions make local look worthwhile, while over-conservative ones understate cloud cost. Enterprises should use measured data rather than subjective assumptions where possible.

### 20.2 Collecting real data from pilots

The most reliable method is to instrument real users during pilots, collecting per-user request count, input and output tokens per request, usage time distribution, and peak concurrency, to obtain the organization’s own usage distribution rather than industry averages.

### 20.3 Separating input and output

Input and output tokens differ in cost and throughput meaning; output is usually more expensive and constrained by generation speed, and should be counted separately. The script simplifies with blended tokens, but enterprises able to do so should split them for accuracy.

### 20.4 Time distribution and peaks

Measurement should also characterize time distribution, identifying peak periods and the amplification of peak over average, which directly determines capacity redundancy. The peak factor should be estimated from real logs rather than assumed.

### 20.5 Growth and uncertainty

Usage forecasting needs growth trends and uncertainty, especially as agent scaling may bring order-of-magnitude changes. Enterprises should make interval forecasts rather than single points and use scenario analysis to cover high and low growth paths.

### 20.6 Connecting measurement back to the framework

After collecting real parameters, replace the assumed constants at the top of the script and rerun to get results fitted to the organization. This measure-insert-recompute closed loop is the key to making the method land. The next chapter discusses the relationship of model choice to cost.

## 21 Model Choice and Cost Trade-offs

### 21.1 Not every task needs the largest model

A common error is to standardize the largest, strongest model for all tasks, inflating cost. Many routine tasks (classification, summarization, extraction) are met by smaller models, and only complex reasoning needs flagship capability. Tiering models by task difficulty is a major source of cost optimization.

### 21.2 Model cascades

One systematic approach is cascading: first process with a small model and escalate to a large one only when confidence is low, significantly lowering average cost while preserving effect. Combined with hybrid architecture, it optimizes both model size and deployment environment.

### 21.3 The effect of quantization on capability

As noted, quantization lowers hardware need but may affect performance; enterprises should evaluate the effect before and after quantization on concrete tasks to find an acceptable accuracy-cost balance rather than use the lowest precision indiscriminately.

### 21.4 Specialized versus general models

A specialized model fine-tuned for a domain often reaches the effect of a general large model at smaller scale and lower inference cost; but fine-tuning itself needs data and investment, and its scale benefit should be assessed.

### 21.5 The dynamism of model choice

Model capability and price change quickly, so model choice is not a one-time decision but should be periodically reassessed. This returns to model lifecycle governance: keep the flexibility to switch models and avoid lock-in to a single one. The next chapter discusses organizational capability and talent.

## 22 Organizational Capability and Talent

### 22.1 Local deployment tests organizational capability

Choosing local is essentially choosing to build and maintain a professional team over the long term. Models do not run stably once bought; weight loading, memory management, inference optimization, monitoring and alerting, failure recovery, and security hardening all need continuous engineering capability. Whether the organization has or can build this capability is a realistic constraint.

### 22.2 Team role composition

A complete local team usually includes platform engineers, inference performance engineers, security and operations staff, and application developers interfacing with the business; small organizations may need one person in multiple roles. The FTE configuration in TCO quantifies these roles.

### 22.3 Talent scarcity and cost

Industry sources show qualified AI infrastructure engineers earn from 300,000 yuan a year and talent is scarce, and hiring and retention themselves are difficult. When choosing local, enterprises should assess the local talent market and long-term labor availability, not just whether they can hire now.

### 22.4 How cloud and hosting substitute capability

For organizations lacking a team, cloud or hosted private cloud outsources infrastructure capability to suppliers, lowering the organizational capability threshold, an important benefit beyond explicit cost. Enterprises should judge between building capability and buying service in light of long-term strategy.

### 22.5 Knowledge retention and documentation

Whether self-built or outsourced, organizations should document architecture, processes, and emergency plans to avoid knowledge concentrating in individuals. This is also the meaning of collaboration records and reproduction notes. The next chapter discusses integration with existing IT systems.

## 23 Integration with Existing IT Systems

### 23.1 Models are not isolated systems

Deploying models is not building a standalone service but connecting to existing identity, data, application, and security systems. Integration complexity and cost are easily underestimated parts of TCO and affect landing speed.

### 23.2 Identity and permission integration

The model platform should connect to the enterprise’s existing unified identity and access management, reusing accounts, roles, and permissions rather than building a separate identity system, consistent with zero trust and least privilege.

### 23.3 Data and system interfacing

Models often need access to internal knowledge bases, databases, and business systems, and data access, synchronization, permission control, and interface development all need investment. The local advantage is that these connections happen on the intranet with data staying inside; the cloud needs secure data channels.

### 23.4 Application and workflow integration

Embedding model capability into existing office and business workflows needs application development, interface wrapping, and front-end changes. Enterprises should prefer standard interfaces and open protocols to reduce integration coupling and keep future replacement flexible.

### 23.5 Operations and monitoring integration

Model platform monitoring, logs, and alerts should merge into the existing operations system for unified observability rather than a monitoring island, which is also the basis of FinOps cost visibility and security auditing.

### 23.6 Effect of integration on architecture choice

Organizations whose existing systems are mainly local and private integrate more smoothly locally; those deeply using cloud services may find cloud integration smoother. Integration cost should be included in full TCO. The next chapter discusses special scenarios such as edge deployment.

## 24 Edge Deployment and Special Scenarios

### 24.1 When edge is needed

When compute must be near where data is produced, such as factory floors, stores, vehicles, or remote environments with unreliable networks, centralized data centers or the cloud do not apply; edge deployment places smaller models on local devices for offline, low-latency, on-site processing.

### 24.2 Edge hardware constraints

Edge devices have limited compute and memory and usually run quantized small models, making model compression and lightweighting key. The cost logic differs from data centers, emphasizing device cost, power, and on-site maintainability rather than throughput alone.

### 24.3 Offline and disconnected availability

A shared value of edge and local is offline availability without public-network dependence, a hard requirement where network interruption is costly or connections unstable, which cloud APIs cannot meet.

### 24.4 Central management and edge coordination

Many edge nodes need central management, remote updates, and monitoring, and model updates must be distributed safely, bringing cloud-edge-device coordination; governance should prevent edge nodes becoming weak security links.

### 24.5 The place of special scenarios in decisions

Edge usually forms part of the overall architecture alongside central local and cloud rather than a standalone option. It further shows enterprises should choose compute location by scenario rather than cover all needs with one environment. The next chapter gives a phased migration roadmap.

## 25 Phased Migration Roadmap

### 25.1 Avoid one-time large outlays

A major risk of local infrastructure is spending large capital before demand is validated, ending idle due to low utilization. The phased roadmap controls uncertainty through small validation and gradual expansion.

### 25.2 Phase 1: Cloud pilot

The first phase pilots quickly with cloud APIs, validating business value and collecting real usage and peak data while bearing almost no fixed cost. The measured data is the basis for later capacity planning.

### 25.3 Phase 2: Data grading and small-scale local

After identifying sensitive data and high-load scenarios, introduce a small local environment for work that must stay internal, forming the earliest hybrid architecture while keeping the cloud for elastic and non-sensitive loads.

### 25.4 Phase 3: Expansion by utilization

Expand local hardware in batches based on measured utilization and growth, adding GPUs only when utilization approaches the planning ceiling, and verify with TCO at each expansion.

### 25.5 Phase 4: Governance and exit drills

As scale grows, complete identity, auditing, FinOps, and high availability, and periodically drill exit and migration to keep the architecture switchable.

### 25.6 The value of the roadmap

The roadmap turns the static local-versus-cloud choice into dynamic adjustment as the business evolves, controlling capital risk while preserving future flexibility. The next chapter collects the key assumptions.

## 26 Key Assumptions and Parameter List

### 26.1 The need for explicit assumptions

The conclusions rest on a set of parameters; verifiable ones come from public sources and those not precisely obtainable are explicit assumptions. Listing assumptions centrally helps readers judge the boundary and lets enterprises substitute their own parameters.

### 26.2 Price and exchange assumptions

The exchange rate is assumed at 7.1 yuan per US dollar for converting dollar quotes; cloud API prices use the related study’s November 2026 convention; hardware quotes come from the public market. These price parameters change over time and need the most regular updates.

### 26.3 Utilization and peak assumptions

Average utilization is 35 percent and the peak factor 2.5, both explicit; the former has industry support and the latter should be replaced by measured data where possible. These two strongly affect capacity.

### 26.4 Labor and hosting assumptions

Engineer salary is 300,000 yuan, social-security multiplier 1.3, electricity price 0.75 yuan per kWh, and PUE 1.5, reflecting typical but not enterprise-specific conditions.

### 26.5 Workload assumptions

The three workload tiers are assumed typical intensities, with the high tier corresponding to agent scaling; enterprises should replace them with pilot measurements.

### 26.6 Effect of assumption changes

As sensitivity shows, single parameters within reasonable ranges do not change the direction; what can change the conclusion is an order-of-magnitude workload change. Enterprises should focus on accurately measuring workload rather than the precision of secondary parameters. The next chapter discusses common pitfalls.

## 27 Common Pitfalls and Anti-patterns

### 27.1 Comparing only purchase price and token price

The most common pitfall is directly comparing server purchase price with cloud token price, ignoring local labor, hosting, software, and hidden costs and thus underestimating local TCO. Full convention is essential.

### 27.2 Over-configuring by full load or peak

Planning by hardware full load or theoretical peak leads to low utilization and idle resources. Realistic average utilization is only 30 to 40 percent, and capacity should be based on this with reasonable redundancy.

### 27.3 Treating vendor reports as neutral

As noted, vendor reports have a stance, and direct adoption overstates local benefit. Independently recompute and demand disclosure of key assumptions.

### 27.4 Ignoring exit and portability

Not considering exit at signing means discovering proprietary formats and contract limits at migration. Exit must be arranged at the architecture and contract stages.

### 27.5 One-size-fits-all architecture

Forcing all workloads into pure local or pure cloud ignores differences in sensitivity and usage. Hybrid that allocates by workload is usually more reasonable.

### 27.6 Treating the choice as one-time

Technology and prices change quickly, and a fixed decision drifts from reality. Through FinOps and periodic review, treat architecture as continuously adjusted. Recognizing these pitfalls, the next chapter gives an operational checklist.

## 28 Decision Checklist

### 28.1 Workload and data

The first group: have all scenarios been inventoried and classified by sensitivity; which data must stay internal; is there pilot-measured usage and peak data; are input and output tokens counted separately.

### 28.2 Capacity and hardware

The second: is capacity calculated at realistic 30 to 40 percent utilization; is the peak factor data-supported; does actual configuration include high-availability redundancy; is phased expansion planned rather than one-time purchase.

### 28.3 Cost

The third: does local TCO include depreciation, labor, power, cabinet, and software; is the cloud benchmarked across tiers; are hidden costs counted; has the script independently recomputed and shown critical intensity.

### 28.4 Governance and security

The fourth: is identity unified with least privilege; are logs complete for auditing; are model update and rollback ready; have high availability and disaster recovery been drilled; are model-specific risks such as prompt injection protected.

### 28.5 Contracts and exit

The fifth: are data ownership and export format clear; are price-adjustment and shutdown clauses set; are service levels and responsibility clear; is credible exit retained and periodically drilled.

### 28.6 Continuous operations

The last: is FinOps allocation and monitoring established; are utilization and cost periodically reviewed; is the architecture based on open standards to stay switchable. This checklist can be used item by item in reviews. The next chapter gives the full conclusion.

## 29 Inference Performance Engineering

### 29.1 Throughput is not single-request speed

Enterprise inference cares not how fast one request generates but how many requests can be served stably at once on a given GPU, total throughput, and tail latency. Performance engineering raises effective throughput under limited memory and compute, directly reducing the hardware needed for capacity.

### 29.2 KV cache

Autoregressive models cache attention keys and values for each request during generation; KV cache grows with concurrency and context length and is a major memory cost, another reason capacity planning cannot look only at model weights. Optimizing KV cache (such as paged management) markedly raises concurrent requests.

### 29.3 Continuous batching

Traditional batching waits for a whole batch to finish before releasing resources, and mixed-length requests slow each other; continuous batching inserts new requests immediately on completion to keep GPUs highly occupied, a key throughput technique and core capability of mainstream open-source frameworks.

### 29.4 Differences in quantization methods

Quantization paths (such as GPTQ, AWQ, and GGUF for consumer cards) differ in memory saving, accuracy retention, and hardware fit, and should be chosen by target GPU and task rather than only bit width.

### 29.5 Speculative decoding and other acceleration

Speculative decoding drafts with a small model and verifies with a large one, reducing serial generation steps without changing output; there are also cache reuse and prefix sharing. The gains need measurement on the enterprise workload.

### 29.6 Meaning of performance engineering for cost

Every improvement equals carrying more work on the same hardware, improving local utilization and unit cost. The engineering capability of the local team is itself a cost variable; weak capability yields less from the same hardware. The next chapter discusses data sovereignty and cross-border transfer.

## 30 Data Sovereignty and Cross-border Transfer

### 30.1 Compliance of cross-border calls

When calling overseas cloud APIs, enterprise data may leave the country in transit and processing, triggering data-export compliance. Many jurisdictions set assessment, certification, or standard-contract mechanisms for cross-border transfer of important data and personal information, and violations carry legal liability, a key reason regulated enterprises favor local or domestic private deployment.

### 30.2 Data localization requirements

Some industries and jurisdictions explicitly require certain data to be stored and processed domestically, making overseas cloud infeasible in those scenarios and local or domestic private cloud a compliance necessity.

### 30.3 Data processing agreements

Whether domestic or overseas, the enterprise as data controller must sign data processing agreements with the model provider, specifying purpose, scope, security measures, sub-processing, and deletion, which connects with contract governance.

### 30.4 Sovereignty and autonomous control

Sovereignty also extends to autonomous control over infrastructure and the technology stack, avoiding key capability being subject to external policy changes. Government and key industries are especially sensitive, an institutional driver of local deployment.

### 30.5 Architectural meaning of compliance-driven rules

Sovereignty and cross-border rules are often hard constraints rather than suggestions; enterprises should first make compliance judgments to set the feasible boundary, then compare cost within the feasible set. The next chapter discusses environment and sustainability.

## 31 Energy Use and Sustainability

### 31.1 Energy structure of large models

Inference continuously consumes power, which forms both cost and carbon emissions. Local cluster power is determined by IT load and PUE and is already counted in TCO; the cloud includes energy in token price but its carbon footprint is not directly visible.

### 31.2 Environmental meaning of utilization

Low utilization means the same fixed power serves fewer requests, raising per-token energy and carbon intensity, so raising utilization is both cost and environmental optimization, consistent with FinOps and performance engineering.

### 31.3 Energy efficiency of local versus cloud

Large cloud data centers usually have better PUE and more efficient scale scheduling, while small local rooms may be disadvantaged; but enterprises can improve with clean power, better PUE, and utilization. Simply asserting either is greener is unreliable.

### 31.4 Carbon disclosure and governance

Enterprises with sustainability disclosure need to account for Scope 2 power emissions; cloud relies on supplier carbon data while local can account from actual use. Carbon governance is becoming a new dimension of deployment decisions.

### 31.5 Synergy of sustainability and cost

Most energy-efficiency optimizations (utilization, less idle, better PUE) cut both cost and carbon, and enterprises can combine the two. The next chapter discusses multi-model and inference routing.

## 32 Multi-model and Inference Routing

### 32.1 Why a unified routing layer is needed

Enterprises usually use multiple models and environments, and a unified routing layer distributes requests among them, shielding applications from the underlying layer so models and environments can be replaced without affecting applications, a key architecture component against lock-in.

### 32.2 Routing by task and cost

The routing layer can send requests to the most suitable model and environment by task difficulty, data sensitivity, and real-time cost: simple tasks to local small models, sensitive tasks internal, and complex reasoning to flagship, minimizing cost while preserving effect, consistent with cascades.

### 32.3 Failover and load balancing

The routing layer also handles failover and load balancing, switching to backup when a model or environment is unavailable, improving reliability and letting local and cloud back each other.

### 32.4 Unified entry for observability and governance

All requests pass through the routing layer, enabling unified collection of usage, cost, and quality metrics as a single data source for FinOps, auditing, and model evaluation.

### 32.5 Importance of open interfaces

The routing layer should build on open standard interfaces so enterprises can freely connect different vendors and self-hosted models, preventing the routing layer itself becoming a lock-in point. The next chapter discusses cloud commitments and reservations.

## 33 Cloud Commitments and Reservation Discounts

### 33.1 Enterprise options beyond on-demand prices

The simulation computes cloud cost at on-demand token prices, but at scale enterprises can usually obtain discounts through committed usage, reserved capacity, or enterprise agreements, and the actual unit price may be below the public on-demand price. This means the cloud cost here is a conservative upper bound, and the real advantage may be larger.

### 33.2 Trade-off between commitment and elasticity

Commitment buys discount but requires guaranteed consumption, and underuse is still paid, resembling local fixed cost. Enterprises should commit only after usage is validated.

### 33.3 Effect on break-even

If the actual cloud unit price falls further through commitment, the critical intensity for local to turn around rises, and the direction of the critical analysis becomes even firmer.

### 33.4 Multi-supplier strategy

Enterprises can split commitments across suppliers and, with the routing layer, stay switchable, avoiding deep binding of discounts to a single supplier, consistent with regulatory encouragement.

### 33.5 Information advantage in negotiation

Holding real usage and full TCO gives enterprises an information advantage in judging whether a discount truly beats local or hybrid rather than being attracted by surface discounts. The next chapter discusses security threat modeling.

## 34 Large Model Security Threat Modeling

### 34.1 Threat modeling instead of scattered protection

Enterprise security should first identify threats, assess likelihood and impact, and then deploy controls rather than patch scattered issues. Threat modeling unifies model-specific and traditional information-security risks into a complete picture.

### 34.2 Prompt injection

Prompt injection is the most prominent new threat; attackers craft inputs to induce the model to ignore instructions, leak data, or execute unauthorized actions. Protection includes input isolation, least privilege, output filtering, and strict limits on tools, assuming injection cannot be fully removed and using permission boundaries as backstop.

### 34.3 Data leakage and training memory

Models may leak sensitive data in output, and in cloud scenarios whether inputs are used for retraining must be confirmed; local fundamentally avoids data outflow.

### 34.4 Model and supply-chain risk

Model weights, inference frameworks, and dependencies form a supply chain that may be poisoned or contain vulnerabilities; enterprises should verify sources, minimize dependencies, and keep updating, and open-source components also need security maintenance.

### 34.5 Autonomous execution risk of agents

Agents can call tools and execute actions autonomously, and once manipulated or mistaken, impact extends from information to actual operations; sandboxes, limits, human confirmation, and full auditing are needed.

### 34.6 Traditional threats do not disappear

Identity theft, permission abuse, network attacks, and ransomware remain, and zero trust, encryption, and backup are still necessary. Threat modeling maps these risks to controls by priority. The next chapter discusses future scenarios and trends.

## 35 Future Scenarios and Trend Outlook

### 35.1 Price trends

Model commoditization drives cloud prices steadily down, with the cheap tier near marginal cost, strengthening cloud cost advantage in the short term. But prices cannot fall forever and may stabilize, and enterprises should watch the curve rather than assume current low prices are eternal.

### 35.2 Hardware and efficiency trends

Hardware gains and inference efficiency improve both local and cloud, but lower unit compute cost is usually offset by larger models and higher usage (Jevons paradox), and agent scaling may bring order-of-magnitude growth in total usage.

### 35.3 Evolution of workloads

As agents move from assistance to autonomous execution, per-user call volume may rise sharply, the variable most likely to push local toward cost feasibility. The high tier and critical analysis characterize this uncertainty.

### 35.4 Regulatory trends

Data governance, cloud competition, and portability legislation may keep lowering switching cost and constraining lock-in, continually changing the relative attraction.

### 35.5 Meaning for decisions

Facing multiple uncertainties, the robust strategy is not betting on a single future but keeping architecture flexible, phased, and exit-capable so the enterprise can adjust with trends. The next chapter compares the related study in detail.

## 36 Systematic Comparison with the Related Study

### 36.1 Expansion of analysis unit

The related study uses individuals and a single card; this paper expands to tiered organizations and multi-card clusters, making capacity, concurrency, and high availability new core problems.

### 36.2 Expansion of cost convention

The related study mainly compares electricity and token fees; this paper includes labor, hosting, software, and hidden costs. After these enter, the local disadvantage is more pronounced because enterprise operations labor is a million-level rigid expense.

### 36.3 Consistent direction of conclusions

Despite the expanded convention, the direction is consistent: local breaks even on pure cost only at high load against flagship, and the real value lies in governance and control. This cross-level consistency strengthens credibility.

### 36.4 New governance dimension

Beyond the cost analysis, this paper systematically adds data security, permissions, auditing, model lifecycle, contract exit, and FinOps, raising the question from worth-it to how-to-govern.

### 36.5 Methodological continuity

Both studies insist on reproducibility, explicit parameters, and no fabrication, and this paper keeps the cloud-price convention for comparability, enabling the project studies to corroborate rather than conflict. The next chapter fully breaks down tier TCO with item data.

## 37 Item Breakdown of Tiered TCO

### 37.1 Item data

The table lists the four items of local annual cost for each tier (unit: 10,000 yuan/year; script output).

| Tier | Depreciation | Labor | Power | Cabinet | Total |
| --- | --- | --- | --- | --- | --- |
| Departmental | 6.00 | 19.50 | 0.27 | 3.00 | 28.77 |
| Small-medium | 17.33 | 78.00 | 0.90 | 8.00 | 104.23 |
| Large | 80.00 | 156.00 | 3.60 | 24.00 | 263.60 |
| Very large | 366.67 | 351.00 | 18.00 | 90.00 | 825.67 |

### 37.2 Labor is the largest item

Labor is the largest item at departmental, small-medium, and large tiers, generally over half, and near 43 percent even at very large. This confirms local deployment is first an organizational capability investment rather than simply buying hardware.

### 37.3 Depreciation rises with scale

Depreciation jumps to 3.67 million at very large, becoming a big item alongside labor and reflecting the large capital of the cluster.

### 37.4 Power share is surprisingly small

A counterintuitive result is that power share is small, only 180,000 yuan or about 2 percent at very large, because labor and depreciation are so large. This corrects the misconception that local cost is mainly electricity; the real burdens are people and equipment.

### 37.5 Decision meaning of the breakdown

The breakdown tells enterprises the key to controlling local cost is not lowering electricity price but sizing hardware reasonably (avoiding over-purchase) and raising team efficiency, honestly assessing whether the fixed investment matches the governance value.

## 38 Key Concepts and Terminology

### 38.1 On-premises, private, hosted, and hybrid

Terms are often mixed. On-premises means hardware at the enterprise site managed by the enterprise; private deployment may be at the enterprise or dedicated resources in a third-party data center; hosted private cloud is operated by the provider with the enterprise not managing hardware; hybrid combines environments. Enterprises should understand the actual delivery model rather than the name.

### 38.2 CapEx and OpEx

Capital expenditure is a one-time long-term asset outlay such as servers; operating expenditure is period cost such as cloud, labor, and rent. Local is mainly CapEx and cloud mainly OpEx, with different financial, cash-flow, and tax treatment.

### 38.3 TCO and unit cost

TCO is total cost over a period; unit cost is cost per token or per user. Scale and utilization affect unit cost through amortizing fixed cost, so the same TCO yields very different unit costs at different usage.

### 38.4 Portability, interoperability, and data portability

Portability means migration across environments, interoperability means systems working together, and data portability specifically means data can be retrieved and transferred; together they form the technical basis against lock-in.

### 38.5 Methodological value of clear concepts

Terminology confusion often causes inconsistent comparison. The glossary provides bilingual correspondence so cost and governance discussions build on clear definitions. The next chapter walks through the decision with a worked example.

## 39 Worked Example of an Enterprise Decision (Illustrative)

### 39.1 Example setup

The following is explicitly illustrative and represents no real enterprise. Consider an organization of about 600 people handling both customer-sensitive information and general office tasks, planning models across customer service, documents, and internal Q&A.

### 39.2 Step 1: Inventory and grading

Workloads split into two: customer service and internal Q&A involving sensitive data must stay internal, while non-sensitive document summarization can move to the cloud, directly pointing to hybrid.

### 39.3 Step 2: Capacity and cost

Following the large tier, capacity at medium load needs only about 3.4 GPUs, but with peaks, discreteness, and high availability the actual configuration is 16. Local annual cost is about 2.64 million (1.56 million labor, 800,000 depreciation); if all moved to the cloud, medium cloud cost is only about 126,000 and high 315,000.

### 39.4 Step 3: Judging the real reason for local

The figures show local is clearly not worth it on pure cost, so the enterprise must answer whether keeping data within the domain and compliance auditing is worth about 2.5 million a year more than the cloud—a governance value judgment rather than cost calculation.

### 39.5 Step 4: Hybrid solution

The practical choice is hybrid: smaller local resources for sensitive work, with non-sensitive and variable loads on the cloud, meeting compliance while avoiding fixed hardware for all demand, and keeping models replaceable through the routing layer.

### 39.6 Lessons of the example

The example walks the full method; the key lesson is cost calculation answers how much each option costs, while the final decision also answers whether the governance value is worth the difference, and the two cannot substitute. The next chapter discusses decisions under uncertainty.

## 40 Decisions Under Uncertainty

### 40.1 Uncertainties faced

Enterprises face not certain figures but multiple uncertainties: future usage, price trends, model replacement, regulatory change, and supplier behavior. Treating single-point forecasts as fact is the root of over-investment.

### 40.2 Scenario planning rather than single-point prediction

The low, medium, high workloads and multiple cloud tiers are scenario thinking; enterprises should assess performance across scenarios rather than bet on one most likely future.

### 40.3 Real-options thinking

Phased investment with credible exit and scalability essentially preserves real options: invest small first, then expand or turn after gaining information, postponing large irreversible outlays until uncertainty falls.

### 40.4 The value of reversibility

Cloud and hybrid are more reversible, while large local capital is less reversible; when uncertainty is high, reversibility itself has value and should be weighted rather than only comparing static cost.

### 40.5 Robust rather than optimal

Under uncertainty, the goal is a robust option that does not do badly across scenarios rather than a fragile one optimal only in a single scenario, further supporting flexible hybrid architecture. The next chapter assesses privatization maturity.

## 41 Maturity Assessment of Privatized Deployment

### 41.1 Why assess maturity

Not all organizations have the conditions to self-build and operate local models, and forcing self-build at low maturity leads to instability, security holes, and cost runaway. Maturity assessment helps locate the stage and the capabilities to build.

### 41.2 Technical maturity

The technical dimension looks at mastery of GPUs, inference frameworks, quantization, and performance optimization. Teams at low maturity should prefer hosted or cloud rather than self-build directly.

### 41.3 Data maturity

The data dimension looks at data governance, grading, and quality; model value depends on data, and organizations with chaotic data cannot produce value even with a good platform.

### 41.4 Security and governance maturity

The security dimension looks at identity, permissions, auditing, and emergency capability; regulated industries especially need to reach the level before deployment.

### 41.5 Operations maturity

The operations dimension looks at monitoring, FinOps, capacity management, and continuous improvement, determining whether the platform runs stably and economically over the long term.

### 41.6 Phased path of maturity

Maturity is reached gradually through phased implementation rather than all at once; enterprises should include maturity assessment in the decision and use hosting to transition when capability is insufficient. The next chapter discusses post-deployment operations.

## 42 Post-deployment Operations and Continuous Improvement

### 42.1 Launch is not the end

Long-term value depends on continuous operations: stability, cost, security, and effect all need maintenance and improvement in running, and many failed projects lose not in building but in neglecting operations.

### 42.2 Stability and incident management

Build monitoring, alerting, and incident response, grade failures, review them, and form improvements so the same problems do not recur. High availability and disaster recovery need drills to verify.

### 42.3 Cost operations

Through FinOps, continuously track utilization and allocated cost, periodically review resource use, clear idle, and adjust scale, making cost governance normal rather than one-time.

### 42.4 Security operations

Security is continuous confrontation, needing patch updates, anomaly monitoring, refreshed threat models, and periodic audits, with model-specific prompt injection and leakage monitored in running.

### 42.5 Effect evaluation and iteration

Continuously evaluate model effect, iterate models, prompts, and workflows with user feedback and business metrics, and regression-test at model updates to prevent degradation.

### 42.6 Organizational support for operations

Continuous operations need clear responsibility and processes, fixing operations duties in the team rather than relying on individuals. This returns to labor cost: operations investment is a necessary part of local TCO. The next chapter reviews methodology and research contribution.

## 43 Methodological Review and Research Contribution

### 43.1 Methodological contribution

The first contribution is method: turning the enterprise local-versus-cloud choice from qualitative judgment relying on experience and vendor material into a reproducible capacity and TCO framework with explicit parameters, implemented with only the standard library to lower the reproduction threshold.

### 43.2 Contribution in convention

The paper insists on full TCO, including labor, hosting, software, and hidden costs, correcting the common bias of comparing only purchase price and token price, and the item breakdown reveals labor and depreciation are the real big items while power is small.

### 43.3 Contribution in conclusion

Scenario simulation and critical analysis quantitatively locate the boundary of local cost advantage: local is hard to beat the cloud on pure cost in realistic scenarios, and its value lies in governance and control, with hybrid the practical choice. This is consistent across levels with the related study.

### 43.4 Contribution in governance

The paper extends cost analysis to data security, permissions, auditing, model lifecycle, contract exit, and FinOps, forming a unified cost-and-governance framework with a checklist and phased roadmap for landing.

### 43.5 Implications for future research

Future work can calibrate parameters with desensitized real-enterprise data, extend throughput modeling for more models and hardware, include business benefit and risk expected cost, and refine commitment discounts and carbon. The next chapter gives a point summary for different readers.

## 44 Point Summary for Different Readers

### 44.1 For technical decision-makers

Focus on: capacity planning at realistic utilization to avoid over-configuration; performance engineering and the routing layer as the core of utilization and replaceability; open standards and open-source stacks to prevent software lock-in beyond hardware.

### 44.2 For finance and procurement

Understand: local is CapEx plus rigid OpEx while cloud is variable OpEx; in full TCO labor and depreciation are the big items and power is small; enterprise commitment discounts further strengthen cloud advantage, and negotiation should rest on measured usage and independent TCO.

### 44.3 For compliance and legal

Grasp: data grading and cross-border rules are often hard constraints that set the feasible boundary first; data processing agreements, exit clauses, and audit rights must be clear at signing; portability and exit are governance assets needing both architecture and contract.

### 44.4 For business and application teams

Recognize: not every task needs the largest model, and tiering and cascades cut cost significantly; model effect and business benefit need continuous evaluation with cost aligned to value.

### 44.5 For management

Treat this as a strategic choice under uncertainty: prefer phased, exit-capable robust paths and understand local is mainly paying for governance and control rather than saving. The next chapter gives the full derivation of cost formulas.

## 45 Full Derivation of Cost and Capacity Formulas

### 45.1 Notation

Let users be n, tokens per user per day q, workdays w, effective hours h, peak factor k, per-GPU throughput s, and average utilization u.

### 45.2 Capacity GPU

Daily volume is nq, average per-second throughput is nq/(wh\cdot3600), peak is k times; effective per-GPU throughput is su, so capacity GPU is

g = \frac{k\,nq}{wh\cdot3600\cdot su}.

This shows g is inversely proportional to utilization, explaining the amplification of hardware planning by the utilization assumption.

### 45.3 Local annual cost

Let hardware be C, depreciation years d, FTE f, salary a, social multiplier m, power p, PUE \pi, electricity e, and cabinet r; then

L = \frac{C}{d} + fam + p\pi wh\,e + r.

The first two are rigid fixed costs and the latter two are relatively small.

### 45.4 Cloud annual cost

Let cloud unit price be p_c (yuan per million tokens); then

V = \frac{nqw}{10^6}p_c,

fully linear with usage and no fixed item.

### 45.5 Critical intensity

Setting V=L gives the critical tokens per user per day

q^* = \frac{10^6 L}{nwp_c}.

This is exactly the critical.csv formula; the critical value is proportional to local cost and inversely proportional to cloud price.

### 45.6 Meaning of the derivation

The formulas reveal the mathematical root: local contains a large fixed item while cloud is purely linear, and the two intersect only when q is large enough, while realistic usage usually sits well below the intersection, structurally explaining the results. The next chapter discusses data preparation and knowledge-base engineering.

## 46 Data Preparation and Knowledge-base Engineering

### 46.1 Why local projects often stall at data

Many local deployments focus on hardware yet neglect data preparation, while the actual in-enterprise value of models depends heavily on knowledge-base and data-access quality. Retrieval-augmented generation combines external knowledge with models and is the mainstream enterprise form, often with more engineering than model deployment itself.

### 46.2 Document processing and splitting

Knowledge-base building parses, cleans, and splits enterprise documents into suitable chunks; splitting strategy affects retrieval quality, and too long or too short both reduce effect, needing repeated adjustment for document types.

### 46.3 Embedding and vector storage

Text is converted by an embedding model into vectors stored in a vector database, and retrieval recalls relevant chunks by semantic similarity. The embedding model, vector database, indexing, and update mechanisms are all engineering decisions, and local deployment lets the whole retrieval chain complete internally.

### 46.4 Retrieval quality and evaluation

The effect of retrieval depends on recall accuracy, and an evaluation set is needed to measure retrieval hit rate and final answer quality, avoiding plausible answers based on wrong chunks.

### 46.5 Data update and permissions

Knowledge bases need updating with the business, and document-level permissions must pass into retrieval so users only retrieve content they can access, the key to knowledge governance and otherwise producing unauthorized leakage.

### 46.6 Cost meaning of data engineering

The labor of data preparation should be counted in full TCO as an important hidden cost, also explaining why local teams need data-capable roles. The next chapter compares local and cloud risks.

## 47 Risk Comparison of Local and Cloud

### 47.1 Data risk

The main cloud data risk is outflow and use in retraining, which local removes architecturally; but if local security controls are weak, internal leakage and breach remain, and data staying internal does not mean automatic safety.

### 47.2 Cost risk

Cloud cost risk is usage runaway and long-term price increases, while local cost risk is idle resources from low utilization and fixed-cost waste. The former is mitigated by monitoring and contracts, while the latter is hard to reverse once hardware is purchased.

### 47.3 Availability risk

Cloud depends on supplier availability and networks with external interruption risk, while local depends on its own high-availability capability and failure recovery is fully the enterprise’s responsibility, potentially longer if capability is weak.

### 47.4 Supplier and technology risk

Cloud faces lock-in, shutdown, and policy change, while local faces hardware replacement, software maintenance, and talent loss, both needing active management.

### 47.5 Decision meaning of risk comparison

Neither is risk-free; the risks differ in nature. Enterprises should choose by which risk they can better bear and control, and diversify through hybrid rather than assume one is naturally safe. The next chapter discusses deployment acceptance.

## 48 Deployment Acceptance and Testing

### 48.1 The need for acceptance

After building, the platform must pass systematic acceptance before carrying real business, or performance, security, and stability problems surface in production. Acceptance criteria should be set in advance.

### 48.2 Functional and effect testing

First verify model effect on actual enterprise tasks, evaluating accuracy, retrieval quality, and answer quality on representative data and comparing before/after quantization and across models.

### 48.3 Performance and stress testing

Stress testing measures throughput, response time, and tail latency at target concurrency, verifying capacity planning and finding the actual load ceiling.

### 48.4 Security testing

Security testing covers identity, permissions, isolation, encryption, prompt injection, and data leakage, verifying unauthorized access is denied and sensitive data not leaked, with agent tools within the authorization boundary.

### 48.5 High availability and recovery testing

Actively inject failures to verify failover and backup recovery, confirming recovery time and data integrity meet goals.

### 48.6 Acceptance records

Results form records as the basis for launch and later audits, with failed items retested after fixing, connecting to the project’s acceptance norms. The next chapter reviews the typical technology stack.

## 49 Typical Local Technology Stack

### 49.1 Hardware layer

From single-card department servers to eight-card HGX and multi-node clusters, chosen by capacity and high availability, avoiding over-purchase and expanding in batches.

### 49.2 Model and quantization layer

Select open-weight models and determine quantization, balancing memory, capability, and hardware fit, verifying quantized effect on enterprise tasks.

### 49.3 Inference and service layer

Mainly open-source inference frameworks with continuous batching and KV cache optimization, serving through standard interfaces, with the routing layer distributing across models.

### 49.4 Knowledge base and data layer

Document processing, embedding, vector databases, and retrieval, with document permissions connected into retrieval for controlled knowledge access.

### 49.5 Security and observability layer

Identity, encryption, auditing, monitoring, alerting, and cost aggregation across the stack, the technical support for governance and FinOps.

### 49.6 Integration layer

Connecting enterprise identity, business systems, and workflows on open standards to reduce coupling and keep layers replaceable.

### 49.7 Overall principle of the stack

Layered decoupling, open standards, and lock-in avoidance so each layer can be replaced independently, consistent with full-stack governance and exit. The next chapter synthesizes the full points.

## 50 Synthesis of the Full Points

### 50.1 One main line

A single main line runs through the paper: under model commoditization and very low cloud prices, the local-versus-cloud choice is essentially a trade-off of governance value and controllability rather than a cost dispute. Understanding this line prevents being led by scattered prices and vendor material.

### 50.2 Three judgments

Around the line, three stable judgments form: on cost, local is almost never advantageous in realistic scenarios, with rigid labor and depreciation the root; on value, the real meaning is data staying within the domain, compliance, offline, latency, and lifecycle control; on architecture, hybrid plus open standards plus credible exit is the robust solution balancing control and elasticity.

### 50.3 One method

Supporting the judgments is a reproducible method: inventory and grading, measured usage, capacity planning, full TCO, critical analysis, governance design, and phased implementation, with explicit assumptions and script-produced figures, and enterprises can insert their own parameters.

### 50.4 One attitude

The paper also conveys an attitude: independently review vendor conventions, stay humble about uncertainty, and use scenario and option thinking instead of deterministic illusion, building decisions on verifiable evidence rather than marketing assertions. The next chapter clarifies practical questions in Q&A form.

## 51 Practical Questions Clarified

### 51.1 Should small organizations never consider local

Not absolutely. With strong compliance or highly sensitive data, small-scale local may still be necessary; without these constraints, the cloud is clearly better on cost and capability threshold, and the decision should follow data grading rather than size.

### 51.2 Does cloud mean data is necessarily insecure

Not necessarily. Cloud providers offer enterprise security and compliance, and risk is managed through contracts, encryption, and data processing agreements; the key is confirming whether data is used for retraining and meets industry compliance.

### 51.3 Is local once and for all

No. Local still faces hardware replacement, software maintenance, model updates, and talent loss, and low utilization keeps wasting; it swaps external dependence for internal responsibility rather than removing governance.

### 51.4 Does high load necessarily make local worthwhile

Not necessarily. The critical analysis shows only very large, flagship-benchmarked, extremely high-load cases may break even, and most high-load scenarios still fall below the critical intensity.

### 51.5 Is hybrid just a compromise

Hybrid is not a helpless compromise but an active design matching environments precisely to workloads; despite higher management complexity, the combination usually beats any single option.

### 51.6 The common stance of these clarifications

There is no universal optimum, only concrete judgments tied to the organization’s data, scale, and governance; the paper provides a method rather than a standard answer. The next chapter discusses the ethical dimension.

## 52 The Ethical Dimension of Deployment Decisions

### 52.1 Technical choices are also value choices

Local and cloud appear technical and cost decisions but carry value orientation: keeping data internal reflects commitment to user privacy and data responsibility; choosing open standards reflects an attitude toward contestability and avoiding monopoly. Enterprises should recognize the ethical meaning.

### 52.2 Privacy responsibility to users

Enterprises holding user data have a duty of careful custody, and the architecture should serve this through data minimization, permission control, and auditing rather than treating user privacy as a tradable cost variable.

### 52.3 Responsibility and accountability

When model output causes impact, clear logs and audits are the premise of accountability, and enterprises cannot evade responsibility by saying “the model did it”; the architecture should support traceability.

### 52.4 Fairness and accessibility

Technical choices also affect the fair allocation of internal capabilities, avoiding models serving only a few departments, and the choice of supplier should avoid deepening dependence that harms long-term autonomy.

### 52.5 Unity of ethics and governance

The ethical dimension ultimately unifies with governance: privacy, accountability, and fairness land through concrete permissions, audits, documentation, and processes rather than principle statements, returning to the overall stance of governance presiding over deployment.

## 53 Connecting Finance and Procurement Processes

### 53.1 Budget approval and capitalization

Large local purchases go through capital budget and approval, and hardware is usually recorded as a fixed asset and depreciated over the depreciation years, unlike cloud directly entering operating expenses. Finance needs to understand the difference for cash flow and statements, and the TCO model provides an annual convention for budgeting.

### 53.2 Tendering and supplier evaluation

Procurement often involves tendering or comparison, and enterprises should set evaluation criteria covering hardware specs, software licensing, service capability, open standards, and exit clauses rather than only quotes, avoiding higher later costs from lock-in.

### 53.3 Full lifecycle budget

Budgets should cover not just the purchase year but arrange depreciation, labor, hosting, and software over three years, with replacement and expansion funds reserved.

### 53.4 Internal cost-benefit argument

At project initiation, the scenario results and critical analysis can serve as independent, verifiable evidence for management, helping distinguish paying for capability from paying for governance rather than building on vendor optimism.

## 54 Cross-jurisdiction Compliance Points

### 54.1 Stacking rules in multi-region operation

Enterprises operating across regions or countries may face multiple jurisdictions’ data, industry, and export-control rules that stack, and the architecture must meet the strictest constraint, usually strengthening local or regional deployment.

### 54.2 Data localization and partitioning

Enterprises can divide data regions by jurisdiction, storing and processing data locally, with transfers between regions following the rules, architecturally leaning to regionalized local or private nodes rather than one centralized cloud.

### 54.3 Export controls and technology limits

High-end GPUs and related technologies may be subject to export controls, and enterprises need to consider supply availability and policy risk, avoiding architecture built on potentially restricted components.

### 54.4 Unified governance and local adaptation

Cross-jurisdiction operation requires local adaptation under a unified framework: headquarters sets common identity, security, and audit standards, while regions adjust data processing by local rules.

## 55 Key Technical Decision Points

### 55.1 Buy or rent GPUs

Buying suits long-term, stable, high-utilization workloads with the asset owned but bearing depreciation and idle risk; renting (bare metal or GPU cloud) lowers initial outlay and is flexible but pricier per unit time. The script can compare by replacing depreciation with rental parameters.

### 55.2 Open-source framework or vendor solution

Open-source has zero license cost and strong portability but requires internal tuning and maintenance; vendor solutions deploy fast with support but charge per GPU and may bind platforms. High maturity and large scale favor open-source, while low capability or fast launch favors vendor.

### 55.3 Quantization precision trade-off

Lower precision needs less memory and hardware but higher capability-loss risk; build an evaluation set on key tasks and measure the effect, choosing the lowest precision that meets business requirements.

### 55.4 Model size and number

Configure models by task difficulty and use cascades and routing so small models handle most requests and large models handle complex tasks.

### 55.5 Vector database and retrieval

Choose by scale, performance, permission integration, and portability, avoiding hard-to-migrate proprietary options; splitting and embedding need tuning through evaluation sets.

### 55.6 Monitoring and observability

Build unified observability covering performance, utilization, errors, and cost at launch, the basis for stability, FinOps, and auditing.

### 55.7 Common principle of decision points

Prefer open, replaceable, and exit-capable choices, controlling lock-in at each layer and using the enterprise’s measured data rather than generic assumptions.

## 56 Organizational Adoption and Change Management

### 56.1 Adoption barriers beyond technology

The success of a model project depends not only on technology but on whether the organization truly adopts it. Users may avoid it due to distrust, fear of replacement, or lack of training, leading to low utilization and poor return, so change management is a necessary component and should be counted in cost.

### 56.2 Clarifying human-machine division

Successful adoption starts with a clear division that positions the model as augmentation rather than simple replacement, letting users understand where the model helps and where humans retain judgment and responsibility.

### 56.3 Training and support

Provide role-based training and support to lower the threshold, with an internal support channel for questions and feedback so users get help rather than give up.

### 56.4 Pilot demonstration and rollout

Use successful pilot teams as demonstration, driving adoption with perceptible efficiency gains, then roll out gradually rather than all at once, consistent with the phased roadmap.

### 56.5 Feedback loop and continuous improvement

Build a feedback loop that connects problems and suggestions back to iteration, making the platform evolve with real needs and strengthening continued use.

### 56.6 Correcting capacity with adoption data

The actual adoption rate may be below expectation, directly affecting real utilization; enterprises should correct capacity forecasts and expansion pace accordingly rather than over-configure by theoretical all-user use.

### 56.7 Overall meaning of change management

Including adoption and change management reminds enterprises the local-versus-cloud decision is not only compute and cost but organizational capability and people; neglecting this, even a good architecture cannot deliver value.

## 57 Implementation Risk Register and Mitigation

### 57.1 Demand misjudgment risk

The first risk is configuring hardware on optimistic assumptions while actual utilization is far below, causing fixed-cost waste. Mitigate through cloud pilots first, measured data, and retaining shrink and exit ability.

### 57.2 Technology selection risk

Chasing immature options or binding to a single vendor can make the project passive. Mitigate with open standards, layered decoupling, and evaluating portability and exit cost rather than only current performance.

### 57.3 Security and compliance risk

Insufficient controls may cause leakage or violation, especially prompt injection and agent overreach. Mitigate with threat modeling at design, least privilege, encryption, auditing, and dedicated security tests at acceptance.

### 57.4 Talent and operations risk

Key-person loss or weak operations capability makes the platform hard to run. Mitigate with documented knowledge, cross-backup roles, standardized processes, and hosting when capability is insufficient.

### 57.5 Budget and replacement risk

Hardware depreciation and model replacement may make investment obsolete early; mitigate with conservative three-year depreciation, phased expansion, and replacement funds in the lifecycle budget.

### 57.6 Using the risk register

The register should be continuously updated with owners and mitigation status, serving as the basis for reviews and making risk management a trackable governance activity rather than one-time paperwork.

## 58 Quick Reference of Key Figures and Usage Tips

### 58.1 Cost figures

Key cost figures: local annual cost from about 288,000 yuan at departmental to 8.26 million at very large, while high-load cloud is about 15,800, 78,800, 315,000, and 1.58 million respectively; local three-year TCO from about 860,000 to 24.77 million. All figures are script output with units and conventions in the tables.

### 58.2 Critical figures

Against flagship, the very large tier needs about 820,000 tokens per user per day and the large about 1.3 million for local to catch the cloud; against mid or cheap, the critical values reach 5 to 22 times the heavy load, basically unrealistic.

### 58.3 Capacity figures

Even at high load, the large and very large capacity needs are about 8.5 and 42.5 GPUs, well below the 16 and 80 configured, with the gap reflecting peaks, discreteness, and high-availability redundancy.

### 58.4 Usage tips

Note three points: the figures are anchored to November 2026 and need rerunning after price changes; they are scenario simulations rather than enterprise-specific measurements and should use the organization’s parameters; they answer only cost, while the final decision also combines governance value.

### 58.5 Position of the quick reference

This section introduces no new conclusions and serves only as a quick index, with detailed derivation and assumptions in the body and script.

### 58.6 Figure comparison with the individual-level study

Adding million-level labor and hosting raises the fixed-cost base, and although users and loads grow together, the amortization still cannot offset the low price of commoditized cloud; the two levels point the same way, and the enterprise gap is more pronounced.

### 58.7 Standard process for updating figures

Whenever cloud prices, hardware quotes, or usage data change, update the constants at the top of the script with source and time, rerun to generate results, and check consistency across the bilingual manuscripts and evidence, writing updates into the changelog.

Finally, the value of the quick figures lies not in a specific quote but in the stable structural relationship: local is dominated by rigid fixed cost and cloud by variable cost, rarely intersecting within realistic usage; as long as this structure holds, the core judgment on cost and governance division does not change even if individual prices fluctuate.

## 59 Limitations and scope

### 59.1 Timeliness of parameters

Prices are anchored to November 2026, while hardware, cloud, and labor costs move quickly; readers should use the latest official information and rerun the script rather than apply the figures directly.

### 59.2 Simplification of assumptions

The simulation uses explicit assumptions—exchange rate, peak factor, PUE, social-security multiplier, tokens per user per day—that are typicalized and cannot reflect every enterprise; hybrid cost allocation is also simplified.

### 59.3 Single throughput convention

Per-GPU throughput takes one conservative constant, while actual throughput varies with model size, quantization, batching, and framework; the paper does not model every model, and enterprises should measure throughput for the intended model.

### 59.4 Factors not included

Model quality differences, business benefit, downtime loss, and the expected cost of security events are hard to quantify fully, and the paper mainly does structured cost and governance analysis rather than a full net-present-value investment judgment.

### 59.5 Conventions of external data

The cited industry reports and vendor materials each carry stance and sample limits; the paper distinguishes independent and vendor conventions as far as possible but cannot fully remove source bias.

### 59.6 Scope

The paper targets the methodology of enterprise deployment decisions and does not constitute procurement, legal, or individual medical advice; concrete decisions should be made with professionals.

## 60 Conclusion

### 60.1 Main conclusions

This paper builds the enterprise local-versus-cloud choice on four dimensions—tiered budgets, capacity planning, full TCO, and governance—and tests the judgment with a reproducible scenario simulation. There are three core conclusions.

First, at the very low November 2026 cloud prices and high model commoditization, local holds almost no advantage in pure token cost. Across all twelve realistic scenarios, the cost optimum is always the cloud; even under the heavy 500,000 tokens-per-user-per-day load, annual cloud cost remains well below local because local operations labor and hardware depreciation form rigid fixed costs while the cloud carries none.

Second, for local to turn around on cost, the workload must reach 1.6 to 22 times the heavy load; except for the extreme combination of a very large organization benchmarked against flagship with very high agent workload, most scenarios are unrealistic, and static payback is generally “no recovery.” This firmly pushes the real reasons for local toward non-cost factors: data staying within the domain, compliance auditing, offline availability, stable latency, and model lifecycle control.

Third, hybrid architecture keeps sensitive and heavy workloads local and moves the rest to the cloud, balancing control and elasticity as the practical choice for most enterprises; regardless of architecture, open standards, data portability, and credible exit are key to preventing lock-in.

### 60.2 Echo of the related study

This paper echoes and extends the related study’s finding at the individual level: local value lies mainly in governance and control rather than savings. From a single consumer card to enterprise clusters, the logic becomes even more pronounced after full labor and hosting costs enter; scale improves amortization but does not reverse the cost advantage of commoditized cloud.

### 60.3 Methodological stance

This paper gives no procurement advice but a reusable method: inventory workloads, grade data, measure usage, full TCO, governance design, and phased implementation. Enterprises inserting their own parameters reach conclusions suited to themselves.

## AI use disclosure

This paper was developed through the author’s discussions with Doubao (ByteDance). Doubao assisted with source searching, discussion of the argument and drafting; the author set the question and requirements, made the substantive choices and approved the final text.

### Tools and scope

This work was conducted in November 2026. The AI assistance included searching and organizing public materials, organizing the bilingual manuscripts, writing and running the simulation script, and organizing supporting files such as the evidence table and glossary.

### Verification responsibility

All external data and prices were checked online with source and time points labeled, and the simulated figures were all computed by the script rather than entered by hand or fabricated; cited references are real and verifiable, with no invented review status or institutions. Key assumptions and limitations are explicitly stated in the body.

### Author judgment

The problem framing, conclusion choices, and final responsibility rest with the author, and the AI does not replace the author’s professional judgment; this paper does not constitute procurement, legal, or individual medical advice, and concrete decisions should be made with professionals in light of reality.

## Data and reproducibility

### Accompanying materials

All editable materials of this study are kept in the same working directory: the simulation script is at code/enterprise_tco.py, and the four result files it generates are in the figures directory—tiered TCO, static payback, critical intensity, and sensitivity. Metadata is in paper.json, references in references.bib, evidence in evidence.csv, bilingual terminology in glossary.csv, and reproduction steps in reproduce.md.

### Reproduction method

Reproduction requires only Python 3 with no third-party dependencies; running `python code/enterprise_tco.py` in the working directory regenerates all results in figures. Modify the parameter constants at the top of the script to insert the enterprise’s measured usage, prices, and labor for tailored results; the steps and outputs are recorded in reproduce.md.

### Data and permissions

The external data used come from publicly verifiable sources, with links and time points noted in references and the evidence table; the assumed parameters are clearly marked and not mixed with measured data. Source and material licenses follow paper.json and project conventions, and cited third-party content belongs to its respective holders.

### Note on inapplicable items

This study collected no real enterprise private data and ran no real hardware benchmarks; all capacity and throughput are scenario simulations based on public conventions, a boundary stated in limitations, and simulated results are not presented as measured conclusions.

## References

- 36氪. (2026). *AI 基础设施工程师人才与私有化团队成本观察*. [https://36kr.com/p/3919067749275272](https://36kr.com/p/3919067749275272)

- Azumo. (2026). *Self-hosting LLMs: Cost and utilization planning*. [https://azumo.com/artificial-intelligence/ai-insights/self-hosting-llms-cost](https://azumo.com/artificial-intelligence/ai-insights/self-hosting-llms-cost)

- Devox Software. (2026). *On-premises LLMs for enterprise: Hardware, TCO and strategy*. [https://uat.devoxsoftware.com/blog/on-premises-llms-for-enterprise-hardware-tco-and-strategy/](https://uat.devoxsoftware.com/blog/on-premises-llms-for-enterprise-hardware-tco-and-strategy/)

- Haink. (2026). *On-premises versus cloud LLM: Hybrid as the mainstream path*. [https://haink.org/knowledge/software/on-premises-vs-cloud-ll](https://haink.org/knowledge/software/on-premises-vs-cloud-ll)

- Lenovo Press. (2026). *On-premise versus cloud generative AI: Total cost of ownership 2026 edition*. [https://lenovopress.lenovo.com/lp2368-on-premise-vs-cloud-generative-ai-total-cost-of-ownership-2026-edition](https://lenovopress.lenovo.com/lp2368-on-premise-vs-cloud-generative-ai-total-cost-of-ownership-2026-edition)

- Made-in-China. (2026). *NVIDIA H200 NVL AI server products and prices*. [https://m.made-in-china.com/hot-china-products/Nvidia_H200.html](https://m.made-in-china.com/hot-china-products/Nvidia_H200.html)

- PremAI. (2026). *On-premise LLM deployment: Real costs, trade-offs and decision framework*. [https://blog.premai.io/on-premise-llm-deployment-the-real-costs-trade-offs-decision-framework/](https://blog.premai.io/on-premise-llm-deployment-the-real-costs-trade-offs-decision-framework/)

- ProdInit. (2026). *Self-hosted LLM in the enterprise: Memory, quantization and planning*. [https://prodinit.com/blog/self-hosted-llm-enterprise](https://prodinit.com/blog/self-hosted-llm-enterprise)

- Simplico. (2026). *On-premise LLM deployment: Hardware, models and TCO 2026*. [https://www.simplico.net/2026/07/01/on-premise-llm-deployment-hardware-models-tco-2026/](https://www.simplico.net/2026/07/01/on-premise-llm-deployment-hardware-models-tco-2026/)

- 云老大. (2026). *大模型私有化部署的六大成本*. [https://www.673040.com/new/212.html](https://www.673040.com/new/212.html)

- 并行科技 Paratera. (2026). *H 系列 GPU 服务器租赁服务*. [https://www.paratera.com/Home.html](https://www.paratera.com/Home.html)
