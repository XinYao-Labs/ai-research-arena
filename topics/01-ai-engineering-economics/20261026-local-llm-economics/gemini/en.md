[← Back to Topic Arena](../README.md) · [🌐 阅读中文版](./zh.md) · [📄 Download English PDF](./en.pdf) · [🏠 Arena Home](../../../../README.md)

# How Much Must You Use a Local Language Model Before It Pays Off?

**A Coupled Micro-Techno-Economic Break-Even and Physical Throughput Model**

> **Author**: lawyer112 · **Independent Research Model**: Gemini (Google) · **Date**: 2026-11-06 · **Version**: `v0.1.1` · **License**: CC BY 4.0

### Abstract

As open-weight large language models and post-training quantization mature, developers and small studios must decide whether to purchase consumer or prosumer hardware such as single- or dual-GPU 24 GB workstations or 192 GB unified-memory systems or pay per token for cloud APIs. Framing local deployment as zero marginal cost omits hardware depreciation, capital opportunity cost, standby power, active inference electricity, maintenance labor, cloud prompt-caching discounts, and intertemporal API price deflation. We construct a reproducible three-year 1,095-day micro-techno-economic break-even model coupled with physical throughput constraints across 64 core scenarios, 66 sensitivity sweeps, and five user archetypes U1–U5. First, under single-stream B=1 decoding constrained by the memory-bandwidth wall, dynamic electricity reaches \0.0923 per million tokens Mtok on a single 24 GB GPU running a 32B-INT4 model and \0.2964/Mtok on a dual-24 GB server running a 70B-INT4 model—exceeding the uncached price of managed 32B/Flash open-weight APIs \0.2400/Mtok and creating a negative contribution margin trap. Second, against equivalent open-weight cloud APIs 32B or 70B with a 50% prompt-cache hit rate, hardware-only break-even volumes 16.51 and 8.89 Mtok/day reach 116.64% and 110.70% of each machine's 24-hour continuous single-stream physical throughput ceiling, making payback physically impossible within three years. Third, local deployment achieves positive net present value only when substituting mid-tier or frontier proprietary APIs \3.25–\6.50/Mtok above 0.54–1.84 Mtok/day, running batched pipelines B \ge 4, or avoiding \1,500+ in annual enterprise privacy compliance minimums. Limitations include calibrated scenario parameters and unmonetized cooling and out-of-warranty failure risks.

---

## 1 Introduction

### 1.1 The “Buy Once, Run Free” Intuition Trap and Our Core Accounting Proposition

As generative artificial intelligence transitions from experimental curiosity to an everyday production utility for software engineering, literature synthesis, and institutional document processing, how to provision inference compute has become a foundational economic question for individual developers, academic researchers, and small technical studios. Over the past three years, open-weight model families—including Llama, Qwen, DeepSeek, and Mistral—have achieved reasoning, coding, and instruction-following capabilities at 7B, 14B, 32B, and 70B parameter scales that rival earlier proprietary frontier models. Simultaneously, mature local inference engines such as `llama.cpp`, vLLM (Kwon et al., 2023), SGLang (Zheng et al., 2024), ExLlamaV2, and Ollama have eliminated much of the software friction previously associated with self-hosting transformer models on desktop or workstation hardware.

Within developer communities and hardware enthusiast forums, an intuitively appealing narrative has taken hold: *“Calling cloud APIs is like paying rent into a bottomless pit where every prompt ticks the meter; buying your own GPU to run models locally is like buying a house—once you pay for the hardware upfront, every subsequent token you generate is free.”* Motivated by this “zero marginal cost” intuition, numerous independent developers and boutique research teams spend between $1,000 and $7,000 on consumer or prosumer hardware—such as a single or dual NVIDIA RTX 4090 (24 GB GDDR6X VRAM per card), second-hand RTX 3090 nodes, or high-capacity unified-memory workstations such as the Apple Mac Studio with M2/M3 Ultra (128 GB to 192 GB unified memory)—expecting to quickly amortize their capital outlay by eliminating monthly cloud API bills.

When we subject this intuition to rigorous micro-techno-economic accounting, however, the “buy once, run free” narrative immediately reveals four structural omissions:

First, **accelerated hardware depreciation and the opportunity cost of tied-up capital are treated as zero**. AI inference hardware is not appreciating real estate; it is a rapidly depreciating technological asset subjected to intense architectural obsolescence. Generational leaps in low-precision tensor cores (FP8/FP4) and memory subsystem bandwidth routinely erode 60% to 75% of a consumer GPU’s resale value over a three-year horizon. Upfront capital expenditure (C_0) of $2,200 to $6,800 entails both substantial net capital depreciation (C_{\text{dep}}) and an unavoidable opportunity cost of capital (C_{\text{cap}}) foregone on risk-free financial instruments.

Second, **physical energy consumption and marginal electricity costs in local inference are strictly positive and severely penalized by the single-stream memory-bandwidth wall**. During autoregressive decoding, generating each individual output token requires streaming tens of gigabytes of model weights from off-chip memory (GDDR6X or unified LPDDR5) into on-chip compute units (Gholami et al., 2024; Williams et al., 2009). Unlike cloud data centers that amortize each weight read across dozens of concurrent user requests via continuous batching, a solo developer working at batch size B=1 expends 145 W to 620 W of active incremental power to produce merely 16 to 38 tokens per second. Coupled with 24-hour standby power draw required to keep model weights pinned in VRAM for instant responsiveness, the resulting electricity cost per million tokens is far from negligible.

Third, **engineering setup, quantization calibration, framework upgrades, and troubleshooting labor (Engineering Shadow Cost) are completely omitted from casual calculations**. Cloud APIs deliver a managed, high-availability endpoint with zero maintenance overhead and instantaneous access to newly released models. Self-hosting requires the user to absorb initial system integration, CUDA/ROCm driver debugging, quantization format selection (GGUF, AWQ, GPTQ, EXL2), out-of-memory (OOM) context tuning, multi-GPU PCIe peer-to-peer communication fixes, and thermal/acoustic management. For skilled developers or researchers whose time carries an explicit market shadow wage (w_L), 40 to 100+ hours of cumulative engineering maintenance over three years frequently exceeds the net depreciation of the silicon itself.

Fourth, **cloud API pricing is not a static target, but a rapidly moving target driven downward by prompt caching and intertemporal price deflation**. Mainstream cloud inference providers now offer prefix key-value cache reuse (Prompt Caching), which discounts repeated system prompts, codebase contexts, and document prefixes by 50% to 90%. Concurrently, algorithmic efficiency gains and hyperscale hardware competition have driven annual API price deflation (\delta_{\text{API}}) of 30% to 50% per year for equivalent model capability. Locking in fixed capital at t=0 to compete against an exponentially deflating cloud alternative raises the real break-even volume far above naive static estimates.

Addressing these four mechanisms simultaneously, this study formulates and answers a precise techno-economic research question:

> **For an individual developer, academic researcher, or small studio (1–5 people), what daily and cumulative three-year token volume is required for local LLM deployment on consumer/prosumer hardware to break even against pay-as-you-go cloud APIs on a Total Cost of Ownership (TCO) basis? Once we incorporate physical single-stream throughput ceilings, human interactive duty cycles, quantization quality retry penalties, and cloud API price deflation, under which regimes is local break-even physically impossible, and under which regimes does local deployment genuinely pay off?**

### 1.2 Why Personal and Small-Studio Local Ledgers Differ Fundamentally from Cloud Data Centers

Existing literature on LLM inference economics predominantly examines hyperscale cluster optimization, throughput-latency trade-offs, and unit serving costs on enterprise accelerators such as NVIDIA H100, H200, or B200 nodes (Agrawal et al., 2024; Patel et al., 2024; Pope et al., 2023). Directly extrapolating data-center unit economics to a desktop workstation introduces a severe ecological fallacy because personal and small-studio deployments operate under three structural asymmetries:

1. **An Order-of-Magnitude Gap in Batching Concurrency**: Cloud inference providers aggregate thousands of independent user streams onto shared GPU clusters. Using iteration-level scheduling (continuous batching) (Yu et al., 2022) and PagedAttention (Kwon et al., 2023), cloud clusters sustain effective decoding batch sizes of B \in [32, 128]. In the memory-bandwidth-bound decoding phase, reading the model weights once from high-bandwidth memory (HBM) simultaneously advances 32 to 128 user sequences, amortizing per-token energy and hardware depreciation by more than an order of magnitude. By contrast, interactive local usage by an individual developer (e.g., IDE code completion, interactive chat, document drafting) operates almost exclusively at batch size B=1: every time the user presses Enter, 100% of the GPU’s memory bandwidth and hundreds of watts of board power serve a single token stream.
2. **Temporal Burstiness and Ultra-Low Natural Duty Cycles**: Human cognitive workflows are inherently episodic. Even a heavy software engineer working an intense 8-hour day spends the majority of that window reading code, designing architecture, running tests, and inspecting model outputs. The cumulative time during which a local GPU is actively saturating its compute or memory bus rarely exceeds 20% to 35% of the 8-hour workday—corresponding to an overall 24-hour duty cycle below 12%. During the remaining ~88% of the day, local hardware sits idle while capital depreciation and opportunity cost accrue relentlessly every second.
3. **Hard Coupling Between VRAM Capacity and Model Capability Ceilings**: A cloud API user can dynamically route trivial summarization tasks to an ultra-cheap 8B/32B Flash endpoint while sending complex architectural refactoring or mathematical proofs to a trillion-parameter frontier reasoning model within the same workflow, paying zero fixed cost for peak capacity. A local hardware buyer is strictly imprisoned by physical VRAM capacity: a 24 GB card can host at most a 32B model in 4-bit quantization with moderate context length, and a 48 GB dual-card setup tops out at a 70B 4-bit model. When a task exceeds the reasoning horizon of the local quantized model, the user either suffers repeated generation retries (inflating effective token consumption and human debugging time) or must fall back to paying for a cloud frontier API anyway.

### 1.3 Scope of Analysis: Four Hardware Tiers and Four Cloud API Reference Tiers

To ground our model in verifiable engineering reality, we bound our study population to individual developers, independent researchers, and small technical studios (1–5 members) whose total token consumption spans **10^4 (10 thousand) to 1.5 \times 10^7 (15 million) tokens per day**. We evaluate four representative local hardware configurations (**HW1–HW4**) deployable in a standard office or home-lab environment:

- **HW1: Single Prosumer GPU Workstation (`HW1_RTX4090_24G`)**—representing a workstation built around a single flagship 24 GB GDDR6X GPU (~936–1,008 GB/s memory bandwidth, RTX 4090 class) with upfront CapEx C_0 = \$2,200.00 (including GPU and incremental PSU/chassis cooling allocation), primarily serving a dense 32B 4-bit quantized model (e.g., Qwen2.5-32B-Instruct-AWQ or DeepSeek-R1-Distill-Qwen-32B-GPTQ).
- **HW2: Dual-GPU Tensor-Parallel Server Node (`HW2_DUAL_24G_48G`)**—representing a 48 GB total VRAM node with two 24 GB GPUs running tensor parallelism (TP=2) over PCIe, with upfront CapEx C_0 = \$4,200.00, primarily serving a dense 70B 4-bit quantized model (e.g., Llama-3.3-70B-Instruct-AWQ/EXL2).
- **HW3: High-Capacity Unified-Memory Workstation (`HW3_UNIFIED_192G`)**—representing an ultra-low-power unified-memory system with 192 GB of shared memory (~800 GB/s memory bandwidth, Mac Studio M2/M3 Ultra class), upfront CapEx C_0 = \$6,800.00, serving higher-precision 70B models (Q6_K/Q8_0) or large Mixture-of-Experts (MoE) models (120B–236B class).
- **HW4: Second-Hand Value 24 GB GPU Node (`HW4_USED_3090_24G`)**—representing the community-favorite budget build using a second-hand 24 GB GPU (used RTX 3090 class) installed in an existing desktop with PSU upgrade, reducing upfront CapEx to C_0 = \$950.00 while running 32B 4-bit models at lower prefill/decode throughput and higher annual depreciation/maintenance risk.

