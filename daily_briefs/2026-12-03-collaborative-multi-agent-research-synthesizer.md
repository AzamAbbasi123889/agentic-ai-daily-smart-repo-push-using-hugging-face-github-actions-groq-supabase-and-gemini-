# Collaborative Multi‑Agent Research Synthesizer (CARS)

> An agentic web service that takes a user’s research question, orchestrates specialized LLM agents to search, retrieve, verify, and synthesize evidence, and returns a citation‑rich, fact‑checked summary. The MVP runs locally with free LLM APIs and open‑source vector stores.

**Date:** 2026-12-03 | **Category:** Agentic AI and Multi-Agent Systems | **Difficulty:** Intermediate | **Effort:** 5 days

**Build-it-yourself brief:** this factory produces the specification, not source code.

## 1. Problem statement

Students and professionals spend hours manually searching scholarly sources, evaluating credibility, and drafting literature summaries. Existing tools either rely on single‑step retrieval or expose users to hallucinated citations, leading to wasted time and misinformation.

### Target users

- Undergraduate/graduate students
- Researchers needing quick literature overviews
- Content creators preparing evidence‑backed articles

## 2. Unique angle

Combines a multi‑agent orchestration layer (LangGraph) with an evidence‑acquisition benchmark (InSite‑Bench) to automatically verify that each cited source actually contains the claimed fact, reducing hallucinations common in single‑agent summarizers.

## 3. MVP features and acceptance criteria

### Research Query Endpoint

Accepts a natural‑language research question and returns a task ID

- [ ] POST /research/query returns 202 and a UUID
- [ ] Task is persisted in Postgres with status 'queued'

### Agentic Orchestration Engine

LangGraph workflow that spawns Search, Retrieval, Validation, and Summarization agents

- [ ] All four agents execute in sequence for each task
- [ ] Workflow logs are stored in Neo4j as nodes/relationships

### Citation‑Verified Summary

Generates a concise summary with in‑text citations that have been cross‑checked against source snippets

- [ ] Returned summary contains at least one citation per major claim
- [ ] Each citation points to a source document whose snippet contains the exact quoted phrase

### Result Retrieval API

Pollable endpoint to fetch status and final output

- [ ] GET /research/status/{id} returns 'completed' after <2 min for typical queries
- [ ] GET /research/result/{id} returns JSON with fields: summary, citations, source_urls

## 4. Technology stack

- FastAPI – lightweight HTTP API for rapid prototyping
- LangChain – unified LLM wrapper for search and summarization
- LangGraph – explicit graph‑based orchestration of Search, Retrieval, Validation, and Summarization agents
- Open‑source LLM (e.g., Groq/Llama‑3‑8B) – free, low‑latency inference
- Neo4j – knowledge‑graph store of source documents and citation relationships
- Postgres + pgvector – dense vector store for semantic search of retrieved snippets
- Redis – short‑lived cache of intermediate agent outputs
- Docker – reproducible environment
- GitHub Actions – CI/CD pipeline
- OpenTelemetry – basic tracing of agent calls

## 5. Architecture

FastAPI receives a query, stores it, and triggers an asynchronous LangGraph workflow. The workflow writes intermediate artifacts to Redis (cache) and Neo4j (graph of sources and citation edges). When the workflow finishes, the result is persisted in Postgres and made available via result endpoints. OpenTelemetry traces each agent call for debugging and performance monitoring.

- **API Layer** — HTTP request handling, authentication (optional), task persistence
- **Orchestration Service** — Runs LangGraph DAG, coordinates async agent execution
- **Search Agent** — Uses SerpAPI (free tier) + LLM prompting to generate search queries and fetch URLs
- **Retrieval Agent** — Downloads HTML/PDF, extracts text, creates embeddings, stores in pgvector
- **Validation Agent** — Matches claim statements to retrieved snippets using semantic similarity; flags mismatches
- **Summarization Agent** — Generates final narrative with structured citations
- **Data Stores** — Postgres (tasks & results), Neo4j (source graph), Redis (cache)
- **Observability** — OpenTelemetry exporters to console/file

### Data flow

1. User POSTs query → API stores task → Orchestrator starts DAG → Search Agent returns URLs → Retrieval Agent downloads & embeds → Validation Agent cross‑checks claims → Summarization Agent creates summary → Result saved to Postgres → User GETs result

## 6. Data model

