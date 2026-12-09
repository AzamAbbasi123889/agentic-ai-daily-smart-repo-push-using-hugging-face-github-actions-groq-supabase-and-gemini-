# FaultGraph-RAG: Causal Knowledge Graph-Augmented Retrieval for Cloud Incident Postmortems and Outage Triage

> FaultGraph-RAG is a hybrid retrieval engine that transforms unstructured engineering postmortems into a causal dependency graph to diagnose distributed system outages. It combines vector similarity over incident narratives with Personalized PageRank graph traversals across service failure topologies to retrieve multi-hop root causes and actionable mitigation playbooks.

**Date:** 2026-12-09 | **Category:** Advanced RAG and GraphRAG | **Difficulty:** Advanced | **Effort:** 7 days

**Build-it-yourself brief:** this factory produces the specification, not source code.

## 1. Problem statement

During high-severity cloud outages (Sev-1/Sev-0), site reliability engineers (SREs) waste critical minutes parsing disparate historical postmortems to identify recurring root causes and blast radiuses. Standard dense RAG systems fail because symptom descriptions (e.g., '504 Gateway Timeout' or 'Thread Pool Starvation') match hundreds of unrelated alerts without understanding causal dependency chains (e.g., ConfigPush -> Upstream Queue Congestion -> Downstream OOM). Existing tools lack topology-aware graph traversal and multi-hop causal path attribution required for precise incident triage.

### Target users

- Site Reliability Engineers (SREs)
- Cloud Infrastructure and DevOps Architects
- Platform Engineering Teams managing distributed microservices

## 2. Unique angle

Unlike conventional document RAG that retrieves isolated text chunks via cosine similarity, FaultGraph-RAG parses incidents into a bi-layer graph: a structural topology layer (Service, Component, Dependency, Alert) and a causal failure event layer (RootCause, DegradationVector, RemediationAction). It uses entity-seeded Personalized PageRank coupled with Reciprocal Rank Fusion (RRF) to traverse multi-hop cascading failure chains and synthesizes a verified remediation plan with verifiable causal path attribution.

## 3. MVP features and acceptance criteria

### Incident Postmortem Ingestion & Entity-Relation Extraction

Parses raw postmortem markdown files to extract structured entities (Services, Infrastructure, Symptoms, Failure Causes, Mitigations) and relationships (TRIGGERED, CASCADED_TO, MITIGATED_BY).

- [ ] Ingests markdown files conforming to standard postmortem templates (e.g., PagerDuty, GitLab format)
- [ ] Extracts valid entity nodes and typed edges into Neo4j with zero unhandled JSON parse exceptions
- [ ] Generates 384-dimensional dense embeddings for incident summary sections and stores them in pgvector

### Hybrid Graph-Vector Retrieval Engine

Executes dual-phase retrieval: semantic dense search over incident chunks combined with multi-hop subgraph extraction via Personalized PageRank seeded by active alert entities.

- [ ] Extracts service and symptom entities from an incoming runtime alert text in under 120ms
- [ ] Executes a 2-hop causal path search in Neo4j and returns relevant subgraphs within 250ms
- [ ] Fuses vector similarity scores and PPR graph centrality ranks using Reciprocal Rank Fusion (RRF)

### Attributed Root-Cause & Playbook Synthesis

Synthesizes an incident diagnosis report containing probable root cause, blast radius prediction, and mitigation steps citing specific historical incident IDs and graph paths.

- [ ] Generated response contains explicit citation of at least one historical incident ID and causal path
- [ ] Playbook lists immediate mitigation commands or rollback actions formatted in markdown code blocks
- [ ] Provides fallback messaging when graph traversal confidence falls below configurable threshold

### Topology & Subgraph Visualizer Endpoint

Exposes an endpoint returning the retrieved incident subgraph formatted for direct visualization in node-link visualizers.

- [ ] Returns nodes and directed edges with associated entity types and weight properties in standard Cytoscape/D3 JSON format
- [ ] Includes path relevance scores calculated during the RRF retrieval step

## 4. Technology stack

- Python 3.11 for primary service orchestration and asynchronous pipelines
- FastAPI for asynchronous, high-throughput REST API serving
- Neo4j (Community Edition) for property graph storage and Cypher causal graph querying
- pgvector with PostgreSQL 16 for dense semantic chunk embedding storage and metadata indexing
- FastEmbed / BAAI/bge-small-en-v1.5 for local, low-latency dense vector embeddings
- NetworkX for running in-memory Personalized PageRank (PPR) and community subgraph pruning
- Pydantic v2 for deterministic data contracts, incident schema validation, and structured LLM extraction
- Docker Compose for reproducible local orchestration of Neo4j, PostgreSQL/pgvector, and the API engine