On the cloud side, to distinguish between “horizontally substituting an equivalent open-weight cloud API” and “substituting a more expensive proprietary commercial API,” we establish four cloud API pricing tiers (**API1–API4**) evaluated at a baseline input-to-output token ratio of \rho = 4:1 (s_{\text{in}} = 80\% input tokens, s_{\text{out}} = 20\% output tokens):

- **API1: Managed Open-Weight 32B / Flash API (`API1_OPEN_32B_FLASH`)**—p_{\text{in}} = \$0.15/\text{Mtok} input, p_{\text{out}} = \$0.60/\text{Mtok} output; static uncached blended price of **$0.2400/Mtok**.
- **API2: Managed Open-Weight 70B Standard API (`API2_OPEN_70B`)**—p_{\text{in}} = \$0.60/\text{Mtok} input, p_{\text{out}} = \$1.80/\text{Mtok} output; static uncached blended price of **$0.8400/Mtok**.
- **API3: Mid-Tier Proprietary Coding/Reasoning API (`API3_MID_PROPRIETARY`)**—p_{\text{in}} = \$2.50/\text{Mtok} input, p_{\text{out}} = \$10.00/\text{Mtok} output; static uncached blended price of **$4.0000/Mtok**.
- **API4: Frontier Flagship Reasoning API (`API4_FRONTIER_FLAGSHIP`)**—p_{\text{in}} = \$5.00/\text{Mtok} input, p_{\text{out}} = \$20.00/\text{Mtok} output; static uncached blended price of **$8.0000/Mtok**.

### 1.4 Four Necessary Criteria for Local Deployment to Pay Off

In our analytical framework, a local LLM deployment is economically rational (i.e., achieves lower three-year TCO than a target cloud API tier) if and only if it **simultaneously satisfies four necessary conditions**:

1. **Criterion 1: Positive Unit Contribution Margin (\Delta m > 0)**. The dynamic marginal electricity cost per million tokens generated locally (c_{\text{elec,dyn}}) must be strictly lower than the effective blended cloud API price (\bar{p}_{\text{API}}) after accounting for prompt caching and intertemporal price deflation: \Delta m = \bar{p}_{\text{API}} - c_{\text{elec,dyn}} > 0. If \Delta m \le 0, every additional token generated locally widens the net loss.
2. **Criterion 2: Full Fixed-Cost Amortization (V_{\text{user}} \ge V^*) over the Lifecycle**. Over the three-year (D = 1,095\text{ days}) hardware lifecycle, the user’s actual daily token volume V_{\text{user}} must exceed the break-even threshold V^* = F_{\text{daily}} / \Delta m, where F_{\text{daily}} encompasses net depreciation, capital opportunity cost, standby idle power, and (under fully loaded studio accounting) engineering setup and maintenance labor.
3. **Criterion 3: Physical Throughput and Duty-Cycle Feasibility (V^* \le V_{\max})**. The financial break-even volume V^* must obey physical time conservation. It cannot exceed the hardware’s 24-hour continuous single-stream physical capacity ceiling V_{\max, 24\text{h}} (otherwise the card cannot physically emit enough tokens in 1,095 days of non-stop operation to pay for itself); furthermore, for interactive human users who do not run 24/7 automated background queues, V^* cannot exceed the human workday window capacity V_{\max, \text{human}}.
4. **Criterion 4: Quality-Adjusted Task Equivalence**. When a local 4-bit quantized 32B/70B model exhibits higher first-pass failure rates than a cloud benchmark on complex coding or reasoning tasks—requiring a retry token multiplier m_{\text{retry}} > 1 to solve the same unit task—the break-even volume must survive quality-adjusted expansion.

## 2 Background and related work

### 2.1 Physical Heterogeneity of Two-Stage Transformer Inference: Compute-Bound Prefill vs. Memory-Bandwidth-Bound Decode

Understanding why consumer hardware incurs high per-token energy costs and tight daily capacity ceilings under single-stream operation requires examining the computer architecture of autoregressive Transformer inference (Gholami et al., 2024; Pope et al., 2023; Williams et al., 2009). Unlike model training, where full sequences across large batches are processed in parallel through dense matrix-matrix multiplications (GEMMs), online generative inference splits into two computationally opposite phases:

The first phase is the **Prefill (Prompt Processing) Phase**. When a user submits an input prompt of length L_{\text{in}} tokens (comprising system instructions, conversation history, retrieved documents, or repository files), the inference engine computes query (Q), key (K), and value (V) projections and self-attention activations across all L_{\text{in}} tokens in parallel, populating the key-value cache (KV-Cache) and emitting the first output token. Because all L_{\text{in}} tokens share the exact same model weight matrices, the arithmetic intensity (operations performed per byte of memory transferred from VRAM, measured in \text{OPs/Byte}) scales approximately linearly with L_{\text{in}}. Under the Roofline performance model (Williams et al., 2009), once L_{\text{in}} exceeds a few hundred tokens, prefill crosses the hardware’s ridge point into the **compute-bound regime**. GPU Tensor Cores operate near peak utilization, enabling an RTX 4090 class card running a 32B-INT4 model to achieve prefill throughputs around R_{\text{prefill}} \approx 950\text{ tok/s} (and over 2,800\text{ tok/s} on 8B models).

The second phase is the **Autoregressive Decode Phase**. Because the probability distribution of the t-th output token depends causally on the sampled identity of the (t-1)-th token, token generation is strictly sequential in time. At batch size B=1 (single-user interactive streaming) without speculative decoding (Leviathan et al., 2023), generating **each single output token** requires executing a matrix-vector multiplication (GEMV): the entire set of quantized model weights (plus the growing KV-Cache) must be streamed from off-chip VRAM into on-chip registers and SRAM to compute inner products against a single token’s activation vector.

This creates a dramatic collapse in arithmetic intensity. For a model with P parameters quantized to b_w bytes per parameter (e.g., b_w \approx 0.55\text{ Bytes/param} for 4-bit group-quantized weights including scaling factors), generating one token at B=1 performs roughly 2P floating-point/integer multiply-accumulate operations while transferring M_{\text{weights}} = P \cdot b_w bytes of model weights plus M_{\text{KV}} bytes of KV-Cache. The resulting arithmetic intensity of single-stream decoding is bounded by:

I_{\text{decode}}(B=1) = \frac{2P}{P \cdot b_w + M_{\text{KV}}} < \frac{2}{b_w} \approx 3.6\text{ OPs/Byte}

Meanwhile, the ridge point (ratio of peak tensor compute to memory bandwidth) of modern GPUs such as the RTX 4090 or H100 lies between 150 and 300\text{ OPs/Byte} (Gholami et al., 2024). Consequently, during B=1 local decoding, **over 97% of the GPU’s compute cores sit idle waiting for memory transfers**, and token generation speed is strictly dictated by physical memory bandwidth BW_{\text{mem}}:

R_{\text{decode}}^{\max}(B=1) \approx \frac{\eta_{\text{bw}} \cdot BW_{\text{mem}}}{P \cdot b_w + M_{\text{KV}}(L_{\text{ctx}})}

where \eta_{\text{bw}} \in [0.65, 0.85] denotes effective memory controller utilization (after accounting for kernel launch overhead, layer normalization, and inter-GPU synchronization). For a 32B 4-bit model (~18.5–20.0 GB footprint including runtime buffers and moderate KV-Cache) on a 24 GB card with 1,008\text{ GB/s} peak bandwidth and \eta_{\text{bw}} \approx 0.72, single-stream decoding is physically capped near 1008 \times 0.72 / 19.0 \approx 38\text{ tok/s}. For a 70B 4-bit model (~39–41 GB footprint) split across two 24 GB cards via tensor parallelism, PCIe all-reduce overhead and memory bandwidth cap single-stream decoding near 22\text{ tok/s}. This **Memory Wall** (Gholami et al., 2024) directly governs both the maximum number of tokens a local machine can physically produce in 24 hours and the joules of electrical energy expended per token.

### 2.2 Memory Management, IO-Aware Attention, and Batching Economies of Scale: From FlashAttention to PagedAttention

At the systems software layer, breakthroughs over the past three years have transformed LLM serving efficiency, yet their economic benefits accrue asymmetrically between centralized cloud clusters and isolated personal workstations.

Dao et al. introduced FlashAttention (Dao et al., 2022) and FlashAttention-2 (Dao, 2024), utilizing IO-aware SRAM tiling and online softmax rescaling to eliminate redundant reads and writes of the O(L^2) attention matrix to high-bandwidth memory, reducing attention memory complexity to linear in sequence length and accelerating prefill. Complementarily, architectural adoption of Multi-Query Attention (MQA) (Shazeer, 2019) and Grouped-Query Attention (GQA) (Ainslie et al., 2023) shares key and value heads across groups of query heads, shrinking KV-Cache footprints by 4× to 8×. Together, FlashAttention and GQA enable a 24 GB consumer GPU to hold a 32B 4-bit model alongside a 16K–32K context window.

However, the systems innovations that truly drive the massive cost wedge between cloud APIs and local workstations are **iteration-level scheduling (continuous batching)** introduced in Orca (Yu et al., 2022) and **PagedAttention** introduced by Kwon et al. in vLLM (Kwon et al., 2023). Early serving systems pre-allocated contiguous virtual memory tensors for each request’s maximum possible sequence length, wasting 60%–80% of VRAM to internal and external fragmentation and severely restricting batch size B. PagedAttention partitions the KV-Cache into fixed-size physical blocks mapped via a virtual block table, reducing memory waste below 4% and enabling dozens of concurrent requests to be batched together (Kwon et al., 2023).

Subsequent scheduling advances—including chunked prefill in Sarathi-Serve (Agrawal et al., 2024), prefill-decode phase splitting in Splitwise (Patel et al., 2024), and tree-structured prefix caching (RadixAttention) in SGLang (Zheng et al., 2024)—allow cloud providers to operate high-density serving pipelines:

- At B=64 concurrent decoding streams in the cloud, a single pass over model weights produces 64 tokens simultaneously, slashing dynamic energy and hardware amortization per token by an order of magnitude compared to a local user at B=1;
- Furthermore, cloud providers monetize RadixAttention/PagedAttention prefix sharing directly as **Prompt Caching discounts**: when an IDE assistant or agentic workflow repeatedly sends the same system prompt and repository context, the cloud provider reuses cached KV blocks without re-running prefill, cutting input token prices by 50% to 90%.

While a local user can also run vLLM, SGLang, or `llama.cpp` with local prefix caching (improving time-to-first-token latency on multi-turn chats), an individual interactive user still has only B=1 active request at any instant. The throughput multiplier of continuous batching remains dormant unless the user explicitly constructs automated multi-worker batch pipelines.

### 2.3 Post-Training Quantization (PTQ): VRAM Compression Dividends vs. Capability Degradation Penalties

Because half-precision (FP16/BF16) weights require 2 GB of VRAM per billion parameters (64 GB for 32B and 140 GB for 70B), running mid-to-large open-weight models on 24 GB or 48 GB consumer hardware relies almost entirely on **Post-Training Quantization (PTQ)** (Dettmers et al., 2022; Frantar et al., 2023; Lin et al., 2024; Xiao et al., 2023).