- **Task:** id (UUID), user_query (TEXT), status (ENUM), created_at (TIMESTAMP), completed_at (TIMESTAMP)
- **SourceDocument:** doc_id (UUID), url (TEXT), title (TEXT), full_text (TEXT), embedding (VECTOR)
- **Citation:** citation_id (UUID), task_id (FK), source_doc_id (FK), claim_text (TEXT), matched_snippet (TEXT)
- **SummaryResult:** task_id (FK), summary_markdown (TEXT), citations (JSON)

## 7. API contracts

| Method | Path | Purpose |
|---|---|---|
| POST | /research/query | Submit a natural‑language research question and receive a task identifier |
| GET | /research/status/{task_id} | Check processing status (queued, running, completed, failed) |
| GET | /research/result/{task_id} | Retrieve the final citation‑verified summary and source metadata |

## 8. Build milestones

### 1 — MVP Foundations

- [ ] Set up FastAPI skeleton with Docker
- [ ] Create PostgreSQL + Redis containers
- [ ] Implement Task model and POST /research/query endpoint

**Deliverable:** Working API that accepts queries and stores task records

### 1 — Agent Orchestration Core

- [ ] Add LangGraph DAG with placeholder agents
- [ ] Wire async task runner to trigger DAG
- [ ] Persist DAG state in Neo4j

**Deliverable:** End‑to‑end workflow that logs agent execution but returns mock summary

### 2 — Search & Retrieval Integration

- [ ] Integrate SerpAPI for web search
- [ ] Implement text extraction (BeautifulSoup / PyPDF)
- [ ] Store documents and embeddings in pgvector

**Deliverable:** Real URLs and document embeddings available to downstream agents

### 2 — Citation Validation & Summarization

- [ ] Build Validation Agent using cosine similarity over embeddings
- [ ] Create Summarization Agent with LLM prompting (citation placeholders)
- [ ] Connect agents in DAG and store final JSON result

**Deliverable:** Fully functional pipeline delivering citation‑verified summary

### 3 — Testing, Observability & Deployment

- [ ] Write unit & integration tests (pytest)
- [ ] Add OpenTelemetry tracing and basic Grafana dashboard
- [ ] Create GitHub Actions CI workflow
- [ ] Docker‑compose production stack (FastAPI, Postgres, Neo4j, Redis)

**Deliverable:** CI‑verified Docker image ready for cloud or local deployment


## 9. Evaluation plan

Targets to test, not claimed results.

- **Citation Precision:** Manual audit of 20 random summaries: count of citations whose matched snippet contains the claimed phrase / total citations Target: ≥ 90 %
- **Summary ROUGE‑L:** Compare generated summary against a human‑written abstract for a held‑out set of topics (using rouge_score library) Target: ≥ 0.55

## Testing checklist

- [ ] Unit tests for each FastAPI route (200/400 responses)
- [ ] Mocked LangGraph DAG tests verifying agent order
- [ ] Integration test that runs full pipeline on a sample query and asserts presence of ≥2 citations
- [ ] Load test with locust for 20 concurrent users measuring latency

## Deployment and setup

- [ ] Dockerfile builds a slim Python image (python:3.11‑slim)
- [ ] docker‑compose.yml defines services: api, postgres, neo4j, redis, otel‑collector
- [ ] GitHub Actions workflow builds image, runs tests, pushes to Docker Hub
- [ ] Deploy to Render (free tier) or Fly.io using the built image; environment variables for API keys are injected via secret store

## Prerequisites

- Python 3.10+
- Familiarity with FastAPI and async programming
- Basic understanding of LangChain/LangGraph concepts
- Introductory knowledge of graph databases (Neo4j)
- Experience with vector similarity search

## Safety and privacy

- No persistent storage of raw user‑provided queries beyond 24 h (auto‑purge task records)
- All external web fetches are sandboxed with timeout and size limits
- Sanitize HTML to prevent script injection before embedding
- GDPR‑compatible opt‑out endpoint to delete a task and its associated sources

## Learning outcomes

- Design and implement a graph‑structured multi‑agent workflow
- Integrate LLM‑driven web search with a persistent knowledge graph
- Apply citation‑validation techniques to mitigate hallucinations
- Deploy a full stack AI service with containerization and observability

## Stretch goals

- Add PDF upload support for closed‑access papers
- Introduce a React dashboard for real‑time task progress and interactive citation view
- Swap Groq LLM with a locally‑run Llama‑3 via vLLM for zero‑cost inference
- Enable multi‑turn conversational refinement of the summary

