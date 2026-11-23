# Curriculum Gap Navigator

> An agentic web service that ingests a course syllabus and a student’s known topics, builds a concept graph, identifies prerequisite gaps, and generates a personalized study plan with open‑access resources. Combines LangChain for document parsing, LangGraph for workflow orchestration, and CrewAI for coordinated agents.

**Date:** 2026-11-23 | **Category:** LangChain, LangGraph and CrewAI | **Difficulty:** Intermediate | **Effort:** 7 days

**Build-it-yourself brief:** this factory produces the specification, not source code.

## 1. Problem statement

Students often enroll in advanced courses without a clear view of missing prerequisite concepts, leading to frustration and poor performance. Existing tools either provide static study guides or generic recommendation engines, lacking a dynamic, syllabus‑aware gap analysis that respects privacy and personal learning history.

### Target users

- University students
- Self‑learners tackling MOOCs
- Corporate training managers

## 2. Unique angle

Leverages a hybrid vector‑graph knowledge base to compare a course’s concept hierarchy with an individual’s knowledge profile, producing a fine‑grained gap report and curated learning path—all processed locally with optional user‑controlled data retention.

## 3. MVP features and acceptance criteria

### Syllabus Ingestion

Upload a PDF syllabus; system extracts headings, topics, and builds a Neo4j concept graph with vector embeddings for semantic search.

- [ ] PDF of up to 200 pages accepted
- [ ] Extraction yields ≥90% of headings (manual spot‑check)
- [ ] Concept nodes stored in Neo4j with embeddings persisted in pgvector

### Student Knowledge Profile

User provides a list of known concepts (free‑form text or previous course codes); system normalizes to graph nodes.

- [ ] Profile API accepts JSON list of strings
- [ ] All entries mapped to existing concept nodes or flagged as unknown

### Gap Analysis Agent

Compares syllabus graph against student profile, identifies missing prerequisite concepts, ranks by importance.

- [ ] API returns a JSON report with missing concepts sorted
- [ ] Reported gaps cover ≥80% of prerequisite edges (manual verification)

### Study Plan Generator

For each gap, retrieves up to three open‑access resources (videos, articles) using a local metadata store and returns a structured plan.

- [ ] Each missing concept linked to ≥1 resource
- [ ] Study plan JSON validates against provided schema

## 4. Technology stack

- Python – core language for rapid prototyping
- FastAPI – lightweight, async REST layer
- LangChain – PDF loading, chunking, and embedding with Sentence‑Transformers
- LangGraph – declarative workflow graph for orchestrating multi‑agent steps
- CrewAI – defines specialized agents (Parser, Profile, Gap, Planner) and their collaboration
- PostgreSQL + pgvector – persistent metadata and dense vector store
- Neo4j – concept graph with relationships (prerequisite, related)
- Docker – reproducible containerization
- GitHub Actions – CI/CD pipeline with linting and tests
- OpenTelemetry – tracing of agent calls for observability

## 5. Architecture

FastAPI acts as the entry point, delegating to a LangGraph workflow that orchestrates CrewAI agents. PDF parsing and embedding are handled by LangChain; concepts are persisted in Neo4j, while dense vectors live in PostgreSQL‑pgvector. OpenTelemetry records each agent step for debugging and performance monitoring.

- **API Gateway (FastAPI)** — Expose HTTP endpoints, handle authentication, and trigger workflows
- **LangGraph Orchestrator** — Define the directed acyclic graph of steps: parse → profile → gap → plan
- **CrewAI Crew** — Encapsulate specialized agents (ParserAgent, ProfileAgent, GapAgent, PlannerAgent) that invoke LLMs via OpenAI/Groq
- **LangChain Retriever** — Chunk syllabus PDF, embed chunks, store/retrieve via pgvector
- **Neo4j Knowledge Graph** — Store concepts and prerequisite edges, support graph queries
- **PostgreSQL + pgvector** — Persist metadata and dense embeddings for fast similarity search
- **OpenTelemetry Collector** — Collect traces and metrics from all services

### Data flow

1. User uploads syllabus PDF → FastAPI stores file → ParserAgent (LangChain) extracts concepts → concepts persisted in Neo4j & vectors in pgvector
2. User submits knowledge profile → ProfileAgent normalizes entries → GapAgent queries Neo4j to compute missing prerequisites → PlannerAgent fetches resources and assembles study plan → FastAPI returns JSON

## 6. Data model