Dettmers et al. demonstrated in `LLM.int8()` (Dettmers et al., 2022) that systematic emergent outlier features appear in transformer activations above 6.7B parameters, necessitating mixed-precision decomposition; QLoRA subsequently introduced 4-bit NormalFloat (NF4) quantization and double quantization (Dettmers et al., 2023). To accelerate memory-bandwidth-bound B=1 decoding via weight-only quantization, Frantar et al. developed GPTQ (Frantar et al., 2023), using approximate second-order inverse Hessian information to quantize models to 3–4 bits per weight with minimal perplexity increase. Lin et al. proposed Activation-Aware Weight Quantization (AWQ) (Lin et al., 2024), showing that protecting just 0.1%–1% of salient weight channels corresponding to large activation magnitudes via per-channel scaling substantially reduces quantization error while achieving over 3× decoding speedup over FP16. For high-concurrency serving requiring both weight and activation quantization (W8A8), SmoothQuant (Xiao et al., 2023) migrates activation outlier difficulty onto weights via a mathematically equivalent per-channel scaling transformation.

While 4-bit quantization (AWQ, GPTQ, EXL2, or `llama.cpp` Q4_K_M) makes local 32B and 70B deployment physically possible on consumer cards, techno-economic modeling cannot treat a 4-bit quantized local 32B/70B model as unconditionally equivalent to a full-precision (BF16/FP8) cloud frontier model. Empirical benchmarks consistently show that while 4-bit quantization preserves performance on casual chat and basic summarization, it induces measurable degradation on **multi-step mathematical reasoning, complex multi-file code refactoring, strict schema-constrained JSON generation, and long-context needle-in-a-haystack retrieval** (especially when combined with 8-bit or 4-bit KV-Cache quantization). In production software development, this accuracy gap manifests as lower single-pass success (`Pass@1`), forcing the developer or agent loop to re-prompt, re-sample, or execute self-consistency voting. We formalize this effect via a **Quality Retry Multiplier (m_{\text{retry}} \ge 1.0)**: if solving a coding task takes 10,000 tokens on a cloud proprietary model but requires 15,000 or 20,000 raw local tokens across retries on a quantized local model, both the effective marginal electricity cost and the required physical runtime expand nonlinearly.

### 2.4 Inference Energy Accounting, Carbon Footprints, and Real Options under Irreversible Investment

From an energy systems perspective, the lifecycle energy burden of machine learning has shifted decisively from one-time pre-training toward continuous inference serving. Patterson et al. (Patterson et al., 2022) documented that inference accounts for 60%–80% of total machine learning compute and energy demand in production settings, emphasizing that data-center power usage effectiveness (PUE), low-carbon grid siting, and accelerator utilization determine per-query environmental impact. Benchmarking studies by Samsi et al. (“From Words to Watts”) (Samsi et al., 2023) and Luccioni et al. (“Power Hungry Processing”) (Luccioni et al., 2024) further confirmed that generative autoregressive models consume orders of magnitude more energy per query than discriminative models, and that unbatched single-stream requests maximize energy expenditure per generated token.

Finally, the microeconomic theory of **investment under uncertainty and real options** developed by Dixit and Pindyck (Dixit & Pindyck, 1994) provides a rigorous theoretical lens for comparing upfront hardware CapEx against pay-as-you-go cloud APIs. Purchasing dedicated GPU hardware is a **partially irreversible sunk capital investment** (subject to steep secondary-market depreciation and transaction friction) made in an environment of rapid, stochastic technological deflation. Paying per token for cloud APIs embeds a valuable **Real Option to Wait and Switch**: when a faster, cheaper, or more capable model architecture is released three months later, an API user switches endpoints instantly at zero capital loss, whereas a local hardware owner remains locked into depreciating silicon whose fixed VRAM capacity may no longer fit the new model generation. Conversely, local hardware embeds a countervailing real option—the **Data Sovereignty and Air-Gapped Privacy Option (B_{\text{priv}})**—which shields regulated enterprises from cloud compliance fees and data-breach liabilities. Our model integrates both forces into a unified quantitative framework.

## 3 Methods or line of argument

To replace anecdotal rules of thumb with reproducible quantitative analysis, we formulate a **Coupled Micro-Techno-Economic Break-Even and Physical Throughput Model**. Every equation is implemented in a deterministic, zero-external-dependency Python script (`code/local_llm_breakeven.py`) that outputs the full 64-scenario break-even matrix (`data/breakeven_matrix.csv`), the 66-row multi-dimensional sensitivity dataset (`data/sensitivity_analysis.csv`), and the hardware/archetype summary dictionary (`data/local_llm_summary.json`). Below we detail the five mathematical modules and parameter calibrations.

### 3.1 Lifecycle Total Cost of Ownership (TCO) Decomposition

Let the planning and amortization horizon for local AI hardware be T years (set to the standard consumer/prosumer generational replacement cycle T = 3\text{ years}, or D = 365 \times T = 1,095\text{ days}, M = 12 \times T = 36\text{ months}). At t = 0, the buyer incurs upfront capital expenditure C_0 (in USD), covering the accelerator card(s) or unified-memory workstation plus incremental supporting components (power supply upgrades, PCIe risers/motherboard lanes, chassis cooling).

#### 3.1.1 Net Hardware Depreciation

Given an annual compound secondary-market depreciation rate d \in (0, 1), the realizable salvage value at the end of year T is:

S(T) = C_0 \cdot (1 - d)^T

yielding a three-year **net hardware depreciation cost** of:

C_{\text{dep}}(T) = C_0 - S(T) = C_0 \cdot \left[1 - (1 - d)^T\right]

For newly purchased discrete 24 GB GPU systems (HW1 and HW2), we set the baseline annual depreciation rate to d = 30.0\% (reflecting a 2-year GPU architecture cadence and a 34.3% three-year residual value). For integrated high-memory Apple Silicon workstations (HW3), which retain broader general-purpose creative and workstation resale demand, we set d = 25.0\% (42.19% three-year residual value). For second-hand 24 GB GPUs (HW4) that have already undergone one lifecycle, we set d = 35.0\% (27.46% three-year residual value) to reflect higher memory thermal wear, lack of manufacturer warranty, and steeper obsolescence risk.

#### 3.1.2 Opportunity Cost of Tied-Up Capital

Capital locked in hardware foregoes returns on risk-free sovereign bonds or money-market instruments. With an annual real/nominal opportunity cost rate of r = 5.0\%, the average capital stock tied up over the three-year holding period is the arithmetic mean of initial outlay and terminal salvage value, \bar{K} = \frac{1}{2}\left[C_0 + S(T)\right]. The cumulative three-year **capital opportunity cost** is:

C_{\text{cap}}(T) = \bar{K} \cdot r \cdot T = \frac{C_0 \cdot \left[1 + (1 - d)^T\right]}{2} \cdot r \cdot T

#### 3.1.3 Continuous Standby / Idle Electricity Overhead

For a local LLM node to provide cloud-like “always-on” responsiveness (e.g., serving IDE autocompletion plugins, local network requests, or scheduled agents without a 30-second cold model-loading delay), the host system must remain powered on with model weights pinned in VRAM. Even when no tokens are actively being generated, keeping VRAM and host controllers active incurs an **incremental standby power draw** \Delta P_{\text{idle}} (in Watts) relative to an unprovisioned machine. Evaluated over 24 hours per day at electricity tariff p_e (USD/kWh), the three-year **standby electricity cost** is:

C_{\text{idle}}(T) = \frac{\Delta P_{\text{idle}} \times 24}{1000} \cdot D \cdot p_e

Here, unified-memory architecture (HW3) enjoys a substantial physical advantage, drawing only \Delta P_{\text{idle}} = 18.0\text{ W} (0.432\text{ kWh/day}), compared to 45.0\text{ W} (1.080\text{ kWh/day}) for a single discrete GPU workstation (HW1) and 85.0\text{ W} (2.040\text{ kWh/day}) for a dual-GPU server node (HW2).

#### 3.1.4 Engineering Setup and Ongoing Maintenance Labor Shadow Cost

Self-hosting an LLM stack requires initial integration labor H_{\text{setup}} (hardware assembly, thermal testing, OS/driver installation, compiling vLLM/`llama.cpp`/SGLang, downloading and benchmarking quantized weights, and configuring local API gateways) plus recurring monthly maintenance labor H_{\text{maint}} (updating model weights, resolving dependency breakages across inference engine releases, debugging long-context OOM crashes, and fixing multi-GPU NCCL/PCIe hangs). Over M = 36\text{ months}, total engineering hours equal H_{\text{total}}(T) = H_{\text{setup}} + M \cdot H_{\text{maint}}. Valuing engineering time at shadow wage rate w_L (USD/hour), we report all break-even metrics across **two transparent accounting conventions**:

1. **Hardware-Only Fixed TCO (\text{NL}, No-Labor Convention, w_L = \$0/\text{h})**—treating all setup and tinkering time as a zero-cost hobby or sunk learning activity:

F_{\text{3yr}}^{\text{NL}} = C_{\text{dep}}(T) + C_{\text{cap}}(T) + C_{\text{idle}}(T), \qquad F_{\text{daily}}^{\text{NL}} = \frac{F_{\text{3yr}}^{\text{NL}}}{D}

1. **Fully-Loaded Studio Fixed TCO (\text{WL}, With-Labor Convention, baseline w_L = \$40.00/\text{h})**—pricing engineering maintenance at a conservative professional developer shadow wage:

F_{\text{3yr}}^{\text{WL}} = F_{\text{3yr}}^{\text{NL}} + w_L \cdot \left(H_{\text{setup}} + M \cdot H_{\text{maint}}\right), \qquad F_{\text{daily}}^{\text{WL}} = \frac{F_{\text{3yr}}^{\text{WL}}}{D}

### 3.2 Dynamic Per-Token Inference Energy and Marginal Electricity Cost Equations

When actively serving inference requests, the hardware draws an **incremental active power** \Delta P_{\text{active}} (in Watts above standby idle). Let s_{\text{in}} \in (0, 1) denote the fraction of input prompt tokens and s_{\text{out}} = 1 - s_{\text{in}} denote the fraction of generated output tokens in total processed tokens, with input-to-output ratio \rho = s_{\text{in}} / s_{\text{out}} (baseline \rho = 4:1, i.e., s_{\text{in}} = 0.80, s_{\text{out}} = 0.20). Under single-stream operation (B=1), let R_{\text{prefill}} (tok/s) and R_{\text{decode}} (tok/s) denote the hardware’s average prefill and autoregressive decode throughputs on the target model.

Because prefill and decode execute sequentially in time, the active GPU time \tau_{\text{tok}} (in seconds per composite token) required to process one composite token (s_{\text{in}} input tokens plus s_{\text{out}} output tokens) is:

\tau_{\text{tok}} = \frac{s_{\text{in}}}{R_{\text{prefill}}} + \frac{s_{\text{out}}}{R_{\text{decode}}} \quad (\text{s/tok})

Crucially, because R_{\text{prefill}} is 15× to 25× faster than R_{\text{decode}} (e.g., on HW1, R_{\text{prefill}} = 950\text{ tok/s} vs. R_{\text{decode}} = 38\text{ tok/s}), even though output tokens represent only 20\% of total token volume, they account for:

\tau_{\text{in}} = \frac{0.80}{950} = 0.8421\text{ ms}, \qquad \tau_{\text{out}} = \frac{0.20}{38} = 5.2632\text{ ms}, \qquad \tau_{\text{tok}} = 6.1053\text{ ms}

meaning that **the 20% output decoding share consumes 86.2% of total active GPU runtime and dynamic electrical energy**.

Multiplying active incremental wattage \Delta P_{\text{active}} by per-token active duration \tau_{\text{tok}} yields the dynamic energy per composite token e_{\text{tok}} (in Joules/token):

e_{\text{tok}} = \Delta P_{\text{active}} \cdot \tau_{\text{tok}} = \Delta P_{\text{active}} \cdot \left(\frac{s_{\text{in}}}{R_{\text{prefill}}} + \frac{s_{\text{out}}}{R_{\text{decode}}}\right) \quad (\text{J/tok})

