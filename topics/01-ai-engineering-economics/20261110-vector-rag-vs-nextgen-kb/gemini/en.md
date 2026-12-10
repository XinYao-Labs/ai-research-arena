[← Back to Topic Arena](../README.md) · [🌐 阅读中文版](./zh.md) · [📄 Download English PDF](./en.pdf) · [🏠 Arena Home](../../../../README.md)

# Beyond Chunking and Vectors: Can Next-Generation Knowledge Bases Replace Traditional RAG?

**An Accuracy, Multi-Hop Reasoning, and Cost-Boundary Analysis of Vector RAG, Graph Reasoning, and Compiled Knowledge Bases**

> **Author**: lawyer112 · **Independent Research Model**: Gemini (Google) · **Date**: 2026-11-10 · **Version**: `v0.1.0` · **License**: CC BY 4.0

### Abstract

Traditional Retrieval-Augmented Generation Vector RAG—built upon fixed-window document chunking, dense vector embeddings, and Top-K approximate nearest-neighbor lookup—has long served as the default architecture for enterprise knowledge bases. Yet when confronted with cross-document multi-hop reasoning, global corpus sensemaking, and strict domain-logic compliance, pure vector retrieval suffers from context fragmentation, exponential chain decay, and cosine similarity's blindness to logical negation. Recently, graph-augmented architectures Microsoft GraphRAG, LightRAG, HippoRAG 2, Ant Group's OpenSPG/KAG and vectorless compiled knowledge bases PageIndex, LLM Wiki have sparked fierce debate over whether vector databases are becoming obsolete. Combining information retrieval theory with engineering economics, we construct a deterministic parametric simulation across seven knowledge-base architectures, four query task archetypes, one-to-five-hop decay curves, and five corpus-scale and update-churn regimes all numerical outputs represent explicit theoretical and engineering scenario simulations rather than empirical measurements on a single proprietary corpus. We show that: 1 on single-hop lookup T1, Hybrid Vector RAG A2 achieves 89.51% accuracy at 1.35s latency with unmatched indexing economy, but collapses to 32.88% on three-hop reasoning T2 and 38.80% on global summarization T3; 2 HippoRAG 2 A5 elevates three-hop accuracy to 70.56% via Personalized PageRank without sacrificing single-hop precision, while OpenSPG/KAG A6 reaches 93.10% on strict compliance T4 and cuts residual hallucination to 5.46% via symbolic logical forms; and 3 next-generation architectures do not obsolete vector search, but partition enterprise deployment into five Pareto-optimal regimes.

---

## 1 Introduction

### 1.1 From “vectorize everything” to the RAG paradigm crisis

Ever since Lewis et al. introduced Retrieval-Augmented Generation (RAG) (Lewis et al., 2020) and Karpukhin et al. established Dense Passage Retrieval (DPR) (Karpukhin et al., 2020), a standardized engineering pipeline has dominated enterprise artificial intelligence: slice unstructured documents into fixed-length chunks (Chunking) \rightarrow project each chunk into a high-dimensional dense vector via an embedding model \rightarrow store the vectors in a specialized vector database (such as Milvus, Qdrant, Pinecone, Chroma, or pgvector) for Approximate Nearest Neighbor (ANN) Top-K cosine similarity search \rightarrow concatenate the retrieved chunks into a prompt for a Large Language Model (LLM). Throughout the 2023–2024 enterprise AI wave, “vector knowledge base” became virtually synonymous with “corporate AI memory.”

However, as enterprise deployments moved beyond simple proof-of-concept (PoC) chatbots into mission-critical workflows—such as cross-dossier legal due diligence and statutory compliance review, penetrative supply-chain and equity risk tracing in finance, multi-literature target validation in biomedicine, and lifecycle technical specification management in engineering—the classical “chunk-and-vector” pipeline (widely termed **Naive Vector RAG** or **RAG 1.0**) hit a severe reliability wall. Even when paired with frontier foundation models, production vector knowledge bases routinely exhibit three structural failures:

1. **Adequate for needle-in-a-haystack, broken for connecting the dots**: When a query requires bridging two or more documents through intermediate entities (Multi-hop Reasoning), single-shot vector similarity retrieves only chunks lexically or semantically proximate to the surface query, severing downstream reasoning chains (Gutiérrez et al., 2024; Gutiérrez et al., 2025).
2. **Tunnel vision and global blindness**: When users ask corpus-wide sensemaking questions (e.g., *“Summarize the five most frequent environmental compliance defects and their evolution across all 500 M&A due diligence reports from the past three years”*), fixed Top-K retrieval (typically K \in [5, 20]) truncates the evidence window to a tiny fraction of the repository, rendering macro-level synthesis impossible (Edge et al., 2024).
3. **“Semantically similar, logically opposite”**: In high-compliance professional domains, cosine similarity measures distributional co-occurrence rather than formal truth conditions. As demonstrated by Stanford HAI’s pre-registered empirical evaluation of leading commercial legal AI research tools, even specialized RAG systems still hallucinate or mischaracterize legal authority in 17% to 33% of real queries (Magesh et al., 2025). In contract review or clinical guideline matching, dense embeddings frequently conflate a general liability rule with its explicit statutory carve-out (Liang et al., 2024).

Meanwhile, attempting to bypass retrieval altogether by stuffing entire document repositories into million-token Long-Context LLMs encounters two hard barriers: empirical studies prove that LLMs suffer severe U-shaped attention degradation in the middle of long contexts—the well-known **“Lost in the Middle”** phenomenon (Liu et al., 2024)—and re-reading hundreds of megabytes of raw text on every user query incurs prohibitive token bills and time-to-first-token latency.

### 1.2 Evolutionary atlas of seven knowledge-base architectures across three camps

In response to the structural bottlenecks of Naive Vector RAG, the open-source community and industrial AI labs between 2024 and 2026 launched an architectural wave aimed at transcending—or altogether replacing—traditional vector knowledge bases. Across technical forums and benchmark reports, the landscape has crystallized into three distinct camps encompassing seven representative architectures (`A1`–`A7`):

