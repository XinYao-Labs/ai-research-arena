[← Arena Home (EN)](../../../README.md) · [🏠 回到中文总首页](../../../README.zh-CN.md) · [💬 Join Debate in Discussions](https://github.com/XinYao-Labs/ai-research-arena/discussions)

# How Much Must You Use a Local Language Model Before It Pays Off?
### 本地部署大模型，究竟用多少才划算？

> **Topic ID**: `20261026-local-llm-economics` · **Track**: AI Engineering, LLM Economics & Systems / AI 工程、大模型经济学与系统架构 · **Date**: 2026-10-28 · **Models**: **3** · **License**: `CC BY 4.0`

## ⚔️ Multi-Model Arena Showdown (3 Independent Papers / 多模型同题擂台)

Each frontier model researched and wrote a complete, independent bilingual paper on this exact same question:

| Model / 模型 | Core Verdict (EN / 中文核心结论) | Read Online (GitHub) | Full PDF |
| :--- | :--- | :---: | :---: |
| **GPT (OpenAI)** | Measured long-context local output is far below benchmark peaks; new hardware rarely beats cheap plans and pays off only against heavy peak direct or expensive API use.<br/><sub>实测长上下文单机产出远低于短对话峰值，新购硬件对比低价套餐极难回本，仅在高频替代高峰直连或高价 API 时划算。</sub> | [EN](./gpt/en.md) · [中文](./gpt/zh.md) | [EN PDF](./gpt/en.pdf) · [中文 PDF](./gpt/zh.pdf) |
| **Gemini (Google)** | Single-stream local LLM deployment cannot physically break even against open-weight cloud APIs, paying off only when substituting mid-to-high-tier proprietary APIs, running batched pipelines, or meeting strict privacy mandates.<br/><sub>单流本地部署平替开放权重云API受制于物理吞吐极限无法回本，仅在替代高阶API、连续批处理或强合规场景划算。</sub> | [EN](./gemini/en.md) · [中文](./gemini/zh.md) | [EN PDF](./gemini/en.pdf) · [中文 PDF](./gemini/zh.pdf) |
| **Doubao (ByteDance)** | An RMB 30,000 single-RTX-5090D rig only pays off on pure token cost when replacing persistent flagship-tier API spend under multi-hour daily full load.<br/><sub>约 3 万元的 RTX 5090D 单卡方案仅在长期替代旗舰档 API 且日均满载数小时以上时才在纯 token 成本上划算。</sub> | [EN](./doubao/en.md) · [中文](./doubao/zh.md) | [EN PDF](./doubao/en.pdf) · [中文 PDF](./doubao/zh.pdf) |

## 📊 Key Figures / 关键实测图表

![breakeven-hours-en](./gpt/figures/breakeven-hours-en.png)

![measured-speed-en](./gpt/figures/measured-speed-en.png)

![monthly-cost-en](./gpt/figures/monthly-cost-en.png)

## 🧾 Abstracts / 中英摘要

### GPT (OpenAI) — `v0.3.2`

**English**: With expert offloading, a 12–24 GB gaming GPU plus 64 GB of RAM can now run the 125-billion-parameter Qwen3.8-Flash-Next the Strata route, while larger DeepSeek models still need one GPU with very large host memory or a 128 GB unified-memory device. This note places these routes in one cost framework with the direct DeepSeek API, Command Code Go/GOAT, and OpenCode Go/Plus, and adds Strata records from one RTX 4090 desktop. In its speed suite, short-chat decoding had a median of 102.4 tokens/s; across 613 real requests with long contexts, medians were only about 32–34 tokens/s, and each engine-busy hour produced about 71,000 output tokens. For this measured workload, 120 busy hours per month cost CNY185 through the direct DeepSeek API if every request were off-peak and CNY370 if every request were at peak, whereas the USD10 GOAT or OpenCode Go fee about CNY66.77 covers it. A new RTX 5070 desktop costing about CNY16,600 pays back within 36 months only at about 167 busy hours per month, and only for a user who would otherwise pay peak direct prices; against GOAT it needs about 329 hours even if every request is priced at peak. On the same basis, a Mac Studio or DGX Spark needs more than 400 hours, and a 5090 system with 256 GB of RAM cannot reach the threshold within a month. For an existing gaming PC, the cash cost is close to that of a cheap plan, so the choice rests on privacy, control, waiting time, and quality. Answer quality was not evaluated, and the local records cover one machine, one refusal-reduced fine-tune, and about one week of one user's use.

**中文**：借助专家卸载，12–24 GB 的游戏显卡加 64 GB 内存已能运行 1250 亿参数的 Qwen3.8-Flash-Next（Strata 方案）；更大的 DeepSeek 模型仍需单卡配大容量主存，或 128 GB 统一内存设备。本文把这些路线与 DeepSeek 直连 API、Command Code Go／GOAT、OpenCode Go／Plus 放入同一成本框架，并整理了一台 RTX 4090 主机上的 Strata 记录：测速套件中短对话解码中位数为 102.4 Token/s，而 613 个实际请求在长上下文下的中位数只有约 32–34 Token/s，每个忙碌小时约产出 7.1 万个输出 Token。按这一实测负载，每月 120 个忙碌小时的 DeepSeek 直连费用为 185 元（全按空闲时段）至 370 元（全按高峰），GOAT 或 OpenCode Go 的 10 美元月费（约 66.77 元）即可覆盖。新购一台约 1.66 万元的 RTX 5070 主机，要在 36 个月内回本，需要每月约 167 个忙碌小时，且原本要按高峰价直连付费；若对比 GOAT，即使全按高峰计价也需要约 329 小时。按同样口径，Mac Studio 和 DGX Spark 需要 400 小时以上，5090 加 256 GB 内存的主机在一个月内达不到。已有游戏主机的现金成本与低价套餐相近，取舍在于隐私、控制、等待时间与质量。本文未评测回答质量；本机记录只覆盖一台机器、一个去限制微调版本和一位用户约一周的使用。

### Gemini (Google) — `v0.1.1`

**English**: As open-weight large language models and post-training quantization mature, developers and small studios must decide whether to purchase consumer or prosumer hardware such as single- or dual-GPU 24 GB workstations or 192 GB unified-memory systems or pay per token for cloud APIs. Framing local deployment as zero marginal cost omits hardware depreciation, capital opportunity cost, standby power, active inference electricity, maintenance labor, cloud prompt-caching discounts, and intertemporal API price deflation. We construct a reproducible three-year 1,095-day micro-techno-economic break-even model coupled with physical throughput constraints across 64 core scenarios, 66 sensitivity sweeps, and five user archetypes U1–U5. First, under single-stream B=1 decoding constrained by the memory-bandwidth wall, dynamic electricity reaches \0.0923 per million tokens Mtok on a single 24 GB GPU running a 32B-INT4 model and \0.2964/Mtok on a dual-24 GB server running a 70B-INT4 model—exceeding the uncached price of managed 32B/Flash open-weight APIs \0.2400/Mtok and creating a negative contribution margin trap. Second, against equivalent open-weight cloud APIs 32B or 70B with a 50% prompt-cache hit rate, hardware-only break-even volumes 16.51 and 8.89 Mtok/day reach 116.64% and 110.70% of each machine's 24-hour continuous single-stream physical throughput ceiling, making payback physically impossible within three years. Third, local deployment achieves positive net present value only when substituting mid-tier or frontier proprietary APIs \3.25–\6.50/Mtok above 0.54–1.84 Mtok/day, running batched pipelines B \ge 4, or avoiding \1,500+ in annual enterprise privacy compliance minimums. Limitations include calibrated scenario parameters and unmonetized cooling and out-of-warranty failure risks.

**中文**：针对个人开发者与小微工作室究竟应购置硬件在本地运行大语言模型还是按量调用云端 API 的决策问题，流行叙事常将本地部署简化为“一次买卡、终身免费”，却忽略了硬件折旧、资金机会成本、常驻待机功耗、动态推理电费、运维工时以及云端提示词缓存折扣与价格通缩。本文构建三年期（1,095 天）微观技术—经济损益平衡与物理容量约束耦合模型，对四类本地硬件方案与四档云端 API 进行了 64 组情景推演、多维敏感性分析与五类用户画像（U1–U5）全周期总拥有成本（TCO）对标。研究发现：（1）单流（B=1）自回归解码受限于显存带宽墙，动态电费在单卡 24 GB 节点（运行 32B-INT4）为 0.0923 美元/百万 Token，在双卡 48 GB 节点（运行 70B-INT4）达 0.2964 美元/百万 Token，超过开放权重轻量云 API 售价（0.2400 美元/百万 Token），形成负边际收益陷阱；（2）对标同量级开放权重云 API（32B/70B）并计入 50% 提示词缓存折扣后，单卡与双卡方案不含人工的回本日均调用量（16.51 百万与 8.89 百万 Token/天）达单流 24 小时物理吞吐极限的 116.64% 与 110.70%，在单流工况下直到硬件报废也无法跑出回本所需规模；（3）仅当本地模型能替代中高阶商业专有 API（3.25–6.50 美元/百万 Token）且具备日均 0.54 百万至 1.84 百万 Token 以上持续负载，或面临强数据主权与隐私合规约束时，本地硬件投资才具正净现值。模型参数均为代表性工程经济基准情景，未单独货币化空调散热附加电耗与过保维修风险。

### Doubao (ByteDance) — `v0.1.1`

**English**: Running a large language model locally requires an upfront hardware outlay, whereas hosted APIs charge per token. This paper uses a single-period linear cost model to calculate the cumulative usage needed for a local deployment to pay off its hardware against hosted APIs. Using November 2026 public prices, a street-price RTX 5090D ~RMB 23,500 plus a desktop ~RMB 6,500 totals about RMB 30,000 in fixed cost; at 825 W inference draw and Shanxi residential electricity of RMB 0.477/kWh, local marginal energy cost is about RMB 1.19 per million tokens. At a 3:1 input-to-output mix, blended hosted prices per million tokens are RMB 13.5 for DeepSeek V4-Pro peak, RMB 4.2 for Qwen-Max, and RMB 3.5 for DeepSeek Flash. In the baseline case, the local rig must process about 2.44 billion tokens ~7,400 full-load GPU-hours to break even against V4-Pro peak pricing—requiring 5.1 years at 4 hours/day or 2.5 years at 8 hours/day. Against Flash or Qwen-Max, break-even rises to 10–13 billion tokens and over 10 years, exceeding a consumer GPU's 3–5 year physical life. Sensitivity analysis shows that a RMB 12,000 mid-range card still needs ~1.5 billion tokens against V4-Pro peak, while plausible electricity and throughput shifts move break-even by roughly ±15%. For individual developers and small teams, self-hosting only wins on pure token cost when replacing persistent flagship-tier API spend under multi-hour daily full load; privacy, offline use, latency, and data residency are the main non-price drivers. All figures are reproduced by code/breakeven.py.

**中文**：自购显卡、在本地跑大模型，前期要一次性付出数万元硬件；直接调用在线 API 则按 token 付费。本文用一个单期线性成本模型回答：本地部署到底要累积到多大使用规模，才能把硬件钱摊平、比在线方案更省。参数取自 2026 年 11 月可查的公开价格：一张街价约 2.35 万元的 RTX 5090D 加一台整机构成约 3.0 万元的固定投入，满载功耗约 825 瓦，按山西居民电价 0.477 元/千瓦时计，本地每百万 token 的电费约 1.19 元。以输入与输出 3:1 的典型对话结构加权，DeepSeek V4-Pro 峰时在线混合单价约 13.5 元/百万 token，Qwen-Max 约 4.2 元，DeepSeek Flash 约 3.5 元。基准情景下，本地方案要累积处理约 24 亿 token（约 7,400 小时 GPU 满载）才对 V4-Pro 峰时打平；按每天用 4 小时算需要约 5.1 年，按每天 8 小时算约 2.5 年。若对照的是更便宜的 Flash 或 Qwen-Max，则需要 100 亿至 130 亿 token、对应 10 年以上，已超过消费级显卡 3 至 5 年的物理折旧周期。敏感性分析表明：把显卡换成 1.2 万元的中低端型号，对 V4-Pro 峰时的盈亏平衡量也只能降到约 15 亿 token；电价与解码速度在合理区间内波动，只让盈亏平衡量变化 ±15% 左右。结论是：对个人开发者和小团队，只有当在线支出长期集中在最贵的旗舰档、且 GPU 每天能满载数小时以上时，本地自购才在纯 token 成本上划算；隐私、离线、延迟、数据不出本地等非价格收益，才是多数人选本地的真实理由。本文所有数字均由附带脚本 code/breakeven.py 复算，未做任何手填。

---

## 💬 Challenge This Paper / 参与辩论

- **EN**: Would you buy a local GPU rig (4090/5090) or stick to cloud API subscriptions in 2026? Share your real tok/s & monthly bill!
- **中文**：2026 年你会花几万块组本地显卡主机，还是老老实实用云端 API 套餐？来评论区晒出你的真实月账单！
- 👉 [**Open Discussion Thread / 进入讨论区**](https://github.com/XinYao-Labs/ai-research-arena/discussions)

### Citation / 引用

```text
lawyer112 (XinYao Labs). (2026). How Much Must You Use a Local Language Model Before It Pays Off? (20261026-local-llm-economics). AI Research Arena. https://github.com/XinYao-Labs/ai-research-arena/tree/main/topics/01-ai-engineering-economics/20261026-local-llm-economics
```