Converting Joules per token to kilowatt-hours per million tokens (1\text{ kWh} = 3.6 \times 10^6\text{ J}, where the 10^6 factor cancels exactly for 1\text{ Mtok} = 10^6\text{ tokens}), we obtain the exact analytical expressions for **dynamic energy per million tokens** (E_{\text{dyn}}, in kWh/Mtok) and **dynamic marginal electricity cost per million tokens** (c_{\text{elec,dyn}}, in USD/Mtok):

E_{\text{dyn}} = \frac{e_{\text{tok}}}{3.6} = \frac{\Delta P_{\text{active}}}{3.6} \cdot \left(\frac{s_{\text{in}}}{R_{\text{prefill}}} + \frac{s_{\text{out}}}{R_{\text{decode}}}\right) \quad (\text{kWh/Mtok})

c_{\text{elec,dyn}} = p_e \cdot E_{\text{dyn}} = \frac{p_e \cdot \Delta P_{\text{active}}}{3.6} \cdot \left(\frac{s_{\text{in}}}{R_{\text{prefill}}} + \frac{s_{\text{out}}}{R_{\text{decode}}}\right) \quad (\text{USD/Mtok})

### 3.3 Cloud API Blended Pricing Model: Asymmetric Rates, Prompt Caching, and Intertemporal Deflation

Cloud API providers charge asymmetric rates for input tokens (p_{\text{in}, k}, USD/Mtok) and output tokens (p_{\text{out}, k}, USD/Mtok).

#### 3.3.1 Prompt Caching Discount (\alpha_{\text{cache}})

When a workload achieves a prompt-cache hit rate \alpha_{\text{cache}} \in [0, 1) on input tokens, cached input tokens are billed at discount multiplier \gamma_{\text{cache}} \in (0, 1) (set to the industry-standard 75% discount, \gamma_{\text{cache}} = 0.25). The effective input token price becomes:

p_{\text{in}, k}^{\text{eff}}(\alpha_{\text{cache}}) = p_{\text{in}, k} \cdot \left[\left(1 - \alpha_{\text{cache}}\right) + \alpha_{\text{cache}} \cdot \gamma_{\text{cache}}\right]

yielding a static period-0 blended API price per million composite tokens of:

p_{\text{API}, k}^{(0)}(\alpha_{\text{cache}}) = s_{\text{in}} \cdot p_{\text{in}, k}^{\text{eff}}(\alpha_{\text{cache}}) + s_{\text{out}} \cdot p_{\text{out}, k}

#### 3.3.2 Intertemporal API Price Deflation (\delta_{\text{API}})

If cloud API prices for a given capability tier decline at compound annual deflation rate \delta_{\text{API}} \in [0, 1) over the three-year hardware horizon (y \in \{0, 1, 2\}), the three-year average price multiplier under uniform daily volume is:

\Phi(\delta_{\text{API}}) = \frac{1 + (1 - \delta_{\text{API}}) + (1 - \delta_{\text{API}})^2}{3}

and the three-year effective blended cloud API price is:

\bar{p}_{\text{API}, k}(\alpha_{\text{cache}}, \delta_{\text{API}}) = p_{\text{API}, k}^{(0)}(\alpha_{\text{cache}}) \cdot \Phi(\delta_{\text{API}})

We evaluate four market regimes across every hardware-API pair:

- **Regime R1 (`R1_Baseline_Static`)**: \alpha_{\text{cache}} = 0.0, \delta_{\text{API}} = 0.0 (static uncached baseline most favorable to local hardware);
- **Regime R2 (`R2_PromptCache50_Static`)**: \alpha_{\text{cache}} = 0.50, \delta_{\text{API}} = 0.0 (realistic current production usage with 50% prompt caching);
- **Regime R3 (`R3_PromptCache50_Deflation35`)**: \alpha_{\text{cache}} = 0.50, \delta_{\text{API}} = 0.35 (\Phi(0.35) = 0.69083, moderate 35% annual API deflation);
- **Regime R4 (`R4_PromptCache80_Deflation50`)**: \alpha_{\text{cache}} = 0.80, \delta_{\text{API}} = 0.50 (\Phi(0.50) = 0.58333, heavy prefix caching plus aggressive 50% annual API deflation).

### 3.4 Break-Even Token Volume V^*, 24-Hour Physical Ceiling, and Interactive Human Window

Equating three-year local TCO and three-year cloud API expenditure for daily composite token volume V (Mtok/day):

\text{TCO}_{\text{local}}(V) = D \cdot \left(F_{\text{daily}} + c_{\text{elec,dyn}} \cdot V\right) = D \cdot \bar{p}_{\text{API}} \cdot V = \text{TCO}_{\text{cloud}}(V)

Defining the **net unit contribution margin** per million tokens as \Delta m = \bar{p}_{\text{API}}(\alpha_{\text{cache}}, \delta_{\text{API}}) - c_{\text{elec,dyn}}, a finite positive break-even volume exists if and only if \Delta m > 0:

V^* = \frac{F_{\text{daily}}}{\bar{p}_{\text{API}}(\alpha_{\text{cache}}, \delta_{\text{API}}) - c_{\text{elec,dyn}}} = \frac{F_{\text{daily}}}{\Delta m} \quad (\text{Mtok/day}), \qquad V_{\text{3yr}}^* = D \cdot V^* \quad (\text{Mtok})

If \Delta m \le 0, V^* = +\infty (`IMPOSSIBLE_NEGATIVE_MARGIN`).

To test whether a finite financial break-even volume V^* is physically achievable, we compute each hardware tier’s **24-hour continuous single-stream physical capacity ceiling** (V_{\max, 24\text{h}}, running 86,400 seconds/day at 100% saturation) and **interactive human workday capacity ceiling** (V_{\max, \text{human}}, defined as an 8-hour workday at a maximum 35% active GPU duty cycle without self-queuing stalls, i.e., 10,080\text{ active seconds/day}):

V_{\max, 24\text{h}} = \frac{86,400}{\tau_{\text{tok}} \times 10^6} \quad (\text{Mtok/day}), \qquad V_{\max, \text{human}} = \frac{10,080}{\tau_{\text{tok}} \times 10^6} = \frac{7}{60} V_{\max, 24\text{h}} \quad (\text{Mtok/day})

The required break-even duty cycles are u_{24\text{h}}^* = (V^* / V_{\max, 24\text{h}}) \times 100\% and u_{\text{human}}^* = (V^* / V_{\max, \text{human}}) \times 100\%, classifying every scenario into one of four feasibility regimes:

1. `FEASIBLE_INTERACTIVE_OR_LIGHT_BATCH` (\Delta m > 0 and u_{\text{human}}^* \le 100\%);
2. `REQUIRES_AUTOMATED_BATCH_24H` (\Delta m > 0 and u_{\text{human}}^* > 100\%, but u_{24\text{h}}^* \le 100\%);
3. `EXCEEDS_24H_PHYSICAL_CEILING` (\Delta m > 0 but u_{24\text{h}}^* > 100\%—physically impossible under single-stream B=1 even if run 24/7/365 for three years);
4. `IMPOSSIBLE_NEGATIVE_MARGIN` (\Delta m \le 0).

### 3.5 Quality-Adjusted Cost (QAC) and Privacy Real-Option Premium

#### 3.5.1 Quality Retry Multiplier (m_{\text{retry}}) for Local Quantized Models

When a local quantized model (e.g., 32B-INT4 or 70B-INT4) exhibits higher hallucination, syntax error, or multi-step reasoning failure rates than a full-precision cloud API, a user or agent loop must expend a **quality retry multiplier** m_{\text{retry}} \ge 1.0 of raw local tokens to match the effective task completion of 1.0 unit of cloud API tokens. Under this quality adjustment, the effective local marginal electricity cost per cloud-equivalent Mtok rises to c_{\text{elec,eff}} = m_{\text{retry}} \cdot c_{\text{elec,dyn}}, the effective contribution margin shrinks to \Delta m_{\text{eff}} = \bar{p}_{\text{API}} - m_{\text{retry}} \cdot c_{\text{elec,dyn}}, and the required raw local daily token volume expands nonlinearly (with a vertical asymptote at m_{\text{retry}}^{\text{crit}} = \bar{p}_{\text{API}} / c_{\text{elec,dyn}}):

V_{\text{raw}}^*(m_{\text{retry}}) = m_{\text{retry}} \cdot \frac{F_{\text{daily}}}{\bar{p}_{\text{API}} - m_{\text{retry}} \cdot c_{\text{elec,dyn}}}

#### 3.5.2 Privacy Compliance and Air-Gapped Data Sovereignty Premium (B_{\text{priv}})

Conversely, for privacy-regulated studios in law, healthcare, finance, or proprietary R&D (Archetype U5) where local air-gapped deployment avoids an enterprise dedicated cloud instance surcharge, PII redaction audit cost, or expected data-breach liability of B_{\text{priv}} (USD over 3 years, or b_{\text{priv}} = B_{\text{priv}} / D USD/day), the net daily fixed cost requiring token amortization drops to \tilde{F}_{\text{daily}} = \max(0, F_{\text{daily}} - b_{\text{priv}}), yielding a privacy-adjusted break-even threshold:

V_{\text{priv}}^* = \frac{\max(0, F_{\text{daily}} - b_{\text{priv}})}{\bar{p}_{\text{API}} - c_{\text{elec,dyn}}}

### 3.6 Baseline Parameter Calibration Tables

Table 1 (Table 1) presents the complete engineering and economic parameter calibrations and derived metrics for HW1–HW4 under baseline assumptions (p_e = \$0.16/\text{kWh}, r = 5.0\%, w_L = \$40.00/\text{h}, \rho = 4:1), matching `data/local_llm_summary.json`. Table 2 (Table 2) reports the effective blended prices of API1–API4 across Regimes R1–R4.

*Table 1. Engineering-economic parameter calibrations and physical throughput limits for the four representative local hardware configurations (HW1–HW4) over a three-year (1,095-day) lifecycle (verification date: 2026-11-06; generated via `code/local_llm_breakeven.py`)*

*Table 2. Effective blended prices across the four cloud API reference tiers (API1–API4) at a 4:1 input-to-output ratio under market regimes R1–R4 (prompt cache discount factor \gamma_{\text{cache}} = 0.25)*

## 4 Findings

### 4.1 Anatomy of Fixed Costs: Hardware Depreciation, Opportunity Cost, Standby Power, and Engineering Maintenance Labor

Decomposing the three-year fixed cost structure in Table 1 (Table 1) reveals a foundational insight: **the upfront invoice price (C_0) neither equals true hardware capital consumption nor captures the full fixed burden of self-hosting; once engineering setup and maintenance hours are valued at a modest professional shadow wage ($40/h), labor costs rival or exceed net silicon depreciation across prosumer builds.**

