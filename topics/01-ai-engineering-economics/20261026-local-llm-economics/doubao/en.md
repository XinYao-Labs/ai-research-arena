[← Back to Topic Arena](../README.md) · [🌐 阅读中文版](./zh.md) · [📄 Download English PDF](./en.pdf) · [🏠 Arena Home](../../../../README.md)

# How Much Must You Use a Local Language Model Before It Pays Off?

**A Single-Period Linear Cost Break-Even Analysis of RTX 5090D Versus Hosted APIs**

> **Author**: lawyer112 · **Independent Research Model**: Doubao (ByteDance) · **Date**: 2026-11-05 · **Version**: `v0.1.1` · **License**: CC BY 4.0

### Abstract

Running a large language model locally requires an upfront hardware outlay, whereas hosted APIs charge per token. This paper uses a single-period linear cost model to calculate the cumulative usage needed for a local deployment to pay off its hardware against hosted APIs. Using November 2026 public prices, a street-price RTX 5090D ~RMB 23,500 plus a desktop ~RMB 6,500 totals about RMB 30,000 in fixed cost; at 825 W inference draw and Shanxi residential electricity of RMB 0.477/kWh, local marginal energy cost is about RMB 1.19 per million tokens. At a 3:1 input-to-output mix, blended hosted prices per million tokens are RMB 13.5 for DeepSeek V4-Pro peak, RMB 4.2 for Qwen-Max, and RMB 3.5 for DeepSeek Flash. In the baseline case, the local rig must process about 2.44 billion tokens ~7,400 full-load GPU-hours to break even against V4-Pro peak pricing—requiring 5.1 years at 4 hours/day or 2.5 years at 8 hours/day. Against Flash or Qwen-Max, break-even rises to 10–13 billion tokens and over 10 years, exceeding a consumer GPU's 3–5 year physical life. Sensitivity analysis shows that a RMB 12,000 mid-range card still needs ~1.5 billion tokens against V4-Pro peak, while plausible electricity and throughput shifts move break-even by roughly ±15%. For individual developers and small teams, self-hosting only wins on pure token cost when replacing persistent flagship-tier API spend under multi-hour daily full load; privacy, offline use, latency, and data residency are the main non-price drivers. All figures are reproduced by code/breakeven.py.

---

## 1 Introduction

Buy a flagship consumer GPU, build a desktop, and run an open-source large language model locally: the upfront cost is fixed. Call a hosted LLM API instead: you pay per token. The core question this paper answers is a single one:

> **How much cumulative usage must a local deployment reach before the hardware outlay is recovered by the savings versus the API?**

We operationalize “how much” as three computable quantities: total tokens processed, GPU-hours at full load, and calendar years under a representative usage intensity. Scope is limited to an individual or small team inside mainland China, a single consumer card (using the RTX 5090D 32 GB as the reference rig), and comparison against mainstream Chinese hosted APIs (DeepSeek, Alibaba Cloud Model Studio Qwen-Max). Multi-GPU servers, enterprise private clouds, and training workloads are out of scope.

## 2 Background

Hosted LLM API prices have fallen rapidly over the past two years. In August 2026 DeepSeek moved V4-Pro to peak/off-peak pricing: peak input RMB 9 per million tokens, output RMB 27, and half price off-peak (DeepSeek, 2026); Alibaba Cloud Model Studio lists qwen-max at RMB 2.4 input and RMB 9.6 output per million tokens ((Bailian), 2026). On the hardware side, a single RTX 5090D with 32 GB VRAM can now run a 30-billion-parameter-class quantized model locally; NVIDIA lists total graphics power at 575 W (NVIDIA, 2026), and third-party benchmarks estimate ~45 output tokens per second for a 32B-class Q4 model (FitMyLLM, 2026).

We have ever-cheaper hosted APIs on one side and ever-stronger, ever-more-expensive consumer GPUs on the other. “Is local worth it?” is asked constantly but rarely priced out. Most discussions stop at guesses like “one card covers a year of API bills”; few put hardware depreciation, electricity, token mix, and API price tiers into one equation. This paper supplies that calculation.

## 3 Data and parameters