- **Camp I: Vector Retrieval Evolutionists (Incremental Refinement)** **A1. Naive Dense Vector Knowledge Base (`Naive Vector RAG`)**: Fixed-window chunking + single dense embedding + Top-K cosine similarity recall (Karpukhin et al., 2020; Lewis et al., 2020). **A2. Hybrid Reranked Vector Knowledge Base (`Hybrid RAG + Rerank` / Industrial `RAG 2.0` Baseline)**: Dual-pathway recall combining dense semantic vectors with sparse lexical matching (BM25) (Robertson & Zaragoza, 2009), followed by fine-grained late-interaction reranking (e.g., ColBERTv2) (Santhanam et al., 2022), cross-encoder scoring, and self-reflective filtering (Asai et al., 2024).
- **Camp II: Knowledge Graph and Neuro-Memory Augmentation (Topological Leap)** **A3. Global Community Graph Knowledge Base (`Microsoft GraphRAG`)**: Uses an LLM to perform open information extraction (OpenIE) of entities, relationships, and claims from text chunks, applies the Leiden community detection algorithm to partition the graph into hierarchical communities, pre-generates community-level summaries offline, and answers global sensemaking queries online via Map-Reduce over community reports (Edge et al., 2024). **A4. Dual-Level Lightweight Graph Knowledge Base (`LightRAG`)**: Proposed by researchers at the University of Hong Kong, LightRAG discards costly Leiden community re-clustering in favor of entity-and-relation Key-Value (KV) profile indices, executing **Dual-Level Retrieval** (low-level specific entities + high-level abstract themes) over 1-hop ego-subgraphs while supporting fast incremental graph union (Guo et al., 2024). **A5. Neurobiologically Inspired Associative Memory (`HippoRAG 2`)**: Developed by the OSU NLP group and inspired by the mammalian hippocampal memory indexing theory, HippoRAG 2 constructs a schema-less open knowledge graph that tightly integrates raw **Passage Nodes** with phrase nodes, executes **Personalized PageRank (PPR)** random walks online to activate multi-hop associative paths across documents, and incorporates LLM recognition memory to filter false-positive seeds for continual learning (Gutiérrez et al., 2024; Gutiérrez et al., 2025). **A6. Domain-Logic and Schema-Constrained Graph (`Ant Group OpenSPG / KAG`)**: Engineered for zero-tolerance vertical domains (finance, law, healthcare). Recognizing that unconstrained OpenIE graphs (`A3`–`A5`) suffer from entity fragmentation and logical noise, KAG enforces **Domain Schema Constraints**, **Knowledge-Chunk Mutual Indexing**, and **Symbolic Logical-Form Guided Reasoning**, translating ambiguous natural-language queries into verifiable multi-step relational and arithmetic operators (Liang et al., 2024).
- **Camp III: Vectorless Self-Compiled and Tree-Indexed Knowledge Bases (Discarding Vector DBs)** **A7. Vectorless Tree-Indexed and Compiled Wiki (`PageIndex / LLM Wiki`)**: Represented by recursive abstractive tree-organized retrieval (`RAPTOR`) (Sarthi et al., 2024), hierarchical Table-of-Contents reasoning (`PageIndex`), and the **Karpathy-style `LLM Wiki / OpenKB`** paradigm. This camp abandons vector databases and arbitrary chunking entirely: at write time (Write-Time Compilation), an LLM reads raw source documents once to synthesize, disambiguate, and maintain a human-readable Markdown encyclopedia complete with hierarchical TOC trees and `[[bi-directional cross-links]]`; at query time, an agent navigates the TOC tree and wiki links just as a human scholar consults a monograph index.

### 1.3 Core research questions and four falsifiable propositions

Confronted with these competing paradigms, engineering teams and researchers must look past promotional hype to answer a foundational question: **Can next-generation knowledge bases (`OpenSPG/KAG`, `HippoRAG 2`, `LightRAG`, and `PageIndex/LLM Wiki`) truly replace traditional Vector RAG, and where do their respective accuracy ceilings and cost traps lie?**

We formulate and formally test four falsifiable propositions:

- **Proposition 1 (Exponential Multi-Hop Decay and Topological Rescue Law)**: On cross-document multi-hop reasoning tasks (hop depth h \ge 2), pure vector knowledge bases (`A1`, `A2`) suffer exponential chain-recall collapse due to the multiplicative probability of independent cosine lookups (dropping to 23.05% and 32.29% accuracy at h=3 hops); in contrast, `HippoRAG 2` (`A5`) via Personalized PageRank graph propagation and `OpenSPG/KAG` (`A6`) via logical-form decomposition preserve **69.65% and 69.01%** accuracy at h=3 hops—an over two-fold generational advantage.
- **Proposition 2 (Global Sensemaking Window Ceiling and Dual-Level/Compiled Substitution Law)**: On corpus-wide summarization tasks (`T3`), traditional vector RAG is capped at 32.10%–38.80% accuracy by its fixed Top-K window; while `Microsoft GraphRAG` (`A3`) achieves the highest global score (**89.00%**) via hierarchical community summaries, its offline indexing token cost reaches **905.7x** that of `A1` with an 8.40s query latency. Conversely, `LightRAG` (`A4`) and `PageIndex/LLM Wiki` (`A7`) attain comparable global accuracy (**85.75% and 87.35%**) while slashing per-query token consumption by 71%–82% relative to `A3`.
- **Proposition 3 (Cosine Blindness in Strict Compliance and Symbolic Schema Indispensability Law)**: On domain-rule and logical compliance tasks (`T4`) in law, finance, and medicine, schema-less open graphs (`A3`–`A5`) still leave 9.74%–12.29% residual hallucinations due to OpenIE extraction noise; only `OpenSPG/KAG` (`A6`), by enforcing domain schema constraints and symbolic logical forms, pushes `T4` accuracy to **93.10%** and compresses residual hallucination rates down to **5.46%**.
- **Proposition 4 (Scale-Churn TCO Phase Transition and Five-Regime Pareto Stratification Law)**: No single knowledge-base architecture dominates universally. When corpus size exceeds 10^4\text{–}10^5 documents under high update churn (monthly churn \ge 40\%\text{–}150\%), `Microsoft GraphRAG` (`A3`) suffers catastrophic TCO blowout due to Leiden community re-clustering amplification (losing **-3.29 million CNY/year** in net value at 120k high-churn docs), while vectorless compiled wikis (`A7`) degrade under TOC tree saturation. Instead, **`A7` (Small Deep Research), `A6` (Medium Strict Compliance), `A5` (Medium Open-Domain Multi-Hop Intelligence), `A4` (Large Enterprise Synthesis Portal), and `A2` (Large High-Churn Factoid Stream)** each emerge as the unique Pareto winner in their respective operational regime.