## Resume bullet — add real results after implementation

Designed and shipped a multi‑agent research synthesizer that autonomously searched the web, verified citations, and generated ROUGE‑L ≥ 0.55 summaries with ≤ $0.03 LLM cost per query (5‑day MVP, 100+ user tests)

## Interview questions

- Explain how LangGraph enforces deterministic execution order among agents and how you handled failures.
- Describe the process you used to verify that a citation actually supports a claim. What similarity metric and threshold did you choose?
- How does storing source documents in pgvector complement the Neo4j knowledge graph?
- What steps did you take to ensure user privacy when scraping external web pages?
- If the LLM starts hallucinating citations, how would you modify the pipeline to catch this automatically?

## Recent research to explore

Fetched from arXiv on this run; leads for further reading, not proof of originality.

- [MARS: Segment Anything via Correspondence Matching](http://arxiv.org/abs/2612.02457v1) — updated 2026-12-01.
  - Promptable segmentation tells a model where the target is but not what it looks like, so even correct point prompts can leak into the background or leave holes. We recast the task as correspondence matching and introduce MARS: each positive point becomes a visual prompt pairing its position with the

- [Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents](http://arxiv.org/abs/2612.02456v1) — updated 2026-12-01.
  - Agentic search enables agents to discover relevant sources and acquire evidence to support reasoning, planning, and decision-making. End-to-end evaluations combine these abilities, making failures after source discovery difficult to diagnose. As such, we introduce InSite-Bench, comprising 802 tasks 

- [GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion](http://arxiv.org/abs/2612.02454v1) — updated 2026-12-01.
  - Structured latent diffusion can now generate high fidelity single 3D object Gaussians, while practical scene-level counterparts remain limited in scope and fidelity. We present GaussianDiT, a framework for fast generation of indoor 3D Gaussian scenes via diffusion. We first learn a compact and struc

- [CohereWorld: Reinforcing Spatial and Long-Horizon Consistency in Interactive World Models](http://arxiv.org/abs/2612.02452v1) — updated 2026-12-01.
  - Interactive video world models often struggle to preserve scene identity and geometry across viewpoint changes and extended exploration. We present CohereWorld, a reinforcement learning post-training framework that introduces two complementary rewards for spatial and long-horizon consistency. The Cr

- [Let the Loop Decide: Training-Free Loop-Guided Caching for Looped Diffusion Transformers](http://arxiv.org/abs/2612.02451v1) — updated 2026-12-01.
  - Larger diffusion transformers (DiTs) generate higher-quality images at the cost of many more parameters. Looped DiTs avoid this by running a shared group of blocks several times per sampling step. However, their sampling remains slow, since every step runs the full network, including several passes 

- [RoCoCo: Role-Controllable Co-Generation of Video and 3D Motion for Two-Person Interactions](http://arxiv.org/abs/2612.02450v1) — updated 2026-12-01.
  - Animation of human characters and control of humanoid robots both require generative models of interaction. Generated interactions should adhere to input instructions, scene context, social norms and physical plausibility. While recent work has made great progress in human motion generation, generat

- [Sequence-Level Score Centering Stabilizes Off-Policy LLM Reinforcement Learning](http://arxiv.org/abs/2612.02448v1) — updated 2026-12-01.
  - Numerical differences between rollout and training engines introduce drift into language model reinforcement learning (RL) policy gradients. Score centering (SC) cancels this drift at the token level, where each step independently subtracts the expected score under the sampler. Sequence-level RL met

- [WASD: Writing Agents Steer Dreams](http://arxiv.org/abs/2612.02446v1) — updated 2026-12-01.
  - General-purpose agents offer strong spatial and task reasoning but are too slow for closed-loop control; robotic foundation models (RFMs) act at the control rate but struggle in out-of-distribution states. Combining them is a natural choice but requires a lightweight interface for agents to reliably


## Hugging Face optimization

- Status: failed_keep_original
- Model: openai/gpt-oss-120b:fastest
- Note: Client error '402 Payment Required' for url 'https://router.huggingface.co/v1/chat/completions' (Request ID: Root=1-6b10bed7-1c4d7fd6763b26fc0cdad855;3bd310af-5a6e-4757-a630-302820315f0e)
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402

Purchase pre-paid credits to continue using Inference Providers. Alternatively, subscribe to PRO to get monthly included credits.

---
Generated with Groq / openai/gpt-oss-120b. Verify assumptions and report only measured results.