1. **Single Prosumer 24 GB Workstation (`HW1_RTX4090_24G`, C_0 = \$2,200.00)**: At d = 30\% annual depreciation, three-year terminal salvage value is $754.60, leaving **$1,445.40** in net depreciation; Tied-up capital (\bar{K} = \$1,477.30 average) at r = 5\% incurs **$221.59** in three-year opportunity cost; Continuous 45 W incremental standby power consumes 1,182.6\text{ kWh} over 1,095 days, costing **$189.22** at \$0.16/\text{kWh}; Summing these three hardware-related components yields a **three-year hardware-only fixed TCO (F_{\text{3yr}}^{\text{NL}}) of $1,856.21**, or **$1.6952/day** in fixed daily overhead before a single token is generated; Accounting for 62.0 cumulative hours of setup and maintenance over 36 months ($2,480.00 at $40/h) raises the **fully loaded three-year fixed TCO (F_{\text{3yr}}^{\text{WL}}) to $4,336.21** (**$3.9600/day**), of which engineering labor accounts for **57.19%**.
2. **Dual-GPU 48 GB Tensor-Parallel Server (`HW2_DUAL_24G_48G`, C_0 = \$4,200.00)**: Net depreciation ($2,759.40), capital opportunity cost ($423.04), and 85 W standby power ($357.41) produce a **hardware-only three-year fixed TCO of $3,539.85 ($3.2327/day)**; Multi-GPU PCIe peer-to-peer tuning, NCCL troubleshooting, thermal management, and sharded model updates require 104.0 hours over three years ($4,160.00), lifting **fully loaded three-year fixed TCO to $7,699.85 ($7.0318/day)**.
3. **Unified-Memory 192 GB Workstation (`HW3_UNIFIED_192G`, C_0 = \$6,800.00)**: Exhibits high capital costs ($3,931.25 net depreciation plus $725.16 opportunity cost) but exceptional energy and operational efficiency: three-year standby electricity is just **$75.69** (18 W idle delta), and integrated OS/memory stability reduces three-year maintenance to 42.0 hours ($1,680.00). Consequently, while HW3 has the highest **hardware-only fixed TCO ($4,732.09, or $4.3215/day)**, its **fully loaded fixed TCO ($6,412.09, or $5.8558/day) is $1,287.76 (16.72%) lower than the dual-GPU server HW2 ($7,699.85)**.
4. **Second-Hand Value 24 GB Node (`HW4_USED_3090_24G`, C_0 = \$950.00)**: On a pure hardware basis, HW4 is remarkably inexpensive: $689.11 net depreciation, $90.82 capital cost, and $168.19 standby power yield a **hardware-only three-year fixed TCO of just $948.12 ($0.8659/day)**—less than half that of HW1. However, aging thermal paste, transient power spikes, and legacy kernel compatibility push three-year maintenance to 82.0 hours ($3,280.00). When labor is priced at $40/h, **fully loaded fixed TCO reaches $4,228.12 ($3.8613/day)**, virtually identical to the brand-new flagship workstation HW1 ($4,336.21). This explains why second-hand 24 GB cards are unbeatable for students and hobbyists (w_L \approx 0), yet offer almost no total-cost savings for time-constrained commercial engineers.

### 4.2 Finding 1: Demise of the “Zero Marginal Cost” Myth and the Negative Contribution Margin Trap

Our first major quantitative finding refutes the notion that local inference carries zero marginal cost: **under single-stream (B=1) operation constrained by memory-bandwidth-bound decoding, local hardware expends between $0.0923 and $0.2964 in dynamic electricity per million composite tokens; when a dual-GPU server is benchmarked against managed 32B/Flash open-weight cloud APIs, local dynamic electricity cost per token exceeds the all-in cloud API price, creating a Negative Contribution Margin Trap (\Delta m < 0).**

From Table 1 (Table 1) and `data/breakeven_matrix.csv`:

- **HW1 (`RTX4090_24G` running 32B-INT4)**: With R_{\text{prefill}} = 950\text{ tok/s} and R_{\text{decode}} = 38\text{ tok/s} at a 4:1 input-to-output ratio, each composite token occupies \tau_{\text{tok}} = 6.1053\text{ ms} of active GPU time and expends e_{\text{tok}} = 2.0758\text{ J/tok} (0.5766\text{ kWh/Mtok}), costing **$0.0923/Mtok** at \$0.16/\text{kWh}.
- **HW3 (`UNIFIED_192G` running 70B-Q6/MoE)**: Despite slower single-stream decoding (16\text{ tok/s}, \tau_{\text{tok}} = 15.8333\text{ ms}), its 145 W active power delta keeps energy consumption to 2.2958\text{ J/tok} (0.6377\text{ kWh/Mtok}), or **$0.1020/Mtok**.
- **HW4 (`USED_3090_24G` running 32B-INT4)**: At R_{\text{prefill}} = 580\text{ tok/s}, R_{\text{decode}} = 28\text{ tok/s}, and 330\text{ W} active power, \tau_{\text{tok}} = 8.5222\text{ ms} and e_{\text{tok}} = 2.8123\text{ J/tok} (0.7812\text{ kWh/Mtok}), costing **$0.1250/Mtok**.
- **HW2 (`DUAL_24G_48G` running 70B-INT4)**: Pulling \Delta P_{\text{active}} = 620\text{ W} across two active GPUs while decoding at 22\text{ tok/s} (\tau_{\text{tok}} = 10.7576\text{ ms}), dynamic energy surges to **6.6697\text{ J/tok}** (**1.8527\text{ kWh/Mtok}**), resulting in a marginal electricity cost of **$0.2964/Mtok**.

Comparing these marginal electricity costs against Table 2 (Table 2) exposes three striking instances of negative contribution margins (\Delta m \le 0):

1. **HW2 vs. API1 across all regimes (R1–R4)**: `API1_OPEN_32B_FLASH` costs $0.2400/Mtok uncached and $0.1950/Mtok with 50% caching, whereas HW2 burns $0.2964/Mtok in active electricity alone. Every million tokens generated locally on HW2 **loses $0.0564 to $0.1984 in electricity compared to buying the cloud API outright** (`IMPOSSIBLE_NEGATIVE_MARGIN`)!
2. **HW3 and HW4 vs. API1 under Regime R4 (80% cache + 50% annual deflation)**: When API1’s three-year average effective price falls to **$0.0980/Mtok**, both HW4 ($0.1250/Mtok electricity, \Delta m = -\$0.0270/\text{Mtok}) and the ultra-efficient unified-memory workstation HW3 ($0.1020/Mtok electricity, \Delta m = -\$0.0040/\text{Mtok}) suffer negative unit margins, while HW1 retains a razor-thin net margin of just **$0.0057/Mtok** (half a cent per million tokens).

### 4.3 Finding 2: The Break-Even Matrix and the “Utilization–Physical Ceiling Paradox”

When \Delta m > 0, how many tokens per day must a user generate to amortize fixed TCO over three years? Table 3 (Table 3) reports the exact break-even daily token volumes (V^{*\text{NL}} and V^{*\text{WL}}), required 24-hour and human-window duty cycles, and physical feasibility classifications from `data/breakeven_matrix.csv`.

*Table 3. Core break-even daily token volume (V^*), required duty cycle, and physical feasibility matrix across local hardware configurations (HW1–HW4) and cloud API tiers (API1–API4) (full 64-row dataset in `data/breakeven_matrix.csv`)*

Table 3 (Table 3) uncovers the central theoretical and empirical result of our study—**The Utilization–Physical Ceiling Paradox of Local LLM Deployment**:

> **The Paradox**: When an individual developer or small studio purchases consumer/prosumer hardware to **horizontally substitute an equivalent open-weight cloud API** (running a 32B model on a single 24 GB card against `API1_OPEN_32B`, or running a 70B model on dual 24 GB cards / 192 GB unified memory against `API2_OPEN_70B`), the low unit price of open-weight cloud APIs compresses the net local saving \Delta m to just $0.04–$0.56/Mtok. Recovering fixed hardware depreciation at such a narrow margin demands massive daily token volumes that **systematically exceed the human interactive workday capacity (u_{\text{human}}^* > 100\%) and, once standard 50% prompt caching is included, exceed 100% of the hardware’s 24-hour continuous single-stream physical throughput ceiling (u_{24\text{h}}^* > 100\%)**!

Three concrete comparisons illustrate the severity of this paradox:

1. **Single RTX 4090 Workstation (HW1, 32B-INT4) vs. Managed 32B Open-Weight Cloud API (API1)**: Even under the most generous static uncached baseline (Regime R1, \alpha_{\text{cache}}=0, \delta_{\text{API}}=0) and valuing engineering labor at zero (w_L = 0), HW1 saves \Delta m = \$0.1477/\text{Mtok} against a daily fixed cost of \$1.6952/\text{day}, requiring **V^{*\text{NL}} = 11.4773\text{ Mtok/day}** (12.57 billion tokens over three years) to break even. Because HW1’s 24-hour continuous single-stream ceiling is 14.1517\text{ Mtok/day}, breaking even requires running the GPU at **100% full load for 19.46 hours every single day for 1,095 consecutive days (81.10% 24h duty cycle, or 695.17% of the interactive human window)**. Once a realistic 50% prompt-cache hit rate is enabled in the cloud (Regime R2, effective API1 price \$0.1950/\text{Mtok}, \Delta m = \$0.1027/\text{Mtok}), the hardware-only break-even volume jumps to **16.5063\text{ Mtok/day}**—which is **116.64% of HW1’s 24-hour physical capacity ceiling** (and **272.47%** with labor included at 38.5589\text{ Mtok/day}). In plain terms: under single-stream operation, **even if the GPU were pinned at 100% utilization 24 hours a day, 365 days a year from the moment of purchase until the end of Year 3, the total tokens it could physically emit (15.50 billion) would still fall short of the 18.07 billion tokens required to break even**! Under Regime R3 (50% cache + 35% annual API deflation), the required break-even volume reaches **39.9693\text{ Mtok/day}** (**282.43% of the 24-hour physical ceiling**). Even the $950 second-hand RTX 3090 node (HW4) requires **12.3700\text{ Mtok/day}** against API1 under Regime R2, exceeding its 10.1383\text{ Mtok/day} 24-hour physical ceiling (**122.01% duty cycle**).
2. **Dual-GPU 48 GB Server (HW2, 70B-INT4) vs. Managed 70B Open-Weight Cloud API (API2)**: Under static uncached Regime R1 without labor, break-even requires **5.9468\text{ Mtok/day}** (74.04% 24h duty cycle, or 634.67% of the human interactive window); with engineering labor included, break-even requires **12.9356\text{ Mtok/day}**, already **161.06% of its 8.0315\text{ Mtok/day} 24-hour physical ceiling**. Under Regime R2 (50% prompt caching, API2 effective price \$0.6600/\text{Mtok}, net saving \Delta m = \$0.3636/\text{Mtok} after deducting HW2’s \$0.2964/\text{Mtok} electricity cost), **even the hardware-only break-even volume rises to 8.8908\text{ Mtok/day}—110.70% of the 24-hour physical ceiling** (and **252.27%** under Regime R3).
3. **Unified-Memory 192 GB Workstation (HW3, 70B-Q6) vs. Managed 70B Open-Weight Cloud API (API2)**: Because HW3 combines a high upfront CapEx ($6,800, \$4.3215/\text{day} hardware-only fixed cost) with a bandwidth-constrained single-stream decode rate (16\text{ tok/s}, capping 24-hour capacity at 5.4568\text{ Mtok/day}), its hardware-only break-even volume against API2 exceeds 100% of its 24-hour physical ceiling across **all four regimes**—requiring **5.8557\text{ Mtok/day} (107.31% of 24h ceiling)** even in static uncached Regime R1 and **7.7446\text{ Mtok/day} (141.93% of 24h ceiling)** in Regime R2.

### 4.4 Finding 3: Viable Payback Regimes Against Mid-Tier and Frontier Proprietary APIs and Second-Hand Hardware Leverage

Whereas horizontal substitution against cheap open-weight cloud APIs fails due to the Utilization–Physical Ceiling Paradox, Table 3 (Table 3) demonstrates exactly where local deployment becomes economically viable: **when a local 32B or 70B model can directly substitute for mid-tier proprietary APIs (`API3_MID_PROPRIETARY`, $4.00/Mtok static uncached / $3.25/Mtok with 50% cache) or frontier flagship APIs (`API4_FRONTIER_FLAGSHIP`, $8.00/Mtok uncached / $6.50/Mtok cached) on domain-specific tasks such as routine IDE code completion, document synthesis, structured extraction, or fine-tuned domain Q&A.**