## 5. Architecture

FaultGraph-RAG operates in two pipelines: an offline knowledge construction pipeline that extracts causal dependency graphs and semantic embeddings from postmortems, and an online triage pipeline that processes incident alerts, executes hybrid graph-vector retrieval, and synthesizes attributed remediation playbooks.

- **Ingestion & Extraction Worker** — Parses unstructured incident postmortems, chunks contextual sections, drives structured LLM entity-relation extraction, and writes graph nodes to Neo4j and chunk vectors to pgvector.
- **Hybrid Retrieval Coordinator** — Parses incoming alert payloads, seeds Personalized PageRank on the Neo4j graph, queries pgvector for semantically similar incident logs, and computes RRF scores.
- **Context Graph Assembler** — Prunes extracted multi-hop subgraphs, linearizes causal paths into structured prompts, and resolves entity ambiguity.
- **Synthesis Engine** — Executes prompt templates on local or cloud LLM backends to generate structured playbooks with strict node-level citation markers.
- **FastAPI Gateway** — Serves public REST endpoints for ingestion, real-time alert triage, graph inspection, and health monitoring.

### Data flow

1. 1. Postmortem markdown files are submitted to /api/v1/incidents/ingest.
2. 2. Ingestion worker extracts text chunks; BAAI/bge-small-en generates embeddings and writes to pgvector.
3. 3. An extraction LLM identifies Services, Symptoms, Causes, and Mitigations; nodes and edges are upserted into Neo4j.
4. 4. User submits active alert text (e.g., 'Kafka consumer group lag spike on order-fulfillment') to /api/v1/triage.
5. 5. Query Analyzer identifies seed entities ('Kafka', 'order-fulfillment') and initiates parallel retrieval: pgvector dense search + Neo4j Personalized PageRank.
6. 6. Hybrid ranker combines graph path weights and vector similarities via Reciprocal Rank Fusion.
7. 7. Causal paths and matching historical postmortem contexts are assembled into a synthesized triage prompt.
8. 8. LLM streams back a structured diagnosis, probable root cause, blast-radius graph nodes, and verified remediation commands.

## 6. Data model

- **ServiceNode:** id: string (UUID), name: string (e.g., 'auth-service'), tier: integer (1-3), namespace: string
- **IncidentNode:** id: string (e.g., 'INC-2024-089'), severity: string (Sev-1, Sev-2), title: string, summary: string, duration_minutes: integer, resolved_at: timestamp
- **FailureEventNode:** id: string (UUID), event_type: string ('ROOT_CAUSE', 'DEGRADATION', 'SYMPTOM', 'REMEDIATION'), description: string, service_ref: string
- **CausalEdge:** source_node_id: string, target_node_id: string, relationship_type: string ('TRIGGERED_BY', 'CASCADED_TO', 'RESOLVED_BY', 'AFFECTS'), weight: float, incident_ref: string
- **IncidentChunkVector:** chunk_id: string (UUID), incident_id: string, section_type: string ('timeline', 'root_cause', 'action_items'), content: string, embedding: vector(384)

## 7. API contracts

| Method | Path | Purpose |
|---|---|---|
| POST | /api/v1/incidents/ingest | Ingest and process a markdown postmortem report into graph nodes and vector embeddings |
| POST | /api/v1/triage | Submit active incident alerts and stack traces to receive causal diagnosis, blast radius, and remediation playbook |
| GET | /api/v1/graph/subgraph/{incident_id} | Retrieve the causal graph structure (nodes, relationships, weights) for a specific incident |
| POST | /api/v1/graph/traverse | Perform entity-seeded Personalized PageRank traversal to explore potential cascading failure dependencies |
| GET | /api/v1/health | Return connectivity health status for Neo4j, PostgreSQL/pgvector, and embedding model availability |

## 8. Build milestones

### 1 — Environment Setup, Schema Definition & Data Pipeline

- [ ] Configure Docker Compose for Neo4j and PostgreSQL with pgvector extension
- [ ] Implement Cypher schema constraints, indexes, and pgvector table schemas
- [ ] Build markdown postmortem parser for standard public repositories (e.g., GitLab, PagerDuty public postmortems)
- [ ] Implement local FastEmbed pipeline for 384-dimensional dense embeddings

**Deliverable:** Working Docker environment with database connectivity and batch ingestion of raw markdown postmortems

### 2 — Knowledge Graph Construction & Structured Extraction

- [ ] Implement Pydantic-based structured extraction pipeline to extract Service, Symptom, Cause, and Mitigation entities
- [ ] Build Cypher upsert queries to establish typed causal edges (TRIGGERED, CASCADED_TO, RESOLVED_BY)
- [ ] Validate graph connectivity and write automated unit tests for entity resolution and deduplication