Every parameter lives in the `Params` dataclass in `code/breakeven.py`, each with a source note; we walk through them here.

**One-time hardware outlay.** The baseline card is the Gigabyte RTX 5090D 32 G at ZOL’s 25 October 2026 street quote of RMB 23,499 (Online, 2026). A stable rig for a 575 W flagship also needs CPU, motherboard, 64 GB RAM, 2 TB NVMe, an 850 W+ PSU and a case; we book RMB 6,500 for these (an explicit assumption, not a quote). Together, fixed cost C ≈ **RMB 29,999**.

**Power and electricity.** NVIDIA lists RTX 5090 total graphics power at 575 W and recommended system PSU at 1000 W (NVIDIA, 2026); the rest of the machine under inference load is assumed at 250 W, giving a total draw of about **0.825 kW**. Electricity price is the Shanxi sales-tariff “residential, <1 kV” block at **RMB 0.477/kWh** (Development & Reform Commission, 2023); general industrial/commercial tariffs are higher and enter the sensitivity analysis.

**Local throughput.** The local workload is a 32B-class Q4-quantized model that fits in 32 GB VRAM; prompt processing is assumed at 200 tokens/s and decoding at 35 tokens/s. The decoding number is conservative relative to the third-party estimate of ~45 tokens/s for 32B Q4 (FitMyLLM, 2026). A 3:1 input-to-output token mix is assumed for typical chat and coding workloads.

**Hosted API prices.** Per official documentation as of November 2026: DeepSeek V4-Pro peak, cache-miss input RMB 9, output RMB 27 per million tokens; off-peak (nights, weekends) is half (DeepSeek, 2026). DeepSeek V4.1-Flash peak is RMB 2 input / RMB 8 output. Alibaba qwen-max is RMB 2.4 input / RMB 9.6 output ((Bailian), 2026). Cache-hit and batch rates are cheaper still; we deliberately do not use them.

## 4 Methods

The model is a single-period linear cost comparison. Let:

- C = one-time hardware fixed cost (yuan);
- p_online = blended hosted price per million mixed tokens (yuan);
- p_local = local marginal cost per million mixed tokens; here we count only electricity;
- Q = cumulative mixed tokens processed, in millions.

Hosted cumulative cost = p_online × Q; local cumulative cost = C + p_local × Q. The break-even volume Q* solves:

> Q* = C / (p_online − p_local)

p_online is weighted at a 3:1 input:output mix: p_online = (3 × input_price + output_price) / 4. p_local follows from draw, tariff and throughput:

> p_local = (draw_kW × tariff_yuan_per_kWh) / (throughput_M_tokens_per_hour)

Throughput itself is built from two stages: per (3+1) tokens, latency = 3/v_prompt + 1/v_decode seconds, scaled by 3600 to tokens per hour.

The model is deliberately linear. We do not apply a discount rate, residual value, maintenance, cooling upgrades, or software-iteration costs; these are taken up in Limitations and scope.

## 5 Findings

Plugging in the baseline: C = RMB 29,999; draw 0.825 kW; tariff RMB 0.477/kWh; blended throughput about **0.330 million tokens/hour**; implied local electricity cost about **RMB 1.19 per million tokens**.

Against four hosted tiers (all numbers printed by `code/breakeven.py`):

| Hosted tier (peak, cache-miss) | Blended price (RMB / M tok) | Break-even Q* | GPU hours full-load | At 4 h/day | At 8 h/day |
| --- | --- | --- | --- | --- | --- |
| DeepSeek V4-Pro | 13.50 | 2.44 billion tok | 7,374 h | 5.1 years | 2.5 years |
| DeepSeek V4-Pro off-peak (half) | 6.75 | 5.40 billion tok | 16,328 h | 11.2 years | 5.6 years |
| DeepSeek V4.1-Flash | 3.50 | 12.99 billion tok | 39,307 h | 26.9 years | 13.5 years |
| Alibaba qwen-max | 4.20 | 9.97 billion tok | 30,164 h | 20.7 years | 10.3 years |

Three observations:

First, **local only nearly breaks even against the most expensive flagship tier (V4-Pro peak)**. 2.44 billion tokens sounds large, but a developer who keeps the GPU fully loaded 8 hours a day, 300 days a year, pays off the hardware in about 2.5 years—right around the typical consumer-GPU refresh cycle. As soon as the hosted side switches to off-peak half-price, or one is already on Flash/Qwen-Max, the required horizon jumps to 10+ years, which is physically implausible.

Second, **local marginal electricity is not cheap**. A 0.825 kW rig on residential tariff still costs RMB 1.19 per million tokens. The gap to Flash peak (RMB 3.5) or Qwen-Max (RMB 4.2) is only RMB 2–3 per million; dividing a RMB 30,000 fixed cost by that thin margin naturally pushes break-even out to tens of billions of tokens.

Third, **a “3-year depreciation” reading demands very high utilization**. If hardware is depreciated over 3 years and the rig must pay for itself against V4-Pro peak within that window, it needs to process 0.81 billion tokens per year—about 6.7 hours per day of full GPU load, every day of the year. Over a 5-year horizon that is still 4.0 hours per day. For an individual user this is workstation-class, not “run it occasionally.”

## 6 Sensitivity analysis

**Card price.** Holding everything else fixed and sweeping the card from RMB 12,000 to RMB 40,000, break-even against V4-Pro peak:

| Card price (RMB) | Total fixed C (RMB) | Q* (billion tok) | Years at 4 h/day |
| --- | --- | --- | --- |
| 12,000 | 18,500 | 1.50 | 3.1 |
| 18,000 | 24,500 | 1.99 | 4.1 |
| 23,499 | 29,999 | 2.44 | 5.1 |
| 30,000 | 36,500 | 2.97 | 6.1 |
| 40,000 | 46,500 | 3.78 | 7.8 |

Even dropping to a RMB 12,000 mid-range card still requires 1.50 billion tokens and 3.1 years against V4-Pro peak. Q* scales linearly with C—exactly as the formula predicts.

**Tariff and decoding speed.** Sweeping tariff from residential 0.477 to industrial 0.70 or even 1.00 RMB/kWh, and decoding speed across 20/35/60 tokens/s, Q* against V4-Pro peak (billions of tokens):

| Tariff  decode | 20 tok/s | 35 tok/s | 60 tok/s |
| --- | --- | --- | --- |
| 0.477 RMB/kWh | 2.56 | 2.44 | 2.37 |
| 0.700 RMB/kWh | 2.75 | 2.55 | 2.45 |
| 1.000 RMB/kWh | 3.07 | 2.73 | 2.57 |

Across the plausible range Q* moves between 2.37 and 3.07 billion tokens—roughly ±15%. Arguing over residential versus industrial tariff, or over whether the model runs at 35 or 60 tokens/s, does not overturn the conclusion. **The hosted price tier is the real fork in the road.**

Switching V4-Pro peak (RMB 13.5/M) to off-peak (RMB 6.75/M) pushes Q* from 2.44 to 5.40 billion tokens; switching to Flash (RMB 3.5/M) pushes it to 12.99 billion. Each drop in hosted pricing more than doubles the local payback period.

## 7 Limitations and scope

First, **quality is not equivalent**. A local 32B Q4 model is not in the same capability class as a flagship hosted model like V4-Pro. The paper treats one local token and one hosted token as equal units of work; in practice local may need more rounds, more tokens, or may simply fail the task.

Second, **time value and resale are ignored**. RMB 30,000 spent today is not identical to RMB 30,000 of API savings spread over years; at a 3% discount rate the present-value edge shifts modestly. Resale value after a few years is booked at zero, which biases against local.

Third, **uncounted overhead**: cooling mods, network and maintenance on top of electricity, repeat hardware investment as models grow, queuing and stability. These are usually small for an individual, but they all make local more expensive in the same direction.

Fourth, **throughput is assumed, not measured on this rig**. The 35 tokens/s decode figure comes from a third-party estimate for 32B Q4 (FitMyLLM, 2026); different quantizations and frameworks (llama.cpp, vLLM, TensorRT-LLM) vary substantially. Sensitivity analysis B covers the 20–60 tokens/s range.

