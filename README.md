![Aaron Horvitz GitHub Portfolio Banner](./assets/banner.svg)

## Featured Portfolio Projects

| Project | Focus | Technical Highlights |
|---|---|---|
| [AgentMage](https://github.com/AaronNHorvitz/AgentMage) | Local-first AI agent harness<br>*Pre-alpha / In development* | Developing a Rust-based, local-first AI agent harness with explicit authorization contracts and bounded workspace tools. Current work includes isolated read-only worker components and adversarial validation tests; integrated model workflows and cross-platform releases remain in development. |
| [CodingMage](https://github.com/AaronNHorvitz/CodingMage) | Rust-based multi-agent coding coordinator<br>*In development* | Developing a coordinator for supervised Claude Code implementation and independent Codex review. Includes isolated Git worktrees, deterministic checks, commit-bound review records, durable checkpoints, and an initial serial-campaign workflow. Parallel execution and broader interruption recovery remain in development. |
| [Labels On Tap](https://github.com/AaronNHorvitz/Labels-On-Tap) | ML-assisted alcohol-label verification<br>*Treasury interview project* | Built and publicly deployed a local-first alcohol-label verification prototype for a U.S. Department of the Treasury interview challenge focused on the Alcohol and Tobacco Tax and Trade Bureau (TTB). Integrated local docTR OCR, optional DistilRoBERTa evidence scoring, deterministic validation rules, and visual checks of government-warning typography. Implemented a FastAPI reviewer interface, automated tests, filesystem-backed batch processing with restart recovery, and Docker Compose deployment on AWS Lightsail. |
| [Agent Gatsby](https://github.com/AaronNHorvitz/Agent-Gatsby) | Local-first GenAI pipeline | Built for the U.S. Treasury's supplemental Great Gatsby job application requirement. Uses a deterministic state machine and open-weight models to coordinate evidence extraction, source-backed quotation and citation validation, bounded expansion passes, and configurable word-count checks, followed by Spanish and Mandarin translations. |
| [AdaptiveLASSO](https://github.com/AaronNHorvitz/AdaptiveLASSO) | Statistical computing<br>*Published on PyPI* | Developed and published a Python package implementing adaptive LASSO regression through a Statsmodels-style API. Includes automated tests for variable selection, penalty handling, and API behavior; documentation and a demonstration notebook; and a GitHub Actions workflow for testing, building, and publishing releases. |
| [LexiChess](https://github.com/AaronNHorvitz/LexiChess) | LLM benchmarking and interactive chess<br>*Backend MVP; web interface in development* | A chess tournament and evaluation platform for benchmarking LLMs, chess agents, and custom engines: reproducible match pipeline with deterministic legal-move validation, SQLite-backed game storage, tournament scheduling, Elo-style ratings, PGN exports, Stockfish analysis, and pluggable providers for local models. Includes a FastAPI live-broadcast interface with showmatch controls, moderation workflows, referee commentary, and human-vs-agent play. |
| [TopicMiner](https://github.com/AaronNHorvitz/TopicMiner) | Classical NLP email classification | Developed a modular Python toolkit for email preprocessing, topic discovery, and classification. Combines LDA and embedding-based clustering with Random Forest and XGBoost training, tuning, and evaluation utilities. Designed for narrow-taxonomy classification workflows using classical NLP and machine learning. |
| [iSignify](https://github.com/AaronNHorvitz/iSignify) | Bioinformatics prototype<br>*Developed for Google's Gemma 3n Impact Challenge* | Built a Python/FastAPI pipeline that compares target and background genomes to identify candidate DNA signature regions without a precomputed database. Includes FASTA preprocessing, k-mer comparison, and locally generated Gemma summaries of analysis counts and parameters. |
| [USTE](https://github.com/AaronNHorvitz/USTE) | Universal Spatial-Temporal Engine - Deterministic simulation architecture<br>*Design stage* | Designed the architecture and requirements for a planned Rust simulation kernel using procedural generation, event-sourced deviations, and reproducible replay. Defined numerical-reproducibility, persistence, and multiscale simulation contracts; implementation has not started. |

---

## Project Portfolio Narrative

### AgentMage

A portable, local-first AI agent that runs entirely on the user's own machine on any open-weight model, with no cloud dependency and no data leaving the device. The Rust runtime owns every effect: models propose actions, and deterministic gating, an independent verifier, an event-sourced journal, and operation-scoped credentials decide what actually happens. Built for professionals who hold information under a duty of confidentiality. Pre-release; source available under the Business Source License 1.1.

**Key themes:** local-first AI, open-weight models, deterministic verification, hardened runtime, Rust, confidentiality by design.

### CodingMage

A local multi-agent engineering coordinator that turns a suite of AI models into a development team with a chain of command: a lead that plans and assigns bounded work, isolated pods that implement, and an independent senior reviewer that signs off on the exact commit before integration. The coordinator is the only Git, merge, and credential authority, so long roadmaps run end to end without a human refereeing every step and without any agent acting on the outside world alone.

**Key themes:** multi-agent orchestration, verified results per token, deny-first permissions, deterministic review gates, restart-safe long builds.

### Agent Gatsby

A local-first AI pipeline built around deterministic workflow control. The project demonstrates how GenAI systems can be constrained, verified, and structured to reduce hallucination risk while still producing useful multilingual output.

**Key themes:** GenAI orchestration, deterministic verification, quote validation, local-first AI, bounded generation loops.

### Labels On Tap

A local-first AI verification and compliance system that combines deterministic string matching, OCR/NLP, and human-in-the-loop review. The project demonstrates how AI can assist regulatory triage while preserving auditability.

**Key themes:** compliance automation, OCR/NLP, FastAPI, Docker, deterministic matching, human review.

### LexiChess

A chess tournament and evaluation platform for benchmarking LLMs, chess agents, and custom engines. The project emphasizes reproducibility, legal-move validation, rating updates, persistent storage, and live interaction.

**Key themes:** LLM evaluation, agent benchmarking, SQLite, FastAPI, PGN exports, live broadcast tooling.

### TopicMiner

A modular Python toolkit for deterministic, high-volume email classification using classical NLP and machine learning methods. It is designed as an auditable alternative to LLM-based classification for narrow-taxonomy tasks.

**Key themes:** LDA, Word2Vec, Doc2Vec, K-Means, Random Forest, XGBoost, deterministic NLP.

### AdaptiveLASSO

A statistical computing project implementing adaptive LASSO in Python with a clean workflow inspired by Statsmodels. The project shows applied statistical modeling, packaging, testing, documentation, and reproducibility.

**Key themes:** regression, shrinkage, statistical computing, Python packaging, reproducible modeling.

### iSignify

A bioinformatics and AI pipeline focused on local/on-device interpretation and custom k-mer comparison for identifying unique genomic signatures across large datasets.

**Key themes:** private AI, bioinformatics, k-mer algorithms, local inference, computational efficiency.

### USTE — Universal Spatial-Temporal Engine

A deterministic, multiscale, event-sourced simulation kernel in Rust. It represents an entire universe as a seed, a rulebook, and a clock: compute only what matters at the present moment, store only what deviates from the rules, and replay any moment exactly. The founding trick of Elite and Starflight, rebuilt for modern hardware.

**Key themes:** deterministic simulation, event sourcing, procedural generation, Rust, replay verification, multiscale coordinates.

## Professional Background Snapshot

### IT Specialist (Artificial Intelligence), GS-15 — U.S. Department of the Treasury

AI engineering for Treasury business units.

### Gen AI Python Systems Engineer — PwC Advisory Services

Contributed to production-grade Generative AI systems and built modular Python pipeline components for enterprise AI delivery, including object-oriented pipeline architecture, complex data ingestion, Pydantic validation, unit testing, and peer-reviewed code delivery.

### Statistician / Data Scientist, GS-14 — IRS Research, Analytics, and Applied Statistics

Led and supported projects involving LLM/RAG interfaces, email classification, audit automation, executive briefings, forecasting, and Python ETL systems.

This work combined statistical modeling, automation, technical leadership, and communication with senior federal stakeholders.

### Data Scientist — McDermott International

Built forecasting systems, workforce planning models, Python statistical tooling, and automated executive reporting workflows.

Work included time-series forecasting, statistical learning, internal Python tool development, and applied statistics training.

### Data Scientist — Avangard Innovative

Developed computer vision models, real-time predictive modeling systems, API normalization workflows, and statistical process analysis tools.

Work included CNN image classification, sensor-data modeling, API-driven normalization, ANOVA/Tukey testing, SQL, and time-series forecasting.

---

## Technical Stack

### Languages & Core Tools

Python · SQL · Linux · GitHub · GitLab · VS Code · JupyterLab

### Data Science & Machine Learning

Pandas · NumPy · Scikit-Learn · Statsmodels · PyTorch · XGBoost · Random Forests · LDA · Word2Vec · Doc2Vec

### GenAI & Engineering

LLMs · RAG · Agentic Workflows · FastAPI · Docker · Pydantic · SQLite · Local-First AI · Human-in-the-Loop Review

### Statistical Methods

Time Series · SARIMAX · LOWESS · Regression · Classification · Multivariate Analysis · Forecasting · Shrinkage Methods

### Engineering Practices

Unit Testing · Code Review · Modular Architecture · ETL Automation · Data Validation · Reproducible Workflows · Documentation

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

GitHub: [github.com/AaronNHorvitz](https://github.com/AaronNHorvitz)

LinkedIn: [linkedin.com/in/aaron-horvitz-a666215](https://www.linkedin.com/in/aaron-horvitz-a666215)

Resume: [Download Resume](./assets/Aaron-Horvitz-Resume.pdf)