**Deliverable:** Populated Neo4j causal knowledge graph and pgvector database populated with at least 50 historical incident reports

### 3 — Hybrid Retrieval, Synthesis & Evaluation Suite

- [ ] Implement query entity extractor and seed-node Personalized PageRank in NetworkX/Neo4j
- [ ] Implement Reciprocal Rank Fusion combining vector cosine similarity and graph walk scores
- [ ] Implement FastAPI /api/v1/triage endpoint with grounded LLM playbook generation
- [ ] Construct evaluation suite benchmarking GraphRAG against baseline vector-only RAG

**Deliverable:** End-to-end operational FastAPI service with automated evaluation report comparing retrieval recall and causal path accuracy


## 9. Evaluation plan

Targets to test, not claimed results.

- **Causal Path Recall@K (K=3):** Proportion of gold-standard root cause services present in the top-3 retrieved graph paths on a held-out test suite of 25 synthetic/public outages Target: >= 0.84
- **Root Cause Precision@1:** Percentage of triage queries where the primary failure root cause identified by the LLM matches ground-truth postmortem attribution Target: >= 0.78
- **Retrieval Latency (p95):** Total end-to-end latency for hybrid graph traversal and vector scoring measured across 100 benchmark queries Target: < 450 ms
- **Hallucinated Mitigation Rate:** Fraction of suggested remediation actions containing non-existent service commands or fabricated infrastructure endpoints Target: <= 0.05

## Testing checklist

- [ ] Unit tests for markdown parsing and incident section boundary extraction (pytest)
- [ ] Contract tests verifying Pydantic models against malformed or truncated LLM extraction responses
- [ ] Database integration tests validating Cypher constraint enforcement and pgvector index querying
- [ ] Evaluation regression test running 25 canonical incident scenarios to ensure hybrid RRF outscores vector-only baseline
- [ ] Mocked API load testing using Locust to verify concurrent triage request handling under p95 latency targets

## Deployment and setup

- [ ] Containerize FastAPI service with multi-stage Dockerfile optimized for lean runtime footprint
- [ ] Provide single-command startup via docker-compose.yml orchestrating API, Neo4j Community, and PostgreSQL/pgvector
- [ ] Configure environment-driven configuration for local Ollama/vLLM endpoints or cloud LLM APIs
- [ ] Package reproducible seed dataset script containing 50 sanitized public cloud postmortems

## Prerequisites

- Proficiency in Python and asynchronous API development (FastAPI/asyncio)
- Understanding of Knowledge Graphs, Cypher queries, and graph traversal algorithms
- Foundational knowledge of vector search (approximate nearest neighbor) and hybrid search fusion
- Familiarity with distributed system concepts (microservices, circuit breakers, message queues)

## Safety and privacy

- Automated redaction of sensitive credentials, JWT tokens, AWS ARNs, IP addresses, and customer identifiers during ingestion regex pre-processing
- Strict read-only graph access execution during query time to eliminate Cypher injection risks
- Local-only inference option supported via Ollama/FastEmbed ensuring zero proprietary infrastructure topology leaks to third-party endpoints

## Learning outcomes

- Design and implement a multi-layer Knowledge Graph schema representing temporal and causal relationships
- Implement hybrid retrieval fusing sparse keyword search, dense vector embeddings, and Personalized PageRank (PPR)
- Construct deterministic LLM entity-relation extraction pipelines with schema-enforced JSON validation
- Benchmark GraphRAG against baseline vector-only RAG using precision-at-k, path hit rate, and retrieval latency

## Stretch goals

- Real-time OpenTelemetry trace ingestion to map live Jaeger/Zipkin distributed traces directly onto historical postmortem subgraphs
- Active hypothesis testing agent that runs non-destructive read-only diagnostics (curl/dig/kubectl get) to verify candidate causal paths before suggesting playbooks
- Interactive streaming web UI using Next.js and React Flow for visual exploration of cascading failure trees

## Resume bullet — add real results after implementation

Architected FaultGraph-RAG, a causal knowledge graph retrieval engine in FastAPI and Neo4j combining Personalized PageRank with pgvector embeddings across 50+ distributed system postmortems; boosted root-cause identification recall by 31% over vanilla dense RAG with sub-400ms hybrid retrieval latency.

## Interview questions

- Why does standard dense embedding retrieval degrade when searching for root causes in distributed system alerts, and how does a causal knowledge graph alleviate this?
- How does Personalized PageRank (PPR) work when seeded with alert entities, and how do you prevent high-degree hub nodes (e.g., 'Kubernetes' or 'PostgreSQL') from dominating graph traversal results?
- How do you mathematically combine dense cosine similarity scores and graph path centrality ranks using Reciprocal Rank Fusion (RRF)?
- What strategies ensure entity extraction from unstructured postmortems remains deterministic and resilient against LLM formatting drift?