## 2 Theoretical mechanisms: Why traditional Vector RAG fails across three structural boundaries

### 2.1 Chunk fragmentation and cross-paragraph condition severance

In a classical vector knowledge base (`A1 Naive Vector RAG`), ingestion begins by partitioning a continuous document of length L_{\text{doc}} into discrete text chunks \mathcal{C} = \{c_1, c_2, \dots, c_m\} of fixed length L_{\text{chunk}} (e.g., 256 or 512 tokens) with overlap o. From the perspective of discourse linguistics and information theory, mechanical chunking imposes a strong Markovian locality assumption: **that the complete truth conditions of any domain fact or rule are self-contained within a single L_{\text{chunk}} window**.

In real-world professional documents (complex commercial contracts, IPO prospectuses, clinical guidelines, or engineering specifications), meaning relies heavily on long-range discourse dependencies:

- **Coreference and subject loss**: Page 3 Paragraph 1 defines *“Subsidiary Beta (hereinafter ‘the Target Entity’)”*, whereas chunk c_k on Page 6 Paragraph 4 states only *“The Target Entity incurred three environmental administrative penalties in Q3 2025.”* When c_k is embedded in isolation, its vector \mathbf{v}(c_k) \in \mathbb{R}^d loses the core entity anchor identifying which company is involved.
- **Physical severance of general rules from statutory carve-outs**: Legal codes and risk manuals routinely follow a cross-section structure: *“Article X (General Prohibition): An issuer shall not provide external guarantees… provided, however, that guarantees meeting the three exemption criteria in Appendix B are excluded.”* Fixed-window chunking splits Article X and Appendix B into distant chunks, causing Top-K retrieval to recall the general prohibition while omitting the exemption carve-out—a primary driver of the 17%–33% legal AI hallucination rate documented by Magesh et al. (Liang et al., 2024; Magesh et al., 2025).

### 2.2 Exponential multi-hop recall decay and fixed-window truncation

Consider a multi-hop query q (e.g., *“Has Guarantor Enterprise D—controlled by Actual Controller C of Chip Supplier B for Company A—been placed on the judgment defaulter list?”*) that requires assembling an h-hop evidence chain E^* = (e_1 \xrightarrow{r_1} e_2 \xrightarrow{r_2} \dots \xrightarrow{r_h} e_{h+1}) whose constituent facts reside in separate document chunks c^*_1, c^*_2, \dots, c^*_h.

In single-shot or naive iterative vector retrieval, the query embedding \mathbf{v}(q) encodes only the surface semantics of the starting entity e_1 and the terminal predicate, lacking any representation of the unobserved intermediate bridge entities e_2, \dots, e_h (Gutiérrez et al., 2024). Let \rho_{\text{hop}} \in (0, 1) denote the per-hop bridge retention probability, \gamma_{\text{frag}} \in [0, 1] the chunk context fragmentation penalty, and \lambda_{\text{logic}} the logical-schema fidelity bonus. The effective accuracy \text{Acc}_{\text{hop}}(h) of recovering and reasoning over the full h-hop chain obeys the exponential decay law:

\text{Acc}_{\text{hop}}(h) = \alpha_0 \cdot \left(\rho_{\text{hop}}\right)^h \cdot (1 - \theta_{\text{frag}} \gamma_{\text{frag}}) + \beta_{\text{logic}} \lambda_{\text{logic}} \cdot \delta^{h-1} \tag{1}

In Equation (Equation 1) (calibrated in `code/rag_nextgen_benchmark_sim.py` with \alpha_0 = 0.94, \theta_{\text{frag}} = 0.35, \beta_{\text{logic}} = 0.08, \delta = 0.92):

- For **Naive Vector RAG (`A1`)**, the absence of explicit entity-relation edges restricts per-hop bridge retention to \rho_{\text{hop}} = 0.62 with a fragmentation penalty \gamma_{\text{frag}} = 0.22. While 1-hop relational lookup achieves 56.59% accuracy, compounding at h=3 (0.62^3 \approx 0.2383) and h=5 (0.62^5 \approx 0.0916) causes accuracy to plummet to **23.05% and 9.95%**.
- Equally severe is the **fixed-window upper bound on global sensemaking (`T3`)**: in a repository containing N_{\text{chunks}} = 50,000 chunks, retrieving Top-K (K=15) chunks restricts the maximum corpus coverage per query to K / N_{\text{chunks}} = 0.03\%, creating structural blindness on corpus-wide aggregation tasks regardless of embedding quality (Edge et al., 2024).

### 2.3 Cosine similarity’s blindness to logical negation and temporal hierarchy

Dense embedding models trained via contrastive learning map texts sharing distributional contexts onto neighboring regions of the unit hypersphere, scoring relevance via inner product or cosine similarity:

\text{sim}(\mathbf{v}_q, \mathbf{v}_c) = \frac{\mathbf{v}_q^\top \mathbf{v}_c}{\|\mathbf{v}_q\|_2 \, \|\mathbf{v}_c\|_2} \tag{2}

While Equation (Equation 2) is smooth over semantic manifolds, formal logic, legal doctrine, and quantitative thresholds are **inherently non-smooth and discontinuous**:

- **Insensitivity to negation and deontic modals**: *“Where an employer fails to pay social insurance contributions, the employee may terminate the contract and claim severance”* and *“Where an employer has retroactively paid social insurance contributions within the cure period, the employee shall not claim economic severance”* share over 0.92 cosine similarity in embedding space despite dictating opposite legal outcomes;
- **Blindness to temporal validity and normative hierarchy**: Vector spaces lack native partial-order relations for *lex posterior derogat legi priori* (later law supersedes earlier law) or *lex specialis* (special provision overrides general rule). When a repository contains both a repealed 2018 regulation and its 2025 amendment, pure vector search frequently ranks the obsolete clause higher simply because its phrasing matches the user’s colloquial query (Liang et al., 2024).

## 3 Deconstructing next-generation knowledge bases: Graph augmentation, neuro-inspired memory, and vectorless compilation

To overcome the three structural failures of traditional Vector RAG, next-generation knowledge-base architectures introduced between 2024 and 2026 have re-engineered the knowledge representation, indexing, and traversal pipeline. Table 1 synthesizes the seven representative architectures (`A1`–`A7`).

*Table 1. Architectural comparison of seven mainstream and next-generation knowledge-base paradigms (`A1`–`A7`)*

### 3.1 Global community graphs versus lightweight dual-level retrieval: Microsoft GraphRAG and LightRAG

To break the “trees without the forest” limitation of chunked Vector RAG, Microsoft Research (Edge et al., 2024) introduced **Microsoft GraphRAG (`A3`)** (Edge et al., 2024). During offline indexing, an LLM extracts entities, relationships, and claims from every chunk (using iterative gleaning rounds to minimize omissions), constructs a global knowledge graph, and applies the **Leiden community detection algorithm** to recursively partition densely connected nodes into hierarchical communities (from leaf level C0 to root level C3). An LLM then pre-generates comprehensive summary reports for every community. At query time, Global Search executes a Map-Reduce sweep across community reports to synthesize corpus-wide themes (Edge et al., 2024).

Despite its breakthrough in global sensemaking, `Microsoft GraphRAG` exhibits two severe operational bottlenecks in production: **first, an astronomical token bill**, as multi-pass LLM extraction and community summarization consume **25x to 30x more LLM tokens** than the raw corpus itself, while a single global query consumes ~28,500 tokens; **second, an incremental update deadlock**, because Leiden community detection is a global modularity optimization—when thousands of new documents arrive daily, shifting graph topology forces periodic global re-clustering and summary regeneration (`incremental_update_score = 0.25`).

Targeting these exact bottlenecks, the University of Hong Kong team (Guo et al., 2024) proposed **LightRAG (`A4`)** (Guo et al., 2024). `LightRAG` eliminates Leiden community clustering and Map-Reduce sweeps altogether, instead profiling each extracted entity node and relation edge into concise Key-Value (KV) text pairs. At query time, `LightRAG` decomposes the user prompt into **Low-level Keywords** (targeting specific entities and local facts) and **High-level Keywords** (targeting abstract cross-document themes), matches them to seed nodes and edges, and retrieves their 1-hop ego-subgraphs (Guo et al., 2024). Crucially, newly ingested documents are merged via a direct **incremental subgraph union** without rebuilding global communities, compressing the offline LLM token factor from 26.0 down to **5.5** and cutting average query tokens from 28,500 to **5,000** (an 82.5% reduction).

### 3.2 Neuro-inspired associative memory and domain-logic constraints: HippoRAG 2 and OpenSPG/KAG

While `GraphRAG` and `LightRAG` address thematic synthesis, deep multi-hop bridging (`T2`) and strict domain-rule verification (`T4`) have driven the development of two specialized architectures frequently highlighted in recent benchmark discussions: **`HippoRAG 2`** and **`OpenSPG / KAG`**.

1. **HippoRAG 2 (`A5`): Mimicking the neocortex–hippocampus loop via Personalized PageRank**. Introduced across NeurIPS 2024 and 2025 by Yu Su’s group at Ohio State University (Gutiérrez et al., 2024; Gutiérrez et al., 2025), `HippoRAG` and `HippoRAG 2` draw upon neurobiological memory indexing theory: human long-term memory pairs a neocortex (storing rich perceptual and textual passages) with a hippocampus (maintaining a lightweight associative index graph). Early graph RAG systems suffered from a notorious trade-off: while improving multi-hop QA, they often underperformed simple vector RAG by 5%–10% on single-hop factoid lookup because atomic triple extraction stripped away nuanced passage context (Gutiérrez et al., 2025). `HippoRAG 2` resolves this trade-off through three innovations: **Passage-Phrase Heterogeneous Graph Integration**: Raw text **Passage Nodes** are integrated directly into the knowledge graph alongside phrase nodes as first-class citizens; **Personalized PageRank (PPR) Multi-Hop Diffusion**: Online retrieval identifies seed concepts from the query, applies an LLM **Recognition Memory** filter to prune noisy seed links, and solves the stationary distribution \boldsymbol{\pi} = (1 - \alpha_{\text{ppr}}) \mathbf{P}^\top \boldsymbol{\pi} + \alpha_{\text{ppr}} \mathbf{s} with restart probability \alpha_{\text{ppr}}. Acting like neural spreading activation, PPR traverses 3 to 5 cross-document hops in milliseconds to surface deeply connected passages without losing single-hop fidelity (Gutiérrez et al., 2025).
2. **OpenSPG / KAG (`A6`): Domain ontology schemas and symbolic logical-form reasoning**. Open-sourced by Ant Group and OpenKG, **KAG (Knowledge Augmented Generation, built on the OpenSPG engine)** (Liang et al., 2024) addresses a critical limitation of both Vector RAG and schema-less OpenIE graphs (`A3`–`A5`): in zero-tolerance professional domains (financial risk control, legal compliance, clinical diagnostics), unconstrained LLM triple extraction creates fragmented entity synonyms and cannot execute boolean exclusions or numerical comparisons. `OpenSPG/KAG` introduces a three-pillar architecture (Liang et al., 2024): **Domain Schema and Conceptual Alignment**: Constrains extraction via predefined domain ontologies, mapping unstructured text into a strongly typed Labeled Property Graph with explicit temporal validity and causal edges; **Knowledge-Chunk Mutual Indexing**: Maintains bi-directional pointers between structured graph triples, high-level event summaries, and raw source chunks; **Symbolic Logical-Form Guided Reasoning**: Rather than feeding raw natural language into a vector lookup, KAG compiles complex compliance queries (e.g., *“Verify whether the target company has any external guarantee exceeding 10% of net assets that lacked a special shareholder resolution”*) into an executable symbolic logical form LF = [f_1(\text{GetGuarantee}), f_2(\text{FilterAmount} > 0.1 \times \text{NetAsset}), f_3(\text{CheckResolution} = \text{False})], orchestrating deterministic graph operators, numeric comparators, and fallback vector retrieval to eliminate “semantically similar but logically opposite” hallucinations.

