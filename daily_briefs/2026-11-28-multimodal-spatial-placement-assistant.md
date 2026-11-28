# Multimodal Spatial Placement Assistant

> A web service where users upload a photo of a room and an image of a new object. The system estimates depth, isolates existing furnishings, and uses a vision‑language model to generate a realistic composited preview and step‑by‑step textual guidance for placing the object.

**Date:** 2026-11-28 | **Category:** Computer Vision and Multimodal AI | **Difficulty:** Intermediate | **Effort:** 7 days

**Build-it-yourself brief:** this factory produces the specification, not source code.

## 1. Problem statement

People want to visualize how new items (e.g., furniture, décor) would look in their existing spaces but lack 3‑D modeling skills or expensive AR tools. Existing solutions either require manual 3‑D modeling or provide only 2‑D mockups without spatial reasoning.

### Target users

- Homeowners
- Interior‑design hobbyists
- E‑commerce retailers showcasing products
- AR app developers

## 2. Unique angle

First‑to‑combine zero‑shot monocular depth (MiDaS), Segment‑Anything instance segmentation, and a large vision‑language model (e.g., BLIP‑2 + GPT‑4) to produce both a composited image and natural‑language placement instructions, all runnable on a single GPU instance with privacy‑first local storage.

## 3. MVP features and acceptance criteria

### Image Ingestion & Pre‑processing

Upload a room photo and an object image; store temporarily; generate thumbnails

- [ ] POST /upload returns 200 with unique job_id
- [ ] Images are saved in a temporary folder and cleared after 24 h

### Depth & Segmentation Pipeline

Run MiDaS to obtain a depth map and SAM to segment existing room objects

- [ ] Depth map dimensions match input image
- [ ] Segmentation mask JSON contains at least one object with confidence>0.6

### Placement Generation & Instruction Output

LLM receives depth, segmentation, and object image to produce a composited preview and step‑by‑step textual guide

- [ ] GET /result/{job_id} returns a composite PNG and a markdown instruction list
- [ ] Human evaluators rate plausibility ≥4/5 in a quick test

## 4. Technology stack

- FastAPI (lightweight async API)
- React (responsive UI)
- PyTorch (model serving)
- MiDaS (monocular depth) – chosen for strong zero‑shot depth on arbitrary scenes
- Segment Anything Model (SAM) – for accurate object masks without task‑specific training
- Transformers (BLIP‑2 + OpenAI GPT‑4 via LangChain) – to perform spatial reasoning and generate instructions
- Supabase/Postgres with pgvector – store image embeddings for optional similarity search
- Docker (environment reproducibility)
- GitHub Actions (CI/CD)
- OpenTelemetry (observability)

## 5. Architecture

A front‑end React client talks to a FastAPI gateway. The gateway queues jobs, invokes the CV Service (MiDaS+SAM) and the VLM Service (BLIP‑2+GPT‑4) via LangChain, stores results in Postgres, and streams the final preview and instructions back to the client.

- **Frontend (React)** — File upload UI, display of preview and instructions, progress polling
- **API Gateway (FastAPI)** — Auth‑light, job orchestration, endpoint routing
- **CV Service (PyTorch)** — Run depth estimation and segmentation, expose async functions
- **VLM Service (LangChain)** — Compose prompts with visual embeddings, call LLM, post‑process output
- **Storage (Supabase/Postgres+pgvector)** — Persist job metadata, embeddings for optional similarity search
- **Orchestrator (Celery‑beat or simple asyncio queue)** — Manage job lifecycle, cleanup temporary files

### Data flow

1. User uploads images → FastAPI stores files & creates job_id → CV Service returns depth map & masks → VLM Service receives visual data, generates composite image & instruction text → Results saved in Postgres → Frontend polls GET /result/{job_id} → Composite & instructions displayed

## 6. Data model

- **job:** job_id (uuid), user_id (optional), room_image_path (text), object_image_path (text), depth_map_path (text), segmentation_mask_path (text), composite_image_path (text), instruction_text (text), status (enum: pending, processing, completed, failed), created_at (timestamp), updated_at (timestamp)

## 7. API contracts

| Method | Path | Purpose |
|---|---|---|
| POST | /upload | Accept room and object images, create a processing job, return job_id |
| GET | /status/{job_id} | Check processing state |
| GET | /result/{job_id} | Retrieve composite preview and placement instructions |

## 8. Build milestones

### 1 — Project Bootstrap & Data Pipeline