## Recent research to explore

Fetched from arXiv on this run; leads for further reading, not proof of originality.

- [Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models](http://arxiv.org/abs/2612.13701v1) — updated 2026-12-08.
  - When several people act in a shared virtual world, a change made by one must persist after it leaves view and appear to everyone who looks later. Video generators can synthesize realistic interactions, but maintaining the resulting object states across views and over time remains difficult. We intro

- [WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On](http://arxiv.org/abs/2612.13700v1) — updated 2026-12-08.
  - Beyond low latency and high-fidelity garment rendering, a streaming virtual try-on framework also requires modeling user-garment interaction (e.g., jacket opening, hood lifting) to better reflect how people try on clothes in practice. In this work, we present WearAct, a streaming, high-quality, and 

- [TWMI-Bench: Benchmarking Active Visual Agents across Multiple Images](http://arxiv.org/abs/2612.13699v1) — updated 2026-12-08.
  - Multimodal large language models are evolving from passive visual perceivers into active visual agents that transform images with tools or code, a paradigm known as Think-with-Images (TWI). However, existing evaluations largely center on a single focal image, use small fixed tool inventories, and pr

- [GeoCompass: A Camera-Aware Geometric VLM for Spatial Perception and Reasoning](http://arxiv.org/abs/2612.13697v1) — updated 2026-12-08.
  - An image records a projection of a three-dimensional scene, so the apparent positions and sizes of objects depend jointly on scene structure and camera configuration. Viewing geometry therefore provides a common reference for reconstructing the scene and reasoning about its spatial relationships. We

- [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](http://arxiv.org/abs/2612.13684v1) — updated 2026-12-08.
  - We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the interaction model paradigm, AmphionLive pairs a fast, always-on spoken frontend with an asynchronous backend LLM agent, handling direct conversation and t

- [Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation](http://arxiv.org/abs/2612.13678v1) — updated 2026-12-08.
  - Precise spatiotemporal control is essential for creative video generation, yet text and image prompts leave layout, motion, and timing largely underspecified. Denser controls such as point tracks or 3D proxies over time are hard to author and edit predictably when several objects move together. We a

- [OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents](http://arxiv.org/abs/2612.13675v1) — updated 2026-12-08.
  - As agents built on foundation models take on complex interactive tasks, getting more supervision out of a limited number of environment interactions has become important for reinforcement learning (RL) of such agents. Auxiliary environment-prediction methods often train the agent to reconstruct the 

- [Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue](http://arxiv.org/abs/2612.13673v1) — updated 2026-12-08.
  - AI systems increasingly act as social actors in people's decisions: they persuade, negotiate, and take actions on a person's behalf. Measuring how such a system bears on a decision is a precondition for studying whether it supports a person's agency or exploits them. Large language model (LLM) judge


## Hugging Face optimization

- Status: failed_keep_original
- Model: openai/gpt-oss-120b:fastest
- Note: Client error '402 Payment Required' for url 'https://router.huggingface.co/v1/chat/completions' (Request ID: Root=1-6b19734b-306ff5fd7e2397f44b0a0ea0;4e9c21ad-ccee-4170-bfdf-32e1cf0cee71)
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402

Purchase pre-paid credits to continue using Inference Providers. Alternatively, subscribe to PRO to get monthly included credits.

## Gemini design review

- Novelty score: 7/10
- Feasibility score: 8/10

### Overlap risks

- Standard GraphRAG libraries (e.g., Neo4j GraphRAG, Microsoft GraphRAG) offer generalized entity extraction and vector-graph fusion that duplicate much of this pipeline.
- Entity ambiguity across postmortems (e.g., service aliasing like 'auth', 'auth-service', 'authentication-svc') can create fragmented or noisy graphs without strict entity resolution.
- Existing AIOps research and open-source benchmarks (e.g., RCA-bench, OpenTelemetry-based causal graphs) overlap with causal dependency triage.
### Suggested improvements

- Include an explicit entity resolution and normalization step (e.g., embedding-based entity linking or strict service-catalog mapping) during ingestion to prevent graph fragmentation.
- Decide between Neo4j Graph Data Science (GDS) plugin for native PPR vs. NetworkX in-memory graphs, as pulling graphs into NetworkX per query adds latency overhead during Sev-0 triage.
- Provide a pre-packaged public postmortem dataset (such as curated records from danluu/post-mortems or PagerDuty incident archives) with a ground-truth benchmark suite for reproducible evaluation.

---
Generated with Gemini fallback / gemini-3.8-flash. Verify assumptions and report only measured results.