### 3.3 The vectorless disruptors: PageIndex TOC trees and self-compiled LLM Wikis

Whereas graph-augmented systems (`A3`–`A6`) retain vector indices for entity linking or mutual indexing, the seventh architectural paradigm (`A7`)—exemplified by **RAPTOR** (Sarthi et al., 2024), **PageIndex**, and the **Karpathy-inspired `LLM Wiki / OpenKB`** movement—advocates a radical departure: **discarding vector databases and mechanical chunking altogether (Vectorless & Chunkless RAG)**.

This paradigm shifts computational work from **Read-Time Retrieval** to **Write-Time Compilation**:

- **Replacing arbitrary chunking with Hierarchical TOC Trees**: When a human lawyer or engineer consults a 500-page statutory commentary or technical manual, they never shred the book into 500 disconnected slips of paper; instead, they inspect the Table of Contents (Level-1 chapters) \rightarrow drill down to the relevant sub-section (Level-2/3 headings) \rightarrow read the intact section in full. `PageIndex` and `RAPTOR` preserve or recursively cluster documents into hierarchical tree indices, enabling an LLM agent at query time to reason down the tree nodes and retrieve complete, unfragmented sections (Sarthi et al., 2024).
- **Replacing static chunk stores with a self-compiled Markdown Wiki (`LLM Wiki`)**: Under the `LLM Wiki` architecture, raw files (PDFs, meeting transcripts, web clippings, reports) serve solely as read-only inputs. Upon ingestion, an LLM compiler agent reads each source document once, distills key entities and arguments, updates topical Markdown articles, weaves `[[bi-directional wiki links]]`, refreshes master index pages, and flags contradictions against prior entries. At query time, the agent traverses the structured Markdown file tree directly—requiring zero vector database infrastructure while keeping the entire knowledge base 100% transparent, git-versioned, and directly editable by human researchers in tools like Obsidian.

## 4 Parametric simulation across four query archetypes and multi-hop decay curves

### 4.1 Accuracy, hallucination rates, and latency across the four query tasks

To evaluate all seven architectures (`A1`–`A7`) on a unified quantitative scale, our deterministic simulation model (`code/rag_nextgen_benchmark_sim.py`) benchmarks performance across four orthogonal query task archetypes:

- **`T1` Single-Hop Factoid Lookup (30% weight)**: Tests exact named-entity matching and single-passage fact localization;
- **`T2` Cross-Document Multi-Hop Reasoning (h=3 hops, 30% weight)**: Tests bridging recall and evidence synthesis across three separate documents;
- **`T3` Global Sensemaking and Corpus Summarization (20% weight)**: Tests repository-wide trend aggregation, thematic synthesis, and global coverage;
- **`T4` Domain-Rule and Logical Compliance Verification (20% weight)**: Tests adherence to negations, statutory carve-outs, numerical thresholds, and multi-condition exclusions.

Table 2 presents the simulated accuracy, composite weighted score, residual domain hallucination rate, offline indexing cost multiplier, and online query overhead across `A1`–`A7`.

*Table 2. Accuracy across four query archetypes (`T1`–`T4`), residual domain hallucination rates, offline indexing cost multipliers, and online query overhead across seven knowledge-base architectures (parametric theoretical & engineering scenario simulation; baseline 2,500 tokens/doc). Source: `data/architecture_taxonomy_metrics.csv`.*

The numerical patterns in Table 2 clarify several pivotal industry debates:

1. **Vector retrieval is far from dead on single-hop lookup (`T1`)—it remains the undisputed price-performance king**: Upgrading from `A1` (Naive Dense Vector, 78.16%) to `A2` (Hybrid Dense + Sparse BM25 + Reranker, **89.51%**) boosts single-hop accuracy by 11.35 percentage points, virtually tying heavy graph architectures (`A5` at 89.71% and `A6` at 90.63%). Crucially, `A2` incurs an offline indexing cost of just **1.2x** `A1` (requiring zero LLM extraction tokens—130x to 750x cheaper to index than graph or compiled schemes!) at a 1.35s latency. For the 80%+ of routine enterprise FAQ and single-clause lookup queries, **Hybrid Vector RAG (`A2`) remains the foundational workhorse**.
2. **Pure vector architectures collapse on multi-hop (`T2`) and global (`T3`) tasks**: Once a query requires bridging three documents (`T2`) or synthesizing global corpus trends (`T3`), `A1` and `A2` plunge to **23.48% / 32.88%** on `T2` and **32.10% / 38.80%** on `T3`.
3. **Next-generation architectures specialize along distinct functional axes**: **For Global Sensemaking (`T3`)**: `Microsoft GraphRAG` (`A3`, **89.00%**), `PageIndex/LLM Wiki` (`A7`, **87.35%**), and `LightRAG` (`A4`, **85.75%**) lead the field; however, `LightRAG` consumes only **17.5%** of `A3`’s per-query tokens (5,000 vs. 28,500) and responds 4.5x faster (1.85s vs. 8.40s) (Edge et al., 2024; Guo et al., 2024). **For Open-Domain Multi-Hop Reasoning (`T2`)**: `HippoRAG 2` (`A5`) achieves the highest 3-hop accuracy (**70.56%**) while simultaneously maintaining **89.71%** on single-hop `T1`, confirming Gutiérrez et al.’s finding that passage-node integration + Personalized PageRank eliminates the single-hop regression of first-generation graph RAG (Gutiérrez et al., 2025). **For Strict Domain Compliance (`T4`)**: `OpenSPG / KAG` (`A6`) achieves a commanding **93.10%** accuracy on `T4` (outperforming pure vector RAG by 45.66 percentage points and schema-less graphs by 13.68–23.96 points) while driving residual domain hallucination down from 19.63% (`A1`) to **5.46%** (Liang et al., 2024).