- [ ] Initialize Git repo, set up Docker‑Compose, create FastAPI skeleton
- [ ] Download MiDaS & SAM weights, verify inference on sample images
- [ ] Implement simple upload endpoint and temporary storage

**Deliverable:** Running FastAPI service with /upload that stores files and returns job_id

### 2 — Multimodal Core Engine

- [ ] Wrap MiDaS & SAM into async Python functions
- [ ] Integrate BLIP‑2 to generate image captions
- [ ] Build LangChain prompt that combines depth, masks, and object caption
- [ ] Generate composite image using OpenCV blending

**Deliverable:** Function `process_job(job_id)` that produces depth, masks, and a composite PNG

### 3 — API, Persistence & Frontend

- [ ] Add Postgres models via SQLModel, store job metadata
- [ ] Expose /status and /result endpoints
- [ ] Create minimal React UI for upload and result display

**Deliverable:** End‑to‑end web app demoable locally

### 4 — Testing, CI/CD & Documentation

- [ ] Write unit & integration tests (pytest), set up GitHub Actions for lint & test
- [ ] Add OpenTelemetry tracing
- [ ] Write README & deployment guide

**Deliverable:** Production‑ready Docker image and CI pipeline


## 9. Evaluation plan

Targets to test, not claimed results.

- **Segmentation IoU:** Compare SAM masks on a small hand‑labeled subset of indoor scenes (5 images) using pycocotools Target: ≥0.75
- **Depth RMSE:** Compute RMSE against NYU Depth V2 ground‑truth on 5 validation images Target: ≤0.12 meters
- **Instruction Clarity:** 5‑person Likert survey rating usefulness of generated steps (1‑5) Target: ≥4.0
- **End‑to‑End Latency:** Average time from upload to result for a 720p image on a single RTX 3060 Target: ≤12 seconds

## Testing checklist

- [ ] Unit tests for each model wrapper (MiDaS, SAM, BLIP‑2)
- [ ] Integration test that a full job produces a non‑empty composite image and non‑empty instruction text
- [ ] API contract tests using HTTPX (status codes, JSON schema)
- [ ] Load test with Locust for 10 concurrent uploads
- [ ] Security test: ensure uploaded files are scanned for malicious payloads and deleted after 24 h

## Deployment and setup

- [ ] Docker‑Compose for local dev (fastapi, postgres, redis for queue)
- [ ] Production container pushed to Docker Hub
- [ ] Deploy to Fly.io (single‑region, 1‑CPU instance) with HTTPS via Fly.io certs
- [ ] Environment variables for model paths, OpenAI API key, and data retention policy

## Prerequisites

- Python 3.10+
- Basics of computer vision (CNNs, segmentation)
- Familiarity with HuggingFace Transformers
- FastAPI fundamentals
- Docker basics

## Safety and privacy

- Images are stored only in /tmp and automatically purged after 24 h
- No personally identifiable metadata is extracted; EXIF stripped on upload
- Optional opt‑out flag prevents any logging of image hashes
- All API communication enforced via TLS
- Compliant with GDPR: user can request immediate deletion via DELETE /job/{job_id}

## Learning outcomes

- Integrate multiple CV models into a single inference pipeline
- Prompt LLMs with visual embeddings for spatial reasoning
- Design a multimodal REST API with async processing
- Implement CI/CD for model‑driven services
- Apply privacy‑by‑design data handling

## Stretch goals

- Add WebGL‑based 3‑D AR preview using three‑js and the estimated depth map
- Support batch placement of multiple objects with conflict detection
- Fine‑tune a lightweight VLM on a curated interior‑design dataset for richer reasoning
- Enable user‑feedback loop to re‑rank placement suggestions and store anonymized preferences for future model improvement

## Resume bullet — add real results after implementation

Developed a multimodal placement assistant that combined zero‑shot depth estimation, SAM segmentation, and GPT‑4 reasoning to deliver visual previews and natural‑language instructions; achieved <12 s latency on RTX 3060 and >4/5 user satisfaction in pilot testing

## Interview questions

- How did you handle synchronization between CPU‑bound CV models and async FastAPI calls?
- What trade‑offs did you consider when choosing MiDaS over a learned depth model fine‑tuned on indoor data?
- Explain how you prevented prompt injection when sending visual embeddings to the LLM.
- Describe the steps you took to ensure GDPR‑compliant temporary storage of user images.

## Recent research to explore

Fetched from arXiv on this run; leads for further reading, not proof of originality.