- **Syllabus:** id (UUID), title (text), uploaded_at (timestamp)
- **Concept:** id (UUID), name (text), description (text), embedding (vector)
- **Prerequisite:** source_concept_id (FK), target_concept_id (FK), type (enum: prerequisite, related)
- **StudentProfile:** id (UUID), user_id (text), known_concept_ids (array<UUID>), created_at (timestamp)
- **GapReport:** id (UUID), student_profile_id (FK), syllabus_id (FK), missing_concept_ids (array<UUID>), generated_at (timestamp)
- **Resource:** id (UUID), concept_id (FK), title (text), url (text), type (enum: video, article, tutorial)

## 7. API contracts

| Method | Path | Purpose |
|---|---|---|
| POST | /syllabus | Upload a course syllabus PDF |
| POST | /profile | Submit student's known concepts |
| GET | /gap-report/{studen_id}/{syllabus_id} | Retrieve computed gap analysis |
| GET | /study-plan/{studen_id}/{syllabus_id} | Get personalized study plan |

## 8. Build milestones

### 1 — Project scaffolding & data stores

- [ ] Initialize Git repo, Docker compose, FastAPI skeleton
- [ ] Set up PostgreSQL with pgvector extension
- [ ] Deploy Neo4j container
- [ ] Add CI pipeline

**Deliverable:** Running API server with empty endpoints

### 2 — Syllabus parsing & concept graph

- [ ] Integrate LangChain PDF loader
- [ ] Create ParserAgent to emit concepts
- [ ] Persist concepts in Neo4j & embeddings in pgvector

**Deliverable:** POST /syllabus successfully creates concept graph

### 3 — Student profile handling

- [ ] Design profile schema
- [ ] Implement ProfileAgent for normalization
- [ ] Add POST /profile endpoint

**Deliverable:** Student knowledge profile stored and queryable

### 4 — Gap analysis workflow

- [ ] Model LangGraph DAG (parse→profile→gap)
- [ ] Implement GapAgent using Neo4j traversal & LLM reasoning
- [ ] Expose GET /gap-report

**Deliverable:** Accurate missing‑concept report

### 5 — Study plan generation & polish

- [ ] Create PlannerAgent to fetch resources from local metadata store
- [ ] Add GET /study-plan endpoint
- [ ] Write OpenTelemetry instrumentation
- [ ] Run end‑to‑end tests

**Deliverable:** Fully functional MVP with documentation


## 9. Evaluation plan

Targets to test, not claimed results.

- **Concept extraction recall:** Manual audit of 20 random syllabi vs extracted concepts Target: ≥90%
- **Gap relevance score:** User rating (1‑5) on 30 pilot students Target: ≥4.0
- **API latency (95th percentile):** Locust load test with 10 concurrent users Target: <2 seconds
- **LLM token cost per request:** Sum tokens from OpenAI/Groq logs Target: <1500 tokens

## Testing checklist

- [ ] Unit tests for each CrewAI agent (pytest)
- [ ] Integration tests for LangGraph workflow (mock LLM responses)
- [ ] Contract tests for API endpoints (status codes, schema validation)
- [ ] Load test using Locust (10 concurrent users for 5 minutes)
- [ ] Security tests: input sanitization, file size limits, rate limiting

## Deployment and setup

- [ ] Dockerize each service (FastAPI, PostgreSQL, Neo4j)
- [ ] Compose file for local dev and production
- [ ] GitHub Actions workflow: lint → test → build images → push to Docker Hub → deploy to Render (free tier)
- [ ] Configure environment variables for LLM API keys with GitHub Secrets
- [ ] Enable OpenTelemetry exporter to a free Grafana Cloud instance

## Prerequisites

- Python 3.10+
- Basic FastAPI development
- Familiarity with LLM prompting
- Introductory knowledge of graph databases (Neo4j)
- Understanding of vector embeddings

## Safety and privacy

- All user uploads stored in a temporary volume and automatically deleted after 24 h
- No third‑party analytics; only anonymized OpenTelemetry metrics are sent
- LLM calls are made via server‑side API keys; prompts never contain raw student data beyond concept names
- Compliant with GDPR – provide endpoint DELETE /profile/{id} to erase all personal data

## Learning outcomes

- Design and implement a multi‑agent system using CrewAI
- Compose LangGraph workflows to coordinate LLM agents
- Integrate LangChain document loaders with pgvector retrieval
- Model domain concepts in Neo4j and query prerequisite paths
- Expose a production‑grade FastAPI service with OpenTelemetry tracing

## Stretch goals

- Add multimodal lecture video summarization (LangChain + Whisper) to enrich resources
- Integrate external open‑access APIs (YouTube, arXiv) for dynamic resource discovery
- Implement incremental learning: continuously refine the concept graph from user feedback
- Deploy a lightweight React dashboard for interactive visualisation of the concept graph

## Resume bullet — add real results after implementation

