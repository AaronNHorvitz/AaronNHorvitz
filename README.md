![Aaron Horvitz GitHub Portfolio Banner](./assets/banner.svg)

## Featured Portfolio Projects

| Project | Focus | Technical Highlights |
|---|---|---|
| [CodingMage](https://github.com/AaronNHorvitz/CodingMage) | Rust-based multi-agent coding coordinator<br>*In development* | Developing a coordinator for supervised Claude Code implementation and independent Codex review. Includes isolated Git worktrees, deterministic checks, commit-bound review records, durable checkpoints, and an initial serial-campaign workflow. Parallel execution and broader interruption recovery remain in development. |
| [Labels On Tap](https://github.com/AaronNHorvitz/Labels-On-Tap) | ML-assisted alcohol-label verification<br>*Treasury interview project* | Built and publicly deployed a local-first alcohol-label verification prototype for a U.S. Department of the Treasury interview challenge focused on the Alcohol and Tobacco Tax and Trade Bureau (TTB). Integrated local docTR OCR, optional DistilRoBERTa evidence scoring, deterministic validation rules, and visual checks of government-warning typography. Implemented a FastAPI reviewer interface, automated tests, filesystem-backed batch processing with restart recovery, and Docker Compose deployment on AWS Lightsail. |
| [Agent Gatsby](https://github.com/AaronNHorvitz/Agent-Gatsby) | Local-first GenAI pipeline<br>*Treasury interview project* | Built for the U.S. Treasury's supplemental Great Gatsby job application requirement. Uses a deterministic state machine and open-weight models to coordinate evidence extraction, source-backed quotation and citation validation, bounded expansion passes, and configurable word-count checks, followed by Spanish and Mandarin translations. |
| [AdaptiveLASSO](https://github.com/AaronNHorvitz/AdaptiveLASSO) | Statistical computing<br>*Published on PyPI* | Developed and published a Python package implementing adaptive LASSO regression through a Statsmodels-style API. Includes automated tests for variable selection, penalty handling, and API behavior; documentation and a demonstration notebook; and a GitHub Actions workflow for testing, building, and publishing releases. |
| [LexiChess](https://github.com/AaronNHorvitz/LexiChess) | LLM benchmarking and interactive chess<br>*Backend MVP; web interface in development* | A chess tournament and evaluation platform for benchmarking LLMs, chess agents, and custom engines: reproducible match pipeline with deterministic legal-move validation, SQLite-backed game storage, tournament scheduling, Elo-style ratings, PGN exports, Stockfish analysis, and pluggable providers for local models. Includes a FastAPI live-broadcast interface with showmatch controls, moderation workflows, referee commentary, and human-vs-agent play. |
| [TopicMiner](https://github.com/AaronNHorvitz/TopicMiner) | Classical NLP email classification | Developed a modular Python toolkit for email preprocessing, topic discovery, and classification. Combines LDA and embedding-based clustering with Random Forest and XGBoost training, tuning, and evaluation utilities. Designed for narrow-taxonomy classification workflows using classical NLP and machine learning. |
| [iSignify](https://github.com/AaronNHorvitz/iSignify) | Bioinformatics prototype<br>*Developed for Google's Gemma 3n Impact Challenge* | Built a Python/FastAPI pipeline that compares target and background genomes to identify candidate DNA signature regions without a precomputed database. Includes FASTA preprocessing, k-mer comparison, and locally generated Gemma summaries of analysis counts and parameters. |

---

## Project Portfolio Narrative

### CodingMage
*Rust-based multi-agent coding coordinator · In development*

A coordinator for supervised Claude Code implementation and independent Codex review, so that the agent writing the code is never the agent approving it. Includes isolated Git worktrees, deterministic checks, commit-bound review records, durable checkpoints, and an initial serial-campaign workflow. Parallel execution and broader interruption recovery remain in development.

**Key themes:** multi-agent orchestration, independent review, isolated worktrees, deterministic gates, durable checkpoints, Rust.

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

LLMs · RAG · Agentic Workflows · LangGraph / MCP · Local-First Inference with Open-Weight Models · Synthetic Data Generation · Hallucination Controls · Human-in-the-Loop Review

### Machine Learning & Deep Learning

Scikit-Learn · PyTorch · XGBoost · Random Forests · CNNs · NLP (LDA, Word2Vec, Doc2Vec) · Gaussian Mixture Models

### Statistics & Forecasting

SARIMAX · auto-ARIMA · LOWESS · Survival Analysis · Regression and Shrinkage (adaptive LASSO) · ANOVA / Tukey · Experimental Design · Stratified Sampling

### Data Engineering

Python ETL · Pydantic Validation · SQL · Snowflake · Swagger / OpenAPI Integration · API Ingestion · FastAPI · Docker · SQLite · AWS

### Languages & Engineering Practice

Python · Rust · SQL · Linux · Unit Testing · Peer Code Review · Git-Based CI/CD · GitHub / GitLab · Datadog · Agile Delivery · VS Code · JupyterLab · Codex · Claude Code · Gemini Code Assist · R, SAS, JMP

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