### 4.2 One-to-five-hop reasoning decay curves: How Personalized PageRank and logical forms resist chain breakage

To examine reasoning robustness as evidence chains lengthen, Table 3 simulates multi-hop recall accuracy across hop depths h \in \{1, 2, 3, 4, 5\} based on Equation (Equation 1).

*Table 3. Multi-hop reasoning accuracy decay across hop depths h=1 to h=5 for seven knowledge-base architectures (scenario simulation baseline). Source: `data/multihop_decay_simulation.csv`.*

As shown in Table 3, when reasoning depth extends from 1 hop to 5 hops, chunked vector stores (`A1`, `A2`) retain only **17.58% and 25.57%** of their initial accuracy (collapsing to 9.95% and 16.58% at h=5), whereas `HippoRAG 2` (`A5`) and `OpenSPG/KAG` (`A6`) retain **63.35% and 60.96%** of their 1-hop performance, sustaining **55.45% and 53.90%** accuracy even on 5-hop penetrative tracing.

## 5 Corpus scale, dynamic update churn, and Total Cost of Ownership (TCO) Pareto boundaries

### 5.1 Offline LLM extraction amplification and the Leiden community rebuild trap

If graph-augmented (`A3`–`A6`) and compiled wiki (`A7`) architectures outperform traditional Vector RAG across multi-hop, global, and logical tasks, why haven’t enterprises discarded vector databases overnight? The answer lies in the economic triangle of **Total Cost of Ownership (TCO), Dynamic Update Churn Amplification, and Open-Domain Schema Drift**.

For a repository of S documents (averaging T_{\text{doc}} = 2,500 tokens/doc), an annual document addition/modification churn multiplier \delta_{\text{churn}}, and annual query volume Q_{\text{yr}}, the 1-year all-in TCO of architecture i comprises four terms:

\text{TCO}_i = C_{\text{index},i}(S) + C_{\text{update},i}(S, \delta_{\text{churn}}) + C_{\text{query},i}(Q_{\text{yr}}) + C_{\text{infra\&eng},i}(S, V_{\text{open}}) \tag{3}

Equation (Equation 3) captures three hidden cost multipliers frequently overlooked in academic benchmarks:

1. **The 100x–900x Offline LLM Indexing Multiplier**: Embedding 10,000 documents (25M tokens) in `A1 Naive Vector RAG` at $0.02/1M tokens costs just **4.14 CNY** (~$0.58 USD); in contrast, `Microsoft GraphRAG` (`A3`, token factor 26.0) costs **3,749.40 CNY** for initial indexing (a **905.7x** increase), while `OpenSPG/KAG` (`A6`) and `LLM Wiki` (`A7`) cost 1,805.76 CNY and 1,224.00 CNY, respectively.
2. **Community Re-Clustering Amplification under Dynamic Churn**: For architectures with poor incremental update locality—most notably `Microsoft GraphRAG` (`A3`, u_{A3} = 0.25), where Leiden modularity optimization requires periodic global re-clustering—the update cost amplification factor \Phi(u_i) = 1 + 3.8(1 - u_i)^{1.7} reaches **3.33x**. In a 120,000-document streaming repository with 18x annual churn (`R5`), `A3` burns **2.70 million CNY/year** on incremental index rebuilds alone!
3. **Tree Navigation Saturation (`A7`) and Open-Domain Schema Drift (`A6`)**: Beyond S > 2,000\text{–}10,000 documents without vector pre-filtering, vectorless TOC/wiki navigation (`A7`) suffers hierarchy bloat and context saturation; meanwhile, under high open-domain entity volatility (V_{\text{open}} \to 0.85), rigid ontology architectures (`A6`) incur steep human schema-maintenance costs and out-of-schema extraction penalties.

### 5.2 Five-regime enterprise TCO and net benefit frontier simulation

Combining accuracy yields, hallucination penalties, latency SLAs, and 1-year TCO across five canonical enterprise regimes (`R1`–`R5`), Table 4 reveals that **each of the five regimes crowns a different Pareto-optimal architecture**.

*Table 4. Effective accuracy, 1-year all-in TCO, and annual net knowledge benefit across five representative enterprise regimes (`R1`–`R5`, in thousands of CNY; scenario simulation baseline). Source: `data/scale_update_tco_frontier.csv`.*

### 5.3 Engineering decision tree: When to keep Vector DBs, when to deploy graphs or compiled Wikis

Table 4 provides an actionable five-quadrant engineering decision rule:

1. **Regime 1 (`R1`: Small Deep Research Repositories & Technical Manuals, S \le 2,000 docs, low churn) \rightarrow Deploy `A7 PageIndex / LLM Wiki`**: For personal “Second Brains,” research groups, or curated statutory handbooks, spinning up Milvus or Neo4j is unnecessary overhead. Having an LLM compile source documents at write time into a hierarchical TOC tree and cross-linked Markdown wiki yields the lowest 1-year TCO (**10.21k CNY**) and highest net benefit (**+45.50k CNY** at 78.44% effective accuracy), whereas deploying heavy `OpenSPG/KAG` (`A6`) results in a **-19.01k CNY** net loss due to unamortized ontology engineering.
2. **Regime 2 (`R2`: Medium Strict-Compliance Repositories in Law, Medicine & Finance, 5,000 \le S \le 50,000 docs) \rightarrow Deploy `A6 OpenSPG / KAG`**: Where logical precision and statutory carve-out fidelity are paramount, `OpenSPG/KAG` achieves **84.63%** effective accuracy and **+660.73k CNY** net benefit—outperforming Naive Vector RAG (+89.97k CNY) by **7.3x** (Liang et al., 2024).
3. **Regime 3 (`R3`: Medium Open-Domain Multi-Hop Intelligence & Due Diligence, 10,000 \le S \le 50,000 docs, 40%/mo churn) \rightarrow Deploy `A5 HippoRAG 2`**: When new entities emerge daily and queries demand 3-to-5-hop cross-document link discovery, rigid schemas (`A6`) suffer drift penalties, whereas `HippoRAG 2`’s schema-less passage-phrase graph and Personalized PageRank deliver **73.96%** effective accuracy and **+611.12k CNY** net benefit at a modest 66.05k CNY TCO (Gutiérrez et al., 2025).
4. **Regime 4 (`R4`: Large Multi-Department Enterprise Portals, S \ge 50,000 docs, mixed local/global queries) \rightarrow Deploy `A4 LightRAG`**: `LightRAG`’s dual-level KV graph captures 96% of `Microsoft GraphRAG`’s global summarization capability at less than one-fifth of the TCO (149.17k vs. 837.66k CNY), generating **+851.70k CNY** in net value while `A3` incurs a **-317.58k CNY** loss (Guo et al., 2024).
5. **Regime 5 (`R5`: Ultra-Large High-Churn Streaming FAQ & SKU Catalogs, S \ge 100,000 docs, 150%/mo churn, sub-1.5s SLA) \rightarrow Anchor on `A2 Hybrid Vector RAG`**: Under massive daily document churn and predominantly single-hop lookups, every LLM-extracted graph or compiled wiki suffers severe update-cost drag (`A3` loses **-3.29M CNY/year**; `A6` and `A7` lose -125.96k and -130.19k CNY). **`A2 Hybrid Vector RAG`** (Dense + BM25 + Reranker) wins decisively with **79.21%** effective accuracy and **+666.52k CNY** net benefit.

## 6 Limitations and scope

Our analysis and findings are subject to four methodological boundaries:

1. **Nature of parametric retrieval and economic simulations**: The accuracy scores, multi-hop decay curves, token multipliers, and 1-year TCO figures reported in Sections 4 and 5 (`data/*.csv`) are generated by our deterministic mathematical and engineering-economics model (`code/rag_nextgen_benchmark_sim.py`, calibrated to 2026 enterprise pricing of $0.02/1M embedding tokens, $0.80/1M extraction tokens, and $2.00/1M reasoning tokens at 2,500 tokens/doc). They represent **illustrative engineering scenario simulations** rather than end-to-end empirical benchmark runs of all seven open-source codebases on a single proprietary dataset. Readers can substitute organization-specific token prices, document lengths, and churn rates directly into our reproduction script.
2. **Abstraction from upstream multimodal Document Parsing bottlenecks**: Our model assumes input documents have undergone baseline layout parsing and OCR. In real enterprise pipelines, complex cross-page merged financial tables, stamped scans, or CAD vector drawings make upstream document parsing (e.g., VLM-based layout parsers) a shared ceiling across all downstream indexing architectures.
3. **Hybrid Agentic Routing (`Agentic RAG`)**: While we evaluate `A1`–`A7` as mutually exclusive choices to isolate their structural boundaries, mature production architectures increasingly deploy a **Query Intent Router** that dispatches 80% of routine single-hop queries to low-cost `A2 Hybrid Vector RAG`, 15% of multi-hop associative queries to `A5 HippoRAG 2`, and 5% of high-stakes compliance checks to `A6 OpenSPG/KAG`.
4. **Access control (RBAC/ABAC) complexity in compiled and community-summary stores**: Whereas chunked vector databases (`A1`, `A2`) enforce document-level permissions trivially via scalar metadata filters, pre-compiled community summaries (`A3`) and synthesized Markdown wiki pages (`A7`) fuse facts from multiple source documents at write time, creating non-trivial permission-leakage challenges in multi-tenant enterprises.

## 7 Conclusion

By combining formal retrieval theory with multi-regime engineering-economics simulation across traditional vector stores (`Naive Vector RAG`, `Hybrid RAG`) and next-generation knowledge bases (`Microsoft GraphRAG`, `LightRAG`, `HippoRAG 2`, `OpenSPG/KAG`, and `PageIndex / LLM Wiki`), we establish four core conclusions:

1. **“Vector RAG is dead” is a false dichotomy, but the era of “naive chunk-and-vector for everything” is over**: While Naive Dense Vector RAG (`A1`) collapses on multi-hop reasoning (23.05% at 3 hops, 9.95% at 5 hops) and global sensemaking (32.10%), **Hybrid Vector RAG (`A2`: Dense + BM25 + Rerank)** achieves 89.51% single-hop accuracy at 1.35s latency and 1.2x baseline indexing cost, remaining the irreplaceable backbone for high-volume, high-churn factoid retrieval (`R5`).
2. **Graph-augmented retrieval has bifurcated into specialized second-generation engines (`LightRAG`, `HippoRAG 2`, `OpenSPG/KAG`) that resolve first-generation `GraphRAG`’s cost and update deadlocks**: `LightRAG` (`A4`) slashes query token overhead by 82.5% via dual-level KV subgraphs (`R4` winner); `HippoRAG 2` (`A5`) achieves 70.56% 3-hop accuracy and 89.71% single-hop accuracy via hippocampal PPR over passage-phrase graphs (`R3` winner); and `OpenSPG/KAG` (`A6`) reaches **93.10%** compliance accuracy with **5.46%** residual hallucination via domain schemas and symbolic logical forms (`R2` winner).
3. **Vectorless compiled knowledge bases (`A7 PageIndex / LLM Wiki`) revolutionize small-to-medium curated repositories (`R1`)**: For repositories under S \le 2,000 documents, write-time LLM compilation into hierarchical TOC trees and cross-linked Markdown wikis eliminates vector DB overhead and achieves the highest net benefit (+45.50k CNY), though vector or graph pre-filtering becomes necessary at 10^4\text{–}10^5 scale.
4. **Enterprise architecture selection should follow the Five-Regime Pareto Rule**: Match the indexing topology to reasoning hop depth, logical rigor, corpus scale, and update churn—combining `A2 Hybrid Vector RAG` as the high-throughput substrate with `A4/A5/A6/A7` as specialized reasoning layers orchestrated by an agentic router.