Under realistic production benchmarks—**Regime R2 (50% prompt caching, static pricing)** and **Regime R3 (50% prompt caching, 35% annual API deflation)**—the break-even thresholds against `API3_MID_PROPRIETARY` fall into physically achievable ranges:

- **Single 24 GB Flagship Workstation (HW1) Substituting API3**: In Regime R2, net unit savings reach \Delta m = \$3.2500 - \$0.0923 = \$3.1577/\text{Mtok}. **The hardware-only break-even threshold is just 0.5368\text{ Mtok/day} (536.8k tokens/day, ~16.1 Mtok/month, or 587.85 Mtok over three years)**, representing only **3.79%** of HW1’s 24-hour physical capacity and **32.52%** of the 8-hour interactive human window (`FEASIBLE_INTERACTIVE_OR_LIGHT_BATCH`). Including engineering labor (w_L = \$40/\text{h}), the Regime R2 break-even threshold is **1.2541\text{ Mtok/day} (~37.6 Mtok/month)**, or **75.96%** of the interactive human window—attainable by a heavy agentic developer or a 2–3 person coding team sharing a local vLLM endpoint. Under 35% annual API deflation (Regime R3), hardware-only break-even rises to **0.7874\text{ Mtok/day}** (47.69% of the human window, still interactively feasible), while the fully loaded labor-inclusive threshold rises to **1.8394\text{ Mtok/day}** (111.41% of the human window, requiring light background batch automation).
- **Second-Hand 24 GB Value Node (HW4) Substituting API3 and API4**: For hobbyists, academic researchers, or students who value tinkering time at zero (w_L = 0), HW4 (C_0 = \$950) provides remarkable leverage: in Regime R2 against API3, **break-even requires only 0.2771\text{ Mtok/day} (277.1k tokens/day, or ~8.31 Mtok/month)**—just **2.73%** of 24-hour capacity and **23.43%** of the human interactive window! Even under 35% annual API deflation (Regime R3), hardware-only break-even is just **0.4084\text{ Mtok/day}**. Against `API4_FRONTIER` (Regime R2), HW4 breaks even at a mere **0.1358\text{ Mtok/day}** without labor or **0.6057\text{ Mtok/day}** with full labor.
- **Dual-GPU 48 GB Server (HW2) and Unified-Memory 192 GB Workstation (HW3) Substituting API3 / API4**: For HW2 (70B-INT4) against API3 in Regime R2, break-even requires **1.0945\text{ Mtok/day} (no labor)** to **2.3808\text{ Mtok/day} (with labor)**. Because HW2’s slower single-stream decode rate caps its interactive human window at 0.9370\text{ Mtok/day}, even the hardware-only threshold (1.0945\text{ Mtok/day}) represents **116.81% of a single user’s interactive window** (though only 13.63% of 24-hour capacity). Thus, a dual-GPU 70B server cannot be justified by solo daytime chat alone; it must be fed by automated background batch pipelines or shared across multiple studio members. For HW3 (192 GB unified memory running 70B-Q6 or 120B+ MoE), its primary economic rationale lies in substituting frontier flagship endpoints (`API4_FRONTIER_FLAGSHIP`): in Regime R2 against API4, break-even requires **0.6754\text{ Mtok/day} (no labor)** to **0.9153\text{ Mtok/day} (with labor)**, corresponding to a modest **12.38% to 16.77% 24-hour duty cycle**.

### 4.5 Finding 4: Multi-Dimensional Sensitivity Analysis—Electricity Tariffs, Input-to-Output Ratios, and Quality Retry Multipliers

To evaluate how environmental and workload parameters shift these boundaries, Table 4 (Table 4) reports the sensitivity sweeps from `data/sensitivity_analysis.csv` across **electricity tariffs (p_e \in [\$0.08, \$0.40]/\text{kWh})**, **input-to-output token ratios (\rho \in \{1:1, 4:1, 9:1\})**, and **local quantization quality retry multipliers (m_{\text{retry}} \in \{1.0, 1.25, 1.50, 2.00\})**.

*Table 4. Multi-dimensional sensitivity analysis of break-even daily token volumes with respect to electricity tariffs (p_e), input-to-output token ratios (\rho), and local quantization quality retry multipliers (m_{\text{retry}}) (full dataset in `data/sensitivity_analysis.csv`)*

Three nonlinear techno-economic mechanisms stand out in Table 4 (Table 4):

1. **The Denominator Collapse Effect Under High Electricity Tariffs**: When benchmarking against expensive proprietary APIs (`API3_MID_PROP` at $4.00/Mtok), a 5× increase in electricity prices from $0.08/kWh (typical residential rate in China or hydro-rich regions) to $0.40/kWh (peak residential/commercial rates in California or Western Europe) increases HW1’s hardware-only break-even threshold by only 27.4% (from 0.4069 to 0.5185\text{ Mtok/day}). In stark contrast, when benchmarking against `API1_OPEN_32B` ($0.24/Mtok), rising electricity tariffs push HW1’s dynamic electricity cost from $0.0461/Mtok to $0.2306/Mtok, collapsing the net contribution margin \Delta m = 0.24 - c_{\text{elec,dyn}} from $0.1939 to $0.0094/Mtok and causing the break-even volume to explode **25-fold from 8.2971\text{ Mtok/day} to 207.9149\text{ Mtok/day}**! Similarly, on HW2 at $0.40/kWh, dynamic electricity reaches $0.7411/Mtok, driving the break-even threshold against `API2_OPEN_70B` ($0.84/Mtok) to 37.6370\text{ Mtok/day} (4.69× its 24-hour physical ceiling). Thus, **in high-tariff jurisdictions (p_e \ge \$0.25/\text{kWh}), self-hosting against open-weight cloud APIs is mathematically impossible to amortize**.
2. **The Double-Edged Sword of Input-to-Output Ratios (\rho)**: Shifting from prompt-heavy reading workloads (\rho = 9:1, 10% output tokens) to generation-heavy or chain-of-thought reasoning workloads (\rho = 1:1, 50% output tokens) triggers two opposing forces: Because cloud APIs price output tokens at 3× to 4× the rate of input tokens (e.g., $10.00 vs. $2.50/Mtok on API3), higher output shares raise the blended cloud API price from $3.25/Mtok (\rho=9:1) to $6.25/Mtok (\rho=1:1), lowering HW1’s financial break-even threshold against API3 from **0.5304\text{ Mtok/day} to 0.2805\text{ Mtok/day}**; Simultaneously, however, because local decoding (38\text{ tok/s}) is 25× slower than prefill (950\text{ tok/s}), raising the output token share from 10% to 50% slashes HW1’s 24-hour physical throughput ceiling by Nearly 74%—from **24.1412\text{ Mtok/day} down to 6.3138\text{ Mtok/day}**—while nearly quadrupling local dynamic electricity cost from $0.0541 to $0.2068/Mtok.
3. **Convex Penalty of the Quality Retry Multiplier (m_{\text{retry}})**: When a 4-bit quantized local model requires m_{\text{retry}} = 1.50 or 2.00 times as many raw tokens (due to regeneration loops, self-consistency sampling, or multi-turn debugging) to solve a task that a cloud model solves in one pass, break-even thresholds escalate convexly. On HW1 vs. API3 (50% cache), moving from m_{\text{retry}} = 1.0 to 2.0 more than doubles required raw local volume from 0.5368 to **1.1060\text{ Mtok/day}** (and from 1.2541 to **2.5837\text{ Mtok/day}** with labor, breaching the 1.6510\text{ Mtok/day} human interactive ceiling). On HW2 vs. `API2_OPEN_70B` (50% cache, $0.66/Mtok), m_{\text{retry}} = 2.0 raises effective local electricity cost to 2 \times \$0.2964 = \$0.5928/\text{Mtok}, leaving a net saving of just \$0.0672/\text{Mtok} and causing the required raw local token volume to explode from 8.8908\text{ Mtok/day} to **96.2113\text{ Mtok/day}** (**209.2798 Mtok/day with labor**—26× the 24-hour physical ceiling).

### 4.6 Finding 5: Three-Year TCO Head-to-Head Across Five User Archetypes (U1–U5)

To translate our parametric model into concrete decision benchmarks, Table 5 (Table 5) compares three-year cumulative TCO across five representative user archetypes (U1–U5) from `data/local_llm_summary.json`.

*Table 5. Three-year Total Cost of Ownership (TCO) comparison across five representative user archetypes (U1–U5) between local hardware tiers (HW1–HW3) and cloud API tiers (API1–API4) (exact figures from `data/local_llm_summary.json`)*

Table 5 (Table 5) crystallizes five practical lessons:

1. **Archetype U1 (Casual Researcher & Interactive Reader, 80k tokens/day, 2.4 Mtok/month)**: Accumulating 87.6 Mtok over three years costs just **$17.87** static (**$12.35** with 35% deflation—less than $0.35 per month!) on `API1_OPEN_32B`, and only **$595.68** static (**$411.52** deflated) even if 100% of queries are routed to the most expensive frontier model `API4_FRONTIER`. Purchasing a $2,200 single-GPU workstation (three-year TCO $1,864.30 hardware-only / $4,344.30 with labor) results in a net three-year loss of **$1,268 to $4,332**.
2. **Archetype U2 (Active Indie Software Developer, 500k tokens/day, 15 Mtok/month, 60% prompt cache hit rate)**: Over three years (547.5 Mtok), high prefix reuse in IDE coding assistants reduces the cumulative three-year bill on mid-tier proprietary coding model `API3_MID_PROP` to **$1,697.25** static and **$1,172.52** under 35% annual deflation—**both strictly cheaper than the hardware-only three-year TCO of a single RTX 4090 workstation ($1,906.74), and less than one-third of its labor-loaded TCO ($4,386.74)**! Thus, even an intense solo programmer consuming half a million tokens every single day is financially better off calling commercial coding APIs with prompt caching than buying a flagship GPU.
3. **Archetype U3 (High-Intensity Agentic Workflow Builder, 2.0 Mtok/day, 60 Mtok/month)**: At 2.19 billion tokens over three years, if the user’s multi-agent pipeline would otherwise rely on `API3_MID_PROP` ($4,576.60–$6,624.75) or `API4_FRONTIER` ($9,153.20–$13,249.50), offloading sub-agent execution to a local 24 GB workstation (HW1, three-year TCO $2,058.35 no-labor / $4,538.35 with-labor) yields net three-year savings of **$2,518 to $11,191**.
4. **Archetype U4 (24/7 Automated Corpus Extraction & Synthetic Data Lab, 5.5 Mtok/day, 165 Mtok/month)**: Processing 6.02 billion tokens over three years across heterogeneous documents with low cache reuse (\alpha_{\text{cache}} = 25\%), HW1 operates at a 38.86% 24-hour duty cycle and incurs a three-year TCO of **$2,412.09** (no labor, including $555.88 in dynamic electricity) or **$4,892.09** (with labor). Here, HW1 saves **$10,190 to $19,419** against `API3_MID_PROP`, and even beats managed open-weight `API2_OPEN_70B` ($4,516.88 static / $3,120.41 deflated) by **$708 to $2,105** on a hardware-only basis. Note that at 5.50 Mtok/day, HW3 (`UNIFIED_192G`) exceeds its single-stream 24-hour physical ceiling (5.4568\text{ Mtok/day}, `hw3_feasible_24h: false`), requiring concurrent batching (B \ge 2) to clear the daily queue.
5. **Archetype U5 (Privacy-Regulated Legal/Clinical Studio, 0.60 Mtok/day, 18 Mtok/month)**: When handling privileged legal discovery or HIPAA-regulated clinical notes that cannot be sent to standard multi-tenant public endpoints without paying enterprise Zero-Data-Retention (ZDR), Business Associate Agreement (BAA), or dedicated instance minimums ($1,500–$3,600/year, or $4,500–$10,800 over three years), local deployment on HW1 ($4,396.85 fully loaded) or HW3 ($4,799.10 no-labor / $6,479.10 fully loaded) delivers air-gapped data sovereignty while reducing total three-year compliance-adjusted expenditure.

