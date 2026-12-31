![Aaron Horvitz GitHub Portfolio Banner](./assets/banner.svg)

<p align="center">
  <a href="./assets/Aaron-N-Horvitz-Resume.pdf"><img src="https://img.shields.io/badge/Resume-Download%20PDF-0b7a5f?style=for-the-badge" alt="Download Resume (PDF)" /></a>
  &nbsp;
  <a href="#flagship-ai-stack--isago-ai"><img src="https://img.shields.io/badge/Isago%20AI-v0.2%20Launching%20Jan%202027-111827?style=for-the-badge" alt="Isago AI" /></a>
  &nbsp;
  <a href="https://www.linkedin.com/in/aaron-horvitz-a666215"><img src="https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=for-the-badge" alt="LinkedIn" /></a>
</p>

<p align="center">
  <strong>Applied AI Systems · Statistical Machine Learning · Local-First Rust Infrastructure</strong><br/>
  Building <a href="#flagship-ai-stack--isago-ai"><strong>Isago AI</strong></a> — <em>local-first by default, hybrid by choice: run open-weight models, persistent memory, and sandboxed agents on hardware you own, with zero telemetry.</em>
</p>

---

## Flagship AI Stack — Isago AI

> **Release Status:** Currently in **private pre-release security hardening** ahead of the **January 2027 `v0.2` public launch**. Repository read access and live architecture walkthroughs are available immediately upon request for technical interviews and engineering reviews.

Most AI stacks force a bad trade: hand your memory, prompts, and keys to a single cloud lab — or stitch together fragile local scripts with zero guardrails. **Isago AI** is a composable Rust + TypeScript stack built for **data sovereignty, OS-level confinement, and human-in-the-loop control** over open protocols (`openCypher`, `PostgreSQL Wire`, `MCP`, `ACP`, `Arrow`, OpenAI-compatible loopback HTTP).

| System | Role | What Makes It Different |
|---|---|---|
| **`USTE`**<br>*Rust · `v1.0.0-rc.1` (private hardening)* | **Encrypted Graph, Vector & Agent Memory Engine** | **Own your AI's memory — don't rent it.** Single-binary encrypted multimodel database uniting **openCypher 9** (`3,897/3,897` TCK), SQL, BM25 + AEAD HNSW vectors, bitemporal time travel, exact byte-span citations, cryptographic erasure, an embedded **WebGL2 3D Memory Explorer**, and offline post-quantum (`Ed25519 + ML-DSA-87`) proofs across HTTP, PGWire v3, MCP, Arrow, and 8 language bindings. |
| **`AgentMagik`**<br>*Rust + TS · `v0.2` in hardening* | **Local-First AI Desktop Workspace & Model Host** | **Your AI command center — zero cloud lock-in.** Native Rust WebView workbench (`wry`/`tao`) running `bubblewrap`-confined local `llama.cpp` GGUFs (Vulkan/CUDA, Flash Attention, eviction-aware VRAM/RAM planning) alongside opt-in CLI subscriptions and BYOK cloud APIs. Built with a hard air-gapped **Private Mode**, deterministic Rust outbound DLP/PII guardrails, OS-keyring secret isolation, explicit approval gates, and 1-click open-format exit export. |
| **`AgentMage`**<br>*Rust · `v0.2` in hardening* | **Headless OS-Sandboxed Agent Runtime** | **Autonomous agents without handing over the keys.** `#![forbid(unsafe_code)]` execution kernel separating agent authority from the UI: typed capability grants, split auth tokens, single-use SHA-256 preview-bound human approvals, Linux `bubblewrap`/Landlock/seccomp/cgroup confinement, encrypted SQLCipher durability, budgeted DAG workflows, and unified HTTP v1 / MCP / ACP / CLI interfaces. |
| **`MediaMagik`**<br>*Rust · `v0.2` in hardening* | **Local 4-Modality Creative Media Service (Mod)** | **Images, video, speech, and music on your own GPU.** `#![forbid(unsafe_code)]` standalone or attachable Rust service unifying local `stable-diffusion.cpp` and offline `piper` TTS behind an authenticated OpenAPI 3.1 + MCP surface. Enforces `openat2` vault confinement, zero-pickle binary weight verification, shared-GPU VRAM lease handshakes, post-quantum preferred TLS (`X25519MLKEM768`), and fail-closed Private Mode interlocks. |