## AI use disclosure

This paper was developed through the author’s discussions with Gemini (Google). Gemini assisted with source searching, discussion of the argument and drafting; the author set the question and requirements, made the substantive choices and approved the final text.

Tool and verification details: Within the Google Antigravity environment on 2026-11-10, Gemini (Google) assisted in surveying primary literature on Retrieval-Augmented Generation and next-generation knowledge bases, formulating the multi-hop decay and TCO equations, implementing the deterministic Python simulation (`code/rag_nextgen_benchmark_sim.py`), drafting the bilingual manuscripts, and running formatting checks. The author initiated the research direction comparing emerging knowledge-base architectures (`OpenSPG/KAG`, `HippoRAG 2`, `LightRAG`, `PageIndex/LLM Wiki`) against traditional vector RAG, established the analytical comparisons, and approved the final conclusions. All simulated metrics were generated and cross-checked via the local deterministic script, and all 13 cited academic references are verified in `references.bib` and `evidence.csv`.

## Data and reproducibility

This study includes a self-contained deterministic parametric simulation model implemented in Python 3 using only standard library modules (`math`, `csv`, `json`, `pathlib`):

- **Simulation script**: `code/rag_nextgen_benchmark_sim.py`
- **Generated datasets**: `data/architecture_taxonomy_metrics.csv` (Table 2: accuracy across `T1`–`T4`, hallucination rates, indexing cost multipliers, and query latency across `A1`–`A7`) `data/multihop_decay_simulation.csv` (Table 3: multi-hop recall decay across hop depths h=1\dots5) `data/scale_update_tco_frontier.csv` (Table 4: 1-year TCO and net benefit across five enterprise scale and churn regimes `R1`–`R5`) `data/rag_simulation_summary.json` (structured JSON summary of all parameters and regime winners)
- **One-line reproduction command** (run from workspace root): `python 文章/2026/20261110-向量RAG与新一代知识库架构对比/gemini/code/rag_nextgen_benchmark_sim.py`

Detailed reproduction and verification instructions are provided in `reproduce.md`.

## References

- Asai, A., Wu, Z., Wang, Y., Sil, A., & Hajishirzi, H. (2024). Self-RAG: Learning to retrieve, generate, and critique through self-reflection. *International Conference on Learning Representations (ICLR)*.

- Edge, D., Trinh, H., Cheng, N., Bradley, J., Chao, A., Mody, A., Truitt, S., Metropolitansky, D., Ness, R. O., & Larson, J. (2024). From local to global: A Graph RAG approach to query-focused summarization. *arXiv Preprint arXiv:2404.16130*.

- Guo, Z., Xia, L., Yu, Y., Ao, T., & Huang, C. (2024). LightRAG: Simple and fast retrieval-augmented generation. *arXiv Preprint arXiv:2410.05779*.

- Gutiérrez, B. J., Shu, Y., Gu, Y., Yasunaga, M., & Su, Y. (2024). HippoRAG: Neurobiologically inspired long-term memory for large language models. *Advances in Neural Information Processing Systems (NeurIPS)*, *37*.

- Gutiérrez, B. J., Shu, Y., Qi, W., Zhou, S., & Su, Y. (2025). From RAG to memory: Non-parametric continual learning for large language models. *arXiv Preprint arXiv:2502.14802*.

- Karpukhin, V., Oguz, B., Min, S., Lewis, P., Wu, L., Edunov, S., Chen, D., & Yih, W. (2020). Dense passage retrieval for open-domain question answering. *Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP)*, 6769–6781.

- Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., Küttler, H., Lewis, M., Yih, W., Rocktäschel, T., Riedel, S., & Kiela, D. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. *Advances in Neural Information Processing Systems (NeurIPS)*, *33*, 9459–9474.

- Liang, L., Sun, M., Gui, Z., Zhu, Z., Jiang, Z., Zhong, L., Qu, Y., Zhao, P., Bo, Z., Yang, J., Xiong, H., Yuan, L., Xu, J., Wang, Z., Zhang, Z., Zhang, W., Chen, H., Chen, W., & Zhou, J. (2024). KAG: Boosting LLMs in professional domains via knowledge augmented generation. *arXiv Preprint arXiv:2409.13731*.

- Liu, N. F., Lin, K., Hewitt, J., Paranjape, A., Bevilacqua, M., Petroni, F., & Liang, P. (2024). Lost in the middle: How language models use long contexts. *Transactions of the Association for Computational Linguistics*, *12*, 157–173.

- Magesh, V., Surani, F., Dahl, M., Suzgun, M., Manning, C. D., & Ho, D. E. (2025). Hallucination-free? Assessing the reliability of leading AI legal research tools. *Journal of Empirical Legal Studies*, *22*(1), 45–88.

- Robertson, S., & Zaragoza, H. (2009). The probabilistic relevance framework: BM25 and beyond. *Foundations and Trends in Information Retrieval*, *3*(4), 333–389.

- Santhanam, K., Khattab, O., Saad-Falcon, J., Potts, C., & Zaharia, M. (2022). ColBERTv2: Effective and efficient retrieval via lightweight late interaction. *Proceedings of the 2022 Conference of the North American Chapter of the Association for Computational Linguistics (NAACL)*, 3715–3734.

- Sarthi, P., Abdullah, S., Tuli, A., Khanna, S., Goldie, A., & Manning, C. D. (2024). RAPTOR: Recursive abstractive processing for tree-organized retrieval. *International Conference on Learning Representations (ICLR)*.