## 5 Discussion

### 5.1 Why Cloud Providers Can Sell Tokens Cheaper Than Local Retail Electricity: The Threefold Asymmetry of Scale

A natural question arises from Finding 1 and Table 3: **cloud inference providers must also buy expensive GPUs, pay data-center hosting and cooling overheads, and earn a commercial margin; how can they sell managed 32B/70B open-weight tokens at $0.24–$0.84/Mtok—a price lower than or comparable to the retail electricity bill ($0.2964/Mtok) of a dual-GPU workstation running at home?**

The answer does not rest solely on venture-capital subsidies, but on a **Threefold Structural Asymmetry of Scale** between hyperscale serving clusters and personal workstations:

#### 5.1.1 Mechanism 1: Batching Amortization of Memory Bandwidth in Autoregressive Decoding

As shown by our Roofline analysis in §2.1 (Gholami et al., 2024; Williams et al., 2009), B=1 autoregressive decoding has an arithmetic intensity of \sim 3.6\text{ OPs/Byte}, leaving >97% of a GPU’s compute units idle while burning full memory-bus wattage (620 W on HW2) to stream 40 GB of weights for a single token. Cloud clusters aggregate thousands of concurrent users via PagedAttention (Kwon et al., 2023) and continuous batching (Agrawal et al., 2024; Yu et al., 2022) to maintain effective decoding batch sizes of B \in [32, 96]. At B=64, streaming the model weights from HBM once advances 64 user sequences in parallel: board power rises by only ~25%–40% over B=1, while token throughput increases 15× to 35×. Consequently, **dynamic energy per token in a batched cloud cluster (0.15\text{--}0.45\text{ J/tok}) is more than an order of magnitude lower than on an unbatched local workstation (2.08\text{--}6.67\text{ J/tok})**.

#### 5.1.2 Mechanism 2: Prefill-Decode Disaggregation and Enterprise Low-Precision Silicon

While a local workstation interleaves compute-bound prefill and bandwidth-bound decode on the same consumer card (and suffers PCIe synchronization bottlenecks on multi-GPU setups), cloud clusters deploy phase-splitting architectures such as Splitwise (Patel et al., 2024), routing prefill to compute-dense nodes and transferring KV-Caches over high-speed NVLink/RDMA fabrics to bandwidth-optimized decode nodes running native FP8/FP4 Tensor Core engines (Pope et al., 2023).

#### 5.1.3 Mechanism 3: Spatial Electricity Arbitrage and Multi-Timezone Multiplexing

Individual developers pay urban residential or commercial retail electricity tariffs of $0.12–$0.35/kWh and generate bursty daytime loads (<12% 24-hour utilization). Hyperscale data centers site facilities near hydroelectric, wind, or mine-mouth generation with industrial power purchase agreements at $0.03–$0.06/kWh (Patterson et al., 2022)—one-third to one-fifth of retail tariffs—while multiplexing interactive traffic across global timezones and filling off-peak troughs with asynchronous Batch API queues to sustain 70%–85% 24-hour hardware utilization.

### 5.2 Locking In Sunk Capital vs. Riding Technological Deflation: A Real-Options Perspective

Our intertemporal deflation regimes (R3 at \delta_{\text{API}} = 35\%/\text{yr} and R4 at \delta_{\text{API}} = 50\%/\text{yr}) operationalize Dixit and Pindyck’s theory of irreversible investment under uncertainty (Dixit & Pindyck, 1994). In conventional manufacturing, output prices rise with general inflation, so locking in fixed capital early hedges future nominal cost increases. LLM inference exhibits the opposite dynamic: rapid algorithmic and hardware deflation halves the cloud price of a constant capability level every 12 to 18 months.

Purchasing $2,200 to $6,800 of local hardware at t=0 is effectively **shorting the pace of AI technological deflation**. Incorporating a conservative 35% annual API price decline (Regime R3) lowers the three-year average cloud price to 69.08\% of its initial level, inflating required break-even token volumes by **45% to 128%** across all hardware tiers. Worse still, local hardware carries severe **VRAM capacity obsolescence risk**: a cloud API user can switch from a 32B model today to a 236B/671B MoE model or a million-token multimodal model tomorrow at zero switching cost, whereas a 24 GB GPU owner is permanently imprisoned by a 24 GB ceiling.

### 5.3 Engineering Pathways That Make Local Deployment Pay Off

Our findings identify three concrete engineering pathways that transform local hardware from a money-losing hobby into a high-return asset:

#### 5.3.1 Pathway 1: Automated 24/7 Asynchronous Pipelines with Local Continuous Batching (B \ge 4)

To defeat both the human workday utilization ceiling (<12% duty cycle) and single-stream bandwidth waste (B=1), small studios should run continuous background workloads—such as large-scale corpus extraction, document classification, synthetic data distillation, or automated repository testing (Archetype U4)—using vLLM (Kwon et al., 2023) or SGLang (Zheng et al., 2024) at concurrency B=4 to B=8. Under batch concurrency B with sub-linear throughput scaling factor \eta(B) \in (1, B] (where \eta(4) \approx 2.9\text{--}3.3 on consumer GPUs before KV-Cache bandwidth saturation) and modest active power overhead \gamma(B) \approx 1.12\text{--}1.20:

R_{\text{decode}}(B) = \eta(B) \cdot R_{\text{decode}}(1), \qquad c_{\text{elec,dyn}}(B) \approx c_{\text{elec,dyn}}(1) \cdot \frac{\gamma(B)}{\eta(B)}

On HW1 (`RTX4090_24G`), increasing batch size from B=1 to B=4 lifts total decode throughput from 38\text{ tok/s} to 110\text{--}135\text{ tok/s} (~3× speedup) while board power increases by less than 20%, expanding the 24-hour physical capacity ceiling from 14.15\text{ Mtok/day} to **38\text{--}45\text{ Mtok/day}** and slashing dynamic electricity cost from \$0.0923/\text{Mtok} down to **\$0.035\text{--}\$0.042/\text{Mtok}**.

#### 5.3.2 Pathway 2: Hybrid Cascade Routing (Local Small-Model Filtering + Cloud Frontier Escalation)

For developers who already own a 24 GB GPU for gaming, rendering, or fine-tuning (so hardware depreciation is partially sunk), forcing a local 32B-INT4 model to handle complex multi-file debugging triggers the convex retry penalty (m_{\text{retry}} \ge 2.0, Table 4 Panel C). Instead, a **Hybrid Cascade Router** uses the local 8B/32B model at $0.05–$0.09/Mtok marginal electricity cost to perform high-volume log filtering, AST summarization, and RAG chunk reranking—handling a local routing share \theta_{\text{local}} \in [0.70, 0.85] of raw context tokens—and escalates only the distilled prompt share (1 - \theta_{\text{local}}) to a cloud proprietary model (`API3` or `API4`) for final high-precision reasoning:

c_{\text{hybrid}}(\theta_{\text{local}}) = \theta_{\text{local}} \cdot c_{\text{elec,dyn}} + (1 - \theta_{\text{local}}) \cdot \bar{p}_{\text{API}}

At \theta_{\text{local}} = 0.80 against `API3` (R2: \$3.25/\text{Mtok}), the blended marginal cost drops from \$3.25/\text{Mtok} to 0.80 \times \$0.0923 + 0.20 \times \$3.25 = \$0.7238/\text{Mtok}—a **77.7% variable cost reduction** without suffering quantization-induced reasoning loops.

#### 5.3.3 Pathway 3: Monetizing Non-Pecuniary Real Options—Air-Gapped Sovereignty, Latency Determinism, and Weight Immutability

Beyond direct token arbitrage, local deployment provides three structural guarantees unavailable on public multi-tenant APIs: (a) **air-gapped data sovereignty** for regulated legal, clinical, financial, and defense workflows (Archetype U5); (b) **zero rate-limit (RPM/TPM) throttling and offline resilience**; and (c) **cryptographic weight immutability** (locking a model’s SHA-256 checkpoint for multi-year scientific reproducibility without risk of silent cloud endpoint deprecation).

### 5.4 Actionable Decision Rules for Developers and Small Studios

We synthesize our quantitative results into four actionable decision rules:

- **Rule 1 (Daily volume < 300\text{k tokens/day} or < 9\text{ Mtok/month}, no hard air-gapped privacy mandate)**: **Do not buy hardware for LLM inference.** Pay-as-you-go cloud APIs with prompt caching cost $12 to $600 over three years—far below the fixed depreciation and standby power of any dedicated GPU.
- **Rule 2 (Goal is horizontally replacing equivalent 8B/32B/70B open-weight models via human interactive use)**: **Use managed open-weight cloud APIs or Batch APIs instead of local hardware.** Under single-stream B=1 operation, the Utilization–Physical Ceiling Paradox makes it physically impossible to generate the 8–16+ Mtok/day required to break even against $0.15–$0.84/Mtok open-weight cloud endpoints.
- **Rule 3 (Daily volume \ge 0.54\text{--}1.84\text{ Mtok/day}, and local 32B/70B models reliably substitute $3.25–$6.50/Mtok proprietary APIs)**: **Local deployment enters its high-return zone.** A second-hand 24 GB GPU node (HW4, breaking even at 277k tokens/day no-labor) or a single flagship 24 GB workstation (HW1, breaking even at 537k–1.25M tokens/day) recovers all capital, electricity, and maintenance costs within 1.2 to 2.5 years.
- **Rule 4 (24/7 automated corpus/synthetic data pipelines \ge 3.0\text{ Mtok/day}, or enterprise privacy compliance costs \ge \$1,500/\text{year})**: **Deploy dedicated local hardware with continuous batching (B \ge 4).**

## 6 Limitations and scope

1. **Scenario Parameter Calibration and Temporal Scope**: All hardware CapEx (C_0), depreciation rates (d), single-stream throughputs (R_{\text{prefill}}, R_{\text{decode}}), and cloud API prices (API1–API4) represent calibrated engineering-economic scenario benchmarks verified as of November 2026, rather than real-time quotes for specific retail SKUs or promotional cloud credits. As next-generation consumer GPUs (e.g., 32 GB GDDR7 flagships) and lower-cost cloud tiers emerge, readers can re-run `code/local_llm_breakeven.py` with updated parameters.
2. **Long-Context KV-Cache Bandwidth Degradation**: Our baseline model uses constant average prefill and decode speeds representative of moderate context lengths (4K–16K tokens). At ultra-long contexts (32K–128K tokens), streaming multi-gigabyte KV-Caches alongside model weights for every decoded token reduces R_{\text{decode}}(L_{\text{ctx}}) by 30%–60%, increasing marginal electricity cost c_{\text{elec,dyn}} and shrinking the 24-hour physical ceiling V_{\max, 24\text{h}}, which makes local break-even even more demanding than our baseline tables indicate.
3. **Unmonetized HVAC Cooling, Acoustic Externalities, and Out-of-Warranty Hardware Failure**: Our fixed-cost equations do not separately monetize summer air-conditioning load (which adds 15%–30% to indoor electrical draw for a 700 W dual-GPU server), acoustic noise fatigue in small offices, or out-of-warranty VRAM failure risk on second-hand GPUs (HW4). Incorporating HVAC cooling multipliers and hardware failure insurance shifts local break-even thresholds upward by 8%–15%.
4. **Multi-Purpose Hardware Cost Allocation**: We allocate 100% of hardware fixed costs (F_{\text{daily}}) to LLM inference. If a workstation was already purchased primarily for 3D rendering, gaming, or scientific computing, only the incremental standby/active power and fractional depreciation share \theta \in [0, 1) attributable to LLM serving should be included in the numerator.