- [AnyCam: Anything Can Represent Camera for Video Generation](http://arxiv.org/abs/2611.34944v1) — updated 2026-11-25.
  - Camera-controlled video generation re-renders a video along a target camera trajectory, yet moving the camera around an object, the most natural way to change the viewpoint of an object-centric scene, remains difficult. Existing methods condition either on camera parameters, which are scale-ambiguou

- [Tracking Any Point with Agentic Visual Reasoning](http://arxiv.org/abs/2611.34943v1) — updated 2026-11-25.
  - A general-purpose Vision-Language Model (VLM) has surpassed expert vision models in many domains such as object detection and video recognition. However, point correspondence is known to be challenging for VLMs since it goes beyond object-level recognition: it requires pixel-level localization of th

- [Spectrum Adaptation of AI-Native Autoencoder Communications with Transfer Learning](http://arxiv.org/abs/2611.34942v1) — updated 2026-11-25.
  - End-to-end physical-layer learning replaces separate modulation, coding, and detection operations with an autoencoder (AE) that consists of a jointly trained encoder-decoder pair at the transmitter and the receiver. This paper studies AI-native communications with AEs and quantifies the sensitivity 

- [Improving and Expanding Video Editing Capabilities Without Videos](http://arxiv.org/abs/2611.34941v1) — updated 2026-11-25.
  - Image editing models can follow a wide range of instructions, but video editing models still lag behind, limited in part by the difficulty of collecting paired source and edited videos. Is it possible to transfer advanced image editing capabilities to video editors without new paired videos? We intr

- [LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](http://arxiv.org/abs/2611.34940v1) — updated 2026-11-25.
  - We present LuxAvatar, a feed-forward framework for real-time head avatar animation and relighting from a single portrait. To achieve both 3D controllability and complex facial light transport, we factorize avatar synthesis into an animatable 3D intrinsic Gaussian proxy and a causal autoregressive ne

- [A Mesh for Every Moment](http://arxiv.org/abs/2611.34939v1) — updated 2026-11-25.
  - We present MEMO (a Mesh for Every MOment), a method that reconstructs the geometry of complete dynamic scenes, captured by multiple synchronized cameras, and extracts a mesh at every frame. Existing dynamic Gaussian splatting methods either model appearance alone or target isolated objects segmented

- [Tokenisation is not in APX](http://arxiv.org/abs/2611.34938v1) — updated 2026-11-25.
  - In this paper, we prove that, unless P=NP, no polynomial-time algorithm can find a tokeniser whose objective is within any constant factor of the optimum, meaning that tokenisation is not in the APX complexity class. We prove this for direct and bottom-up tokenisation, under both a compression or un

- [Can image generation help visual reasoning? An empirical study](http://arxiv.org/abs/2611.34935v1) — updated 2026-11-25.
  - Language models think in words; then multimodal models might think in images. We test whether a generated helper improves the answer to a visual question. A model describes the helper it needs and then answers using the original and generated images together. Across 13 vision-language model and gene


## Hugging Face optimization

- Status: failed_keep_original
- Model: openai/gpt-oss-120b:fastest
- Note: Client error '402 Payment Required' for url 'https://router.huggingface.co/v1/chat/completions' (Request ID: Root=1-6b0ab15d-71ce8bc45f1a00940d137366;e038a6ee-4ff0-44ba-b0bf-aa20620f23af)
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402

Purchase pre-paid credits to continue using Inference Providers. Alternatively, subscribe to PRO to get monthly included credits.

## Gemini design review

- Novelty score: 5/10
- Feasibility score: 7/10

### Overlap risks

- Virtual staging apps and interior design generative pipelines (e.g., Interior AI, RoomGPT, IKEA Place).
- Standard zero-shot image composition pipelines combining SAM with inpainting diffusion models (e.g., AnyDoor, Paint-by-Example, ControlNet).
### Suggested improvements

- Clarify image compositing mechanics: standard LLMs/VLMs (like BLIP-2 + GPT-4) cannot output composite images; replace or augment the pipeline with an inpainting diffusion model (e.g., Stable Diffusion Inpainting with ControlNet Depth) guided by the LLM's spatial coordinates.
- Upgrade depth estimation from MiDaS to metric depth models like Depth Anything V2 or Metric3D to enable actual real-world dimensional checks (e.g., verifying if a 2-meter couch fits into a 1.8-meter gap).
- Revise the deployment plan: hosting MiDaS, SAM, and BLIP-2 simultaneously on a single Fly.io 1-CPU instance will trigger severe Out-Of-Memory (OOM) crashes and fail to meet the <=12s latency target without a dedicated GPU.

---
Generated with Groq / openai/gpt-oss-120b. Verify assumptions and report only measured results.