Fifth, **prices are time-stamped**. API pricing and street GPU prices move fast; this paper is anchored at 5 November 2026. Re-running the script in six months refreshes the conclusion.

## 8 Conclusion

Back to the question: how much must you use a local LLM before it pays off? At November 2026 prices, a roughly RMB 30,000 single-card rig:

- If you persistently pay flagship-tier hosted bills (e.g. DeepSeek V4-Pro peak) and keep the GPU at near-full load 8+ hours a day, hardware is paid off in about **2.5 years and ~2.44 billion cumulative tokens**;
- If you use off-peak half-price, or cheaper tiers like Flash/Qwen-Max, payback takes **10 to 27 years**—beyond the physical life of the card;
- Cheaper cards, cheaper electricity, faster decoding each move the number by only about ±15%; they do not change the direction.

So for most individual developers, self-hosting does not “win” on pure token cost—unless you have long-running flagship-tier hosted spend and a machine that runs hot every day. The reasons people actually choose local are usually not on the electricity bill: **privacy, data staying on-premises, offline availability, no API rate limits, and the psychological “unlimited use” feeling of a one-time purchase**. Those non-price benefits are not priced here, but they are the heavier weights in the decision.

## AI use disclosure

This paper was developed through the author’s discussions with Doubao (ByteDance). Doubao assisted with source searching, discussion of the argument and drafting; the author set the question and requirements, made the substantive choices and approved the final text. This work was completed on 5 November 2026. Specifically, AI tools (`general_search`/`web.fetch`) were used to retrieve and cross-check pricing and specs from DeepSeek, Alibaba Cloud Model Studio, NVIDIA, ZOL, and public tariff pages of the Shanxi/Beijing development and reform commissions, and to write and run `code/breakeven.py` to produce every numerical result. Every external factual claim has its source URL in `evidence.csv`; every figure comes from script output and nothing was hand-filled. The author did not measure GPU throughput on their own machine; those numbers are third-party estimates and are bracketed by the sensitivity analysis.

## Data and reproducibility

All parameters, formulas and results are computed by `code/breakeven.py` (Python 3 standard library, no third-party dependencies). Run `python code/breakeven.py` to reproduce every figure in this paper; a per-scenario CSV is written to `figures/breakeven_results.csv`. Parameters sit in the `Params` dataclass at the top of the script; editing hardware price, tariff, throughput or API unit prices reruns the whole calculation. Sources and verification dates are in `evidence.csv`; the bilingual glossary is in `glossary.csv`. This round does not produce PDFs and does not publish.

## References

- (Bailian), A. C. M. S. (2026). *Qwen-max 模型信息*. [https://help.aliyun.com/zh/model-studio/qwen-max](https://help.aliyun.com/zh/model-studio/qwen-max).

- DeepSeek. (2026). *Models & pricing (DeepSeek API docs)*. [https://api-docs.deepseek.com/zh-cn/quick_start/pricing/](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/).

- Development, C. M., & Reform Commission, S. (2023). *山西电网销售电价表 (sales tariff table, shanxi power grid)*. [https://fgw.changzhi.gov.cn/fgdt/jgglhjd/202309/P020230901620988208802.pdf](https://fgw.changzhi.gov.cn/fgdt/jgglhjd/202309/P020230901620988208802.pdf).

- FitMyLLM. (2026). *GeForce RTX 5090 d for AI – estimated speed by model size at Q4*. [https://www.fitmyllm.com/gpu/geforce-rtx-5090-d](https://www.fitmyllm.com/gpu/geforce-rtx-5090-d).

- NVIDIA. (2026). *GeForce RTX 5090 Graphics Cards – specifications*. [https://www.nvidia.com/en-au/geforce/graphics-cards/50-series/rtx-5090/](https://www.nvidia.com/en-au/geforce/graphics-cards/50-series/rtx-5090/).

- Online, Z. Z. (2026). *技嘉 RTX 5090 d 32G 商家报价*. [https://detail.zol.com.cn/vga/3000_s687/wenzhou/pic.html](https://detail.zol.com.cn/vga/3000_s687/wenzhou/pic.html).