```mermaid
flowchart LR
    UI["AgentMagik — Desktop Workspace & Local Model Host"]
    RT["AgentMage — OS-Sandboxed Agent Runtime (HTTP / MCP / ACP)"]
    MOD["MediaMagik — 4-Modality Local Media Mod (HTTP / MCP)"]
    DB["USTE — Encrypted Graph, Vector, Bitemporal & Agent Memory"]

    UI <-->|"ACP stdio + Approval Gate"| RT
    UI <-->|"Keyring Token + VRAM Lease"| MOD
    RT -. "MCP Tools" .-> MOD
    UI -. "MCP / HTTP / PGWire" .-> DB
    RT -. "MCP / Memory & Proofs" .-> DB
```

---

## Featured Applied AI, ML & Statistical Systems

| Project | Domain | Engineering Edge |
|---|---|---|
| **[`Labels On Tap`](https://github.com/AaronNHorvitz/Labels-On-Tap)** | Regulatory Vision & NLP<br>*U.S. Treasury (TTB) Prototype* | **Local-first alcohol-label compliance engine.** Combines `docTR` OCR, optional DistilRoBERTa evidence scoring, deterministic regulatory checks, and typography verification inside a crash-recoverable FastAPI reviewer app deployed via Docker Compose on AWS Lightsail. |
| **[`Agent Gatsby`](https://github.com/AaronNHorvitz/Agent-Gatsby)** | Deterministic GenAI Orchestration<br>*U.S. Treasury Prototype* | **Citation-verified deterministic GenAI pipeline.** Replaces open-ended agent loops with a deterministic state machine driving open-weight models through citation-verified extraction, bounded expansion, strict length guards, and Spanish/Mandarin translation. |
| **[`LexiChess`](https://github.com/AaronNHorvitz/LexiChess)** | LLM Agent Arena & Eval Platform<br>*FastAPI · Stockfish · SQLite* | **Reproducible chess benchmark for LLMs & custom engines.** Enforces deterministic legal-move validation, Elo ratings, Stockfish analysis, PGN exports, pluggable local/cloud model runners, and a live-broadcast FastAPI arena with referee commentary and human-vs-agent play. |
| **[`AdaptiveLASSO`](https://github.com/AaronNHorvitz/AdaptiveLASSO)** | Statistical Computing<br>*Published on PyPI* | **Production-grade regularized regression.** Delivers adaptive LASSO variable selection through a clean `statsmodels`-style Python API backed by automated penalty/selection test suites, documentation notebooks, and GitHub Actions PyPI release automation. |
| **[`iSignify`](https://github.com/AaronNHorvitz/iSignify)** | On-Device Bioinformatics<br>*Google Gemma 3n Impact Challenge* | **Database-free genomic signature discovery.** Pairs custom FASTA k-mer differential analysis with locally generated Gemma interpretations in a FastAPI pipeline — keeping sensitive genomic reads completely on-device. |
| **[`TopicMiner`](https://github.com/AaronNHorvitz/TopicMiner)** | Classical NLP & Taxonomy ML<br>*LDA · XGBoost · Random Forest* | **High-precision email classification without LLM overhead.** Blends LDA topic discovery, embedding clustering, and tuned tree ensembles for narrow-taxonomy workloads where classical ML beats zero-shot LLMs on latency, determinism, and cost. |

<details>
<summary><strong>Deep-Dive Engineering Narratives (Click to Expand)</strong></summary>

### Isago AI — `USTE`, `AgentMagik`, `AgentMage` & `MediaMagik`
*Encrypted graph & agent memory engine, local-first AI workspace, sandboxed agent runtime & modular media service · Private pre-release hardening (`v0.2` launching Jan 2027)*

**Isago AI** is built so individuals and engineering teams can run AI on hardware they control — or opt in to existing CLI subscriptions and pay-per-token cloud APIs — without surrendering data ownership or execution authority. **`USTE`** anchors the stack with an encrypted, single-binary graph/SQL/vector/bitemporal database and offline post-quantum proof verification; **`AgentMagik`** delivers the Linux desktop workbench, local `llama.cpp` VRAM/RAM governor, outbound DLP guardrails, and approval UI; **`AgentMage`** isolates tool execution inside OS sandboxes with single-use SHA-256 preview-bound approvals and budgeted DAG workflows; and **`MediaMagik`** proves the external Mod architecture for local image, video, speech, and music generation over authenticated loopback HTTP and MCP.

**Core themes:** Rust systems engineering · encrypted graph & vector databases (`openCypher`, PGWire v3, BM25/HNSW, bitemporal time travel) · cryptographic erasure & post-quantum proofs (`Ed25519 + ML-DSA-87`) · OS confinement (`bubblewrap`, Landlock, seccomp, cgroups) · human-in-the-loop approvals · local inference (`llama.cpp` / GGUF) · MCP & ACP protocols · SQLCipher · OpenAPI 3.1.

### `Labels On Tap` — U.S. Department of the Treasury (TTB)
Local-first alcohol-label verification prototype combining `docTR` OCR, optional DistilRoBERTa evidence scoring, deterministic regulatory validation, and government-warning typography checks. Built with a FastAPI human-review UI, automated tests, filesystem-backed restart recovery, and Docker Compose deployment on AWS Lightsail.

### `Agent Gatsby` — U.S. Department of the Treasury
Deterministic GenAI pipeline where control flow is strictly code-governed and open-weight models fill bounded, verifiable slots: evidence extraction, exact quotation and citation verification, bounded expansion, configurable word-count enforcement, and Spanish/Mandarin translations.

### `LexiChess` — LLM Benchmarking & Interactive Chess Arena
Reproducible tournament harness for evaluating LLMs, agent loops, and custom chess engines with deterministic move legality checks, SQLite match persistence, Elo ratings, Stockfish move evaluation, PGN exports, and a live FastAPI broadcast studio with moderation and human-vs-agent matches.

### `AdaptiveLASSO` — Published PyPI Statistical Package
Python package implementing adaptive LASSO regression with a `statsmodels`-compatible API, unit/property test suites for shrinkage and variable selection, demonstration notebooks, and automated CI/CD PyPI publishing.

### `iSignify` — Google Gemma 3n Impact Challenge
FastAPI bioinformatics pipeline comparing target vs. background FASTA genomes via k-mer differential analysis to flag candidate DNA signature regions without a precomputed database, paired with local on-device Gemma summaries.

### `TopicMiner` — Classical NLP Email Classification
Modular Python toolkit uniting LDA, Word2Vec/Doc2Vec clustering, Random Forest, and XGBoost for fast, auditable narrow-taxonomy classification where classical ML delivers stronger cost and latency economics than LLM zero-shot calls.

</details>

---

## Technical Arsenal

- **AI Systems & Agents:** Local-First LLM Inference (`llama.cpp` / GGUF) · MCP & ACP Protocols · OS-Sandboxed Agent Execution · Deterministic State Machines · Outbound DLP & Approval Gates · Hybrid Local/Cloud Routing · RAG & Associative Memory Graphs · LangGraph
- **Data, Databases & Protocols:** Encrypted Graph & Multimodel Storage (`openCypher`, PostgreSQL Wire v3, BM25/HNSW, Bitemporal Graphs) · SQL · SQLite / SQLCipher · Apache Arrow · OpenAPI 3.1 · Pydantic · FastAPI · Python ETL
- **Machine Learning & Statistics:** PyTorch · Scikit-Learn · XGBoost · Random Forests · CNNs · Classical & Neural NLP · SARIMAX / auto-ARIMA · Survival Analysis · Adaptive LASSO · Experimental Design · ANOVA / Tukey · Stratified Sampling
- **Systems, Security & Ops:** Rust (`#![forbid(unsafe_code)]`, `wry`/`tao`, cryptographic primitives) · TypeScript / React · Python · Linux Confinement (`bubblewrap`, Landlock, seccomp, cgroups, `systemd`) · Docker / Podman · AWS · GitHub Actions CI/CD · Datadog · R · SAS · JMP

---

## Engineering Philosophy

> **Use GenAI where it genuinely adds leverage, classical ML where it wins on speed and cost, and deterministic systems code everywhere reliability, security, or math actually matters.**

- **Verifiable over theatrical:** Real integration tests, reproducible benchmarks, and auditable outputs over fragile demo scripts.
- **Sovereign by default:** Local-first execution, explicit permission boundaries, and open protocols so users never get trapped by a vendor.
- **Production-minded:** Built to survive messy real-world data, crashes, hardware limits, and strict compliance environments.

---

## Connect

- **Resume:** [Download Aaron N. Horvitz Resume (PDF)](./assets/Aaron-N-Horvitz-Resume.pdf)
- **Isago AI Organization:** [github.com/IsagoAI](https://github.com/IsagoAI) *(public `v0.2` repositories launching January 2027 — private walkthroughs available for interviews)*
- **GitHub:** [github.com/AaronNHorvitz](https://github.com/AaronNHorvitz)
- **LinkedIn:** [linkedin.com/in/aaron-horvitz-a666215](https://www.linkedin.com/in/aaron-horvitz-a666215)
