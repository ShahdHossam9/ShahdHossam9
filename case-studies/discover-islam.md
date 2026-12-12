# Case Study: Discover Islam — Production AI Engine

**Role:** AI & Data Science Engineer (RAG, Multi-Agent Systems, Guardrails & Speech/Video AI)  
**Repository Status:** Private Production Codebase  
**Live Deployments:**
- **Web Platform:** https://discoverislamway.com
- **Android (Google Play):** https://play.google.com/store/apps/details?id=com.app.islamicappp
- **iOS (App Store):** https://apps.apple.com/us/app/islam-app/id6844071323

---

## Project Overview

**Discover Islam** is a multilingual Islamic dialogue, Q&A, and educational platform deployed across Web, Android, and iOS. The AI backend powers grounded religious Q&A, citation-verified scripture retrieval, multi-agent safety moderation, automated scholar handoff, meeting summarization, and multilingual educational video generation.

*(Source code remains private to respect production intellectual property; this document summarizes my engineering contributions.)*

---

## My AI Engineering Contributions

### 1. Hybrid RAG Architecture & Fail-Closed Grounding (`Python` · `FastAPI`)
- Designed and refined a **Hybrid Retrieval-Augmented Generation (RAG)** pipeline combining:
  - **Semantic Vector Search** over vetted `approved` knowledge chunks.
  - **Lexical BM25 Search** tailored with Arabic unicode/diacritic normalization, Alef/Ta-Marbuta normalization, definite-article handling, and direct scripture reference matching.
  - **Result Fusion:** Supports **Reciprocal Rank Fusion (RRF)** and weighted consensus fusion with confidence-threshold gating.
- Implemented **Approved Q&A priority matching** (`approved_qa`) to serve scholar-verified responses directly when high-confidence matches exist.
- Built **post-generation grounding verification** requiring `[S1]` citation tags and triggering constrained regeneration or mandatory human-preacher escalation (`connect_to_preacher`) when confidence is insufficient.

### 2. Multi-Agent Orchestration & Multi-LLM-as-Judge Guardrails
- Implemented a **Multi-LLM-as-Judge** verification graph with deterministic checks, safety/red-team evaluation, and fail-closed aggregation.
- Built and integrated domain-specialized agents and routing:
  - **`QuestionRouterAgent`** for topic-based routing (directing Quran, Hadith/Seerah, Tafsir, and Fundamentals inquiries accurately).
  - **`quran_agent` & `tafsir_agent`** featuring a **local 114-surah Al-Muyassar Tafsir store** alongside authoritative Al-Azhar / Ministry of Awqaf references.
  - **`hadith_agent`** with canonical reference validation and **`fundamentals_agent`** backed by a read-only whitelisted **`ApprovedQADatabaseTool`**.
- Added **`MultiOpinionGuard`** for deterministic handling of topics with multiple authentic scholarly answers, plus safety-intent fallbacks and **Langfuse** observability tracing.

### 3. Multilingual Support & Automated Verification
- Completed **5-language support** (`Arabic`, `English`, `French`, `Hindi`, `Chinese`) across system prompts, Tafsir resolution, and output language-consistency guardrails.
- Authored E2E verification test suites and structured JSON multi-judge evaluation reports.

### 4. AI Meetings, Speech-to-Text & Video Narration Pipelines
- Built **Speech-to-Text meeting summarization** endpoints (`POST`/`GET`) to automatically transcribe and summarize sessions.
- Integrated **Google Meet scheduling & link generation** with the preacher booking and AI scholar-matching handoff workflow (`Laravel` API integration).
- Implemented automated **multilingual (Arabic, English, French) narrated educational video generation** with proper Arabic RTL slide shaping, opening hook slides, and voiceover narration.

---

[← Back to GitHub Profile](../README.md)
