<div align="center">

# Amirulhazym

### Applied AI Engineer · Agentic RAG · AI Agent Harness Engineering

*B.Eng. (Electrical - Electronics), Major in Computer Engineering · Universiti Teknologi Malaysia (UTM)*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-amirulhazym-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/amirulhazym)
[![Email](https://img.shields.io/badge/Email-amirulhazym%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:amirulhazym@gmail.com)
[![Location](https://img.shields.io/badge/Selangor%2C%20MY%20%7C%20Global%20Remote-2EA043?style=for-the-badge)](#)

<br/>

> **Observe · Vision · Improvise**

> Observe the world on how it's done,
> Set a vision on how to achieve similar,
> Improvise on how to achieve better.

</div>

<br/>

I'm **Amirulhazym**, an `<AI(m)>bitious` Applied AI Engineer with a creative design background who builds end-to-end AI systems through `#LearnbyDoing`. I work iteratively from **Self-Research -> POC -> MVP -> Enhancement**, pairing detail-oriented architecture with result-oriented execution under real operational constraints (cost, latency, RAM, and safety). From 2025 cloud AI, MLOps, and serverless data pipelines to 2026 bilingual Agentic RAG and 24/7 multi-channel AI agent operations, I focus on turning open-ended problems into working, testable software.

---

## Core Engineering Focus

| Engineering Pillar | General Capability | Specific Systems & Tools Shipped (2025-2026) |
| :--- | :--- | :--- |
| **Retrieval & Agentic AI Systems** | Designing grounded RAG workflows, hybrid retrieval pipelines, bounded agent orchestration, and automated evaluation suites | [`sovereign-agentic-rag`](https://github.com/amirulhazym/sovereign-agentic-rag) v3.1.1 (Qdrant Hybrid Dense + Sparse BM25 RRF, Parent-Child + Breadcrumb chunking, ONNX Cross-Encoder, LangGraph bounded retries, DeepSeek V4.1 prefix caching + Ollama `Qwen3.8-4B`, 3-judge confidence-cascaded evaluation pipeline); [`malay-qa-bot-rag`](https://github.com/amirulhazym/malay-qa-bot-rag) (Pinecone, FAISS, RAGAs) |
| **AI Agent Harness & Operations** | Extending and hardening model-agnostic agent runtimes for 24/7 multi-channel reliability under strict RAM, cost, and safety boundaries | [`hermes-agent-personal_assistant`](https://github.com/amirulhazym/hermes-agent-personal_assistant) (Nous Research Hermes `v0.21.0` on `1.9 GiB RAM` VPS, Telegram/WhatsApp/CLI, SQLite FTS5 `1,983+` sessions, `13` scheduled jobs, `300s` HITL approvals, atomic state writes, 3-job CI with `328` standalone pytest + `105` unittest + `695`-file SHA-256 manifest, Tier 2 multi-agent `router/` Slice v1 with `18` security tests) |
| **Full-Stack AI Apps & APIs** | Building end-to-end user workspaces, typed streaming APIs, and contract-tested client/server architectures | Python, FastAPI, Typed SSE, Pydantic v2, Next.js 15, TypeScript, Tailwind CSS, SQLite, Vitest, Pytest, `BroadcastChannel` real-time `/chat` <-> `/studio` sync |
| **ML, MLOps & Cloud Data Pipelines** | Training explainable tabular/NLP models, automating large-scale data pipelines, and shipping containerized CI/CD workflows | [`realtime-fraud-detection-api`](https://github.com/amirulhazym/realtime-fraud-detection-api) (XGBoost + SMOTE + SHAP, AWS Lambda/SAM/S3), [`mlops-automated-pipeline`](https://github.com/amirulhazym/mlops-automated-pipeline) (6.3M-row PySpark, MLflow, DVC/S3, Evidently, Prometheus/Grafana), [`gcp-serverless-etl-pipeline`](https://github.com/amirulhazym/gcp-serverless-etl-pipeline) (GCS -> Eventarc -> Cloud Functions -> BigQuery), [`gcp-vision.api-ocr`](https://github.com/amirulhazym/gcp-vision.api-ocr), [`sentiment-analysis-api`](https://github.com/amirulhazym/sentiment-analysis-api), Docker Compose, GitHub Actions |

---

## Flagship 2026 Projects Built

### 1. [Sovereign Hybrid Agentic RAG Platform (`sovereign-agentic-rag` v3.1.1)](https://github.com/amirulhazym/sovereign-agentic-rag)

![Local Speedup](https://img.shields.io/badge/Local%20CPU-12.6x%20Faster%20(24.6s)-2EA043?style=flat-square)
![Cloud Speedup](https://img.shields.io/badge/DeepSeek%20V4.1-4.2s%20%7C%2072%25--84%25%20Cache-356AC3?style=flat-square)
![Citations](https://img.shields.io/badge/Citations%20%26%20Refusal-100%25%20Verified-0E8A16?style=flat-square)
![Eval Cascade](https://img.shields.io/badge/3--Judge%20Eval-Kappa%201.000%20%7C%20--19.7%25%20Cost-6F42C1?style=flat-square)
![CI](https://img.shields.io/badge/CI%20Tests-99%20Passing-2EA043?style=flat-square)

Private, bilingual (**EN / BM / code-switching**), local-first Agentic RAG platform built for air-gapped sovereignty and prefix-cached cloud speed, pairing a clean `/chat` executive workspace with a glass-box `/studio` developer trace & evaluation console.

<details>
<summary><b>Inspect Full Architecture & Verified v3.1.1 Benchmarks</b></summary>

- **Dual-Mode Sovereignty & Speed:** Cuts air-gapped CPU median latency **12.6x** (`310.6s -> 24.6s` on Ollama `Qwen3.8-4B` + FastEmbed ONNX) and achieves **`4.2s` median (`73.4x` faster)** with **`72%-84%` live DeepSeek V4.1 prefix cache hits** in cloud mode; strict `collection_id` isolation & zero-web-fallback.
- **High-Precision Retrieval & Bounded Control Flow:** Async `PyMuPDF4LLM` `ParentChunk`/`ChildChunk` + `Breadcrumb` ingestion -> Qdrant Hybrid Search (`BAAI/bge-m3` + BM25 RRF, **`1.000` context precision**) -> ONNX Cross-Encoder re-ranking -> bounded LangGraph state machine (`max_retries=2`) with history-aware multi-turn follow-ups, adaptive cross-collection fallback, **`10/10` verified `[doc_id:pX]` citations**, and **`2/2` unanswerable refusals on a 12-query evaluation suite (zero hallucinations)**.
- **Full-Stack UX & 3-Judge Confidence Cascade:** Separated `/chat` and `/studio` Next.js 15 surfaces with real-time `BroadcastChannel` sync over Typed FastAPI SSE (**`99` passing CI tests**), plus a decoupled evaluation pipeline (`LocalNLIVerifier` ONNX, `TypeSafeJEVEvaluator`, `DeepSeekLLMJudge`) delivering **`100%` pass rate**, **Cohen's Kappa `1.000`**, and **`19.7%` cloud eval cost savings (`1.80x` local speedup)**.
- *Direct architectural evolution of my 2025 multilingual RAG project ([`malay-qa-bot-rag`](https://github.com/amirulhazym/malay-qa-bot-rag)).*

</details>

---

### 2. [Hermes: AI Agent Harness & Multi-Channel Operations (`hermes-agent-personal_assistant`)](https://github.com/amirulhazym/hermes-agent-personal_assistant)

![Runtime](https://img.shields.io/badge/Hermes-v0.21.0%20%7C%20MIT-356AC3?style=flat-square)
![Live Scale](https://img.shields.io/badge/SQLite%20FTS5-1%2C983%2B%20Sessions%20%7C%2013%20Cron-003B57?style=flat-square)
![CI Gates](https://img.shields.io/badge/3--Job%20CI-test%20%7C%20pytest%20%7C%20695--File%20Guards-2EA043?style=flat-square)
![Router Slice](https://img.shields.io/badge/Multi--Agent%20Router-Slice%20v1%20%7C%2018%20Security%20Tests-6F42C1?style=flat-square)

Model-agnostic AI agent runtime (Nous Research Hermes) extended and hardened into a 24/7 multi-channel operations harness across **Telegram, WhatsApp (local Baileys bridge), and CLI** on a `1.9 GiB RAM` VPS since June 2026.

<details>
<summary><b>Inspect Harness Capabilities, 3-Job CI & Multi-Agent Router Slice v1</b></summary>

- **24/7 Operational Dogfooding:** Continuously operated on real daily workflows with tangible failure cost (`1,983+` SQLite FTS5 sessions, `13` active scheduled jobs, `9` modular plugins, `112` skill definitions [`29` project-specific], `125` automation scripts, `context7` MCP).
- **Governance, Reliability & 3-Job CI:** Fail-closed allowlist & LID/JID session-resume checks, `300s` HITL approvals, atomic state writes with `.bak1/.bak2/.bak3` rotation, `AGENTS.md` v4 exact-SHA release promotion, and 3 parallel GitHub Actions CI jobs (`105` deterministic `unittest` + `328` standalone `pytest` tests + `secret-scan`/`pii-review`/`695`-file SHA-256 manifest guards).
- **Multi-Agent Department Router (Slice v1 Verified):** Standalone Pydantic v2 package (`config/departments.example.yaml`, `router/registry.py`, `router/handoff.py`, **`18` unit & negative security tests**, public ADR) enforcing fail-closed pre-prompt JID mapping, recursive Zero Raw JID rejection (`@g.us`/`@lid`), `origin != target`, `depth <= 2`, restart-safe `sha256` idempotency, and `blocked_awaiting_owner_approval` gates.

</details>

---

## Applied AI, ML & Cloud Foundations (2025)

| Project | Verified Engineering Highlights | Core Stack |
| :--- | :--- | :--- |
| **[Serverless Fraud Detection API](https://github.com/amirulhazym/realtime-fraud-detection-api)** | Imbalanced XGBoost + SMOTE (`98.12%` recall, `76.32%` precision, `F1 0.8586`); bypassed AWS Lambda 250MB limit via dynamic S3 model-loading; EC2 SHAP explainability + Streamlit UI. | Python, FastAPI, XGBoost, Docker, AWS Lambda/SAM/S3, SHAP |
| **[Automated Fraud MLOps Pipeline](https://github.com/amirulhazym/mlops-automated-pipeline)** | 6.3M-row PySpark ETL + MLflow champion XGBoost (`F1 0.888` vs. TF MLP `0.837`); DVC/S3 data versioning, GitHub Actions CI/CD, Evidently + Prometheus/Grafana drift monitoring. | PySpark, MLflow, DVC/S3, GitHub Actions, Docker, Evidently |
| **[Multilingual E-Commerce RAG](https://github.com/amirulhazym/malay-qa-bot-rag)** | Bilingual `v1 -> v2` RAG foundation (FAISS/FLAN-T5 -> decoupled FastAPI + Pinecone + Cross-Encoder + RAGAs) that evolved into `sovereign-agentic-rag`. | FastAPI, Streamlit, LangChain, Pinecone, Cross-Encoder, RAGAs |
| **[GCP Serverless ETL Pipeline](https://github.com/amirulhazym/gcp-serverless-etl-pipeline)** | Event-driven data ingestion: GCS upload -> Eventarc -> Gen 2 Cloud Function -> Pandas transformation -> BigQuery warehouse load. | Python, GCP Cloud Functions, GCS, Eventarc, BigQuery |
| **[GCP Vision OCR](https://github.com/amirulhazym/gcp-vision.api-ocr)** & **[RoBERTa Sentiment](https://github.com/amirulhazym/sentiment-analysis-api)** | Applied CV/NLP utilities: GCP Vision `document_text_detection` extractor & fine-tuned `twitter-roberta-base-sentiment` web app. | Python, Transformers, GCP Vision API, Streamlit |

---

## Technical Stack

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square" />
  <img src="https://img.shields.io/badge/SQLite%20FTS5-003B57?style=flat-square&logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/Pydantic%20v2-E92063?style=flat-square&logo=pydantic&logoColor=white" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" />
  <img src="https://img.shields.io/badge/XGBoost%20%2B%20SHAP-150458?style=flat-square" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/GCP%20BigQuery-4285F4?style=flat-square&logo=googlecloud&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux%20%2F%20systemd-FCC624?style=flat-square&logo=linux&logoColor=black" />
</p>

- **Agentic AI & Harness:** LangGraph, LangChain, multi-step state machines, tool/function calling, MCP, plugins & lifecycle hooks, SQLite FTS5, fail-closed routing & HITL approvals
- **RAG & Evaluation:** Qdrant Hybrid (Dense + Sparse BM25 RRF), Pinecone, FAISS, FastEmbed ONNX, Cross-Encoder re-ranking, Parent-Child + Breadcrumb chunking, RAGAs-style & Confidence-Cascaded Evaluation Pipelines (ONNX NLI, TypeSafe JEV, LLM-as-a-Judge)
- **Backend, Data & MLOps:** Python, FastAPI, Typed SSE, REST APIs, SQL (SQLite/FTS5, BigQuery), PySpark, Pandas, Scikit-learn, XGBoost, SMOTE, SHAP, MLflow, DVC, Evidently AI, Docker Compose, GitHub Actions

---

## GitHub Activity & Language Metrics

<div align="center">

<img height="170em" src="https://github-readme-stats.vercel.app/api?username=amirulhazym&show_icons=true&hide_border=true&bg_color=00000000&title_color=356AC3&icon_color=356AC3&text_color=768390&rank_icon=github" alt="Amirulhazym GitHub Stats" />
<img height="170em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=amirulhazym&layout=compact&langs_count=6&hide=html,jupyter%20notebook&hide_border=true&bg_color=00000000&title_color=356AC3&text_color=768390" alt="Amirulhazym Top Languages" />

<br/>

<img src="https://streak-stats.demolab.com/?user=amirulhazym&hide_border=true&background=00000000&ring=356AC3&fire=356AC3&currStreakLabel=356AC3&sideLabels=768390&currStreakNum=768390&sideNums=768390&dates=768390" alt="Amirulhazym GitHub Streak" />

</div>

---

## Education & Certifications

- **Bachelor of Engineering (Electrical - Electronics), Major in Computer Engineering** · Universiti Teknologi Malaysia *(2025)* | *FYP: Enabling Smart Faculty Systems Through the Integration of AI*
- **Generative and Agentic AI** · Saïd Business School, University of Oxford / Coursera *(Nov 2025)*
- **Generative AI with Large Language Models** · DeepLearning.AI & AWS / Coursera *(Sep 2025)*
- **Supervised Machine Learning: Regression and Classification** · DeepLearning.AI / Coursera *(Aug 2025)*
- **AWS Cloud Technical Essentials** · AWS / Coursera *(Jul 2025)* · **IBM Python for Data Science, AI & Development** *(May 2025)*

---

<div align="center">
<sub>Open to Applied AI Engineer, AI Solution Engineer, and GenAI Engineer roles (Kuala Lumpur / Selangor or Global Remote). Connect on <a href="https://linkedin.com/in/amirulhazym">LinkedIn</a> or via <a href="mailto:amirulhazym@gmail.com">email</a>.</sub>
</div>
