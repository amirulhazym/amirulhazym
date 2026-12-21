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

| Area | What I work on |
| --- | --- |
| Retrieval and agents | Bilingual document search, scoped tool calls and multi-turn conversations |
| Evaluation | Testing whether answers follow the evidence, when to refuse and what a second judge costs |
| Agent operations | Routing messages across isolated profiles, approval checks and recovery on a small VPS |
| Applications and data | Streaming APIs, responsive interfaces, model deployment and cloud data pipelines |

## Selected projects

### [Sovereign Agentic RAG](https://github.com/amirulhazym/sovereign-agentic-rag) · v3.2.2

**A document assistant for English and Bahasa Melayu.** I built the chat and trace interfaces, combined semantic and keyword search in Qdrant, and added a separate evaluation CLI. Users can open the passage behind an answer. Operators can inspect how the system selected it.

[Try the demo](https://sovereign-agentic-rag.vercel.app/chat) · [Architecture](https://github.com/amirulhazym/sovereign-agentic-rag#how-it-works) · [Evaluation code](https://github.com/amirulhazym/sovereign-agentic-rag/tree/main/eval)

<details>
<summary><strong>Two failures I tested and what changed</strong></summary>

- **Routing.** Adding “Hi” caused factual questions to bypass retrieval in 9 of 12 paired prompts. After the routing change, that fell to 0 of 12. The [broader regression study](https://github.com/amirulhazym/sovereign-agentic-rag#engineering-results) also exposed slower tail latency.
- **Evaluation.** In a [12-control pilot](https://github.com/amirulhazym/sovereign-agentic-rag/blob/main/docs/Benchmark-Notes.md) repeated three times, Gemini Decision 2 and JEV each matched 33/36 labels. A refusal rule corrected the same error in each run, bringing both final pipelines to 36/36.

</details>

### [Hermes](https://github.com/amirulhazym/hermes-agent-personal_assistant) · Multi-channel agent operations

I extended [Nous Research Hermes](https://github.com/NousResearch/hermes-agent) with routing for **eight isolated profiles** on a **1.9 GiB VPS**. My work covers WhatsApp routing, approval checks, scheduled jobs and release verification across a runtime also accessible through Telegram, web, mobile and CLI.

[Department routing](https://github.com/amirulhazym/hermes-agent-personal_assistant#live-multi-agent-department-architecture) · [CI history](https://github.com/amirulhazym/hermes-agent-personal_assistant/actions)

<details>
<summary><strong>How I keep conversations and actions separate</strong></summary>

- Resolve the destination profile before sending context to a model. Reject unknown mappings and restrict cross-profile handoffs.
- Require owner approval for sensitive actions and guard against repeating a handoff after a restart.
- Use SQLite FTS5 for searchable session history and check release files against a versioned manifest.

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
- **RAG & Evaluation:** Qdrant Hybrid (Dense + Sparse BM25 RRF), Pinecone, FAISS, FastEmbed ONNX, Cross-Encoder re-ranking, Parent-Child + Breadcrumb chunking, ONNX NLI, Gemini Decision 2 and JEV via OpenRouter, LLM judges and confidence cascades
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
