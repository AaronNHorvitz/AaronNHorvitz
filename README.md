![Aaron Horvitz GitHub Portfolio Banner](./assets/banner.svg)

<p align="center">
  <a href="./assets/Aaron-N-Horvitz-Resume.pdf"><img src="https://img.shields.io/badge/Resume-Download%20PDF-0b7a5f?style=for-the-badge" alt="Download Resume (PDF)" /></a>
  &nbsp;
  <a href="https://github.com/IsagoAI"><img src="https://img.shields.io/badge/Isago%20AI-Open--Source%20Stack-2f4858?style=for-the-badge" alt="Isago AI" /></a>
  &nbsp;
  <a href="https://www.linkedin.com/in/aaron-horvitz-a666215"><img src="https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=for-the-badge" alt="LinkedIn" /></a>
</p>

## Flagship Open-Source Organization — [Isago AI](https://github.com/IsagoAI)

Creator and maintainer of **[Isago AI](https://github.com/IsagoAI)** (`Apache-2.0`), a local-first AI software stack in Rust and TypeScript built around encrypted persistent memory, OS sandboxing, single-use human approvals, and predictable cost — run local open-weight models on hardware you own, or opt in to existing CLI subscriptions and pay-per-token cloud APIs under one governed control plane.

| Project | Focus | Technical Highlights |
|---|---|---|
| [USTE](https://github.com/IsagoAI/USTE) | Encrypted graph, multimodel & agent memory database<br>*Rust · v1.0.0-rc.1 (pre-audit)* | Single-binary encrypted Rust graph and multimodel database unifying **openCypher 9** property graphs (`3,897/3,897` TCK), SQL tables, BM25 + AEAD HNSW vector search, bitemporal time travel, provable agent memory with exact byte-span citations, cryptographic erasure, an embedded **WebGL2 3D Memory Explorer**, and offline post-quantum (`Ed25519 + ML-DSA-87`) proofs over HTTP/1.1, PostgreSQL Wire v3, MCP, Arrow, and 8 language bindings. *(Prebuilt Linux binaries live.)* |
| [AgentMagik](https://github.com/IsagoAI/AgentMagik) | Linux AI desktop workspace & host<br>*Rust + TypeScript · v0.1 Preview* | Native Rust WebView desktop app (`wry`/`tao`) and React/TypeScript workbench for `bubblewrap`-confined local `llama.cpp` GGUF inference (Vulkan/CUDA + VRAM/RAM planning) or opt-in CLI subscriptions and BYOK cloud models. Features a hard **Private Mode** air-gap toggle, deterministic outbound DLP guardrails, desktop-keyring secret isolation, local OpenAI-compatible and `/v1/systemone` APIs, and explicit human approvals for ACP/MCP agents and local companion services (Mods). |
| [AgentMage](https://github.com/IsagoAI/AgentMage) | Headless sandboxed agent runtime<br>*Rust · v0.1 Preview* | Memory-safe (`#![forbid(unsafe_code)]`) headless agent runtime separating execution boundaries from UI. Enforces typed capability permissions, single-use SHA-256 preview-bound `control.token` approvals, Linux `bubblewrap`/Landlock/seccomp/cgroup sandboxing, encrypted SQLCipher operational storage with shadow-staged rekeying, durable budgeted DAG workflows, attenuated multi-agent coordination, and a unified local HTTP v1 / MCP / ACP / CLI surface. |
| [MediaMagik](https://github.com/IsagoAI/MediaMagik) | Local 4-modality creative media service (Mod)<br>*Rust · v0.1 Preview* | Memory-safe (`#![forbid(unsafe_code)]`) standalone or attachable media service (images, video, speech, music) behind one authenticated loopback HTTP v1 / OpenAPI 3.1.0 API and MCP tool catalog. Enforces `openat2` asset vault confinement, zero-pickle binary weight inspection, shared-GPU VRAM lease handshakes, and a fail-closed `private_mode` interlock over strictly opt-in BYOK cloud adapters. |

---

## Featured Portfolio Projects

| Project | Focus | Technical Highlights |
|---|---|---|
| [Labels On Tap](https://github.com/AaronNHorvitz/Labels-On-Tap) | ML-assisted alcohol-label verification<br>*Treasury interview project* | Built and publicly deployed a local-first alcohol-label verification prototype for a U.S. Department of the Treasury interview challenge focused on the Alcohol and Tobacco Tax and Trade Bureau (TTB). Integrated local docTR OCR, optional DistilRoBERTa evidence scoring, deterministic validation rules, and visual checks of government-warning typography. Implemented a FastAPI reviewer interface, automated tests, filesystem-backed batch processing with restart recovery, and Docker Compose deployment on AWS Lightsail. |
| [Agent Gatsby](https://github.com/AaronNHorvitz/Agent-Gatsby) | Local-first GenAI pipeline<br>*Treasury interview project* | Built for the U.S. Treasury's supplemental Great Gatsby job application requirement. Uses a deterministic state machine and open-weight models to coordinate evidence extraction, source-backed quotation and citation validation, bounded expansion passes, and configurable word-count checks, followed by Spanish and Mandarin translations. |
| [AdaptiveLASSO](https://github.com/AaronNHorvitz/AdaptiveLASSO) | Statistical computing<br>*Published on PyPI* | Developed and published a Python package implementing adaptive LASSO regression through a Statsmodels-style API. Includes automated tests for variable selection, penalty handling, and API behavior; documentation and a demonstration notebook; and a GitHub Actions workflow for testing, building, and publishing releases. |
| [LexiChess](https://github.com/AaronNHorvitz/LexiChess) | LLM benchmarking and interactive chess<br>*Backend MVP; web interface in development* | A chess tournament and evaluation platform for benchmarking LLMs, chess agents, and custom engines: reproducible match pipeline with deterministic legal-move validation, SQLite-backed game storage, tournament scheduling, Elo-style ratings, PGN exports, Stockfish analysis, and pluggable providers for local models. Includes a FastAPI live-broadcast interface with showmatch controls, moderation workflows, referee commentary, and human-vs-agent play. |
| [TopicMiner](https://github.com/AaronNHorvitz/TopicMiner) | Classical NLP email classification | Developed a modular Python toolkit for email preprocessing, topic discovery, and classification. Combines LDA and embedding-based clustering with Random Forest and XGBoost training, tuning, and evaluation utilities. Designed for narrow-taxonomy classification workflows using classical NLP and machine learning. |
| [iSignify](https://github.com/AaronNHorvitz/iSignify) | Bioinformatics prototype<br>*Developed for Google's Gemma 3n Impact Challenge* | Built a Python/FastAPI pipeline that compares target and background genomes to identify candidate DNA signature regions without a precomputed database. Includes FASTA preprocessing, k-mer comparison, and locally generated Gemma summaries of analysis counts and parameters. |

---

## Project Portfolio Narrative

### Isago AI — USTE, AgentMagik, AgentMage & MediaMagik
*Encrypted graph & agent memory engine, local-first AI workspace, sandboxed agent runtime & modular media service · Apache-2.0 (`USTE v1.0.0-rc.1` · `v0.1.0-preview`)*

[Isago AI](https://github.com/IsagoAI) is an open-source systems stack built to let individuals and teams run AI locally on hardware they own — or opt in to existing CLI subscriptions and pay-per-token cloud APIs — without surrendering data ownership or execution control. **[USTE](https://github.com/IsagoAI/USTE)** provides the single-binary encrypted graph, SQL, BM25/HNSW vector, bitemporal time-travel, and provable agent-memory database with cryptographic erasure, offline post-quantum (`Ed25519 + ML-DSA-87`) proofs, and an embedded WebGL2 3D Memory Explorer; **[AgentMagik](https://github.com/IsagoAI/AgentMagik)** provides the Linux desktop workspace, local `llama.cpp` model governor, deterministic outbound DLP guardrails, and approval UI; **[AgentMage](https://github.com/IsagoAI/AgentMage)** provides the headless OS-sandboxed agent runtime with typed capability grants, single-use digest-pinned approvals, encrypted SQLCipher durability, and budgeted multi-agent DAG workflows; and **[MediaMagik](https://github.com/IsagoAI/MediaMagik)** demonstrates the external Mod architecture for 4-modality local media generation over loopback HTTP and MCP.

**Key themes:** Rust systems engineering, encrypted graph & multimodel databases (`openCypher`, PostgreSQL Wire v3, BM25/HNSW, bitemporal time travel), cryptographic erasure & post-quantum proofs (`Ed25519 + ML-DSA-87`), OS sandboxing (`bubblewrap`, Landlock, cgroups), human-in-the-loop approvals, local LLM inference (`llama.cpp` / GGUF), MCP & ACP protocols, SQLCipher, OpenAPI 3.1, predictable cost governance.

### Labels On Tap
*ML-assisted alcohol-label verification · Treasury interview project*

A local-first alcohol-label verification prototype, built and publicly deployed for a U.S. Department of the Treasury interview challenge focused on the Alcohol and Tobacco Tax and Trade Bureau. It integrates local docTR OCR, optional DistilRoBERTa evidence scoring, deterministic validation rules, and visual checks of government-warning typography. Delivery included a FastAPI reviewer interface, automated tests, filesystem-backed batch processing with restart recovery, and Docker Compose deployment on AWS Lightsail.

**Key themes:** regulatory triage, OCR and NLP, deterministic validation, FastAPI, Docker, human-in-the-loop review, cloud deployment.

### Agent Gatsby
*Local-first GenAI pipeline · Treasury interview project*

Built for the U.S. Treasury's supplemental Great Gatsby job application requirement. A deterministic state machine drives open-weight models through evidence extraction, source-backed quotation and citation validation, bounded expansion passes, and configurable word-count checks, followed by Spanish and Mandarin translations. The point is that the control flow is deterministic and the model fills bounded slots inside it.

**Key themes:** GenAI orchestration, deterministic state machines, citation validation, bounded generation, multilingual output.

### AdaptiveLASSO
*Statistical computing · Published on PyPI*

A Python package implementing adaptive LASSO regression through a Statsmodels-style API, developed and published to PyPI. Includes automated tests for variable selection, penalty handling, and API behavior; documentation and a demonstration notebook; and a GitHub Actions workflow for testing, building, and publishing releases.

**Key themes:** regression, shrinkage, statistical computing, Python packaging, CI/CD, reproducible modeling.

### LexiChess
*LLM benchmarking and interactive chess · Backend MVP; web interface in development*

A chess tournament and evaluation platform for benchmarking LLMs, chess agents, and custom engines. The match pipeline is reproducible, with deterministic legal-move validation, SQLite-backed game storage, tournament scheduling, Elo-style ratings, PGN exports, Stockfish analysis, and pluggable providers for local models. A FastAPI live-broadcast interface adds showmatch controls, moderation workflows, referee commentary, and human-versus-agent play.

**Key themes:** LLM evaluation, agent benchmarking, reproducible pipelines, SQLite, FastAPI, live broadcast tooling.

### TopicMiner
*Classical NLP email classification*

A modular Python toolkit for email preprocessing, topic discovery, and classification. It combines LDA and embedding-based clustering with Random Forest and XGBoost training, tuning, and evaluation utilities. Designed for narrow-taxonomy classification workflows where fine-tuned classical methods remain competitive with LLM zero-shot at a fraction of the inference cost and latency.

**Key themes:** LDA, Word2Vec, Doc2Vec, K-Means, Random Forest, XGBoost, auditable classification.

### iSignify
*Bioinformatics prototype · Developed for Google's Gemma 3n Impact Challenge*

A Python and FastAPI pipeline that compares target and background genomes to identify candidate DNA signature regions without a precomputed database. Includes FASTA preprocessing, a custom k-mer comparison, and locally generated Gemma summaries of analysis counts and parameters, so interpretation stays on the device.

**Key themes:** bioinformatics, k-mer algorithms, on-device inference, data privacy, FastAPI.

---

## Technical Stack

### GenAI & Agents

LLMs · RAG · Agentic Workflows · MCP · ACP · LangGraph · Local-First Inference (`llama.cpp` / GGUF) · Opt-In Cloud & CLI Orchestration · Outbound DLP & Hallucination Controls · Human-in-the-Loop Approvals

### Machine Learning & Deep Learning

Scikit-Learn · PyTorch · XGBoost · Random Forests · CNNs · NLP (LDA, Word2Vec, Doc2Vec) · Gaussian Mixture Models

### Statistics & Forecasting

SARIMAX · auto-ARIMA · LOWESS · Survival Analysis · Regression and Shrinkage (adaptive LASSO) · ANOVA / Tukey · Experimental Design · Stratified Sampling

### Data Engineering

Python ETL · Pydantic Validation · SQL · SQLite / SQLCipher · OpenAPI 3.1 · API Ingestion · FastAPI · Docker · AWS

### Languages & Engineering Practice

Python · SQL · Linux (`bubblewrap`, Landlock, `systemd`) · Rust & TypeScript (AI-assisted systems projects) · Unit & Integration Testing · Peer Code Review · Git-Based CI/CD · GitHub / GitLab · Datadog · Agile Delivery · VS Code · JupyterLab · Antigravity · Claude Code · Codex · Gemini Code Assist · R, SAS, JMP

---

## Portfolio Principles

I am especially interested in AI and data systems that are:

- **Useful in real operational settings**
- **Reviewable and explainable**
- **Reliable under messy real-world data**
- **Statistically defensible**
- **Testable and maintainable**
- **Production-ready rather than demo-only**

My preferred approach is pragmatic: use GenAI where it adds value, use classical ML where it is stronger, and use deterministic validation wherever reliability matters.

---

## Connect

Please use the contact and social links in my GitHub profile sidebar.

Resume: [Download Aaron N Horvitz Resume (PDF)](./assets/Aaron-N-Horvitz-Resume.pdf)

GitHub: [github.com/AaronNHorvitz](https://github.com/AaronNHorvitz)

Isago AI: [github.com/IsagoAI](https://github.com/IsagoAI)

LinkedIn: [linkedin.com/in/aaron-horvitz-a666215](https://www.linkedin.com/in/aaron-horvitz-a666215)