Designed and delivered a multi‑agent curriculum‑gap analysis platform (LangChain + LangGraph + CrewAI) that parses course syllabi, identifies missing prerequisites for individual learners, and generates personalized study plans; achieved >90% extraction recall and sub‑2‑second response times in production.

## Interview questions

- Explain how LangGraph differs from a simple sequential function call and why it suits multi‑agent orchestration.
- Describe the role of CrewAI in this project and how you defined agent responsibilities.
- How does the hybrid vector‑graph store improve gap detection compared to pure vector search?
- What strategies did you employ to keep LLM token usage low while maintaining answer quality?
- How would you extend the system to handle non‑English syllabi?

## Recent research to explore

Fetched from arXiv on this run; leads for further reading, not proof of originality.

- [Optimal Linear Regression Without a Variance](http://arxiv.org/abs/2611.27983v1) — updated 2026-11-20.
  - We study high-probability linear regression in the infinite variance regime, wherecthe regression noise has only a finite conditional $α$-moment $ν$ for some unknown $α\in(1,2)$, and the covariates may only have finite moments up to a given order (e.g., 4th moment). We give a black-box reduction tha

- [A Methodologically Rigorous Benchmark of Linear Regression,RNN, and LSTM for S&P 500 Forecasting:Identifying Sources of Performance Inflation in Financial DeepLearning](http://arxiv.org/abs/2611.27978v1) — updated 2026-11-20.
  - This study examines one-day-ahead forecasting of the S&P 500 closing level using a 2006-2025 dataset that includes fundamental price data, macroeconomic indicators, and engineered technical features. We benchmark three model families, namely linear regression, vanilla recurrent neural networks (RNN)

- [MemOnce: A Scalable Memory Architecture for Large Language Models](http://arxiv.org/abs/2611.27973v1) — updated 2026-11-20.
  - Deploying large language models (LLMs) in long-horizon and continual interactions requires maintaining reusable memory states for future inference, posing challenges for existing architectures. Standard Transformers accumulate layer-wise, token-level KV caches, incurring linear GPU memory growth and

- [On the Complete Feature Set for ADHD Classification in Children and Adolescents Based on EEG Signals](http://arxiv.org/abs/2611.27970v1) — updated 2026-11-20.
  - Attention-deficit/hyperactivity disorder is a neurodevelopmental condition that can affect attention, activity and impulse control. Electroencephalography (EEG) records brain activity as children and adolescents perform cognitive tasks. However, comparing features derived from these recordings requi

- [Non-penetrating World Models](http://arxiv.org/abs/2611.27963v1) — updated 2026-11-20.
  - We study a new problem of preventing object penetration in interactive video world models. To understand how existing models handle this, we introduce NoPeBench, a benchmark that evaluates how world models respond to physical obstacles. Our evaluation reveals that none of the open-source models can 

- [Model Carving: Training Transformers That Optimize Their Own Topology](http://arxiv.org/abs/2611.27962v1) — updated 2026-11-20.
  - Machine learning has largely kept separate the choice of architecture and the process of training. A classic Transformer, for instance, trains a fixed set of attention and MLP sublayers at every layer, in the same order, and optimizes the weights within. This uniformity is a convention rather than a

- [Ranking-Preserving Coreset Selection for Efficient Evolutionary Hyperparameter Optimization](http://arxiv.org/abs/2611.27959v1) — updated 2026-11-20.
  - Hyperparameter optimization (HPO) is essential for high predictive performance, but its computational cost becomes prohibitive when candidate configurations require repeated training on large datasets. This paper proposes a ranking-preserving coreset (RPC) selection framework for accelerating evolut

- [Topology Hub Optimal Transport: Eliminating Long Context Dilution at Flash Speed](http://arxiv.org/abs/2611.27951v1) — updated 2026-11-20.
  - Long-context models use sparse or structured attention to avoid quadratic cost, yet retrieving a small set of relevant facts embedded among hundreds of thousands of distractors degrades as normalization mass disperses with length. Hub-and-spoke optimal transport (OT) replaces the dense $L \times L$ 


## Hugging Face optimization

- Status: failed_keep_original
- Model: openai/gpt-oss-120b:fastest
- Note: Client error '402 Payment Required' for url 'https://router.huggingface.co/v1/chat/completions' (Request ID: Root=1-6b041e8a-66f76eb13da3b69f6e44d799;57ba6533-8429-4dec-8b20-cacac432e859)
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402

Purchase pre-paid credits to continue using Inference Providers. Alternatively, subscribe to PRO to get monthly included credits.

---
Generated with Groq / openai/gpt-oss-120b. Verify assumptions and report only measured results.