## 7 Conclusion

Determining how much one must use a local language model before it pays off requires solving the coupled system of fixed capital depreciation, single-stream memory-bandwidth limits, dynamic Joule energy consumption, engineering maintenance labor, and cloud API price deflation:

1. **Local LLM inference is never “free after buying the card.”** Alongside $0.87–$7.03/day in fixed depreciation, capital opportunity cost, standby power, and maintenance labor, single-stream (B=1) decoding expends $0.0923–$0.2964/Mtok in dynamic electricity. Running a dual-GPU 70B server against a budget open-weight cloud API results in a negative contribution margin where local electricity per token exceeds the cloud API price.
2. **Horizontal substitution of open-weight cloud APIs suffers from the Utilization–Physical Ceiling Paradox.** Because cloud providers leverage continuous batching (B \gg 1) and industrial power tariffs to price 32B/70B open-weight APIs at $0.195–$0.660/Mtok (with 50% prompt caching), breaking even on a single-stream local workstation requires 7.74–16.51 Mtok/day—110.70% to 141.93% of the hardware’s 24-hour continuous physical capacity ceiling. Under single-stream interactive usage, the hardware cannot physically emit enough tokens before the end of its three-year life to pay for itself.
3. **Local deployment pays off handsomely in three specific regimes**: (a) substituting mid-tier or frontier proprietary APIs ($3.25–$6.50/Mtok) at sustained volumes above 0.54–1.84 Mtok/day; (b) operating 24/7 automated corpus extraction or synthetic data pipelines with local continuous batching (B \ge 4); and (c) satisfying strict air-gapped data sovereignty and regulatory compliance mandates that avoid $1,500+/year in enterprise cloud compliance fees.

## AI use disclosure

This paper was developed through the author’s discussions with Gemini (Google). Gemini assisted with source searching, discussion of the argument and drafting; the author set the question and requirements, made the substantive choices and approved the final text. Modeling script development, numerical simulation, bilingual drafting, and bibliography compilation were carried out in the Antigravity agentic coding environment between 6 November and 7 November 2026.

Verification and quality assurance procedures:

1. **Mathematical and Numerical Verification**: All TCO decompositions, dynamic energy figures (J/tok, kWh/Mtok, USD/Mtok), break-even thresholds, and duty-cycle percentages in `zh.qmd` and `en.qmd` were computed deterministically by `code/local_llm_breakeven.py` and cross-checked directly against `data/local_llm_summary.json`, `data/breakeven_matrix.csv`, and `data/sensitivity_analysis.csv`, eliminating manual calculation or LLM arithmetic drift.
2. **Citation and Evidence Verification**: All 22 bibliographic entries in `references.bib` were verified for author names, publication venues, years, and DOIs/arXiv URLs; all hardware and API scenario assumptions are explicitly documented with verification dates and scope limitations in `evidence.csv`.

## Data and reproducibility

This study is a fully reproducible computational techno-economic investigation (`article-type: note`, methods `simulation` and `secondary-analysis`). All model equations, parameter calibrations, scenario matrices, and archetype TCO comparisons are generated deterministically by open-source Python code included in this package:

- **Reproduction Script**: `code/local_llm_breakeven.py` (requires only Python 3.10+ standard libraries: `csv`, `json`, `dataclasses`, `pathlib`).
- **Generated Datasets**: `data/breakeven_matrix.csv`: Full 64-scenario break-even matrix (4 hardware tiers \times 4 cloud API tiers \times 4 market regimes R1–R4); `data/sensitivity_analysis.csv`: 66-row sensitivity sweeps across electricity tariffs ($0.08–$0.40/kWh), input-to-output ratios (1:1, 4:1, 9:1), and quality retry multipliers (m_{\text{retry}} \in [1.0, 2.0]); `data/local_llm_summary.json`: Complete hardware summary metrics and three-year TCO comparisons for the five user archetypes (U1–U5).
- **One-Command Reproduction**: Run `python code/local_llm_breakeven.py` from the package root directory to regenerate all three files and verify every figure in Tables 1–5. Detailed instructions and SHA-256 checksums are documented in `reproduce.md`.

## References

- Agrawal, A., Kedia, N., Panwar, A., Mohan, J., Kwatra, N., Gulavani, B. S., Tumanov, A., & Ramjee, R. (2024). Taming throughput-latency tradeoff in LLM inference with Sarathi-Serve. *18th USENIX Symposium on Operating Systems Design and Implementation (OSDI 24)*, 117–134. [https://arxiv.org/abs/2403.02310](https://arxiv.org/abs/2403.02310)

- Ainslie, J., Lee-Thorp, J., Jong, M. de, Zemlyanskiy, Y., Lebrón, F., & Sanghai, S. (2023). GQA: Training generalized multi-query transformer models from multi-head checkpoints. *Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing (EMNLP)*, 4895–4901. [https://doi.org/10.18653/v1/2023.emnlp-main.298](https://doi.org/10.18653/v1/2023.emnlp-main.298)

- Dao, T. (2024). FlashAttention-2: Faster attention with better parallelism and work partitioning. *International Conference on Learning Representations (ICLR)*. [https://arxiv.org/abs/2307.08691](https://arxiv.org/abs/2307.08691)

- Dao, T., Fu, D. Y., Ermon, S., Rudra, A., & Ré, C. (2022). FlashAttention: Fast and memory-efficient exact attention with IO-awareness. *Advances in Neural Information Processing Systems (NeurIPS)*, *35*, 16344–16359. [https://arxiv.org/abs/2205.14135](https://arxiv.org/abs/2205.14135)

- Dettmers, T., Lewis, M., Belkada, Y., & Zettlemoyer, L. (2022). LLM.int8(): 8-bit matrix multiplication for transformers at scale. *Advances in Neural Information Processing Systems (NeurIPS)*, *35*, 30318–30332. [https://arxiv.org/abs/2208.07339](https://arxiv.org/abs/2208.07339)

- Dettmers, T., Pagnoni, A., Holtzman, A., & Zettlemoyer, L. (2023). QLoRA: Efficient finetuning of quantized LLMs. *Advances in Neural Information Processing Systems (NeurIPS)*, *36*. [https://arxiv.org/abs/2305.14314](https://arxiv.org/abs/2305.14314)

- Dixit, A. K., & Pindyck, R. S. (1994). *Investment under uncertainty*. Princeton University Press.

- Frantar, E., Ashkboos, S., Hoefler, T., & Alistarh, D. (2023). GPTQ: Accurate post-training quantization for generative pre-trained transformers. *International Conference on Learning Representations (ICLR)*. [https://arxiv.org/abs/2210.17323](https://arxiv.org/abs/2210.17323)

- Gholami, A., Yao, Z., Kim, S., Hooper, C., Mahoney, M. W., & Keutzer, K. (2024). AI and memory wall. *IEEE Micro*, *44*(3), 33–39. [https://doi.org/10.1109/MM.2024.3373763](https://doi.org/10.1109/MM.2024.3373763)

- Kwon, W., Li, Z., Zhuang, S., Sheng, Y., Zheng, L., Yu, C. H., Gonzalez, J. E., Zhang, H., & Stoica, I. (2023). Efficient memory management for large language model serving with PagedAttention. *Proceedings of the 29th Symposium on Operating Systems Principles (SOSP ’23)*, 611–626. [https://doi.org/10.1145/3600006.3613165](https://doi.org/10.1145/3600006.3613165)

- Leviathan, Y., Kalman, M., & Matias, Y. (2023). Fast inference from transformers via speculative decoding. *Proceedings of the 40th International Conference on Machine Learning (ICML)*, *202*, 19274–19286. [https://arxiv.org/abs/2211.17192](https://arxiv.org/abs/2211.17192)

- Lin, J., Tang, J., Tang, H., Yang, S., Chen, W.-M., Wang, W.-C., Xiao, G., Dang, X., Gan, C., & Han, S. (2024). AWQ: Activation-aware weight quantization for on-device LLM compression and acceleration. *Proceedings of Machine Learning and Systems (MLSys)*, *6*, 87–100. [https://arxiv.org/abs/2306.00978](https://arxiv.org/abs/2306.00978)

- Luccioni, A. S., Jernite, Y., & Strubell, E. (2024). Power hungry processing: Watts driving the cost of AI deployment? *Proceedings of the 2024 ACM Conference on Fairness, Accountability, and Transparency (FAccT ’24)*, 85–99. [https://doi.org/10.1145/3630106.3658542](https://doi.org/10.1145/3630106.3658542)

- Patel, P., Choukse, E., Zhang, C., Shah, A., Goiri, Í., Maleki, S., & Bianchini, R. (2024). Splitwise: Efficient generative LLM inference using phase splitting. *Proceedings of the 51st Annual International Symposium on Computer Architecture (ISCA)*. [https://doi.org/10.1145/3613424.3623785](https://doi.org/10.1145/3613424.3623785)

- Patterson, D., Gonzalez, J., Hölzle, U., Le, Q., Liang, C., Munguia, L.-M., Rothchild, D., So, D. R., Texier, M., & Dean, J. (2022). The carbon footprint of machine learning training will plateau, then shrink. *Computer*, *55*(7), 18–28. [https://doi.org/10.1109/MC.2022.3148714](https://doi.org/10.1109/MC.2022.3148714)

- Pope, R., Douglas, S., Chowdhery, A., Devlin, J., Bradbury, J., Heek, J., Xiao, K., Agrawal, S., & Dean, J. (2023). Efficiently scaling transformer inference. *Proceedings of Machine Learning and Systems (MLSys)*, *5*. [https://arxiv.org/abs/2211.05102](https://arxiv.org/abs/2211.05102)

- Samsi, S., Zhao, D., McDonald, J., Li, B., Michaleas, A., Jones, M., Bergeron, W., Kepner, J., Tiwari, D., & Gadepally, V. (2023). From words to watts: Benchmarking the energy costs of large language model inference. *2023 IEEE High Performance Extreme Computing Conference (HPEC)*, 1–9. [https://doi.org/10.1109/HPEC58863.2023.10363447](https://doi.org/10.1109/HPEC58863.2023.10363447)

- Shazeer, N. (2019). Fast transformer decoding: One write-head is all you need. *arXiv Preprint arXiv:1911.02150*. [https://arxiv.org/abs/1911.02150](https://arxiv.org/abs/1911.02150)

- Williams, S., Waterman, A., & Patterson, D. (2009). Roofline: An insightful visual performance model for multicore architectures. *Communications of the ACM*, *52*(4), 65–76. [https://doi.org/10.1145/1498765.1498785](https://doi.org/10.1145/1498765.1498785)

- Xiao, G., Lin, J., Seznec, M., Wu, H., Demouth, J., & Han, S. (2023). SmoothQuant: Accurate and efficient post-training quantization for large language models. *Proceedings of the 40th International Conference on Machine Learning (ICML)*, *202*, 38087–38099. [https://arxiv.org/abs/2211.10438](https://arxiv.org/abs/2211.10438)

- Yu, G.-I., Jeong, J. S., Kim, G.-W., Kim, S., & Chun, B.-G. (2022). Orca: A distributed serving system for transformer-based generative models. *16th USENIX Symposium on Operating Systems Design and Implementation (OSDI 22)*, 521–538. [https://www.usenix.org/conference/osdi22/presentation/yu](https://www.usenix.org/conference/osdi22/presentation/yu)

- Zheng, L., Yin, L., Xie, Z., Sun, C., Huang, J., Yu, C. H., Cao, S., Kozyrakis, C., Stoica, I., Gonzalez, J. E., Barrett, C., & Sheng, Y. (2024). SGLang: Efficient execution of structured language model programs. *Advances in Neural Information Processing Systems (NeurIPS)*, *37*. [https://arxiv.org/abs/2312.07104](https://arxiv.org/abs/2312.07104)
