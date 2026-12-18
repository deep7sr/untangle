# VideoGen: complete project reference for code review

**Date of snapshot:** 18 December 2026 · **Scope:** all three repositories (`videogen-api`, `videogen-agent`, `videogen-ui`) as checked out on the `sprint1`-based working trees.

> **Confidential: internal source code.** This document quotes source code. No secrets, keys,
> connection strings, tenant or client IDs, internal hostnames or personal data are included; anything
> like that in a quoted snippet has been replaced with `<REDACTED>`. Environment variables are listed by
> **name only**.

---

## 0. How to use this document (for the reviewer)

You don't have the source, so this document is meant to stand in for it. It is organised as follows:

| Part | What it gives you |
|---|---|
| §1–§4 | What the product is, the system architecture, the tech stack and the end-to-end job lifecycle |
| §5 | Cross-repo contracts: queue message, storage layout, database, ownership rules |
| §6 `videogen-api` | The orchestrator: pipeline, all HTTP endpoints, adapters, key code, tests, gaps |
| §7 `videogen-agent` | The render worker: lifecycle, rendering tiers, key code, tests, gaps |
| §8 `videogen-ui` | The Next.js front end: pages, auth, the API proxy, key code, tests, gaps |
| §9–§13 | Configuration, security, build and deploy, development workflow, testing |
| §14 | **Consolidated list of known gaps and risks, ranked** |
| §15 | Specific questions we want the reviewer to answer |

In this document:

- File references use `path/file.py:line`, relative to that repo's root.
- Every snippet under "Important code" is quoted **verbatim** from the working tree, apart from redactions.
- Every gap or bug is marked either **confirmed**, meaning we checked it in the code or by running it, or **hypothesis**, meaning it comes from reading the code and hasn't been confirmed in logs.
- Code comments cite design IDs such as `D51`, `T38A` and `VG-08`. `D` refers to the decision logs, `T` to task-list items and `VG-` to security-remediation tickets. Several of the documents those IDs point to are not committed to the repos. We call this out as a gap.

**What we want from the review:** correctness bugs, security weaknesses, reliability and scaling risks, architectural problems, gaps in tests and CI, and inconsistencies between docs and code. Please rank each finding by severity and suggest a fix.

---

## 1. What the product does

VideoGen turns a topic or prompt into a **narrated explainer video**, typically a few minutes long. The pipeline runs in this order:

1. An LLM writes an **outline** and a **narration script**.
2. **Text-to-speech** (Azure Speech) narrates each segment. The audio duration is **measured** and frozen at this point.
3. An LLM writes a **visual plan** per segment, and optionally **AI illustrations** are generated.
4. The LLM fills a **strict JSON schema** for each scene. **Jinja templates** turn it into HTML, so the LLM never writes HTML. A **storyboard** of screenshots is produced.
5. A human **reviews and edits** the storyboard. This is the single human-in-the-loop gate. Approving it freezes the storyboard.
6. On approval the job is handed over a **queue** to a separate **render worker**. The worker renders each segment with Playwright/Chrome and the HyperFrames animation CLI, muxes it to exactly its audio length with ffmpeg, concatenates the segments, writes subtitles (SRT) and uploads the final MP4.
7. The UI streams progress over **SSE** and plays the finished video.

**Render tiers.** A pure function (`core/tier_resolver.py` in the api) assigns each segment a tier under a global frame budget:

- **Tier 0, STATIC:** one screenshot held for the length of the narration.
- **Tier 1, REVEAL:** 3–5 screenshots at successive reveal states, crossfaded.
- **Tier 2, ANIMATED:** a full frame-by-frame HyperFrames animation.

**Other product features** are covered in the repo sections. They include learning courses and projects, an asset library, per-user roles with a superadmin console, billing and usage (cost metering), email notifications and content guardrails on uploads.

---

## 2. System architecture

### 2.1 Three repositories, one per compute box

| Repo | Azure compute | Tech | Owns |
|---|---|---|---|
| `videogen-ui` | Container App, Frontend (Web) | Next.js (App Router), React 19, plain JS, Tailwind v4, NextAuth v5 | Browser UI and the sign-in session. It is also a server-side proxy (BFF) to the API |
| `videogen-api` | Container App, API / Orchestrator | Python 3.11, FastAPI, LangGraph | Everything up to and including storyboard approval: LLM, TTS, images, scene authoring, review endpoints, the `openapi.json` contract and the queue hand-off |
| `videogen-agent` | Container Apps **Job**, Background Processing | Python 3.11, Playwright with Chrome, HyperFrames (Node), ffmpeg | Everything after approval: render each segment, mux, concat, SRT, final upload |

The repos share **no code package**. Shared Python code (models, interfaces, some core logic) is **copied** between api and agent, and the duplication is controlled by a contract document and by mirrored tests. Infrastructure (Container Apps, queue triggers, CPU/RAM, `MaxDeliveryCount`) lives in a **separate infra repo that this review doesn't cover**.

### 2.2 Diagram

```mermaid
flowchart LR
  B[Browser] -->|same-origin /api/*| UI[videogen-ui<br/>Next.js server / BFF]
  UI -->|Bearer access token| API[videogen-api<br/>FastAPI + LangGraph]
  UI -.->|OIDC sign-in| ENTRA[(Microsoft Entra ID)]
  API --> SQL[(Azure SQL<br/>documents, users, checkpoints)]
  API --> BLOB[(Blob Storage<br/>audio, images, video)]
  API --> KV[(Key Vault<br/>gateway key)]
  API --> GW[Internal AI gateway<br/>LLM, images, embeddings]
  API --> SPEECH[Azure Speech TTS]
  API -->|1 message per job| SB[[Service Bus queue]]
  SB -->|queue-depth trigger| AG[videogen-agent<br/>Container Apps Job]
  AG --> BLOB
  AG --> SQL
  AG --> GW
  AG -->|email| SMTP[SMTP]
  API -->|SSE progress| UI
```

### 2.3 Architectural rules the code follows (ports and adapters)

- **`core/` knows nothing about the outside world.** It contains no vendor SDK imports. Business logic calls an `interfaces/` ABC, an `adapters/azure|local/` class implements it, and **only `config*.py` names concrete adapter classes**. `langgraph` may be imported only under `core/graph/`. CI is supposed to enforce this with grep.
- **Only entrypoints read environment variables** (`api/main.py`, `worker.py`, `cli.py`). `create_app()` takes a verifier and adapters as arguments.
- **Vendor exceptions never leave an adapter.** They are translated into `interfaces/errors.py` classes that say whether a retry helps (`ProviderUnavailable`, `ProviderMisconfigured`, `ObjectNotFound`, `RateLimited`, `StructuredOutputError` and others).
- **All LLM output is strict structured output.** Every field is required and `additionalProperties` is false. The LLM fills data, and templates own the presentation.
- **Prompts are versioned "skill packs"** (`runtime_skills/*.md`) loaded through a `SkillRegistry`.
- **Conventions:** every `.py` file stays under 200 lines; no `utils.py` or `helpers.py`; type hints and Pydantic (`extra="forbid"`) on every boundary; ruff (line length 100, py311); module docstrings explain *why*.

---

## 3. Tech stack

| Layer | Technology |
|---|---|
| Front end | Next.js (App Router), React 19, plain JavaScript/JSX, Tailwind CSS v4, TanStack Query, zustand, Radix UI, motion/react, @dnd-kit, openapi-fetch. Exact versions are in §8.1 |
| Front-end auth | NextAuth / Auth.js v5, Microsoft Entra ID provider (confidential Web client), JWT session strategy with manual refresh-token rotation |
| API | Python 3.11, FastAPI, Uvicorn, Pydantic v2, LangGraph (orchestration and checkpointing), httpx, PyJWT (Entra token verification) |
| AI | Internal OpenAI-compatible AI gateway (chat, image and embedding models; the model names are config), Azure Speech (TTS, SSML), an optional guardrail model |
| Rendering | Jinja2 HTML templates, vendored GSAP, Playwright with Google Chrome (screenshots and the REVEAL/STATIC tiers), the HyperFrames Node CLI (the ANIMATED tier), ffmpeg (mux, concat; called as a subprocess, never moviepy) |
| Data | Azure SQL through pyodbc and ODBC Driver 18 (a JSON document table, users, LangGraph checkpoints), Azure Blob Storage (binaries), Azure Service Bus (render queue) |
| Identity | `DefaultAzureCredential` / managed identity for Blob, Service Bus and Key Vault. `ActiveDirectoryMsi` for SQL. One Key Vault secret is read through a service principal |
| Hosting | Azure Container Apps (ui, api), an Azure Container Apps Job (agent), Azure Container Registry |
| CI/CD | Azure DevOps Pipelines (`azure-pipelines.yml` per repo): `az acr build`, then `az containerapp update` |
| Tooling | ruff, pytest, ESLint, Prettier. vitest is referenced but not installed (see §8 and §14) |

---

## 4. End-to-end workflow (job lifecycle)

### 4.1 Job state machine

`JobStatus` (StrEnum): `queued → running → awaiting_storyboard_approval → (approve) → queued → running → succeeded`, plus `failed` and `cancelled`.

- While retries remain, a failure that isn't final is supposed to go back to `queued`. Only the last attempt writes `failed`. §6 and §7 show where the code deviates from this.
- **Cancel:** the api writes a marker blob, `jobs/{owner}/{job}/cancel_requested`, which the agent polls.
- **Resume:** the api re-queues a job that is stale or has failed. The pipeline continues from the last LangGraph checkpoint.
- After hand-off the **agent is the only writer** of the job record. The one exception is resume.

### 4.2 Sequence

```mermaid
sequenceDiagram
  actor U as User
  participant UI as ui (Next.js BFF)
  participant API as api (FastAPI)
  participant SQL as Azure SQL / Blob
  participant Q as Service Bus
  participant AG as agent (Job)
  U->>UI: sign in (Entra)
  U->>UI: create video (topic, options, uploads)
  UI->>API: POST /jobs (Bearer)
  API->>SQL: job.json (queued)
  API->>API: in-process asyncio task runs LangGraph pipeline
  Note over API: outline, script, TTS (measured durations), tiers,<br/>visual plan, images, scene authoring, storyboard screenshots
  API->>SQL: checkpoints + artifacts; status awaiting_storyboard_approval
  UI-->>API: GET /jobs/{id}/events (SSE, via proxy)
  U->>UI: review / edit storyboard, approve
  UI->>API: POST approve
  API->>SQL: freeze approved_storyboard_segments; status queued
  API->>Q: send {owner_id} (message_id = job_id)
  Q->>AG: trigger execution, claim message
  AG->>SQL: load frozen job, narration
  AG->>AG: render each segment (tier 0/1/2), mux to audio length, concat, SRT
  AG->>SQL: final.mp4, usage_render.json, job.json succeeded
  AG->>Q: complete message
  API-->>UI: SSE re-reads job record -> succeeded
  U->>UI: play video (Range requests via proxy)
```

### 4.3 Where the work runs

| Work | Runs in | Notes |
|---|---|---|
| Interactive AI phases (up to storyboard) | **An asyncio background task inside the api process**, one per job | Not durable. Checkpoints in SQL and staleness detection make resume possible. This pins the API to **a single replica** |
| Final render | **The agent**, one execution per queue message, which exits when done | The platform scales the number of executions on queue depth |

---

## 5. Cross-repo contracts and data

### 5.1 ui ↔ api

- **The contract** is `openapi.json`, generated by the api (`scripts/dump_openapi.py`) and copied into the ui. The ui calls the API only through `src/api/` (the generated client) and `src/adapters/` (which maps responses to UI shapes). ESLint stops UI components from importing `src/api` directly.
- **The browser never calls the API directly.** Every call goes to the ui's own `/api/*` route, and the Next.js server forwards it with the Bearer token.

### 5.2 api ↔ agent (render hand-off)

- **The queue:** one Service Bus queue, with the api as its **only producer** and the agent as its **only consumer**. `message_id = job_id`. The body is minimal (`{"owner_id": ...}`). The agent loads everything else from storage.
- **The contract document** is `docs/render-handoff.md` in the agent repo. **Gap:** `docs/` is gitignored, so this document isn't shared through git.
- **Idempotency:** a duplicate delivery of a finished job is acknowledged and dropped.
- **Retries:** both repos share one budget, `MAX_RETRIES`. The queue's `MaxDeliveryCount`, set in infra, must be **greater than** `MAX_RETRIES`. **Gap:** the dev queue appears to be configured with `MaxDeliveryCount = 1` (see §14).

### 5.3 Storage layout

| Key | Written by | Purpose |
|---|---|---|
| `jobs/{owner}/{job}/job.json` | api, then **only** the agent after hand-off | The job record (the single source of truth) |
| `jobs/{owner}/{job}/usage.json` | api | Raw cost units per pipeline stage |
| `jobs/{owner}/{job}/usage_render.json` | agent | Raw cost units for the render (LLM tokens for scene recovery) |
| `jobs/{owner}/{job}/cancel_requested` | api | The cancel marker |
| `{job}/segments/{i}/...` | api / agent | Per-segment audio, screenshots, clips (`clip.mp4`), failed-attempt diagnostics |
| `{job}/final.*` | agent | Final MP4 and SRT |
| `notifications/{owner}/{job}/{kind}.json` | agent | Email audit record and dedupe |
| `projects/…`, `learning/…`, `assets/…` | api | Projects, courses, asset library |
| Master/library container | ops | Shared read-only assets (bumpers, icons, fonts, style references) |

A `SqlRoutedStorage` adapter implements the single `Storage` interface. It **routes by key shape**: small owner-scoped `.json` records become rows in `dbo.documents`, and everything else goes to Blob.

### 5.4 Database (Azure SQL, shared by api and agent)

| Table | Purpose |
|---|---|
| `dbo.user_groups` | Teams (`group_id` identity PK, unique `group_name`) |
| `dbo.users` | App-level provisioning and roles. PK `preferred_username` (case-insensitive collation). `uid` is the Entra `oid`, with a filtered unique index. `role` is either `user` or `superadmin`. Also `is_active` and a `group_id` FK |
| `dbo.documents` | All JSON metadata records. `doc_key` PK uses a binary collation; also `owner_id`, `owner_preferred_username` (FK), `content`, `content_type`, `updated_at` |
| `dbo.lg_checkpoints`, `dbo.lg_writes` | LangGraph checkpoints and pending writes (`VARBINARY(MAX)` payloads) |

Identity rules: `owner_id` is the Entra **`oid`** and prefixes every key and row. "Not found" and "not yours" both return **404**. All timestamps are `DATETIME2(3)` in UTC.

---

## 6. videogen-api

> Scope of this section: the Python backend repository `videogen-api` (package name `s-bites`, version 0.1.0 in `pyproject.toml`). All facts below were read from the source tree as it exists on disk; file paths are relative to the repo root and line numbers refer to the current files. Secrets, connection strings, tenant/client IDs, hostnames and e-mail addresses are deliberately omitted or shown as `<REDACTED>`.

### 6.1. Purpose and responsibilities

`videogen-api` is the FastAPI backend of the VideoGen product ("give it a topic, get back a narrated explainer video"). It is one of three repos: `videogen-api` (this one), `videogen-agent` (the render worker, "Background Processing") and `videogen-ui` (a Next.js frontend that consumes the `openapi.json` this repo's CI publishes).

What this repo does itself, in-process:

1. **Authenticates** every caller with a Microsoft Entra ID access token (RS256, single tenant, required scope, optional app role) and exposes a session cookie for browser-native GETs (video, images, SSE).
2. **Owns the data model**: projects, video jobs, learning courses (Topic -> Section -> Unit -> Lesson), uploaded assets, trainer chats, assessments, usage ledgers, users/roles.
3. **Runs the generation pipeline up to the storyboard** as a LangGraph graph inside the API process (one `asyncio` task per job, `api/pipeline_task.py`):
   outline -> narration (+ optional greeting / recap / sign-off) -> TTS per segment (measured duration + word marks) -> render-tier assignment -> whole-video visual plan -> image generation or brand-library picking -> per-block scene authoring -> annotation budget -> one Playwright screenshot per segment (the "storyboard").
4. **Hosts the human review loop** on the storyboard: free-text feedback, narration rewrite, image regenerate/upload/library swap, accept/reject proposals, approve.
5. **Hands off to the render agent** on storyboard approval: freezes `approved_storyboard_segments` on the job record, writes a spoken outro-credit WAV, clears any cancel marker and sends one Service Bus message (`message_id = job_id`, body `{"owner_id", "owner_preferred_username"}`) to the render queue. The agent then loads `jobs/{owner_id}/{job_id}/job.json` from the shared storage and owns everything afterwards (`render_scene` -> `finalize`: HyperFrames animation, ffmpeg mux, subtitles, final MP4, `usage_render.json`, final status).
6. Serves finished artifacts (MP4, subtitles, SCORM 1.2 packages for a single video or a whole course, thumbnails, per-segment audio/clip/storyboard images), a per-job cost breakdown, an SSE progress stream, e-mail notifications, a content guardrail for uploads, and a superadmin user-admin API.

Everything after approval (the actual MP4) is **not** in this repo. `cli.py` runs the same graph end-to-end but also stops at storyboard capture.

### 6.2. Tech stack

| Area | Choice (pinned in `requirements.txt`) |
|---|---|
| Language / runtime | Python 3.11 (`pyproject.toml` `requires-python >=3.11`; Docker `python:3.11-slim-bookworm`; local `.venv` is actually CPython 3.12) |
| Web | FastAPI 0.143.0, uvicorn[standard] 0.54.0, sse-starlette 3.5.0, python-multipart |
| Orchestration | LangGraph 1.2.15 (`StateGraph`, `Send` fan-out, `RetryPolicy`, custom Azure SQL checkpointer) |
| Models | pydantic 2.14.1 (strict structured-output schemas), Jinja2 3.1.6 templates |
| LLM / images / embeddings | `openai` 3.31.0 SDK pointed at an internal OpenAI-compatible LiteLLM gateway (Claude and GPT deployments), Bearer key fetched from Azure Key Vault; `tenacity` retries; `truststore` for the corporate CA (imported but **not** pinned in requirements) |
| TTS | `azure-cognitiveservices-speech` 1.52.0 (managed identity by default; key opt-in) |
| Storage | Azure Blob (`azure-storage-blob`, managed identity / `DefaultAzureCredential`), Azure SQL via `pyodbc` 5.3.0 + ODBC Driver 18 |
| Queue | Azure Service Bus (`azure-servicebus` 7.15.0), render hand-off only |
| Secrets | `azure-identity`, `azure-keyvault-secrets` (listed twice in requirements) |
| Auth | PyJWT[crypto] 2.15.1 against Entra JWKS |
| Browser | Playwright 1.64.0 (Chromium) for storyboard screenshots |
| Documents | pypdf 6.20.1 (14 CVEs explicitly ignored in CI), python-docx, python-pptx, Pillow 13.0.0 |
| Lint | ruff (line length 100, rules E,F,I,UP,B,SIM,RUF) |
| CI/CD | Azure DevOps (`azure-pipelines.yml`), ACR build, Azure Container Apps |

### 6.3. Directory layout

| Path | What lives there |
|---|---|
| `api/` (79 modules) | FastAPI app factory (`app.py`), ASGI entrypoint (`main.py`), every router, the in-process pipeline runner, auth, stores for jobs/usage, render hand-off |
| `core/` (~125 modules) | Business logic and domain models; must not import vendor SDKs (CI grep). Block schemas, tier resolver, lifecycles (script/storyboard), learning, assessment, guardrail, image library, usage pricing, sentence-casing |
| `core/graph/` | LangGraph: `pipeline.py` (only place a `StateGraph` is built), `node_registration.py`, `state.py`, `context.py`, `retry_policy.py`, `node_timing.py` |
| `core/graph/nodes/` (40 modules) | Node bodies and their helpers: plan/outline/scripting/greeting/summary/signoff, synthesize, tiering, visual_plan*, generate_images, scene_author/scene_fill/annotation_author, collect_scenes, capture_storyboard, re-author helpers used by review |
| `interfaces/` | Abstract contracts: `LLMProvider`, `TTSProvider`, `Storage`, `SkillRegistry`, `JobQueue`, `RenderBackend`, `EventChannel`, `VectorStore`, `ImageProvider`, `EmailSender`, plus the error vocabulary (`errors.py`) and usage context vars |
| `adapters/azure/` | Concrete Azure/gateway implementations (Blob, SQL documents/checkpoints/users, Service Bus queue, Speech TTS, Key Vault-bearer LLM, gateway image + embeddings, SMTP sender) and error translators |
| `adapters/local/` | Disk skill registry, Playwright capture + HyperFrames CLI render backend, in-process event channel, `DiskStorage` (fallback), several unused local adapters |
| `adapters/*.py` | `usage_meter.py` (billing ledger + JSONL), `library_routed_storage.py`, `audio_duration.py`, `openai_messages.py`, `skill_pack_format.py`, `email_message.py` |
| `rendering/` | Scene composition: `compose.py` turns a `ComposedScene` into HTML via Jinja; anchors/annotations/timing/flowchart layout/brand colours/frame treatment; `templates/` holds ~45 `_block_*.html` partials, brand logo, vendored GSAP and Aptos fonts |
| `mux/` | Only `caption_cues.py` remains (subtitle cue maths); the ffmpeg mux moved to the agent |
| `extraction/` | Document parsing (pdf/docx/pptx/md), embedded image extraction and triage, `parse_worker.py` child process used by `api/isolated_parse.py` |
| `scorm/` | SCORM 1.2 manifest and package builders (single video and multi-SCO course) |
| `runtime_skills/` | 10 markdown prompt packs with YAML front matter, loaded at runtime by `DiskSkillRegistry` |
| `sql/` | `schema.sql` (destructive DDL for all 5 tables), `add_user.sql` (manual provisioning script) |
| `scripts/` (37 files) | Ops / one-off tools: `dump_openapi.py`, library importers, migrations, verifiers, Claude Code hooks, PowerShell helpers |
| `tests/` (110 `test_*.py` + 9 helpers) | Hermetic pytest suite, 1,926 tests |
| `assets/` | Aptos fonts, 4 image-style reference PNGs used to build the image-model style sheet |
| `pipelines/deploy-steps.yml` | ACR build + `az containerapp update` template |
| `runtime_data/usage.jsonl` | Local usage JSONL (gitignored) |
| `artifacts/_api_run/` | Per-job scratch working dirs (WAVs, composed HTML, PNGs); gitignored, never cleaned up |
| `config.py` + `config_*.py` (13 files) | The only modules allowed to name concrete adapter classes |
| `cli.py` | `python cli.py "<topic>"` runs the full graph once (stops at storyboard) |
| `openapi.json` | Generated API contract (76 paths / 96 operations), consumed by the UI repo |
| `Dockerfile`, `.dockerignore` | API image (ODBC 18 + Playwright Chromium, non-root, port 8080) |
| `azure-pipelines.yml` | CI (audit, lint, 3 security test files, boundary greps, 200-line ceiling, openapi dump) and Dev/Prod deploy |
| `README.md` | Overview; partly stale (see section 12) |
| `.env` | Local configuration (gitignored; names listed in section 6) |

Not present in the repo although referenced throughout docstrings and README: `CLAUDE.md`, `handoff.md`, `decisionlog.md`, `tasks.md`, `docs/render-handoff.md`, `.env.example`. They are listed in `.gitignore`, so the "D-numbers" (D2, D24, D73, ...) and "T-numbers" (T18E, T46, ...) cited in code cannot be resolved by a reader of the repo.

### 6.4. Pipeline

#### 6.4.1 How a job runs

1. `POST /jobs` (or a lesson's "generate video") calls `api/jobs.py::create_and_enqueue_job`, which validates project/voice, builds a `VideoJob` (status `QUEUED`), saves it and its index entry under `index_lock`, then calls `PipelineRunner.start(owner_id, job_id)` and schedules a cover thumbnail in the background.
2. `PipelineRunner._phases` (`api/pipeline_task.py:121-164`) loops: `plan_graph_run(job)` (`api/script_run.py`) chooses the phase from the job record:
   - `script_status is None` -> **SCRIPT** phase, thread id `{job_id}:script:{script_generation}`;
   - else `storyboard_status is None` -> **STORYBOARD** phase, thread id `{job_id}:storyboard:{storyboard_generation}`, seeded with `approved_segments`;
   - else raise `RenderHandedOff` (the agent owns it).
3. Each phase is executed by `api/graph_drive.py::drive_graph`, which opens the checkpointer, compiles the phase's graph, checks `saver.aget_tuple` to decide between fresh input and resume (`None` input), and streams `astream_events(version="v2", durability="sync")`. Every node end publishes a stage event on the in-process bus, saves a mid-run preview of the job, and flushes usage.
4. SCRIPT result -> `core/script_lifecycle.py::complete_script_phase` (script auto-approved, frozen into `approved_segments`) -> loop continues straight into STORYBOARD in the same task.
5. STORYBOARD result -> `core/storyboard_lifecycle.py::begin_review` -> status `AWAITING_STORYBOARD_APPROVAL`. If the course has `auto_approve_storyboard`, `api/auto_approve.py` approves immediately and the runner calls `enqueue_render`.
6. Human review uses the `/jobs/{id}/storyboard/*` routes; `POST /jobs/{id}/storyboard/approve` freezes the segments, verifies every referenced image exists in storage, saves, and calls `enqueue_render` (section 7, snippet 7).

#### 6.4.2 Graph nodes, in order

| # | Node (registered name) | Kind | What it does | Retry policy |
|---|---|---|---|---|
| 1 | `plan_segments` (`core/graph/nodes/plan.py`) | single | Gathers grounding (owner's uploaded docs via chunk + embedding ranking `source_context.py`, uploaded images), computes a per-segment duration plan, LLM **outline** call (`outline.py`, schema `Outline`), applies user image order, LLM **narration** call per segment (`scripting.py`, concurrent, bounded by the provider semaphore), optional **recap** (`summary.py`), **greeting** (`greeting.py`) at index 0 and **sign-off** (`signoff.py`) at the end, re-indexes, then locks the uploaded assets it consumed (`AssetStore.lock`). Usage stage `script`. | transient only (`MAX_RETRIES` attempts); `StructuredOutputError` retried per call (2 attempts) via `generate_with_bounded_retries` |
| -- | *checkpoint seam* | | `build_script_graph` ends here; `build_storyboard_graph` starts at the next fan-out | |
| 2 | `synthesize_segment` (`synthesize.py`) | **fan-out** (`Send` per segment) | Azure Speech TTS (SSML), measures duration, stores `{job_id}/segments/{n}/narration.wav`, writes `duration_ms` + `word_marks`. Usage stage `tts`. | transient + bounded (`build_retry_policies`) |
| 3 | `assign_tiers` (`tiering.py`) | join | `scale_frame_budget(FRAME_BUDGET, target_duration_ms)` then `resolve_tiers` (Tier 0 STATIC, 1 REVEAL, 2 ANIMATED). Requires every segment measured (Invariant 1). | none |
| 4 | `plan_visuals` (`visual_plan.py`) | join | One LLM call plans every segment's layout (SINGLE/GRID) and blocks (~40 block types) for the whole video. Detects missed block opportunities (`block_triggers.py`), variety violations (`scene_variety.py`), unused/misassigned uploaded images and picture-count gaps, and makes **at most one** corrective re-ask. Then forces segment 0 to a title card, sign-off to its fixed scene, motif to `UST`, resolves transitions, rebalances text panels, places/dedupes uploaded/generated/library pictures in code, reconciles consumed assets. Usage stage `visuals`. | transient only |
| 5 | `generate_images` (`generate_images.py`) | single | For each planned `IMAGE_PANEL` with `image_prompt`: draws an on-brand illustration via `ImageProvider.illustrate` through the `scene-illustration` skill and brand hooks (`core/illustrator.py`, one retry when off-brand), stamps the "Generated with AI" label, stores the bytes. Any failure downgrades the block to `TEXT_PANEL`; never fails the job. Skipped when `GENERATE_ILLUSTRATIONS=false` (library pictures used instead). Usage stage `images`. | none (catches its own errors) |
| 6 | `author_scene` (`scene_author.py`, `scene_fill.py`) | **fan-out** (`Send` per segment) | One LLM call **per block** (D29: strict structured output cannot express a discriminated union), concurrently, with GRID "no repeated cell" hook, anchor-phrase check with one corrective re-ask when < 50% of item anchors appear verbatim in the narration, icon offers from the brand icon library, then an annotation-authoring call (`annotation_author.py`). Usage stage `scenes`. | transient only |
| 7 | `collect_scenes` (`collect_scenes.py`) | join | Applies the whole-video annotation budget (`core/annotation_normalize.py`). | none |
| 8 | `capture_storyboard` (`capture_storyboard.py`) | single (internal `asyncio.gather`) | `rendering/compose.py` renders each scene to HTML, Playwright captures one PNG 0.7 s before the segment end, stores `{job_id}/segments/{n}/storyboard.png`, sets `storyboard_key`. | transient only |
| -- | *pause* | | Job -> `AWAITING_STORYBOARD_APPROVAL`; human review; approval -> Service Bus -> agent | |

Usage-stage labels are set by `core/graph/node_timing.py::timed`, which also logs node start/elapsed.

```mermaid
flowchart TD
    A[POST /jobs or lesson video] --> B[VideoJob saved, status QUEUED]
    B --> C[PipelineRunner task in API process]
    subgraph SCRIPT["Script graph (thread job:script:gen)"]
        P[plan_segments: grounding, outline LLM, narration LLM per segment, recap, greeting, sign-off, asset locks]
    end
    C --> P
    P --> CS[complete_script_phase: script auto-approved]
    subgraph STORY["Storyboard graph (thread job:storyboard:gen)"]
        S1[synthesize_segment x N: Azure TTS + duration + word marks]
        T[assign_tiers: frame budget -> tier 0/1/2]
        V[plan_visuals: 1 LLM call + at most 1 re-ask, code enforcement]
        G[generate_images: gateway image model or brand library]
        AU[author_scene x N: 1 LLM call per block + annotations]
        CO[collect_scenes: annotation budget]
        CAP[capture_storyboard: Playwright PNG per segment]
        S1 --> T --> V --> G --> AU --> CO --> CAP
    end
    CS -->|fan-out Send per segment| S1
    CAP --> R{auto_approve_storyboard?}
    R -->|no| H[AWAITING_STORYBOARD_APPROVAL: human review routes]
    H -->|feedback / narration / image swaps| H
    H -->|POST storyboard/approve| AP[approve: freeze approved_storyboard_segments, status QUEUED]
    R -->|yes| AP
    AP --> E[enqueue_render: outro credit WAV, clear cancel marker, Service Bus message]
    E --> AG[[videogen-agent: render_scene, finalize, MP4, subtitles]]
    AG --> ST[(Blob + Azure SQL: job.json status SUCCEEDED/FAILED)]
```

#### 6.4.3 State shape

`core/graph/state.py`:
- `GraphState` (TypedDict, checkpointed after every superstep): `job: VideoJob`, `segments: Annotated[dict[int, Segment], merge_segments]` (dict keyed by index so concurrent fan-out writes merge without conflict).
- `SegmentTask` (payload of every `Send`): `job_id`, `segment`, `voice`.
- `GraphContext` (`core/graph/context.py`, injected via `Runtime[GraphContext]`, re-supplied on every invocation so a resume picks up current config): `llm, tts, storage, skills, render, working_dir, frame_budget, fps, vector_store, images?, library?, icons?, generate_illustrations`. The job queue is deliberately excluded.

`Segment` (`core/models.py`): `index, title, summary, visual_intent, importance, kind, image_asset_id, narration, duration_ms, word_marks, tier, scene (dict of ComposedScene), clip_key, storyboard_key, render_outcome, storyboard_proposal, image_proposal, image_changed_since_script`.

`VideoJob` (`core/video_job.py`, `extra="forbid"`): ids (`job_id, owner_id, owner_preferred_username, project_id, topic_id, lesson_id`), request (`topic, title, target_duration_ms, include_summary, summary_duration_hint_ms, include_greeting, include_signoff, language, voice, background_music, include_subtitles, ground_from_library, attached_asset_ids, shared_asset_ids, auto_approve_*`), progress (`status, segments, approved_segments, approved_storyboard_segments, original_segments, script_status, storyboard_status, *_generation, error`), outputs (`video_key, subtitles_key, thumbnail_key, permanent_video_key, degraded_segments, source_asset_ids, illustrations_generated`).

`JobStatus`: `queued, running, awaiting_script_approval (legacy, never entered), awaiting_storyboard_approval, succeeded, failed, cancelled`. `ScriptStatus`: `ai_generated, draft (legacy), approved`. `StoryboardStatus`: `ai_generated, approved`.

#### 6.4.4 Checkpointing, retries, resume

- **Checkpointer**: `adapters/azure/sql_checkpointer.py::AzureSqlSaver` over `dbo.lg_checkpoints` / `dbo.lg_writes`; one saver instance for the process, returned by `config_database.resolve_checkpoints` (the `working_dir` argument is unused).
- **Retry layers** (they multiply):
  1. Provider level: `KeyVaultBearerLLMProvider` retries rate-limit/connection/timeout/5xx/empty replies with exponential jitter up to 4 attempts (honours `Retry-After`, max 30 s); one key refresh on 401/403.
  2. Call level: `generate_with_bounded_retries` retries `StructuredOutputError` twice per LLM call.
  3. Node level: LangGraph `RetryPolicy` with `max_attempts=MAX_RETRIES` for `RateLimited`, `ProviderUnavailable`, `RenderFailed` (`core/graph/retry_policy.py`). Documented caveat: LangGraph shares one attempt counter across policies.
  4. Phase level: `PipelineRunner._drive_with_retries` re-runs the phase up to `MAX_RETRIES` times (resuming from the checkpoint); the last failure marks the job `FAILED`, releases locked assets, ends the SSE stream.
- **Resume**: `POST /jobs/{id}/resume` for `FAILED`, `CANCELLED`, legacy `AWAITING_SCRIPT_APPROVAL`, or a `RUNNING` job whose task is gone and whose record is older than `STALE_RUNNING_MINUTES` (default 30). An approved job is re-sent to the render queue instead.
- **Cancel**: in-process task is cancelled and awaited; after hand-off a `jobs/{owner}/{job}/cancel_requested` marker is written for the agent (a still-`QUEUED` handed-off job is marked `CANCELLED` immediately).
- **Not durable**: the pipeline task dies with the process; there is no queue for the script/storyboard phases.

#### 6.4.5 Tier resolver

`core/tier_resolver.py` is pure (stdlib + `core.models`). Frame costs: STATIC = 1, REVEAL = 8, ANIMATED = ceil(duration_s x fps). Ideal tier by importance: CRITICAL/MAJOR/NORMAL/MINOR -> ANIMATED, ASIDE -> REVEAL. Everyone starts at STATIC; a first pass promotes to REVEAL and a second to ANIMATED, in importance order (ties by index), greedily skipping candidates that do not fit the budget. `core/frame_budget.py::scale_frame_budget` scales `FRAME_BUDGET` linearly by requested length relative to `DEFAULT_TARGET_DURATION_MS`, capped at 2x. The API only computes tiers; the agent is the consumer.

#### 6.4.6 Guardrails and quality enforcement

- **Upload content guardrail** (`core/guardrail.py`, `core/guardrail_rules.py`, `core/guardrail_categories.py`, `api/asset_guardrail.py`): enabled only when `ENABLE_GUARDRAILS` is true; regex rules first, then an LLM check on a dedicated small model (default deployment constant `DEFAULT_GUARDRAIL_MODEL` in `config_guardrail.py:24`) with `GUARDRAIL_TIMEOUT_S` (default 15 s; timeout = reject).
- **Isolated parsing** (`api/isolated_parse.py`, `extraction/parse_worker.py`): pypdf / python-docx / python-pptx / Pillow run in a short-lived child process with an output cap of 256 MiB (security finding VG-02).
- **Render process isolation** (`adapters/local/render_process_env.py`): browsers/HyperFrames get an allow-listed environment; `config_secret_env.py` removes `CLIENT_SECRET`, `SMTP_PAaSSWORD`, `AZURE_SPEECH_KEY`, `AZURE_SQL_CONNECTION_STRING` from `os.environ` after startup (VG-08). Chromium sandbox on by default (`RENDER_BROWSER_SANDBOX`).
- **Diagram id hardening** (`core/diagram_id.py`, VG-01): LLM-written ids constrained before they reach `<script>`.
- **LLM output enforcement in code**: strict pydantic schemas (`core/strict_schema.py`), `gateway_reply_cleanup.py` repairs, scene variety, text-panel rebalancing, annotation budget, sentence-case normalisation, GRID duplicate-cell hook, anchor coverage re-ask, image dedupe/placement, brand illustration hooks (`core/illustration_hooks.py`, `core/illustration_image_checks.py`), forced UST motif and title card.
- **Gateway content filter**: a 403 containing "content blocked" is surfaced as an error and not retried with a fresh key.

### 6.5. HTTP API

96 operations in `openapi.json` (76 paths), exactly matching the routers in code, plus `GET /healthz` (excluded from schema). CORS origins come from `WEB_ORIGINS` (default `http://localhost:3000`), credentials allowed, `Content-Range`/`Accept-Ranges` exposed.

Auth levels:
- **Read** = `CurrentPrincipal` (`api/auth.py::current_principal`): `Authorization: Bearer <Entra JWT>` or the `s_bites_session` cookie.
- **Write** = `MutatingPrincipal` (`mutating_principal`): bearer header only (CSRF defence, because the cookie is `SameSite=None`).
- **Superadmin** = `RequireSuperadmin` (`api/user_roles.py::require_superadmin`): valid token + active `dbo.users` row with `role='superadmin'`.
- Ownership is structural: every record key contains `owner_id` (= token `oid`), so another user's id is a 404.
- **Important**: the `dbo.users` "login gate" (403 when not provisioned / inactive) is only evaluated by `GET /users/me/role` and the admin routes. All other routes accept any valid token from the configured tenant with the required scope (see section 12).

| Method | Path | Auth | Handler | Purpose |
|---|---|---|---|---|
| GET | `/healthz` | none | `api/app.py:112` | Liveness probe (excluded from schema). |
| POST | `/admin/user-groups` | Superadmin | `api/admin_users.py:66` | Create a user group (team). |
| GET | `/admin/user-groups` | Superadmin | `api/admin_users.py:79` | List user groups. |
| POST | `/admin/users` | Superadmin | `api/admin_users.py:88` | Provision a user row in dbo.users (API equivalent of sql/add_user.sql). |
| PATCH | `/admin/users/{preferred_username}` | Superadmin | `api/admin_users.py:109` | Change a user's role / group / is_active (deactivate is reversible, never deletes). |
| GET | `/admin/users` | Superadmin | `api/admin_users.py:126` | List provisioned users. |
| GET | `/admin/usage` | Superadmin | `api/admin_users.py:139` | Dollars consumed per user and per group (a group is the sum of its users). List-price |
| GET | `/jobs/{job_id}/video` | Read: bearer or cookie | `api/artifacts.py:23` | Stream the finished MP4 (Range supported; redirect/SAS on Blob). |
| GET | `/jobs/{job_id}/subtitles` | Read: bearer or cookie | `api/artifacts.py:37` | Download the finished subtitle file. |
| POST | `/learning/topics/{topic_id}/lessons/{lesson_id}/questions` | Write: bearer only | `api/assessment.py:39` | Generate (once, then cached) comprehension questions for a lesson (LLM). |
| GET | `/learning/topics/{topic_id}/lessons/{lesson_id}/questions` | Read: bearer or cookie | `api/assessment.py:75` | Read a lesson's question set. |
| POST | `/learning/topics/{topic_id}/lessons/{lesson_id}/questions/{question_id}/attempts` | Write: bearer only | `api/assessment.py:89` | Score one learner attempt (deterministic for MCQ/TF, LLM-graded for short answer). |
| PATCH | `/assets/{asset_id}` | Write: bearer only | `api/asset_management.py:23` | Rename / exclude an uploaded asset. |
| DELETE | `/assets/{asset_id}` | Write: bearer only | `api/asset_management.py:62` | Delete an uploaded asset (and its extracted child images). |
| PUT | `/assets/{asset_id}/content` | Write: bearer only | `api/asset_management.py:79` | Replace an asset's file bytes (re-extracts / re-analyses). |
| PUT | `/assets/order` | Write: bearer only | `api/asset_management.py:153` | Re-order assets (drives image ordering in the outline). |
| POST | `/assets` | Write: bearer only | `api/assets.py:60` | Upload a document (pdf/docx/pptx/md) or image; guardrail check, isolated parse, background image analysis / extraction. |
| GET | `/assets` | Read: bearer or cookie | `api/assets.py:103` | `project_id` narrows to one project's uploads; omitted, the whole library (Library page). |
| GET | `/assets/{asset_id}/images` | Read: bearer or cookie | `api/assets.py:125` | The images extracted from document `asset_id`, in extraction order. |
| GET | `/assets/{asset_id}` | Read: bearer or cookie | `api/assets.py:134` | Read one asset record. |
| GET | `/assets/{asset_id}/content` | Read: bearer or cookie | `api/assets.py:142` | Download the original uploaded bytes. |
| GET | `/assets/{asset_id}/extracted` | Read: bearer or cookie | `api/assets.py:159` | Read the normalized extracted text of a document. |
| GET | `/assets/{asset_id}/analysis` | Read: bearer or cookie | `api/assets.py:178` | Read the vision analysis of an image. |
| GET | `/auth/me` | Read: bearer or cookie | `api/auth.py:121` | Return the caller Principal (owner_id = token oid, name, username, email). |
| POST | `/auth/session` | none / special | `api/auth.py:128` | Exchange a bearer token for an HttpOnly/Secure/SameSite=None session cookie (30 min) holding the same JWT. Bearer only. |
| DELETE | `/auth/session` | none / special | `api/auth.py:150` | Clear the session cookie. No auth required. |
| GET | `/config/illustrations` | Read: bearer or cookie | `api/illustration_settings.py:22` | Whether scene pictures are generated or picked from the brand library (GENERATE_ILLUSTRATIONS). |
| POST | `/jobs/{job_id}/cancel` | Write: bearer only | `api/job_cancel.py:35` | Cancel an in-process script/storyboard task, or drop a cancel marker for the render agent (202). |
| GET | `/jobs/{job_id}/events` | Read: bearer or cookie | `api/job_events.py:27` | Server-Sent Events progress stream (history replay + live, 5 s record re-check). |
| POST | `/jobs/{job_id}/regenerate` | Write: bearer only | `api/job_regenerate.py:48` | Returns the new job (a different id). 409 while this one is still queued or running. |
| POST | `/jobs` | Write: bearer only | `api/jobs.py:126` | Submit a new video job (topic, duration, voice, project, attachments); starts the in-process pipeline task. |
| GET | `/jobs` | Read: bearer or cookie | `api/jobs.py:169` | `project_id` narrows to one project's jobs, lesson videos included -- callers that want |
| GET | `/jobs/{job_id}` | Read: bearer or cookie | `api/jobs.py:181` | Full job record (segments, scenes, proposals, status). |
| POST | `/jobs/{job_id}/resume` | Write: bearer only | `api/jobs.py:228` | Resume a FAILED/CANCELLED/legacy-AWAITING_SCRIPT_APPROVAL job from its checkpoint (or re-send render hand-off if already approved). Stale RUNNING jobs are treated as FAILED. |
| DELETE | `/jobs/{job_id}` | Write: bearer only | `api/jobs.py:242` | Cancel any in-flight task, then delete job record, video, subtitles, index entry (segment blobs are left behind). |
| POST | `/learning/topics` | Write: bearer only | `api/learning.py:75` | Generate a course hierarchy (Topic -> Section -> Unit -> Lesson) from a prompt with one LLM call. |
| GET | `/learning/topics` | Read: bearer or cookie | `api/learning.py:149` | List the caller's courses. |
| GET | `/learning/topics/{topic_id}` | Read: bearer or cookie | `api/learning.py:173` | Read one course. |
| POST | `/learning/topics/{topic_id}/lessons/{lesson_id}/content` | Write: bearer only | `api/learning.py:196` | Learning Phase 2: generated once, then cached on the lesson -- a second call with content |
| POST | `/learning/topics/{topic_id}/sections` | Write: bearer only | `api/learning_add.py:23` | Add a section. |
| POST | `/learning/topics/{topic_id}/sections/{section_id}/units` | Write: bearer only | `api/learning_add.py:37` | Add a unit. |
| POST | `/learning/topics/{topic_id}/units/{unit_id}/lessons` | Write: bearer only | `api/learning_add.py:58` | Add a lesson. |
| DELETE | `/learning/topics/{topic_id}` | Write: bearer only | `api/learning_delete.py:46` | Delete a course and everything generated for it (lesson videos, trainer chats, assessments). |
| PATCH | `/learning/topics/{topic_id}/sections/{section_id}` | Write: bearer only | `api/learning_edit.py:52` | Edit a section. |
| DELETE | `/learning/topics/{topic_id}/sections/{section_id}` | Write: bearer only | `api/learning_edit.py:69` | Remove a section. |
| PATCH | `/learning/topics/{topic_id}/units/{unit_id}` | Write: bearer only | `api/learning_edit.py:82` | Edit a unit. |
| DELETE | `/learning/topics/{topic_id}/units/{unit_id}` | Write: bearer only | `api/learning_edit.py:99` | Remove a unit. |
| PATCH | `/learning/topics/{topic_id}/lessons/{lesson_id}` | Write: bearer only | `api/learning_edit.py:112` | Edit a lesson. |
| DELETE | `/learning/topics/{topic_id}/lessons/{lesson_id}` | Write: bearer only | `api/learning_edit.py:126` | Remove a lesson. |
| PATCH | `/learning/topics/{topic_id}` | Write: bearer only | `api/learning_edit.py:136` | Edit course-level settings (e.g. auto-approve storyboards, music). |
| POST | `/learning/topics/{topic_id}/lessons/{lesson_id}/video-watched` | Write: bearer only | `api/learning_progress.py:18` | Mark a lesson's video as watched (progress). |
| POST | `/learning/topics/{topic_id}/lessons/{lesson_id}/video` | Write: bearer only | `api/learning_video.py:44` | Learning Phase 2: routes the lesson through the exact same job-creation path a |
| POST | `/learning/topics/{topic_id}/videos` | Write: bearer only | `api/learning_video.py:151` | Learning Phase 2: one click after the learner has edited/confirmed the course hierarchy |
| POST | `/learning/topics/{topic_id}/lessons/{lesson_id}/video/regenerate` | Write: bearer only | `api/learning_video_regenerate.py:85` | Starts one lesson's video over from its original prompt and settings. 409 while the |
| POST | `/learning/topics/{topic_id}/videos/regenerate-failed` | Write: bearer only | `api/learning_video_regenerate.py:160` | One click to start every lesson in the course whose video failed over from scratch. |
| POST | `/projects/{project_id}/generate-all` | Write: bearer only | `api/project_bulk.py:31` | Starts a video for every lesson, in every ready course of this project, that has none. |
| POST | `/projects/{project_id}/retry-failed` | Write: bearer only | `api/project_bulk.py:48` | Resumes every FAILED video in the project, lesson videos included. |
| GET | `/projects/{project_id}/export` | Read: bearer or cookie | `api/project_bulk.py:65` | Every finished video (and its subtitles) in one zip. 409 when nothing has finished yet. |
| POST | `/projects` | Write: bearer only | `api/projects.py:32` | Create a project (typed: video or course) with default language/voice/source files. |
| GET | `/projects` | Read: bearer or cookie | `api/projects.py:47` | List projects. |
| GET | `/projects/{project_id}` | Read: bearer or cookie | `api/projects.py:52` | Read one project. |
| PATCH | `/projects/{project_id}` | Write: bearer only | `api/projects.py:57` | `None` means leave the field alone (same convention as `api/schemas.py::AssetPatch`). |
| DELETE | `/projects/{project_id}` | Write: bearer only | `api/projects.py:81` | A project that still holds videos or courses is refused with 409 unless `force=true`, |
| GET | `/jobs/{job_id}/scorm` | Read: bearer or cookie | `api/scorm.py:33` | Download the finished video as a SCORM 1.2 zip. |
| GET | `/learning/topics/{topic_id}/scorm` | Read: bearer or cookie | `api/scorm.py:58` | Every finished lesson in the course as one multi-SCO SCORM package. 409 when nothing has |
| GET | `/jobs/{job_id}/segments/{index}/audio` | Read: bearer or cookie | `api/segments.py:34` | Segment narration WAV. |
| GET | `/jobs/{job_id}/segments/{index}/audio/proposal` | Read: bearer or cookie | `api/segments.py:50` | A pending proposal's re-narrated audio -- same shape as `get_segment_audio` above, keyed |
| GET | `/jobs/{job_id}/segments/{index}/clip` | Read: bearer or cookie | `api/segments.py:68` | Rendered segment clip (written by the agent). |
| GET | `/jobs/{job_id}/segments/{index}/scene` | Read: bearer or cookie | `api/segments.py:84` | Composed scene HTML/JSON for a segment. |
| GET | `/jobs/{job_id}/segments/{index}/storyboard` | Read: bearer or cookie | `api/segments.py:95` | A real screenshot of the segment's composed scene -- never the final render. Same shape |
| GET | `/jobs/{job_id}/segments/{index}/storyboard/proposal` | Read: bearer or cookie | `api/segments.py:113` | A pending proposal's own preview, distinct from the segment's live one -- same shape as |
| GET | `/jobs/{job_id}/segments/{index}/images/{block_index}` | Read: bearer or cookie | `api/segments.py:131` | One block's own picture, for the storyboard review strip's per-image thumbnail -- the |
| GET | `/jobs/{job_id}/segments/{index}/storyboard/image-proposal` | Read: bearer or cookie | `api/segments.py:153` | A pending image swap's own candidate preview -- same shape as |
| POST | `/jobs/{job_id}/storyboard/segments/{index}/feedback` | Write: bearer only | `api/storyboard.py:63` | Free-text reviewer feedback -> LLM re-narration/re-authoring -> pending proposal (new audio + preview). |
| POST | `/jobs/{job_id}/storyboard/segments/{index}/proposal/accept` | Write: bearer only | `api/storyboard.py:100` | Accept a pending proposal (promotes audio + preview). |
| POST | `/jobs/{job_id}/storyboard/segments/{index}/proposal/reject` | Write: bearer only | `api/storyboard.py:130` | Discard a pending proposal. |
| POST | `/jobs/{job_id}/storyboard/reopen` | Write: bearer only | `api/storyboard.py:146` | Back into review after the render finished or failed, so the script/images can be edited |
| POST | `/jobs/{job_id}/storyboard/approve` | Write: bearer only | `api/storyboard.py:162` | Approve the storyboard: freeze segments, save, enqueue the render hand-off on Service Bus, notify. |
| POST | `/jobs/{job_id}/storyboard/segments/{index}/images/{block_index}/regenerate` | Write: bearer only | `api/storyboard_images.py:47` | Generate a new picture for one block (pending image proposal). |
| POST | `/jobs/{job_id}/storyboard/segments/{index}/images/{block_index}/upload` | Write: bearer only | `api/storyboard_images.py:90` | Upload a replacement picture for one block (pending image proposal). |
| POST | `/jobs/{job_id}/storyboard/segments/{index}/image-proposal/accept` | Write: bearer only | `api/storyboard_images.py:137` | Accept the pending image swap. |
| POST | `/jobs/{job_id}/storyboard/segments/{index}/image-proposal/reject` | Write: bearer only | `api/storyboard_images.py:183` | Reject the pending image swap. |
| GET | `/jobs/{job_id}/storyboard/segments/{index}/library-images` | Read: bearer or cookie | `api/storyboard_library_images.py:58` | The library pictures closest to `query` (default: this segment's own narration), best |
| POST | `/jobs/{job_id}/storyboard/segments/{index}/images/{block_index}/library` | Write: bearer only | `api/storyboard_library_images.py:84` | Use a brand-library picture for one block (pending image proposal). |
| GET | `/library/images/{lib_id}/content` | Read: bearer or cookie | `api/storyboard_library_images.py:119` | One library picture's bytes (a redirect on Blob), for the picker's thumbnails. Every |
| PUT | `/jobs/{job_id}/storyboard/segments/{index}/narration` | Write: bearer only | `api/storyboard_narration.py:39` | Replace a segment's narration with reviewer text; re-TTS and re-author downstream. |
| POST | `/jobs/{job_id}/storyboard/script-refresh` | Write: bearer only | `api/storyboard_script_refresh.py:55` | Re-narrate every segment whose image changed during review. |
| GET | `/jobs/{job_id}/thumbnail` | Read: bearer or cookie | `api/thumbnails.py:61` | The video's cover: the picture its own render produced once there is one |
| GET | `/learning/topics/{topic_id}/thumbnail` | Read: bearer or cookie | `api/thumbnails.py:71` | The course's cover. Unlike a video's, this one never changes: a course outlives any single |
| GET | `/projects/{project_id}/thumbnail` | Read: bearer or cookie | `api/thumbnails.py:90` | The project's cover, drawn from its name. Never promoted from a render -- a project holds |
| GET | `/learning/topics/{topic_id}/lessons/{lesson_id}/trainer` | Read: bearer or cookie | `api/trainer.py:37` | Read the AI Trainer conversation for a lesson. |
| POST | `/learning/topics/{topic_id}/lessons/{lesson_id}/trainer` | Write: bearer only | `api/trainer.py:48` | Ask the AI Trainer one question (one LLM call). |
| GET | `/jobs/{job_id}/usage` | Read: bearer or cookie | `api/usage.py:21` | Priced usage (tokens, images, TTS chars) per stage; `final` once render usage is in. |
| GET | `/users/me/role` | Read: bearer or cookie | `api/user_roles.py:67` | Login gate: 403 if not provisioned / inactive; syncs `uid` from token `oid`. |
| GET | `/config/video-duration` | Read: bearer or cookie | `api/video_limits.py:24` | Min/max video length for UI sliders. |
| GET | `/voices` | Read: bearer or cookie | `api/voices.py:58` | List curated Azure neural voices for a language. |
| POST | `/voices/preview` | Read: bearer or cookie | `api/voices.py:66` | Synthesize a short voice sample (billed TTS call). Note: uses the read dependency (cookie accepted). |

### 6.6. Interfaces, adapters and configuration wiring

#### 6.6.1 Interface -> adapter map

| Interface (`interfaces/`) | Methods | Adapter used at runtime (`config*.py`) | Other implementations in repo |
|---|---|---|---|
| `LLMProvider` | `generate(prompt, schema, *, system, images)` | `adapters/azure/keyvault_bearer_llm_provider.py::KeyVaultBearerLLMProvider` (gateway, Key Vault Bearer key, `MODEL` or `ANTHROPIC_MODEL`) via `config_llm.py`; a second instance for the guardrail model via `config_guardrail.py` | `AzureOpenAILLMProvider`, `OpenAICompatibleLLMProvider` (unused) |
| `TTSProvider` | `synthesize(text, path, *, voice) -> SynthesisResult`, `list_voices(language)` | `adapters/azure/tts_provider.py::AzureSpeechTTS` (`config.py::_tts_provider`, managed identity unless `AZURE_SPEECH_USE_KEY`) | -- |
| `Storage` | `put_bytes, put_file, get_bytes, get_file, exists, delete, url` (+ `read_many`, optional `VersionedStorage`) | `LibraryRoutedStorage( SqlRoutedStorage( BlobStorage(videos container), SqlDocuments ), BlobStorage(master container) )`; or `SqlRoutedStorage(DiskStorage)` when `LOCAL_STORAGE_DIR` is set | -- |
| `SkillRegistry` | `load(name, version)`, `versions`, `list_packs` | `adapters/local/skill_registry.py::DiskSkillRegistry` (`./runtime_skills`, not configurable) | `BlobSkillRegistry` (only used by `scripts/sync_skills_to_blob.py`) |
| `JobQueue` | `enqueue, dequeue, complete, fail` (API only enqueues) | `adapters/azure/job_queue.py::ServiceBusJobQueue` (`config_queue.py`, namespace + `DefaultAzureCredential`) | `LocalJobQueue` (unused) |
| `RenderBackend` | `capture, render, lint, validate_geometry` (API only calls `capture`) | `adapters/local/render_backend.py::PlaywrightHyperFramesRenderBackend` (`config_render.py`) | -- |
| `EventChannel` | `publish, end_stream, subscribe, unsubscribe, start, history` | `adapters/local/event_channel.py::LocalEventChannel` (in-process, `config_events.py`) | `ServiceBusEventChannel` (unused) |
| `VectorStore` | `search(chunks, query, top_k)`, `embed(texts)` | `adapters/azure/gateway_vector_store.py::GatewayEmbeddingVectorStore` (`TEXT_EMBEDDING_MODEL`) | `AzureEmbeddingVectorStore` (unused) |
| `ImageProvider` | `generate(prompt)`, `illustrate(prompt)` | `adapters/azure/gateway_image_provider.py::GatewayImageProvider` (`IMAGE_MODEL`, optional `IMAGE_FALLBACK_MODEL`, style sheet from `assets/image_style/`); `None` if `IMAGE_MODEL` or `GATEWAY_URL` missing | -- |
| `EmailSender` | `send(OutboundEmail)` | `adapters/azure/smtp_email_sender.py::SmtpEmailSender` (STARTTLS relay); `None` unless `ENABLE_EMAIL_NOTIFICATIONS` and `SMTP_HOST` | `OutboxEmailSender` (unused) |
| (no interface) | user lookup / admin | `SqlUserRoles`, `SqlUserAdmin` (`config_database.py`) | -- |
| (no interface) | checkpoint saver | `AzureSqlSaver(SqlCheckpointTable)` (`config_database.py`) | -- |
| (domain) | brand image / icon library | `core/image_library.py::ImageLibrary`, `core/icon_library.py` (on storage + vector store) | -- |

#### 6.6.2 Wiring

`config.py::build_adapters` (snippet 1) calls `load_dotenv()`, then each `config_*.resolve(env)`; every adapter constructor takes explicit arguments (adapters never read `os.environ`, "D51"). There is **no** local/azure switch anymore: Azure SQL, Blob (unless `LOCAL_STORAGE_DIR`), Service Bus, Key Vault, the gateway and Azure Speech are all mandatory. `api/main.py` additionally requires `FRAME_BUDGET`, `FPS`, `MAX_RETRIES`, `AZURE_AD_TENANT_ID`, `AZURE_AD_CLIENT_ID`, `AZURE_AD_API_SCOPE`.

Environment variable **names** (values intentionally not reproduced):

- Present in `.env`: `AZURE_SPEECH_ENDPOINT, AZURE_SPEECH_KEY, AZURE_SPEECH_REGION, DEFAULT_AZURE_SPEECH_VOICE, AZURE_SPEECH_USE_KEY, AZURE_SQL_CONNECTION_STRING, AZURE_STORAGE_ACCOUNT_NAME, AZURE_STORAGE_VIDEOS_CONTAINER, AZURE_STORAGE_MASTER_CONTAINER, AZURE_SERVICE_BUS_QUEUE, AZURE_SERVICE_BUS_NAMESPACE, FPS, FRAME_BUDGET, RENDER_MAX_CONCURRENCY, RENDER_WORKERS, RENDER_WIDTH, RENDER_HEIGHT, RENDER_QUALITY, MIN_VIDEO_DURATION_S, MAX_VIDEO_DURATION_S, TENANT_ID, CLIENT_ID, CLIENT_SECRET, AZURE_VAULT_URL, GATEWAY_URL, MODEL, IMAGE_MODEL, IMAGE_FALLBACK_MODEL, SECRET_NAME, TEXT_EMBEDDING_MODEL, ENABLE_GUARDRAILS, GUARDRAIL_TIMEOUT_S, GUARDRAIL_MODEL, ENABLE_EMAIL_NOTIFICATIONS, SMTP_HOST, SMTP_PORT, SMTP_USERNAME, SMTP_FROM, SMTP_PAaSSWORD, AZURE_SDK_HTTP_LOGGING, MAX_RETRIES, AZURE_AD_CLIENT_ID, AZURE_AD_TENANT_ID, AZURE_AD_API_SCOPE, CAMERA_PLANNING_ENABLED, GENERATE_ILLUSTRATIONS`.
- Read by code but not in `.env`: `ENABLE_ANTHROPIC_MESSAGES_API, ANTHROPIC_MODEL, AZURE_OPENAI_MAX_CONCURRENCY, MAX_OUTPUT_TOKENS, KEY_VAULT_AUTH, IMAGE_SIZE, IMAGE_QUALITY, IMAGE_STYLE_REFERENCES, IMAGE_STYLE_REFERENCE_DIR, IMAGE_STYLE_SHEET_MAX_SIDE, CC_EMAILS, LOCAL_STORAGE_DIR, RENDER_BROWSER_SANDBOX, AZURE_AD_ALLOWED_TENANTS, AZURE_AD_REQUIRED_APP_ROLE, WEB_ORIGINS, USAGE_LOG_PATH, STALE_RUNNING_MINUTES, LOG_LEVEL`.
- In `.env` but read by nothing: `RENDER_WIDTH, RENDER_HEIGHT, CAMERA_PLANNING_ENABLED`.

#### 6.6.3 Can it run without Azure / corporate network?

No, not without code changes. `build_adapters` hard-fails without `AZURE_SQL_CONNECTION_STRING`, `AZURE_STORAGE_*` (or `LOCAL_STORAGE_DIR`), `AZURE_SERVICE_BUS_*`, Key Vault service-principal settings, `GATEWAY_URL` (an internal LiteLLM gateway), `TEXT_EMBEDDING_MODEL`, and Azure Speech; `api/main.py` hard-fails without Entra settings. Adapter constructors are lazy (no network at import), so the app *starts* only when every variable is set, and the first real call then needs the services. What does run offline: the whole pytest suite (all I/O faked, outbound sockets blocked in `tests/conftest.py`; 1,926 tests pass, ~33 skipped with `SKIP_BROWSER_TESTS=1`) and `scripts/dump_openapi.py`. `README.md` still describes a `RUNTIME_ENV=local` mode that no longer exists, and `scripts/serve_fake.py` (meant to run the app against fakes) imports `tests/fakes/*`, which is not in the repo. Unused local adapters (`OpenAICompatibleLLMProvider`, `LocalJobQueue`, `OutboxEmailSender`, `DiskStorage`) would be the starting point for a local profile.

### 6.7. Important code (verbatim)

**Snippet 1 -- adapter resolution, `config.py:150-176`.** The single composition root: every interface gets exactly one concrete adapter, all Azure, with no partial bundles.

```python
def build_adapters(env: Mapping[str, str] | None = None) -> Adapters:
    """Resolve the full, always-Azure adapter bundle. A full bundle, or a clear failure -- never a
    partial one."""
    load_dotenv()
    env = env if env is not None else os.environ
    llm = config_llm.resolve(env)
    storage = _storage(env)
    vector_store = config_vector_store.resolve(env)
    return Adapters(
        llm=llm,
        tts=_tts_provider(env),
        storage=storage,
        skills=_skill_registry(),
        render_queue=config_queue.resolve(env),
        render=config_render.resolve(env),
        events=config_events.resolve(env),
        vector_store=vector_store,
        images=config_image.resolve(env),
        library=ImageLibrary(storage, vector_store),
        icons=icon_library(storage, vector_store),
        generate_illustrations=config_image.generate_illustrations(env),
        email=config_email.resolve(env),
        guardrail=config_guardrail.resolve(env, llm),
        checkpoints=config_database.resolve_checkpoints(env),
        user_roles=config_database.resolve_user_roles(env),
        user_admin=config_database.resolve_user_admin(env),
    )
```

**Snippet 2 -- the two graph halves, `core/graph/pipeline.py:68-90`.** The script/storyboard split is a checkpoint boundary; the storyboard graph starts with the TTS fan-out.

```python
def build_script_graph(
    checkpointer: BaseCheckpointSaver | None = None, *, max_retries: int = 5
) -> CompiledStateGraph:
    """``plan_segments`` alone: outline + narration, then stop. The first of the two phases
    ``api/pipeline_task.py`` runs back to back -- see ``core/script_lifecycle.py``."""
    builder = StateGraph(GraphState, context_schema=GraphContext)
    add_script_nodes(builder, max_retries=max_retries)
    builder.add_edge(START, "plan_segments")
    builder.add_edge("plan_segments", END)
    return builder.compile(checkpointer=checkpointer)


def build_storyboard_graph(
    checkpointer: BaseCheckpointSaver | None = None, *, max_retries: int = 5
) -> CompiledStateGraph:
    """``synthesize_segment`` through ``capture_storyboard``, then stop -- at the job's one
    review pause, ``AWAITING_STORYBOARD_APPROVAL`` (see ``core/storyboard_lifecycle.py``).
    Seeded with the frozen ``approved_segments`` the script phase produced."""
    builder = StateGraph(GraphState, context_schema=GraphContext)
    add_storyboard_nodes(builder, max_retries=max_retries)
    builder.add_conditional_edges(START, fan_out_to_segments, ["synthesize_segment"])
    builder.add_edge("capture_storyboard", END)
    return builder.compile(checkpointer=checkpointer)
```

**Snippet 3 -- fan-out and edges, `core/graph/node_registration.py:29-39` and `104-112`.** Shows how per-segment parallelism and the join ordering are expressed.

```python
def fan_out_to_segments(state: GraphState) -> list[Send]:
    """One ``synthesize_segment`` task per segment ``plan_segments`` produced, run concurrently
    in the same superstep -- this is the fan-out, and it is what makes the resume test meaningful:
    a failure in one task must not cost the others their already-completed work."""
    return [
        Send(
            "synthesize_segment",
            SegmentTask(job_id=state["job"].job_id, segment=segment, voice=state["job"].voice),
        )
        for segment in state["segments"].values()
    ]
# ...
    builder.add_edge("synthesize_segment", "assign_tiers")
    # No policy: generate_images catches every AdapterError itself and downgrades the block, so
    # nothing it raises is worth retrying the whole node for.
    builder.add_node("generate_images", timed("generate_images", generate_images))
    builder.add_edge("assign_tiers", "plan_visuals")
    builder.add_edge("plan_visuals", "generate_images")
    builder.add_conditional_edges("generate_images", fan_out_to_scene_authoring, ["author_scene"])
    builder.add_edge("author_scene", "collect_scenes")
    builder.add_edge("collect_scenes", "capture_storyboard")
```

**Snippet 4 -- state and reducer, `core/graph/state.py:16-27`.** The dict-keyed reducer is what makes concurrent fan-out writes legal.

```python
def merge_segments(existing: dict[int, Segment], update: dict[int, Segment]) -> dict[int, Segment]:
    """Combine two segment-index maps. Later values win on a repeated key, which never happens
    in practice -- each fan-out task owns exactly one index -- but a plain merge is simpler than
    a merge that asserts disjointness for a case the graph shape already rules out."""
    return {**existing, **update}


class GraphState(TypedDict):
    """The whole run's state, and what gets checkpointed after every superstep."""

    job: VideoJob
    segments: Annotated[dict[int, Segment], merge_segments]
```

**Snippet 5 -- tier resolution, `core/tier_resolver.py:150-180`.** The budget-greedy two-pass promotion that decides how expensive each segment's render is.

```python
    _validate(segments, frame_budget=frame_budget, fps=fps)

    ideals = {segment.index: ideal_tier(segment) for segment in segments}
    assigned = dict.fromkeys(ideals, Tier.STATIC)
    spent = len(segments) * STATIC_FRAME_COST
    order = sorted(segments, key=lambda s: (-s.importance, s.index))

    for target in (Tier.REVEAL, Tier.ANIMATED):
        for segment in order:
            if ideals[segment.index] < target:
                continue
            current = assigned[segment.index]
            step = frame_cost(target, segment.duration_ms, fps) - frame_cost(
                current, segment.duration_ms, fps
            )
            if spent + step <= frame_budget:
                assigned[segment.index] = target
                spent += step

    return TierPlan(
        assignments=tuple(
            TierAssignment(
                index=segment.index,
                ideal=ideals[segment.index],
                assigned=assigned[segment.index],
                frame_cost=frame_cost(assigned[segment.index], segment.duration_ms, fps),
            )
            for segment in sorted(segments, key=lambda s: s.index)
        ),
        frame_budget=frame_budget,
    )
```

**Snippet 6 -- the in-process phase loop, `api/pipeline_task.py:121-164`.** The real "runner": no queue, script flows into storyboard, auto-approval triggers the hand-off.

```python
    async def _phases(self, owner_id: str, job_id: str) -> None:
        job = await self._store.load(owner_id, job_id)
        while True:
            try:
                run = plan_graph_run(job)
            except RenderHandedOff:
                logger.warning("job %s is already handed off to the render queue", job_id)
                return
            job = job.model_copy(update={"status": JobStatus.RUNNING, "error": None})
            await self._store.save(job)
            finished = await self._drive_with_retries(job, run)
            if finished is None:
                return
            if run.phase == Phase.SCRIPT:
                # No human pause here any more: the script phase always flows straight into the
                # storyboard phase, in this same task. The stream is deliberately left open.
                await self._store.save(finished)
                await self._bus.publish(
                    job_id, {"job_status": finished.status.value, "terminal": False}
                )
                job = finished
                continue
            finished, advanced = apply_auto_approval(
                finished,
                run.phase,
                illustrations_generated=self._adapters.generate_illustrations,
            )
            await self._store.save(finished)
            await self._bus.publish(
                job_id, {"job_status": finished.status.value, "terminal": advanced is None}
            )
            if advanced == Phase.STORYBOARD:
                await enqueue_render(
                    self._adapters,
                    job_id,
                    owner_id,
                    finished.owner_preferred_username,
                    job=finished,
                    usage=self._usage,
                )
                if self._notifier is not None:
                    await self._notifier.notify(finished, NotificationType.RENDER_QUEUED)
            await self._bus.end_stream(job_id)
            return
```

**Snippet 7 -- render hand-off, `api/render_handoff.py:33-56`.** The only producer of the cross-repo contract with the agent.

```python
async def enqueue_render(
    adapters: Adapters,
    job_id: str,
    owner_id: str,
    owner_preferred_username: str | None = None,
    *,
    job: VideoJob | None = None,
    usage: UsageStore | None = None,
) -> str:
    # The spoken outro credit (the agent never narrates) is stored before the message is sent,
    # so the agent can never claim a job whose credit is still being written. Re-stored on resume.
    # A cancel marker left by an earlier run must not cancel this one.
    await clear_cancel(adapters.storage, owner_id, job_id)
    if job is not None:
        await store_outro_credit(adapters, job, WORKING_ROOT)
    message_id = await adapters.render_queue.enqueue(
        job_id,
        {"owner_id": owner_id, "owner_preferred_username": owner_preferred_username},
    )
    # Only after the hand-off is sent, and in the background: the approved storyboard's generated
    # pictures join the brand image library (api/library_publish_task.py). Never delays approval.
    if job is not None:
        schedule_library_publish(adapters, usage, owner_id, job)
    return message_id
```

**Snippet 8 -- storyboard approval, `api/storyboard.py:161-196`.** Save-then-send ordering; also the place where a failed send leaves a job stuck (section 12).

```python
@router.post("/jobs/{job_id}/storyboard/approve", response_model=VideoJob)
async def approve_storyboard(
    job_id: str,
    request: Request,
    principal: MutatingPrincipal,
    body: StoryboardApproval | None = None,
) -> VideoJob:
    job = await load_job(request, principal, job_id)
    try:
        job = approve(
            job,
            include_subtitles=body.include_subtitles if body else None,
            illustrations_generated=request.app.state.adapters.generate_illustrations,
        )
    except StoryboardEditNotAllowed as exc:
        raise HTTPException(409, str(exc)) from None
    except StoryboardValidationError as exc:
        raise HTTPException(422, str(exc)) from None
    # Fail here, naming the scene, rather than in the render agent minutes later.
    await require_images_in_storage(request.app.state.adapters.storage, job)
    await request.app.state.job_store.save(job)
    # The boundary of this repo: the job is saved (approved_storyboard_segments frozen) BEFORE the
    # message is sent, so the agent can never claim a job whose record it cannot load. After this
    # the agent owns the job -- see api/render_handoff.py and docs/render-handoff.md.
    await enqueue_render(
        request.app.state.adapters,
        job.job_id,
        principal.owner_id,
        job.owner_preferred_username,
        job=job,
        usage=request.app.state.usage_store,
    )
    notifier = request.app.state.notifier
    if notifier is not None:
        await notifier.notify(job, NotificationType.RENDER_QUEUED)
    return job
```

**Snippet 9 -- graph driving with checkpoint resume, `api/graph_drive.py:48-80`.** How fresh-vs-resume is decided and how progress reaches the UI.

```python
    async with adapters.checkpoints(working_dir) as saver:
        graph = graph_builders[run.phase](saver, max_retries=max_retries)
        gconfig = {"configurable": {"thread_id": run.thread_id}}
        # Connecting creates the checkpoint store (Azure SQL's tables) before any checkpoint is
        # ever written -- checking for its existence says nothing about whether
        # this thread_id has actually run before. Asking the saver directly is the only correct
        # check: `None` means a genuinely first attempt, gets the full initial state; anything
        # else -- a retry after a transient failure, or the explicit resume endpoint -- means
        # `None` input (continue from the last checkpoint).
        existing_checkpoint = await saver.aget_tuple(gconfig)
        input_state = (
            {"job": job, "segments": run.seed_segments} if existing_checkpoint is None else None
        )
        async for event in graph.astream_events(
            input_state, gconfig, context=context, version="v2", durability="sync"
        ):
            stage = summarize_node_event(event)
            if stage is not None:
                await bus.publish(job.job_id, stage)
                # Otherwise a REST poll (or the frontend's SSE-triggered refetch) sees an empty
                # `segments[]` for the entire run and only ever jumps straight to the finished
                # state.
                if stage.get("stage") == "end":
                    in_progress = await graph.aget_state(gconfig)
                    await store.save(assemble_preview(in_progress.values))
                    if usage is not None:
                        await usage.flush(job.owner_id, job.job_id)
        snapshot = await graph.aget_state(gconfig)
    finished: VideoJob = snapshot.values["job"]
    segments = list(snapshot.values["segments"].values())
    if run.phase == Phase.SCRIPT:
        return complete_script_phase(finished, segments)
    return begin_storyboard_review(finished, segments)
```

**Snippet 10 -- authentication dependency, `api/auth.py:70-117` (abridged docstrings).** Bearer vs cookie split that every route relies on.

```python
    async def principal(self, request: Request, *, bearer_only: bool = False) -> Principal:
        token = _bearer_token(request)
        if token is None and not bearer_only:
            token = request.cookies.get(SESSION_COOKIE)
        if not token:
            raise _unauthorized("no bearer token or session cookie")
        try:
            claims = await self._verifier.verify(token)
        except TokenInvalid as exc:
            # Logged with the real reason, answered with a flat 401 -- a caller must not be able to
            # probe which check it failed.
            logger.info("rejected token: %s", exc)
            raise _unauthorized("invalid token") from None
        return _principal_from(claims)


async def current_principal(
    request: Request,
    _credentials: Annotated[HTTPAuthorizationCredentials | None, Security(_bearer_scheme)] = None,
) -> Principal:
    return await _authenticator(request).principal(request)


async def mutating_principal(
    request: Request,
    _credentials: Annotated[HTTPAuthorizationCredentials | None, Security(_bearer_scheme)] = None,
) -> Principal:
    return await _authenticator(request).principal(request, bearer_only=True)


CurrentPrincipal = Annotated[Principal, Depends(current_principal)]
MutatingPrincipal = Annotated[Principal, Depends(mutating_principal)]
```

**Snippet 11 -- token verification core, `api/token_verifier.py:62-101`.** Pins RS256, audience, issuer-from-tid, tenant allow-list, scope, optional app role and `oid`.

```python
    async def verify(self, token: str) -> dict[str, Any]:
        """Return the validated claims, or raise ``TokenInvalid``."""
        header = self._header(token)
        # (2) Select the key by `kid`. RS256 is pinned rather than read from the header --
        # honouring the token's own `alg` is exactly how `alg: none` and HMAC-confusion work.
        if header.get("alg") != "RS256":
            raise TokenInvalid(f"unexpected signing algorithm {header.get('alg')!r}")
        kid = header.get("kid")
        if not kid:
            raise TokenInvalid("token header carries no kid")
        try:
            signing_key = await self._keys.key_for(kid)
        except SigningKeyUnavailable as exc:
            raise TokenInvalid(str(exc)) from exc

        # The unverified `tid` is used *only* to build the issuer string that the real,
        # signature-checked decode below then enforces -- and step (6) re-checks the verified
        # `tid` against it afterwards, so a forged `tid` cannot survive the round trip.
        claimed_tid = self._unverified_tid(token)
        expected_issuer = self._expected_issuer(signing_key, claimed_tid)

        # (4)(5) Signature, exp, nbf, plus aud and iss, all inside PyJWT.
        try:
            claims = jwt.decode(
                token,
                key=signing_key.key,
                algorithms=["RS256"],
                audience=self._config.client_id,
                issuer=expected_issuer,
                options={"require": ["exp", "iat", "iss", "aud", "sub"]},
            )
        except jwt.PyJWTError as exc:
            raise TokenInvalid(f"token rejected: {exc}") from exc

        self._check_tenant(claims, claimed_tid)
        self._check_scope(claims)
        self._check_app_role(claims)
        if not claims.get("oid"):
            raise TokenInvalid("token carries no oid claim")
        return claims
```

**Snippet 12 -- LLM call wrapper, `adapters/azure/keyvault_bearer_llm_provider.py:211-251`.** Every structured LLM call in the system goes through this parse/validate path.

```python
        try:
            completion = await client.chat.completions.create(
                model=self.model,
                messages=messages,  # type: ignore[arg-type]
                response_format=type_to_response_format_param(schema),
                max_completion_tokens=self.max_output_tokens,
            )
        except openai.APIStatusError as exc:
            if _debug_logging_enabled():
                logger.error(
                    "llmproxy request failed, HTTP %d: %s\nreproduce with:\n%s",
                    exc.status_code,
                    exc.message,
                    _as_curl(exc.request),
                )
            raise
        usage_meter.record_completion(self.model, schema.__name__, completion)

        choice = completion.choices[0]
        if choice.message.refusal is not None:
            raise StructuredOutputError(
                f"the model refused a {schema.__name__} request: {choice.message.refusal}"
            )
        if choice.finish_reason == "length":
            raise StructuredOutputError(
                f"the {schema.__name__} response was cut off at the token limit before it was "
                "complete; the object is truncated rather than invalid"
            )
        try:
            data = json.loads(choice.message.content or "")
        except ValueError as exc:
            raise StructuredOutputError(
                f"the model returned no parsable {schema.__name__} body "
                f"(finish_reason={choice.finish_reason!r})"
            ) from exc
        data = clean_reply(data, schema)
        if not carries_payload(data, schema):
            raise _EmptyReply(
                f"the model returned no {schema.__name__} fields at all: {str(data)[:200]}"
            )
        return schema.model_validate(data)
```

**Snippet 13 -- per-call structured-output retry, `core/graph/nodes/structured_retry.py:27-48`.** Isolates schema failures per LLM call so one bad call does not re-run a whole node.

```python
async def generate_with_bounded_retries(
    llm: LLMProvider,
    prompt: str,
    schema: type[T],
    *,
    system: str | None = None,
    max_attempts: int = 2,
) -> T:
    """Call ``llm.generate``, retrying only ``StructuredOutputError`` up to ``max_attempts``
    times total for this one call. Raises the last ``StructuredOutputError`` if every attempt
    fails; any other exception is raised on the first attempt, unretried."""
    if max_attempts < 1:
        raise ValueError(f"max_attempts must be at least 1, got {max_attempts}")

    last_exc: StructuredOutputError | None = None
    for _ in range(max_attempts):
        try:
            return await llm.generate(prompt, schema, system=system)
        except StructuredOutputError as exc:
            last_exc = exc
    assert last_exc is not None  # max_attempts >= 1 is the only way to reach here
    raise last_exc
```

**Snippet 14 -- metadata vs blob routing, `adapters/azure/sql_storage.py:18-24`.** Decides which keys become SQL rows and which stay in Blob.

```python
DOCUMENT_PREFIXES = ("jobs/", "projects/", "learning/", "assets/")


def is_document_key(key: str) -> bool:
    """Metadata records are the ``.json`` keys under the four owner-scoped families. Uploaded
    originals (``assets/.../blob``) and job artifacts (``{job_id}/segments/...``) are not."""
    return key.endswith(".json") and key.startswith(DOCUMENT_PREFIXES)
```

**Snippet 15 -- failure bookkeeping, `api/job_failure.py:42-68` (lines 42, 52-68).** What a failed attempt writes; contains two defects noted in section 12.

```python
    final = attempt >= max_attempts
    if final and job.owner_id:
        await release_locked_assets(store, storage, job.owner_id, job.job_id)
    update = (
        {"status": JobStatus.FAILED, "error": str(exc)[:500]}
        if final
        else {"status": JobStatus.QUEUED, "error": None}
    )
    try:
        await store.save(job.model_copy(update=update))
    except Exception:
        logger.exception("could not persist %s status for job %s", update["status"], job.job_id)
    try:
        await bus.publish(job.job_id, {"job_status": JobStatus.FAILED.value, "terminal": final})
        if final:
            await bus.end_stream(job.job_id)
    except Exception:
        logger.exception("could not announce failure of job %s", job.job_id)
    return final
```

### 6.8. Data persisted

#### 6.8.1 Azure SQL (`sql/schema.sql`, destructive drop-and-recreate script)

| Table | Columns | Notes |
|---|---|---|
| `dbo.user_groups` | `group_id INT IDENTITY PK`, `group_name NVARCHAR(200) UNIQUE`, `created_at DATETIME2(3)` | A team; carries no role |
| `dbo.users` | `preferred_username NVARCHAR(256) CI collation PK` (sign-in e-mail), `display_name`, `uid NVARCHAR(256) NULL` (token `oid`, filled at first `/users/me/role`; filtered unique index), `role` CHECK in (`user`,`superadmin`), `is_active BIT` default 1, `group_id FK`, `created_at`, `updated_at` | Provisioned manually (`sql/add_user.sql`) or via `/admin/users` |
| `dbo.documents` | `doc_key NVARCHAR(400) BIN2 PK`, `owner_id` (indexed, no FK), `owner_preferred_username` (FK -> `dbo.users` in `schema.sql` only), `content NVARCHAR(MAX)` (the JSON record), `content_type`, `updated_at` | All metadata records (jobs, projects, learning, assets). Upsert via `MERGE ... WITH (HOLDLOCK)`. `SqlDocuments` also self-creates this table if missing **without** the FK and CI collation |
| `dbo.lg_checkpoints` | `thread_id, checkpoint_ns, checkpoint_id` (PK), `parent_checkpoint_id, type, [checkpoint] VARBINARY(MAX), metadata VARBINARY(MAX), updated_at` | LangGraph checkpoints |
| `dbo.lg_writes` | `thread_id, checkpoint_ns, checkpoint_id, task_id, idx` (PK), `channel, type, value VARBINARY(MAX)` | LangGraph pending writes |

Every SQL call opens a connection on a dedicated 16-thread pool, 3 attempts with 0.5 s backoff; the Docker image turns ODBC pooling on.

#### 6.8.2 Storage keys (Blob unless `.json` under a document prefix)

| Key template | Content | Backend |
|---|---|---|
| `jobs/{owner}/{job}/job.json`, `jobs/{owner}/index.json` | Job record, per-owner job id index | SQL |
| `jobs/{owner}/{job}/usage.json` | API-side usage ledger (raw units per stage/purpose/kind/model) | SQL |
| `jobs/{owner}/{job}/usage_render.json` | Agent's usage ledger, read by `GET /jobs/{id}/usage` | SQL |
| `jobs/{owner}/{job}/cancel_requested` | Cancel marker for the agent | Blob |
| `projects/{owner}/{project}/project.json`, `projects/{owner}/index.json`, `projects/{owner}/{project}/thumbnail` | Projects | SQL / Blob |
| `learning/{owner}/{topic}/topic.json`, `learning/{owner}/index.json`, `.../trainer/{lesson}.json`, `.../assessment/{lesson}.json`, `learning/{owner}/{topic}/thumbnail` | Courses, trainer chats, assessments, cover | SQL / Blob |
| `assets/{owner}/{asset}/asset.json`, `.../blob`, `.../extracted.json`, `.../analysis.json`, `assets/{owner}/index.json` (+ child image folders) | Uploads, extracted text, image analysis | SQL / Blob |
| `{job_id}/segments/{n}/narration.wav`, `narration-proposal.wav` | TTS audio (live / pending proposal) | Blob |
| `{job_id}/segments/{n}/storyboard.png`, `storyboard-proposal.png`, `storyboard-image-proposal.png` | Storyboard previews | Blob |
| `{job_id}/outro_credit.wav`, `{job_id}/thumbnail` | Outro credit audio, cover | Blob |
| `library/catalog.json`, `library/icons/catalog.json`, `library/...` | Brand image and icon libraries (shared master container) | Blob (master) |
| `notifications/{owner}/{job}/{kind}.json` | E-mail audit records | Blob |
| Agent-written: `video_key`, `subtitles_key`, `permanent_video_key`, segment `clip_key` | Final outputs | Blob |

Job artifacts under `{job_id}/...` are not owner-prefixed; access control relies on the route first loading the owner-scoped job record.

#### 6.8.3 Other persisted data

- **Usage**: `adapters/usage_meter.py` keeps an in-memory per-job ledger flushed to `usage.json` after each node and at task end, and appends one JSON line per billed call to `USAGE_LOG_PATH` (default `runtime_data/usage.jsonl`, container-local, ephemeral). Gateway cost header `x-litellm-response-cost` is captured and preferred; `core/usage_prices.json` provides list-price fallback. `GET /admin/usage` rolls up dollars per user and group.
- **Checkpoints**: SQL tables above; never pruned by this repo.
- **Local scratch**: `artifacts/_api_run/{job_id}/...` (relative to CWD) holds WAVs, composed HTML, fonts, GSAP and PNGs per segment; never deleted.
- **In-memory**: event history per job (`LocalEventChannel._history`, never evicted), pipeline tasks, JWKS cache.

### 6.9. Prompt / runtime skills (`runtime_skills/`)

Each pack is markdown with YAML front matter (`author`, `updated`, `notes`, `applies_to`, optional `enforcement`). `core/graph/nodes/skill_prompt.py::load_step_prompt` loads a step pack plus `house-style` as the system prompt.

| Pack | Lines | Used by | Purpose |
|---|---|---|---|
| `house-style.md` | 81 | every LLM step (system prompt) | Audience, voice, tone, punctuation/pacing rules for TTS |
| `outline.md` | 79 | `outline.py` | Topic -> ordered segments (~28 s each), segment 0 title rules, beginner on-ramp |
| `scripting.md` | 94 | `scripting.py`, `narration_reauthor.py` | Per-segment narration, ~2.5 words/s, "say it where it is shown" |
| `greeting.md` | 47 | `greeting.py` | Opening hello + preview segment |
| `summary.md` | 39 | `summary.py` | Closing recap from the full transcript |
| `signoff.md` | 33 | `signoff.py` | Closing thank-you before outro bumper |
| `visual-plan.md` | 334 | `visual_plan.py` | Whole-video layout/block planning, variety rules, image source rules |
| `scene-authoring.md` | 271 | `scene_author.py`, `scene_fill.py`, `scene_reauthor.py` | Filling one block's payload, anchors, per-block rules |
| `annotation-authoring.md` | 68 | `annotation_author.py` | Placing cursor annotations on filled scenes |
| `scene-illustration.md` | 157 | `core/illustration_skill.py`, `generate_images.py`, image swaps | Brand illustration style sent to the image model, hook thresholds, "Generated with AI" label; `enforcement: enforce` |

Other LLM prompts are built in code (no pack): learning outline, lesson content, trainer reply, assessment generation/grading, image analysis, guardrail, greeting title.

### 6.10. Tests

- 110 `test_*.py` files plus 9 helper modules (`conftest.py`, `*_fixtures.py`, `*_world.py`, `guardrail_fakes.py`, `usage_helpers.py`, `isolated_parse_stub.py`); 1,926 tests collected. Local run: all pass, ~33 skipped with `SKIP_BROWSER_TESTS=1`.
- Hermetic: `tests/conftest.py` overwrites every credential-like env var with an inert value before import and monkeypatches `socket.connect` to refuse non-loopback addresses; uploads are parsed in-thread (`ISOLATE=False`); auth is replaced with `app.dependency_overrides[current_principal/mutating_principal]`.
- Well covered: visual blocks and templates (`test_visual_blocks.py` 127 tests), block triggers, scene variety/transitions/motion, storyboard image swap/cleanup/reopen, generated images and brand hooks, image library/dedupe/placement, document extraction and isolated parsing, guardrail, job cancel/failure/events stream, usage ledger/cost/rollup, learning edits and lesson video regeneration, SCORM caption cues, duration planning, sentence casing, the three CI security tests (diagram script injection, diagram references, render process isolation).
- Notable gaps (no test file references them): `core/tier_resolver.py` (despite the docstring's "exhaustively tested in T6"), `build_script_graph` / `build_storyboard_graph` end to end, `api/token_verifier.py` / `EntraTokenVerifier` and the cookie/bearer split, `require_superadmin` and `/admin/*`, `/users/me/role` login gate, `config.build_adapters` wiring (`tests/test_config.py` is cited in `config.py:15` but does not exist), `config_secret_env.drop_secrets_from_environment`, `AzureSqlSaver`/`SqlCheckpointTable`/`SqlDocuments`, `ServiceBusJobQueue`, `AzureSpeechTTS`, `storyboard/approve` route.
- Missing support files referenced by code/tests: `tests/fakes/`, `tests/test_graph_pipeline.py`, `tests/test_fakes.py`, `tests/test_interfaces.py`, `tests/test_slot_schemas.py`.
- CI runs **only** the three security test files; the full suite is never run in the pipeline, and `pytest` is not in `requirements.txt`.

### 6.11. Build, deploy and operations

- **Docker**: `python:3.11-slim-bookworm`, installs Microsoft ODBC Driver 18 and enables unixODBC pooling, `pip install -r requirements.txt`, `playwright install --with-deps chromium`, copies the repo minus `.dockerignore` (tests, scripts, docs, `.env`, `cli.py`, `openapi.json` excluded), runs as non-root `app`, `uvicorn api.main:app --port 8080`. No Node.js (HyperFrames is not needed by the API).
- **CI (PR and main)**: pip-audit with 14 pypdf CVEs ignored (finding VG-05, fix = pypdf 6.21.4), `ruff check` + `ruff format --check`, 3 security tests, boundary greps (`core/` must not import `adapters.`/`azure`/`openai`/`playwright`; `langgraph` only in `core/graph/`), 200-line ceiling on every `.py`, `python -m scripts.dump_openapi` published as artifact `openapi`.
- **CD (main only)**: `DeployDev` then `DeployProd` (environment approval gate `videogen-prod`), each `az acr build` + `az containerapp update --revision-suffix b<BuildId>`, variables from groups `videogen-api-<env>`.
- **Operational notes**: never run uvicorn with `--reload` on Windows (explained in `api/main.py:19-30`); logging forced to INFO; Azure SDK HTTP logging muted unless `AZURE_SDK_HTTP_LOGGING`.
- **Process model**: one process holds pipeline tasks, the event bus, `index_lock` and SSE subscribers, so the design assumes a single API replica.

### 6.12. Gaps, bugs, risks, inconsistencies

#### 6.12.1 Security and access control

1. **Login gate is not enforced server-side.** `dbo.users` provisioning / `is_active` is checked only in `api/user_roles.py:237-248` (`GET /users/me/role`) and `require_superadmin` (`api/user_roles.py:271-281`). Every other route (`CurrentPrincipal` / `MutatingPrincipal`, `api/auth.py:116-117`) accepts any valid token from the tenant with the scope. An unprovisioned or deactivated user can call `POST /jobs`, upload assets, generate courses, and spend LLM/TTS/image budget directly against the API. `AZURE_AD_REQUIRED_APP_ROLE` would close this at the token level but is not set in `.env`. In `schema.sql` deployments, `dbo.documents.owner_preferred_username` has an FK to `dbo.users`, so an unprovisioned user's job save would instead fail with a SQL error (500), which is accidental, not designed, protection, and absent where `SqlDocuments` auto-created the table without the FK (`adapters/azure/sql_documents.py:25-43`).
2. **Bearer key can be logged.** `adapters/azure/keyvault_bearer_llm_provider.py:53-69,218-225`: with `LOG_LEVEL=DEBUG`, a failed gateway call logs a curl command including the `Authorization: Bearer` header (the live gateway key).
3. **No upload size limit.** `api/assets.py:69` does `await file.read()` with no cap (likewise `api/asset_management.py:91` and `api/storyboard_images.py:106`); large uploads are held in memory, stored, and parsed. Only the parse child's output is capped (256 MiB, `api/isolated_parse.py:42`).
4. **`POST /voices/preview` uses the read dependency** (`api/voices.py:66`, `CurrentPrincipal`), so it accepts the `SameSite=None` cookie even though it triggers a billed TTS call. This contradicts the rule in `api/auth.py:96-113` that state-changing/spending routes are bearer-only. A JSON body limits practical CSRF, but it is inconsistent.
5. **`POST /assets` accepts any `project_id`** without checking it belongs to the caller (`api/assets.py:64,80`); low impact because data stays owner-scoped, but dangling/foreign ids can be stored.
6. **Docstring claims vs code in tenancy.** `api/token_verifier.py:158-169` says the expected issuer is built "from that configured, literal tenant rather than from the token's own claim", but `_expected_issuer` (`:119-124`) builds it from the token's `tid`; tenant pinning comes from `allowed_tenants` (defaulting to `{AZURE_AD_TENANT_ID}`, `api/main.py:103-113`). If `AZURE_AD_ALLOWED_TENANTS` lists several tenants, `owner_id = oid` alone (`:169`) is no longer guaranteed unique.
7. **Session cookie is the raw access token** (`api/auth.py:138-145`), 30-minute max-age, `SameSite=None`. Acceptable by design, but any XSS-independent leak of the cookie equals the bearer token.
8. **Prompt injection surface.** Uploaded document text and image OCR are interpolated into outline/narration/trainer prompts (`core/graph/nodes/source_context.py`, `scripting.py::image_grounding_section`). The guardrail checks uploads only for unsafe content and is off unless `ENABLE_GUARDRAILS` is true.
9. **Committed personal data.** `sql/add_user.sql` contains a real person's display name and sign-in e-mail as defaults (values intentionally not reproduced here).
10. **Known-vulnerable parser.** pypdf 6.20.1 with 14 CVEs suppressed in `azure-pipelines.yml:37-44` (mitigated by process isolation, still pending upgrade).

#### 6.12.2 Correctness / reliability bugs

11. **Approved job can get stuck in `QUEUED`.** `api/storyboard.py:180-192` saves the approved job (`status=QUEUED`, `storyboard_status=APPROVED`) before `enqueue_render`; if the Service Bus send (or `store_outro_credit`) fails, the request 500s, the job is not resumable (`RESUMABLE` in `api/jobs.py:195-197` excludes `QUEUED`), and `plan_graph_run` refuses it. Only workaround is cancel then resume. Same pattern in `api/pipeline_task.py:148-160` for auto-approval. Concurrent double-approve can also send two messages (no lock or conditional write).
12. **Failure handler overwrites newer state with a stale snapshot.** `api/job_failure.py:59` saves `job.model_copy(update=...)` where `job` is the snapshot from before the attempt, discarding the mid-run preview segments and `source_asset_ids` written during the attempt (the code even reloads for asset release because of this, `:31-41`).
13. **Wrong status in non-final failure event.** `api/job_failure.py:63` always publishes `job_status: "failed"` even when the attempt is not final and the job was set back to `QUEUED`.
14. **Retry amplification.** Provider (4) x per-call structured retries (2) x node `RetryPolicy` (`MAX_RETRIES`) x phase retries (`MAX_RETRIES`, `api/pipeline_task.py:166-193`) means one persistently failing LLM call can be attempted dozens of times, each billed.
15. **Single-replica assumptions.** `PipelineRunner` tasks, `index_lock` (`api/app.py:128`), `LocalEventChannel` history/subscribers and `is_stale_running` (`api/job_staleness.py:16-20`) are all per process. With more than one Container App replica, SSE subscribers on another replica see nothing, index read-modify-writes race, and a job running on replica A can be judged stale and resumed on replica B.
16. **Unbounded memory / disk growth.** `LocalEventChannel._history` (`adapters/local/event_channel.py:33,65`) is never evicted; `artifacts/_api_run/{job}` scratch dirs (`api/graph_drive.py:20,40`) are never removed; LangGraph checkpoints in SQL are never pruned; `JobStore.delete` leaves all `{job_id}/segments/...` blobs behind (`api/job_store.py:113-116`).
17. **Index and record are two writes** (`api/jobs.py:116-117`); a crash between them leaves an orphan id (tolerated on read but never repaired).
18. **Pipeline not durable.** A process restart kills every in-flight script/storyboard task; jobs remain `RUNNING` until `STALE_RUNNING_MINUTES` (30) and a manual resume.

#### 6.12.3 Stale documentation and inconsistencies

19. **README is out of date**: describes `RUNTIME_ENV=local|azure` (removed; `config.py:7-15`), says the CLI produces an MP4 via ffmpeg (the graph stops at storyboard capture; mux lives in the agent), lists `web/` (separate repo), `cp .env.example .env` (no `.env.example`), "six contracts" (there are ten interfaces), and `/tiers` (no such route).
20. **Leftover `RUNTIME_ENV` mentions**: `config_llm.py:1` ("in every RUNTIME_ENV"), `config_queue.py:8`, `api/main.py:4`, `api/artifacts.py:1-2`, `cli.py:2`, `scripts/hook_session_start.py:46`, `scripts/migrate_to_projects.py:44`.
21. **Misspelled secret env var `SMTP_PAaSSWORD`**: required by `config_email.py:37`, dropped by `config_secret_env.py:21`, and present in `.env` under the same spelling. It works only because all three agree; anyone setting `SMTP_PASSWORD` gets a startup failure.
22. **References to files that do not exist** (moved to the agent repo or gitignored): `docs/render-handoff.md` (4 refs, e.g. `core/graph/pipeline.py:9`, `api/render_handoff.py:6`), `core/graph/nodes/render_scene.py` and `finalize.py`, `api/runner.py` (5 refs), `api/script.py`, `rendering/static.py` (`capture_storyboard.py:4`), `rendering/geometry_findings.py` (`scene_reauthor.py:2`), `mux/ffmpeg_run.py`, `core/thumbnail_pick.py`, `tests/test_config.py` (`config.py:15`), `tests/fakes/*` (`scripts/serve_fake.py`, `tests/conftest.py:23`), plus `CLAUDE.md`, `handoff.md`, `decisionlog.md`, `tasks.md` (README "Development").
23. **Docstrings contradicting code**: `capture_storyboard.py:7-10` says "a plain loop, not gather" but `:87-94` uses `asyncio.gather`; `core/job_status.py:14-17` refers to `build_final_render_graph` (does not exist here); `api/main.py:93-96` says `create_app` still accepts `verifier=None` for tests, but its signature requires a verifier (`api/app.py:68-74`); `synthesize.py:1-5` still calls itself a "skeleton" demonstration over "placeholder" segments; `collect_scenes.py:1-7` describes a `render_scene` fan-out that is not in this graph.
24. **"Config only at the edge" rule broken**: `core/duration_bounds.py:50-51` reads `MIN/MAX_VIDEO_DURATION_S` from the environment at import, and `api/job_staleness.py:13` reads `STALE_RUNNING_MINUTES`, although `core/` claims to read no config and `api/main.py:3-7` claims to be the only `api/` module reading the environment.
25. **Unused / dead configuration and code**: `.env` keys `RENDER_WIDTH`, `RENDER_HEIGHT`, `CAMERA_PLANNING_ENABLED` are read by nothing; `RENDER_WORKERS` / `RENDER_QUALITY` only feed HyperFrames `render`/`lint`, which the API never calls; `ENABLE_ANTHROPIC_MESSAGES_API` only swaps the model name (`config_llm.py:31-35`), not the API shape. Unreferenced adapters: `AzureOpenAILLMProvider`, `AzureEmbeddingVectorStore`, `OpenAICompatibleLLMProvider`, `ServiceBusEventChannel`, `LocalJobQueue`, `OutboxEmailSender`, and the HyperFrames half of `PlaywrightHyperFramesRenderBackend`. Legacy enum members `AWAITING_SCRIPT_APPROVAL`, `ScriptStatus.AI_GENERATED/DRAFT` are kept only for old records.
26. **Schema drift**: `sql/schema.sql` (FK on `owner_preferred_username`, CI collation) vs the table `SqlDocuments` creates itself (`adapters/azure/sql_documents.py:25-43`, no FK, default collation). `schema.sql` is destructive by design (drops all tables) and there is no migration tooling.
27. **Dependency hygiene**: `azure-keyvault-secrets==4.11.3` listed twice in `requirements.txt`; `truststore` imported (`keyvault_bearer_llm_provider.py:28`) but only present transitively; no dev requirements (pytest, pytest-asyncio, ruff) pinned; `.venv` runs Python 3.12 while Docker/CI use 3.11.
28. **`api/outro_credit.py` starts with a UTF-8 BOM** (U+FEFF); tools that parse with plain `utf-8` fail on it.

#### 6.12.4 CI would not pass as configured

29. **200-line ceiling** (`azure-pipelines.yml`, CLAUDE.md rule): 33 non-venv `.py` files exceed 200 lines (19 outside `tests/`), including production modules `adapters/azure/keyvault_bearer_llm_provider.py` (285), `adapters/azure/tts_provider.py` (271), `adapters/usage_meter.py` (267), `core/video_job.py` (258), `core/usage_cost.py` (250), `api/jobs.py` (248), `core/graph/nodes/scene_author.py` (236), `core/storyboard_image_swap.py` (235), `api/learning.py` (228), `adapters/azure/storage.py` (216), `core/graph/nodes/visual_plan.py` (213), `core/graph/nodes/source_context.py` (212), `api/document_images.py` (209), `core/block_triggers.py` (208), `adapters/azure/sql_user_admin.py` (208), `core/models.py` (206), `extraction/images.py` (204), `api/storyboard_images.py` (204), and `scripts/verify_ust_look.py` (743). The `find` in CI also has no exclusion for `tests/` (14 test files exceed 200).
30. **Lint**: `ruff check` reports 32 errors (SIM905, RUF001, RUF007, B905, I001 import order in `api/app.py` and `api/usage_store.py`, etc.) and `ruff format --check` reports 40 files to reformat.
31. **Coverage in CI**: only 3 of 110 test files run in the pipeline (section 10).
32. Boundary greps do pass (no vendor SDK import in `core/`; `langgraph` only under `core/graph/`).

#### 6.12.5 Design observations for the reviewer

- Metadata is stored as whole JSON documents in one SQL table keyed by storage path, plus hand-maintained `index.json` documents per owner; listing/filtering is done in Python (`api/jobs.py:174-177`). There is no relational model for jobs, projects or assets beyond users/groups.
- The API holds both web serving and long CPU/IO pipeline work (LLM fan-out, TTS, Playwright screenshots) in one process; scaling, isolation and restart behaviour all follow from that (items 15, 18).
- The cross-repo contract (queue message shape, `job.json` fields the agent reads, `usage_render.json`, cancel marker, `GENERATE_ILLUSTRATIONS` must be set identically on both services) exists only in code comments and a gitignored `docs/render-handoff.md`.
- Much of the code is defensive post-processing of LLM output (variety, dedupe, anchors, annotation budget, sentence case, brand hooks); it is well documented inline but heavily coupled to prompt pack wording.

---

## 7. videogen-agent

> Scope: the render worker repo (`videogen-agent`). Written for a reviewer who does not have the source. All file paths are relative to the repo root. Line numbers refer to the working copy as read on 18 Dec 2026. Secrets, connection strings, tenant/client IDs, email addresses and internal hostnames are deliberately omitted or shown as `<REDACTED>`; environment variables are listed by **name only**.

### 7.1. Purpose and the hand-off contract with the `api` repo

**What it is.** The system has three repos: `ui` (browser front end), `api` (orchestrator: script, TTS narration, image generation, scene authoring, storyboard screenshots and the one human review gate), and `agent` (this repo). This repo is the "Background Processing" box. It takes a job whose storyboard a user approved in `api` and produces the final narrated MP4. It renders each segment, muxes narration onto it, concatenates the clips (plus intro/outro bumpers and optional music), writes an SRT, and updates the job record. It runs as an **Azure Container Apps Job**. One execution claims one queue message, renders that one job, and exits.

**Tech stack**

| Layer | Technology |
|---|---|
| Language/runtime | Python 3.11 (`python:3.11-slim-bookworm` image), asyncio throughout |
| Orchestration | LangGraph (`StateGraph`, `Send` fan-out, `Runtime[GraphContext]`, checkpointer). The code uses `context_schema=` and `durability="sync"` |
| Data contracts | Pydantic v2 (`VideoJob`, `Segment` with `extra="forbid"`) |
| Queue | Azure Service Bus queue via `azure-servicebus` async, `DefaultAzureCredential`, `AutoLockRenewer` |
| Blob storage | `azure-storage-blob` aio (videos container + "master" container) |
| Metadata + checkpoints | Azure SQL via `pyodbc` + Microsoft ODBC Driver 18. Table `dbo.documents` stores JSON records; a custom LangGraph saver stores checkpoints |
| LLM (scene recovery only) | OpenAI SDK pointed at an internal gateway. The bearer key comes from Key Vault (`azure-keyvault-secrets`). Uses `truststore` for the corporate CA and `tenacity` for retries |
| HTML composition | Jinja2 templates (`rendering/templates/*.html`), vendored GSAP, Aptos fonts, and a vendored WebGPU/three.js module `frost.js` |
| Stills (Tier 0/1) | Playwright 1.64.0 (pinned) driving system Google Chrome (`channel="chrome"`) |
| Full animation (Tier 2) + lint/check | HyperFrames Node CLI `hyperframes@0.8.15` (pinned in `package.json`) on Node 24, using system Chrome via `HYPERFRAMES_BROWSER_PATH` |
| A/V | ffmpeg/ffprobe subprocesses (never moviepy) |
| Email | `smtplib` STARTTLS relay with tenacity retry |
| CI/CD | Azure DevOps (`azure-pipelines.yml`, `pipelines/deploy-steps.yml`): `az acr build`, then `az containerapp job update` |
| Lint | ruff (line length 100; rules E,F,I,UP,B,SIM,RUF) |

**Architectural rules (from `CLAUDE.md`)**
- `core/` imports no vendor SDK. `langgraph` is allowed only under `core/graph/`. A CI grep enforces this.
- Interfaces live in `interfaces/` and implementations in `adapters/`. Only `config*.py` may name concrete adapter classes.
- Every `.py` file has a 200-line ceiling (CI step). Modules named `utils/helpers/common/misc` are not allowed.
- Invariants:
  1. Durations are *measured* (from TTS in the api repo), never estimated.
  2. The LLM never writes HTML. It fills strict-schema slot payloads and Jinja renders them.
  3. Each segment is muxed to exactly its audio length, then all segments are concatenated.
  4. Adapters have parity.
  5. After hand-off, the agent is the **only writer** of the job record.

#### 7.1.1 The message (api → agent)

| Item | Value |
|---|---|
| Queue | `AZURE_SERVICE_BUS_QUEUE` in namespace `AZURE_SERVICE_BUS_NAMESPACE` (both required, no defaults) |
| Auth | `DefaultAzureCredential` (managed identity when deployed). The agent needs *Data Receiver* |
| `message_id` | the `job_id` |
| Body | JSON `{"owner_id": "<id>", "owner_preferred_username": "<email, optional>"}`. The job itself is **not** in the message |
| Producer/consumer | `api` is the only producer (on storyboard approval or resume). The agent is the only consumer. There is no `kind` field and no filtering |
| Delivery | At-least-once. Duplicates are tolerated: a record already in `succeeded`/`failed`/`cancelled` is acked and dropped |
| Poison | A non-JSON or non-object body is dead-lettered in `dequeue` (`undecodable_body`). A body missing `owner_id` raises and goes through the failure path |

#### 7.1.2 What the agent reads

- **Job record**: `jobs/{owner_id}/{job_id}/job.json` (`core.video_job.VideoJob`). `SqlRoutedStorage` routes every `.json` key under `jobs/`, `projects/`, `learning/` or `assets/` to the Azure SQL table `dbo.documents`, not to Blob (`adapters/azure/sql_storage.py:18-24`). At hand-off the record has `status=queued`, `script_status=approved`, `storyboard_status=approved`, and **`approved_storyboard_segments`**, the frozen list the agent renders. Each `Segment` carries `narration`, `duration_ms` (measured), `word_marks`, `tier`, `scene` (authored scene dict) and `storyboard_key`. The record also carries `voice`, `language`, `topic`, `include_subtitles`, `background_music`, `illustrations_generated`, `storyboard_version`, `owner_preferred_username` and other fields.
- **Blobs (videos container)**:
  - `{job_id}/segments/{i}/narration.wav`. All are downloaded before the graph starts (`render_inputs.fetch_narration`). If any is missing, the attempt fails.
  - Scene images at `ImageRef.storage_key`.
  - `{job_id}/outro_credit.wav` (optional).
- **Master container** (`AZURE_STORAGE_MASTER_CONTAINER`):
  - `intro.mp4`, `outro.mp4` and `background_music.mp3` (each optional).
  - `library/images/lib_*.png` and `library/icons/icon_*.png`. Every key starting with `library/` is routed here by `adapters/library_routed_storage.py`.
- **Cancel marker**: `jobs/{owner_id}/{job_id}/cancel_requested`. It is checked at claim time and polled every 3 s during the render.
- **Recipient**: `users/{owner_id}/contact.json`, used only if the message and the record carry no `owner_preferred_username`.
- **Skill packs** (LLM prompts) are read from local disk: `runtime_skills/*.md`.
- **LangGraph checkpoints**: Azure SQL. The thread id is `"{job_id}:render:v{storyboard_version}"`.

#### 7.1.3 What the agent writes

| Where | What |
|---|---|
| `{job_id}/segments/{i}/clip.mp4` (Blob) | Per-segment muxed clip. `Segment.clip_key` is set on the record |
| `{job_id}/segments/{i}/failed_scene_attempt{n}.json` (Blob) | Diagnostics when a composition fails lint/geometry |
| `{job_id}/segments/{i}/storyboard.png` (Blob) | Re-captured preview only when scene recovery replaced the scene |
| `{job_id}/final.mp4` (Blob, tag `artifact=final`) | The finished video. Both `video_key` and `permanent_video_key` point here |
| `{job_id}/final.srt` (Blob) | Subtitles, only when `include_subtitles`. Stored in `subtitles_key` |
| `jobs/{owner}/{job}/job.json` (SQL) | Status transitions, `updated_at`, mid-run previews (segments with clip keys), and the final record (`title`, `thumbnail_key`, `degraded_segments`, `error`) |
| `jobs/{owner}/{job}/usage_render.json` (SQL) | Raw LLM usage rows from scene recovery. Checkpointed at every node end, **before** the preview save |
| `notifications/{owner}/{job}/{kind}.json` | Email audit and idempotency record |
| Cancel marker | Deleted after a cancel is settled |
| Locked assets | `AssetStore.unlock_many` on final failure or cancel |

#### 7.1.4 Status transitions (written by the agent)

```
queued --(claimed, should_render ok)--> running
running --(graph finished)--> succeeded         (message completed, then SUCCEEDED email)
running --(retryable failure, attempt < MAX_RETRIES)--> queued (error=None)   (message abandoned)
running --(final failure / timeout / retries exhausted)--> failed (error=<msg ≤500 chars>)  (dead-lettered, then FAILED email)
running|queued --(cancel marker)--> cancelled    (message completed, no email)
succeeded|failed|cancelled + redelivery --> unchanged (message completed/dropped)
```

The progress events (`stage_events.py`, terminal `{"job_status":..., "terminal": true}`) go to an in-process `LocalEventChannel` with **no subscribers**. Nothing leaves the process. The api therefore learns about progress only by polling `job.json` (`updated_at` and `status`).

### 7.2. Directory layout

| Path | Holds |
|---|---|
| `worker.py` | Entry point: arg parsing, logging, signal handling, building adapters, dropping secrets from env, once/loop/direct mode, exit code |
| `render_runner.py` | `RenderRunner`: claim, load the job, run `should_render`, mark RUNNING, render with cancel/deadline, then settle |
| `render_gate.py` | `should_render`: checks for a duplicate, retries exhausted, storyboard approval, and the cancel marker |
| `render_graph_run.py` | Fetches narration, builds `GraphContext` and the checkpointer, streams graph events, saves previews and usage |
| `render_cancel.py` | Cancel marker plus `run_cancellable` (render raced against the cancel poll and `RENDER_DEADLINE_S`) |
| `render_direct.py` | `--job-id/--owner-id` path with no queue |
| `render_finish.py`, `render_notifier.py`, `render_usage.py` | Success announcement, emails, and usage record |
| `job_store.py`, `job_failure.py`, `job_cancel.py`, `job_preview.py`, `job_log_context.py`, `stage_events.py`, `render_inputs.py` | Record I/O, failure settlement, cancel settlement, preview assembly, job-id log filter, event summarising, narration download |
| `config.py` + `config_{runtime,render,queue,llm,keyvault,email,database,events,close,secret_env}.py` | Environment parsing and adapter wiring (the only place concrete adapters are named) |
| `core/` | Vendor-free domain: `video_job.py`, `models.py` (Segment/Tier), `job_status.py`, scene and block schemas (`block_schemas_*.py`, `scene_schemas.py`), `tier_resolver.py`, `frame_budget.py` (not used by the agent at runtime), notifications, usage models, thumbnail pick, sentence case |
| `core/graph/` | `pipeline.py` (builds the graph), `node_registration.py`, `retry_policy.py`, `state.py`, `context.py`, `clip_restore.py`, `narration_files.py`, `node_timing.py` |
| `core/graph/nodes/` | `render_scene.py`, `finalize.py`, `scene_recovery.py`, `scene_reauthor.py`, `scene_fallback*.py`, `render_diagnostics.py`, `capture_storyboard.py`, `outro_credit.py`, `background_music.py`, `video_title.py`, plus authoring helpers (`scene_author.py`, `annotation_author.py`, `structured_retry.py`, `skill_prompt.py`) that recovery reuses |
| `interfaces/` | ABCs: Storage, JobQueue/QueuedJob, EventChannel, LLMProvider, RenderBackend, SkillRegistry, EmailSender, ImageProvider, TTSProvider, VectorStore, plus the error vocabulary (`errors.py`) |
| `adapters/azure/` | Blob storage, Service Bus queue, SQL client/documents/storage/checkpointer, Key Vault secret, gateway LLM providers, SMTP sender, error translators |
| `adapters/local/` | `render_backend.py` (Playwright + HyperFrames), `playwright_capture.py`, `hyperframes_{cli,check,process}.py`, `render_process_env.py` (env allow-list), `render_errors.py`, `event_channel.py`, `skill_registry.py` (disk), Windows console shim |
| `adapters/` (root) | `library_routed_storage.py`, `usage_meter.py`, `skill_pack_format.py`, `openai_messages.py`, `email_message.py` |
| `rendering/` | `compose.py` (Jinja → `index.html` + assets), `render_segment.py` (lint, geometry, tier dispatch), `static.py`/`reveal.py`/`animated.py` (tiers 0/1/2), `still_plan.py`, `block_timing.py`, `anchors.py`, `annotations.py`, `geometry_findings.py`, palettes, frame treatment, flowchart layout |
| `rendering/templates/` | About 45 Jinja partials (`_layout_*`, `_block_*`, `_captions`, `_tokens`, `_transition_shape_wipe`, …), `brand/` logos, `vendor/` (gsap.min.js, frost.js, Aptos/Geist fonts) |
| `mux/` | `ffmpeg_run.py` (the one ffmpeg spawn), `frames_to_clip.py` (hold/crossfade), `audio_mux.py`, `concat_segments.py`, `subtitles.py`, `caption_cues.py`, `mix_music.py`, `mix_over.py`, `probe_duration.py` |
| `runtime_skills/` | LLM prompt packs: `scene-authoring.md`, `annotation-authoring.md`, `house-style.md` |
| `tests/` | 49 test files, about 285 test functions (section 7) |
| `scripts/clear_render_checkpoint.py` | One-off: delete a job's checkpoint threads from SQL |
| `docs/render-handoff.md`, `docs/parallelization.md` | Contract and parallelism notes. **`docs/` is listed in `.gitignore` as "Local docs (not committed)"** |
| `Dockerfile`, `.dockerignore`, `package.json`/`package-lock.json`, `pyproject.toml`, `requirements*.txt`, `azure-pipelines.yml`, `pipelines/deploy-steps.yml` | Build and deploy |
| `artifacts/_agent_run/<job>/…` | Local scratch from developer runs (gitignored and dockerignored) |
| `'2026-10-23'].name` | Stray empty file at repo root (likely a shell-quoting accident) |

### 7.3. Worker lifecycle

1. **Start** (`worker.run`):
   - Configure logging. A `JobIdFilter` stamps `job_id` on every record. The `azure` logger is set to WARNING unless `AZURE_SDK_HTTP_LOGGING` is set.
   - Parse args. Loop mode is on if `--loop` is passed, `WORKER_MODE=loop` is set, or `APP_MODE=LOCAL` is set.
   - Create an event loop and register SIGTERM/SIGINT to cancel the main task. On Windows this falls back to `signal.signal`.
2. **`main`**:
   - `load_dotenv()`, then `build_adapters()`. Every adapter is built from env vars, and any missing required var fails startup.
   - Enable the usage ledger.
   - Build `RenderRunner(frame_budget=FRAME_BUDGET, fps=FPS, max_attempts=MAX_RETRIES, notifier, deadline_s=RENDER_DEADLINE_S)`.
   - **Then `drop_secrets_from_environment()`** (VG-08). This pops `CLIENT_SECRET`, `SMTP_PAaSSWORD`, `AZURE_SPEECH_KEY` and `AZURE_SQL_CONNECTION_STRING`.
3. **Claim** (`run_next`):
   - `ServiceBusJobQueue.dequeue(timeout_s=WORKER_CLAIM_WAIT_S or 30)` does `receive_messages(max_message_count=1)` in PEEK_LOCK mode.
   - The receipt is `"{message_id}:{delivery_count}"` and `attempt = delivery_count + 1`.
   - A fresh `AutoLockRenewer` is registered per message for `RENDER_DEADLINE_S + 600` s (default 5400 s).
   - If no message arrives, once mode logs and exits 0.
4. **Gate** (`should_render`):
   - Status already settled: complete the message and stop.
   - `attempt > MAX_RETRIES`: raise `RetriesExhausted`, which fails the job.
   - Storyboard not approved: raise.
   - Cancel marker present: `settle_cancelled`.
5. **Run**:
   - Save `status=RUNNING, error=None`.
   - `run_cancellable(render(job))` races the render against the cancel poll (3 s) and the deadline.
   - `render` sets the usage context vars and calls `run_render_graph`.
6. **Settle**:
   - **Success**: save the final record, `complete` the message, publish the terminal event, send the SUCCEEDED email.
   - **`RenderCancelled`**: `settle_cancelled` saves CANCELLED, completes the message and deletes the marker.
   - **Other exception**: `settle_failure(retryable = not RenderTimedOut)`.
     - If `retryable and attempt < MAX_RETRIES`: save QUEUED with error=None, then `abandon` (requeue).
     - Otherwise: save FAILED with the error, release locked assets, `dead_letter`, send the FAILED email, and set `runner.failed`.
   - **Anything escaping `_settle_one`**: `settle_unexpected_failure` reads the record first. If it cannot record the failure, it abandons instead of dead-lettering.
   - **`CancelledError` (SIGTERM)**: `fail(requeue=True)` (abandon) and re-raise.
7. **Exit**:
   - `close_adapters` calls every adapter's `aclose`: the Service Bus receiver/sender/credential, the Playwright browser and the blob clients.
   - `_close_loop` cancels leftover tasks and closes the loop.
   - `sys.exit(1)` if the job failed for good, so the execution shows "Failed" in Container Apps.
   - **Loop mode** repeats `run_next` forever, one job at a time, reusing the same adapters, receiver and browser.
   - **Direct mode** (`--job-id/--owner-id`) skips the queue. It saves FAILED on any exception and has no retry.

```mermaid
sequenceDiagram
    participant API as api repo
    participant SB as Service Bus queue
    participant W as worker.py / RenderRunner
    participant SQL as Azure SQL (job.json, checkpoints, usage)
    participant BL as Blob (videos / master)
    participant G as LangGraph render graph
    participant R as Playwright / HyperFrames / ffmpeg
    API->>SQL: save job (queued, approved_storyboard_segments)
    API->>SB: send {owner_id, owner_preferred_username}, message_id=job_id
    Note over W: Container Apps Job execution starts (KEDA queue trigger)
    W->>SB: receive_messages(max=1, wait=30s) [PEEK_LOCK]
    W->>W: AutoLockRenewer.register(max=deadline+600s)
    W->>SQL: load job.json
    W->>BL: exists(cancel_requested)?
    W->>SQL: save status=running
    W->>BL: download narration.wav for every segment
    W->>G: astream_events(seed or resume, thread=job:render:vN)
    loop per segment (Send fan-out, semaphore-bounded)
        G->>R: compose -> hyperframes lint -> hyperframes check (geometry)
        alt tier 2 ANIMATED
            G->>R: hyperframes render (Chrome via HYPERFRAMES_BROWSER_PATH)
        else tier 0/1 STATIC/REVEAL
            G->>R: Playwright Chrome capture(s) -> ffmpeg hold/crossfade
        end
        G->>R: ffmpeg mux narration (+600ms lead-in, -t exact)
        G->>BL: put clip.mp4
        G-->>W: node end event
        W->>SQL: usage checkpoint, then save preview (segments w/ clip_key)
    end
    G->>R: finalize: concat (+intro/outro, credit, music), SRT
    G->>BL: put final.mp4 / final.srt
    W->>SQL: save status=succeeded
    W->>SB: complete_message
    W->>W: SMTP: RENDER_SUCCEEDED email (best effort)
    alt failure (retryable, attempt < MAX_RETRIES)
        W->>SQL: save status=queued, error=None
        W->>SB: abandon_message (broker redelivers or dead-letters at MaxDeliveryCount)
    else final failure / timeout
        W->>SQL: save status=failed, error
        W->>SB: dead_letter_message
    end
    W->>W: close adapters, exit(0|1)
```

### 7.4. Rendering pipeline

#### 7.4.1 Graph shape
`build_final_render_graph`: `START → (conditional fan-out: one Send("render_scene", SegmentTask) per approved segment) → render_scene → finalize → END`.
- Both nodes are wrapped in `timed()` (start and elapsed logging).
- Both nodes have `RetryPolicy(max_attempts=MAX_RETRIES, retry_on=RateLimited|ProviderUnavailable|RenderFailed)`. Other LangGraph defaults apply: initial interval 0.5 s, backoff ×2, jitter.
- State: `job` and `segments: dict[int, Segment]` with a merge reducer.
- The checkpointer is `AzureSqlSaver` with `durability="sync"`.
- On resume (a checkpoint already exists for the thread), the seed is `None`, so LangGraph continues and does not re-run segments that succeeded. `render_scene` also skips a segment whose `clip_key` is set and whose local clip exists.
- `finalize` restores missing local clips from Blob.

#### 7.4.2 `render_scene` (per segment)
1. Load image bytes for the scene: `ImageRef.storage_key`s plus library icons.
2. `render_segment(with_lead_in(segment))`:
   - The composition is rendered **600 ms longer** (`NARRATION_LEAD_IN_MS`), and every word mark is shifted by the same amount.
   - `compose_scene` writes `index.html`, GSAP, fonts, images and `still_plan.json`. Jinja autoescape is on for html.
   - `render.lint` (`hyperframes lint --json`): any finding that is not `[warning]`/`[info]` raises `CompositionInvalid`.
   - `render.validate_geometry` (`hyperframes check --json --samples 9 --no-contrast --caption-zone …`): findings from the runtime, layout and motion sections are filtered by `is_fatal_geometry_finding` and raise `CompositionInvalid`.
   - Dispatch by tier (see 4.3).
3. On `CompositionInvalid`, run `recover_from_composition_invalid`:
   - Save `failed_scene_attempt1.json`.
   - If the findings are "content-retryable", re-author the scene **once** with the LLM (`reauthor_scene`: same blocks, new slot payloads, feedback appended) and render again.
   - If that fails (or the findings were not content-retryable), build a deterministic `fallback_scene` and **force `Tier.REVEAL`**. This step is unguarded: if the fallback fails, the error propagates.
   - When the scene changed, re-capture `storyboard.png` with Playwright.
   - Set `RenderOutcome` (attempts, codes, findings, `reauthored`, `fallback_used`, `original_tier`).
4. `mux_audio(silent.mp4, narration.wav)` with `adelay=600`, `-c:v copy`, AAC and `-t (duration+600ms)`.
5. Upload `clip.mp4` and return the segment with `clip_key`.

#### 7.4.3 Tiers (`core.models.Tier`, IntEnum)

| Tier | Module | Mechanism |
|---|---|---|
| 0 STATIC | `rendering/static.py` | One Playwright capture at `duration - 0.5 s` (end state), then ffmpeg `hold_frame` (`-loop 1 -t <exact> -r FPS libx264 yuv420p`) |
| 1 REVEAL | `rendering/reveal.py` | Captures at the instants in `still_plan.json` (caption-cue starts and block reveal times). If there is no plan, 4 evenly spaced samples after a settle delay. Then ffmpeg `crossfade` (chained `xfade`, hard 1-frame cut on caption-cue boundaries, `-t` exact) |
| 2 ANIMATED | `rendering/animated.py` | `hyperframes render <dir> -c index.html -o dest --fps FPS --quality RENDER_QUALITY --workers RENDER_WORKERS --browser-timeout 180 --player-ready-timeout 120000 --protocol-timeout 600000 --quiet`. The timeout is `max(180 s, 12 × duration_s)` |

Tiers are **assigned upstream** in the api repo and arrive frozen. `core/tier_resolver.py` and `core/frame_budget.py` exist in this repo but are not called at runtime. The only runtime change of tier is the recovery fallback to REVEAL.

#### 7.4.4 Playwright capture (Tier 0/1, storyboard re-capture)
`adapters/local/playwright_capture.py`:
- One Chrome is launched lazily and reused for every capture in the process: `chromium.launch(channel="chrome", chromium_sandbox=<RENDER_BROWSER_SANDBOX>, env=render_process_env())`. The sandbox setting defaults to **true**.
- Each capture opens a new context with `offline=True`, then `goto(file://…/index.html)` and `wait_for_function(window.__timelines non-empty)`. Both have a 60 s timeout.
- It reads `data-composition-id` and sets the viewport from `data-width/height`.
- For each instant it runs `page.evaluate(_SEEK)` and then `page.screenshot`. `_SEEK` seeks the paused GSAP timeline, dispatches the `hf-seek` event and awaits every `waitUntil` promise.
- A dead browser is detected with `is_connected()` and relaunched.
- Errors are translated to `RenderFailed`, which is retryable. A launch failure message names the setting `RENDER_BROWSER_SANDBOX`.

`render_process_env()` passes the browser and HyperFrames only an allow-list of variables: PATH, HOME, TMP*, locale, proxy/CA vars, Windows basics, and the prefixes `HYPERFRAMES_`, `HF_`, `PRODUCER_`, `PUPPETEER_`, `PLAYWRIGHT_`, `NPM_CONFIG_`, `XDG_`, `LC_`.

#### 7.4.5 HyperFrames process
`adapters/local/hyperframes_process.run`:
- It runs the pinned `node_modules/.bin/hyperframes` (or falls back to `npx hyperframes`) with `asyncio.create_subprocess_exec`.
- The environment is the allow-list plus `PRODUCER_BROWSER_GPU_MODE=software`. On Windows a `NODE_OPTIONS --require` shim is added.
- On POSIX the child gets `start_new_session=True`.
- `asyncio.wait_for(communicate(), timeout_s)`. On timeout or cancel, `_kill_tree` runs `killpg(SIGKILL)`, or `taskkill /T /F` on Windows.
- A non-zero exit raises `RenderFailed`, except for lint/check, which use `allow_nonzero` and parse JSON.
- Timeouts: lint 150 s, check 90 s, render `max(180, 12×duration_s)`.
- The image sets `HYPERFRAMES_BROWSER_PATH=/usr/bin/google-chrome-stable`, so the CLI's Chrome is system Chrome. Whether the CLI passes `--no-sandbox` is decided inside HyperFrames/Puppeteer, not in this repo.

#### 7.4.6 Concurrency limits
- `PlaywrightHyperFramesRenderBackend` holds one `asyncio.Semaphore(RENDER_MAX_CONCURRENCY)`. The default in code is 4; `docs/parallelization.md` says infra deploys 1. The semaphore is shared by `capture`, `render`, `lint` and `validate_geometry`.
- Retries happen **inside** the semaphore: tenacity, `stop_after_attempt(MAX_RETRIES)`, `wait_exponential_jitter(1..10 s)`, retrying on `RenderFailed` only.
- LLM calls have their own semaphore (`LLM_MAX_CONCURRENCY`, default 4).
- Narration downloads are unbounded (`asyncio.gather`).

#### 7.4.7 Finalize
`core/graph/nodes/finalize.py`:
1. Order segments by index and restore any missing clips from Blob.
2. Download `intro.mp4`/`outro.mp4` from master; if one is missing, skip it with a warning. Measure them with ffprobe.
3. Mix `outro_credit.wav` over the outro (`mix_over`, 1.5 s delay).
4. `concat_segments`:
   - One ffmpeg filter graph: per input `fps=FPS,settb=1/90000`, audio `aresample=48000,aformat=stereo`, and a hard `concat` with no xfade.
   - `PAUSE_S=0`.
   - Encoded with libx264 `-preset veryfast -crf 20`, yuv420p, AAC.
   - With a single clip it does `copyfile`.
5. If `job.background_music`, `mix_music` adds a sidechain-ducked bed (with `-stream_loop -1` on the music).
6. Upload `final.mp4`.
7. If `include_subtitles`, `write_srt`:
   - Cues come from `mux/caption_cues.cues_for_segment`, the same grouping the burned-in caption band uses.
   - Each segment's offset is the intro length + previous durations + per-segment 600 ms lead-in.
   - Upload `final.srt`.
8. `degraded_segments` = all `render_outcome`s.
9. If the job has no title and is not a lesson, generate a title with the LLM (`write_video_title`).
10. `thumbnail_key` = a promoted generated scene picture when `illustrations_generated` is not `False`; otherwise the existing cover.
11. Return the job with status SUCCEEDED.

#### 7.4.8 Usage (`usage_render.json`)
- The providers' event hooks record billed LLM attempts into `adapters/usage_meter` (a process-global ledger keyed by the context vars `current_job_id`/`current_stage="render"`).
- `RenderUsage.checkpoint()` drains the ledger and merges it into `jobs/{owner}/{job}/usage_render.json`.
- It runs at every node end before the preview save, and again in `finally` of `render`.
- It never raises. On failure the rows are restored to the ledger.
- The first checkpoint writes the document even when it has no rows; the api relies on its existence.
- Only model usage is metered; compute is deliberately not (D7). `docs/render-handoff.md §3` contradicts this.

#### 7.4.9 Email notification
- Built by `config_email.resolve_notifier`. `ENABLE_EMAIL_NOTIFICATIONS` must be true and `SMTP_HOST` set.
- Once `SMTP_HOST` is set, `SMTP_USERNAME`, `SMTP_FROM` and **`SMTP_PAaSSWORD`** are required. `SMTP_PORT` defaults to 587. `CC_EMAILS` is optional and `;`-separated.
- Recipient order: the message's `owner_preferred_username`, then the record's, then `users/{owner}/contact.json`. With none of these, no email is sent.
- Idempotent through a SENT record at `notifications/{owner}/{job}/{kind}.json`.
- RENDER_SUCCEEDED is sent after the record is saved and the message completed. RENDER_FAILED is sent only on a terminal failure. Cancel sends no email.
- Every error is swallowed, and logs never include the address.

### 7.5. Parallelism and resource settings

| Setting (env name) | Read in | Default | Effect |
|---|---|---|---|
| `MAX_RETRIES` | `config_runtime.max_retries` | **required**, ≥1 | Queue requeue cap, LangGraph node retries, tenacity retries in every adapter (render, LLM, SMTP), structured-output re-asks. One number reused at every layer, so the effects **multiply** (section 8) |
| `RENDER_MAX_CONCURRENCY` | `config_render` | 4 (infra reportedly 1) | Semaphore over capture/render/lint/check |
| `RENDER_WORKERS` | `config_render` | `auto` | `hyperframes render --workers` (Chrome worker processes per render) |
| `RENDER_QUALITY` | `config_render` | `standard` | `hyperframes render --quality` |
| `RENDER_BROWSER_SANDBOX` | `config_render.browser_sandbox` | `true` | Playwright `chromium_sandbox` (VG-08). `false` is the escape hatch |
| `FPS` | `worker._required_int` | **required** | Frame rate for ffmpeg stills, concat normalisation and the HyperFrames render |
| `FRAME_BUDGET` | `worker._required_int` | **required** | Passed into `GraphContext.frame_budget` but **not used** by any node in this repo |
| `RENDER_DEADLINE_S` | `config_runtime.render_deadline_s` | 4800 s (min 60) | Wall-clock cap per attempt. Timeout leads to FAILED with no retry |
| (derived) lock renewal | `config_queue` | deadline + 600 s | `AutoLockRenewer max_lock_renewal_duration` |
| `WORKER_CLAIM_WAIT_S` | `worker` | 30 s | Receive wait |
| `WORKER_MODE` / `APP_MODE=LOCAL` / `--loop` | `worker` | once | Drain loop |
| `LLM_MAX_CONCURRENCY`, `MAX_OUTPUT_TOKENS` | `config_llm` | 4 / provider default | LLM client limits |
| Hard-coded | various | — | ffmpeg timeout 300 s (`mux/ffmpeg_run.py:19`); ffprobe has none; capture browser timeout 60 s; lint 150 s; check 90 s; render ≥180 s; cancel poll 3 s; SQL login 30 s with 3 attempts |

Other env names read: `AZURE_SERVICE_BUS_NAMESPACE`, `AZURE_SERVICE_BUS_QUEUE`, `AZURE_STORAGE_ACCOUNT_NAME`, `AZURE_STORAGE_VIDOES_CONTAINER` (sic), `AZURE_STORAGE_MASTER_CONTAINER`, `AZURE_SQL_CONNECTION_STRING`, `AZURE_VAULT_URL`, `SECRET_NAME`, `SECRET_VERSION`, `KEY_VAULT_AUTH`, `TENANT_ID`, `CLIENT_ID`, `CLIENT_SECRET`, `GATEWAY_URL`, `PEM_FILE_PATH`, `MODEL`, `ENABLE_ANTHROPIC_MESSAGES_API`, `ANTHROPIC_MODEL`, `ENABLE_EMAIL_NOTIFICATIONS`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_FROM`, `SMTP_PAaSSWORD`, `CC_EMAILS`, `AZURE_SDK_HTTP_LOGGING`, `HYPERFRAMES_BROWSER_PATH` (image ENV). The removed switches `QUEUE_ENV`, `EVENTS_ENV` and `STORAGE_ENV` make startup fail if set; `RENDER_ENV` only produces a warning.

**Parallelism model:**
- **Across jobs**, the platform runs N executions (infra `maxExecutions`; per the docs, 4 vCPU / 8 GiB each).
- **Within a job**, every segment is a concurrent LangGraph task, gated by the semaphore. A single job is never split across containers.
- **`finalize` is serial.**

### 7.6. Important code (verbatim)

**6.1 `worker.py:74-103`: startup, secret drop, modes.** Configuration is built and secrets are dropped **before** any claim. A config error (for example a missing SMTP var) therefore fails every execution before it touches the queue.
```python
async def main(args: argparse.Namespace) -> bool:
    """Returns True if the claimed job failed for good (retries exhausted)."""
    load_dotenv()
    adapters = build_adapters()
    usage_meter.enable_ledger()  # no JSONL here: render_usage.py stores the ledger per job
    runner = RenderRunner(
        adapters,
        JobStore(adapters.storage),
        frame_budget=_required_int("FRAME_BUDGET"),
        fps=_required_int("FPS"),
        max_attempts=max_retries(os.environ),
        notifier=config_email.resolve_notifier(os.environ, adapters.storage),
        deadline_s=render_deadline_s(os.environ),
    )
    # VG-08: every credential is now held by the adapter built from it; no child process (Chrome,
    # HyperFrames, ffmpeg) may inherit it from here.
    drop_secrets_from_environment()
    wait_s = float(os.environ.get("WORKER_CLAIM_WAIT_S", DEFAULT_CLAIM_WAIT_S))
    try:
        if args.job_id:
            await runner.run_direct(args.owner_id, args.job_id)
        elif args.loop:
            logger.info("render worker started, draining the queue")
            while True:
                await runner.run_next(wait_s=wait_s)
        elif not await runner.run_next(wait_s=wait_s):
            logger.info("No message in queue for processing (waited %.0fs); exiting", wait_s)
    finally:
        await close_adapters(adapters)
    return runner.failed
```

**6.2 `render_runner.py:274-309`: from claim to settlement.** This is the heart of the status machine. RUNNING is saved before the render starts. A timeout is treated as non-retryable.
```python
        if not await should_render(
            job,
            queued,
            owner_id,
            store=self._store,
            adapters=self._adapters,
            max_attempts=self._max_attempts,
        ):
            return
        job = job.model_copy(update={"status": JobStatus.RUNNING, "error": None})
        await self._store.save(job)
        try:
            finished = await self.render_until_cancelled(job)
        except RenderCancelled:
            await settle_cancelled(job, queued, store=self._store, adapters=self._adapters)
            return
        except Exception as exc:
            logger.error("Processing failed for job id - %s", queued.job_id)
            self.failed = await settle_failure(
                job,
                queued,
                exc,
                store=self._store,
                queue=self._adapters.queue,
                bus=self._adapters.events,
                storage=self._adapters.storage,
                max_attempts=self._max_attempts,
                notifier=self._notifier,
                preferred_username=preferred_username,
                retryable=not isinstance(exc, RenderTimedOut),
            )
            return
        await self._store.save(finished)
        await self._adapters.queue.complete(queued.receipt)
        await finish_render(self._adapters, self._notifier, finished, preferred_username)
        logger.info("Processing completed for job id - %s", queued.job_id)
```

**6.3 `render_gate.py:32-52`: duplicate, retries-exhausted and cancel gate.** The `attempt > max_attempts` guard only works if the broker's `MaxDeliveryCount` is greater than `MAX_RETRIES`.
```python
    # CANCELLED / FAILED here is a redelivery settled before its ack landed: a resume saves
    # QUEUED before it re-sends the message, so a failed job never has a live delivery.
    if job.status in SETTLED_STATUSES:
        await adapters.queue.complete(queued.receipt)  # duplicate delivery: ack, drop
        logger.info("Processing completed for job id - %s", queued.job_id)
        return False
    if queued.attempt > max_attempts:
        # Earlier attempts never settled their message (the worker died or hung), so each was
        # redelivered when its lock ran out. Fail it here, where the record can be updated,
        # rather than let the broker dead-letter it silently at its own MaxDeliveryCount.
        raise RetriesExhausted(
            f"Gave up after {max_attempts} attempts that never finished "
            "(the render worker stopped or timed out). Resume to try again."
        )
    if job.storyboard_status != StoryboardStatus.APPROVED:
        raise ValueError(f"job {job.job_id!r} has no approved storyboard to render")
    # Cancelled while it waited in the queue.
    if await is_cancel_requested(adapters.storage, owner_id, job.job_id):
        await settle_cancelled(job, queued, store=store, adapters=adapters)
        return False
    return True
```

**6.4 `job_failure.py:40-66`: requeue vs final failure.** On a requeue the record is saved as **QUEUED with `error=None`**, so the cause of a retryable failure is never persisted.
```python
    logger.error("job %s failed on attempt %d: %s", job.job_id, queued.attempt, exc)
    requeue = retryable and queued.attempt < max_attempts
    # A requeued attempt is persisted as QUEUED, not FAILED: anything reading persisted state
    # rather than a live stream (a fresh page load, the api's resume guard) cannot otherwise tell
    # a job mid-automatic-retry from one that is genuinely dead, and a user clicking Resume in that
    # window would enqueue a redundant second run of the same job.
    saved_status = JobStatus.FAILED if not requeue else JobStatus.QUEUED
    saved_error = str(exc)[:500] if not requeue else None
    if not requeue and job.owner_id:
        await release_locked_assets(store, storage, job.owner_id, job.job_id)
    failed = job.model_copy(update={"status": saved_status, "error": saved_error})
    await store.save(failed)
    await queue.fail(queued.receipt, str(exc), requeue=requeue)
    # `terminal` is the one bit a client already connected to the stream cannot otherwise observe:
    # a requeued failure and a final one publish an identical {"job_status": "failed"} except for
    # whether the stream stays open for the retry that follows.
    await bus.publish(job.job_id, {"job_status": JobStatus.FAILED.value, "terminal": not requeue})
    if not requeue:
        await bus.end_stream(job.job_id)
        # Terminal only: a requeued attempt sends nothing. After the message is settled, and
        # isolated, so a mail problem can never change the outcome recorded above.
        if notifier is not None:
            with contextlib.suppress(Exception):
                await notifier.notify(
                    failed, NotificationType.RENDER_FAILED, preferred_username=preferred_username
                )
    return not requeue
```

**6.5 `render_cancel.py:62-94`: the cancel/deadline race.** This is the only bound on a whole render attempt.
```python
async def run_cancellable(
    work: Awaitable[T],
    storage: Storage,
    owner_id: str,
    job_id: str,
    *,
    poll_s: float,
    deadline_s: float | None = None,
) -> T:
    """Await ``work``; raise ``RenderCancelled`` (after ``work`` has stopped) if a cancel request
    appears first, or ``RenderTimedOut`` if ``deadline_s`` elapses first. ``work``'s own result or
    exception is returned or raised untouched otherwise."""
    render = asyncio.ensure_future(work)
    watcher = asyncio.create_task(_wait_for_cancel(storage, owner_id, job_id, poll_s))
    try:
        await asyncio.wait(
            {render, watcher}, timeout=deadline_s, return_when=asyncio.FIRST_COMPLETED
        )
        if render.done():
            return render.result()
        cancelled = watcher.done()  # read before awaiting: _stop yields to the loop
        await _stop(render)
        if cancelled:
            raise RenderCancelled(job_id)
        raise RenderTimedOut(
            f"Rendering exceeded its {deadline_s / 60:g} minute deadline and was stopped. "
            "Resume to continue from the last finished step."
        )
    except asyncio.CancelledError:
        await _stop(render)  # shutdown: never leave the render running behind us
        raise
    finally:
        await _stop(watcher)
```

**6.6 `adapters/azure/job_queue.py:80-115`: claim and lock renewal.** The `AutoLockRenewer` has no `on_lock_renew_failure` callback, so a lost lock is silent until settle, where `MessageLockLostError` is swallowed.
```python
    async def dequeue(self, *, timeout_s: float | None = None) -> QueuedJob | None:
        try:
            messages = await self._receiver.receive_messages(
                max_message_count=1, max_wait_time=timeout_s
            )
        except ServiceBusError as exc:
            raise translate(exc) from exc
        if not messages:
            return None  # the empty case is not an error on either implementation
        message = messages[0]
        try:
            payload = _decode(message)
        except ValueError as exc:
            # A poison message (empty or non-JSON body, e.g. posted by hand) can never become a
            # job: dead-letter it so it neither crashes the worker nor is redelivered forever.
            logger.error("dead-lettering undecodable message %s: %s", message.message_id, exc)
            try:
                await self._receiver.dead_letter_message(
                    message, reason="undecodable_body", error_description=str(exc)[:4096]
                )
            except LOCK_LOST_EXCEPTIONS:
                pass
            except ServiceBusError as sb_exc:
                raise translate(sb_exc) from sb_exc
            return None
        receipt = f"{message.message_id}:{message.delivery_count}"
        renewer = AutoLockRenewer()
        renewer.register(self._receiver, message, max_lock_renewal_duration=self._lock_renewal_s)
        self._in_flight[receipt] = message
        self._renewers[receipt] = renewer
        return QueuedJob(
            job_id=str(message.message_id),
            payload=payload,
            receipt=receipt,
            attempt=message.delivery_count + 1,
        )
```

**6.7 `config_render.py:41-50`: the VG-08 sandbox switch (default ON).**
```python
def browser_sandbox(env: Mapping[str, str]) -> bool:
    """``RENDER_BROWSER_SANDBOX`` (VG-08): Chrome's sandbox for the screenshot browser, on unless
    set to false. Off is only an escape hatch for a host whose kernel or container runtime cannot
    run the sandbox -- the launch error names this setting when that happens."""
    raw = env.get("RENDER_BROWSER_SANDBOX", "").strip().lower() or "true"
    if raw in ("1", "true", "yes", "on"):
        return True
    if raw in ("0", "false", "no", "off"):
        return False
    raise RuntimeError(f"RENDER_BROWSER_SANDBOX must be true or false, got {raw!r}")
```

**6.8 `adapters/local/playwright_capture.py:79-98`: capture loop (Tier 0/1).** `goto` and `wait_for_function` have timeouts. `page.evaluate(_SEEK)`, which awaits arbitrary page promises, does **not**.
```python
        try:
            # Inside the try, not before it: a crashed browser most often fails right here (the
            # first call that has to reach it over CDP), not at goto -- and this method's whole
            # contract is that a browser failure comes back as RenderFailed, retryable.
            session = await browser.new_context(offline=True)  # VG-08: no network from a scene
            page = await session.new_page()
            await page.goto(composition.resolve().as_uri(), timeout=self._browser_timeout_ms)
            await page.wait_for_function(_READY, timeout=self._browser_timeout_ms)
            comp_id = await page.eval_on_selector("[data-composition-id]", _COMPOSITION_ID)
            if comp_id is None:
                raise RenderFailed(f"{context}: no element carries data-composition-id")
            await _set_viewport_from_composition(page)

            paths: list[Path] = []
            for n, t in enumerate(at_seconds):
                await page.evaluate(_SEEK, [comp_id, t])
                path = dest_dir / f"{composition.stem}-{n:03d}.png"
                await page.screenshot(path=str(path))
                paths.append(path)
            return paths
```

**6.9 `adapters/local/playwright_capture.py:119-138`: the browser launch with the sandbox.** A launch failure becomes a *retryable* `RenderFailed`.
```python
        async with self._launch_lock:
            if self._browser is not None and self._browser.is_connected():
                return self._browser  # another task relaunched it while this one waited
            if self._playwright is not None:
                await self._playwright.stop()
                self._playwright = None
            self._browser = None
            try:
                self._playwright = await async_playwright().start()
                self._browser = await self._playwright.chromium.launch(
                    channel="chrome", chromium_sandbox=self._sandbox, env=render_process_env()
                )
            except Exception as exc:
                # A launch failure must not leave a started driver behind for the next call
                # to silently overwrite and leak -- reset to a clean slate before translating.
                if self._playwright is not None:
                    await self._playwright.stop()
                    self._playwright = None
                raise translate(exc, context=_launch_context(self._sandbox)) from exc
            return self._browser
```

**6.10 `adapters/local/render_backend.py:83-108`: the semaphore wraps the whole retry loop.**
```python
    async def capture(
        self, composition: Path, dest_dir: Path, *, at_seconds: Sequence[float]
    ) -> list[Path]:
        retryer = self._retryer()
        async with self._semaphore:
            return await retryer(
                self._capture_engine.capture, composition, dest_dir, at_seconds=at_seconds
            )

    async def render(self, composition: Path, dest: Path, *, fps: int, duration_ms: int) -> Path:
        # duration_ms is not passed to the CLI: the composition's own data-duration attribute
        # governs render length (it was written from the same measured duration by whoever
        # authored the composition, per Invariant 1), and passing it again here would be exactly
        # the second source of truth D20 already rejected for width/height. It is used here only
        # to scale this call's own timeout (T18A) -- a longer segment legitimately needs longer.
        retryer = self._retryer()
        async with self._semaphore:
            return await retryer(
                hyperframes_cli.render,
                composition,
                dest,
                fps=fps,
                quality=self.quality,
                timeout_s=render_timeout_s(duration_ms),
                workers=self.workers,
            )
```

**6.11 `adapters/local/hyperframes_process.py:129-148`: subprocess timeout and kill-tree.**
```python
    try:
        stdout, stderr = await asyncio.wait_for(proc.communicate(), timeout_s)
    except asyncio.CancelledError:
        # A sibling segment's failure cancels this task; without this the hyperframes process (and
        # the node/chrome tree under it) outlives the task and its pipes are closed only when the
        # event loop is already gone.
        await _kill_tree(proc)
        raise
    except Exception as exc:
        # A retry after a timeout would otherwise start a second hyperframes process pointed at
        # the same destination while this one is still running -- kill the whole tree, not just
        # the top PID, since npx wraps node in a small process tree and Process.kill() alone
        # leaves node (and any chrome-headless-shell it spawned) running.
        await _kill_tree(proc)
        raise translate(exc, context=context) from exc

    if proc.returncode != 0 and not allow_nonzero:
        detail = stderr.decode(errors="replace") or stdout.decode(errors="replace")
        raise RenderFailed(f"{context}: hyperframes exited {proc.returncode}: {detail[-2000:]}")
    return stdout.decode(errors="replace")
```

**6.12 `render_graph_run.py:56-91`: checkpoint resume, event stream, previews.**
```python
    # Keyed by storyboard_version: approve doesn't bump it, so a retry of the SAME approval still
    # resumes, but every edit/reopen does -- a re-render after "Edit Storyboard" must not resume
    # the previous (finished) checkpoint, which would re-emit the old video and ignore the edits.
    gconfig = {"configurable": {"thread_id": render_thread_id(job)}}
    async with adapters.checkpoints(working_dir) as saver:
        graph = build_final_render_graph(saver, max_retries=max_retries)
        # A first attempt gets the seed; a retry inside the same container resumes from the last
        # checkpoint (passing a fresh seed again would silently restart from scratch).
        first_attempt = await saver.aget_tuple(gconfig) is None
        # clip_key is dropped: reopen keeps the previous render's keys so the old video stays
        # playable, but render_scene skips any segment that has one and a clip on disk.
        seed = (
            {
                "job": job,
                "segments": {
                    s.index: s.model_copy(update={"clip_key": None, "render_outcome": None})
                    for s in approved
                },
            }
            if first_attempt
            else None
        )
        async for event in graph.astream_events(
            seed, gconfig, context=context, version="v2", durability="sync"
        ):
            stage = summarize_node_event(event)
            if stage is None:
                continue
            await adapters.events.publish(job.job_id, stage)
            if stage.get("stage") == "end":
                if usage is not None:
                    await usage.checkpoint()
                in_progress = await graph.aget_state(gconfig)
                await store.save(assemble_preview(in_progress.values))
        snapshot = await graph.aget_state(gconfig)
    return snapshot.values["job"]
```

**6.13 `core/graph/nodes/scene_recovery.py:92-116`: the fallback forces Tier REVEAL, which uses the Playwright browser.** Any ANIMATED segment that fails geometry ends up depending on the sandboxed capture browser.
```python
    if fallback_used:
        logger.warning(
            "segment %s: falling back to a plain deterministic scene after findings -- this "
            "segment's video is degraded; see VideoJob.degraded_segments:\n  %s",
            segment.index,
            summarize_findings(all_findings),
        )
        # T18I latency fix (D153, corrected D154): downgraded to Tier.REVEAL, not Tier.STATIC --
        # see render_scene.py's own history for why. The two REAL attempts above are untouched --
        # only the already-accepted-as-degraded final fallback is cheapened.
        # The APPROVED scene (not a re-authored one) supplies the fallback's points: that is the
        # wording the reviewer signed off on.
        replacement_scene = fallback_scene(segment, scene.motif, failed=scene)
        segment = segment.model_copy(
            update={"scene": replacement_scene.model_dump(), "tier": Tier.REVEAL}
        )
        # Deliberately unguarded: if even the deterministic fallback fails geometry validation,
        # that is a genuine bug in our own templates, not a content problem -- it should
        # propagate and be loud, not be swallowed by a third recovery step.
        await render(segment, context, composition_dir, dest, image_bytes)

    if reauthored or fallback_used:
        segment = await capture_storyboard_preview(
            context.render, context.storage, context.working_dir, job_id, segment
        )
```

**6.14 `mux/audio_mux.py:110-133`: muxing to exactly the measured audio length (Invariant 3).**
```python
    total_s = (duration_ms + lead_in_ms) / 1000
    delay = ["-af", f"adelay=delays={lead_in_ms}:all=1"] if lead_in_ms > 0 else []
    await run_ffmpeg(
        [
            "-y",
            "-i",
            str(video),
            "-i",
            str(audio),
            "-map",
            "0:v:0",
            "-map",
            "1:a:0",
            *delay,
            "-c:v",
            "copy",
            "-c:a",
            "aac",
            "-t",
            f"{total_s:.3f}",
            str(dest),
        ],
        context=f"mux_audio {video} + {audio}",
    )
    return dest
```

**6.15 `Dockerfile:46-57` and `83-95`: the ODBC block (note the trailing whitespace on line 55) and the VG-08 non-root user.**
```dockerfile
# --- Azure SQL driver ------------------------------------------------------------------------
# pyodbc talks to Azure SQL through Microsoft's ODBC Driver 18 on top of unixODBC. The Microsoft
# apt repo below is the Debian 12 one, hence the bookworm pin on the base image above.
RUN apt-get update \
    && apt-get install -y --no-install-recommends unixodbc \
    && curl -fsSL https://packages.microsoft.com/keys/microsoft.asc \
        | gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg \
    && curl -fsSL https://packages.microsoft.com/config/debian/12/prod.list \
        -o /etc/apt/sources.list.d/mssql-release.list \
    && apt-get update \   
    && ACCEPT_EULA=Y apt-get install -y --no-install-recommends msodbcsql18 \
    && rm -rf /var/lib/apt/lists/*
```
```dockerfile
# --- Run unprivileged (VG-08) -----------------------------------------------------------------
# The worker and every Chrome it starts open partly LLM-written HTML, so none of them runs as root.
# `render` owns /app because the job writes there (artifacts/_agent_run, render_graph_run.py);
# Google Chrome (/usr/bin), Node and the Playwright driver (site-packages) only need to be readable.
# Chrome's own sandbox needs a non-root user to start at all -- playwright_capture.py turns it on
# (RENDER_BROWSER_SANDBOX, default true). The api image already runs as its own `app` user.
RUN useradd --create-home --shell /usr/sbin/nologin render && chown -R render:render /app
USER render

# One execution = one job: the Container Apps Job starts this, it claims one message from the render
# queue, renders, and exits (worker.py; WORKER_MODE=once is the default). The platform runs several
# executions in parallel when the queue is deep -- each on a different job.
CMD ["python", "worker.py"]
```

**6.16 `config_email.py:35-42`: the misspelled password variable.**
```python
    return SmtpEmailSender(
        host,
        port,
        _required(env, "SMTP_USERNAME"),
        _required(env, "SMTP_FROM"),
        _required(env, "SMTP_PAaSSWORD"),
        max_attempts=config_runtime.max_retries(env),
    )
```

### 7.7. Tests and coverage gaps

**What exists.** 49 test files and about 285 test functions. Tests are plain `pytest` with `asyncio.run(...)` inside each test; there is no pytest-asyncio. `tests/conftest.py` only provides a `ledger` fixture, and `tests/settlement_fakes.py` provides fake queue/storage/runner helpers. Coverage, roughly by area:
- **Templates/composition (the majority):** visual, data, chart, flowchart, swimlane and frost blocks; icon glyphs; library icons; brand fills; no grey text; no word wrap; table alignment; frame fit; frame treatment and wiring; template and scene motion; scene start timing; grid timing; item lead-in; anchors and annotations; still plan; caption cues and style; subtitle toggle; sentence case; diagram references.
- **Security regressions (run in CI):**
  - `test_diagram_script_injection.py` and `test_diagram_references.py` (VG-01).
  - `test_render_process_isolation.py` (VG-08): env allow-list, the sandbox flag defaulting to true, the browser context offline, Key Vault managed identity, secret drop, and a Dockerfile `USER` line after `COPY . .`.
- **Runner/settlement:**
  - `test_render_settlement.py`: final vs non-final failure, retries exhausted, duplicate for a failed job, deadline timeout leads to FAILED and dead-letter, and an error after success doesn't undo SUCCEEDED.
  - `test_render_cancel.py` and `test_render_deadline.py`.
- **Mux:** `test_concat_segments.py` and `test_mix_music.py` (some may invoke real ffmpeg).
- **Other:** `test_render_usage.py`, `test_library_routed_storage.py`, `test_asset_store_folders.py`, `test_gateway_reply_cleanup.py`, `test_thumbnail_pick.py`, `test_cover_follows_illustration_source.py`, `test_video_title.py`, `test_video_job_length.py`, `test_scene_fallback.py`, `test_scene_rendering.py`.

**Gaps**
- **CI runs only 3 test files** (`azure-pipelines.yml:37-39`). The other 46 never run in CI.
- No tests for `ServiceBusJobQueue` (receipt scheme, lock renewal, settle on a lost lock), the SQL adapters (`sql_client`, `sql_documents`, `sql_checkpoint_table`, `AzureSqlSaver`), `BlobStorage`, the Key Vault/LLM providers, `SmtpEmailSender`, or `config_email` parsing.
- No test of `worker.py` (modes, exit code, signal handling, `_close_loop`) or `render_graph_run` end to end (checkpoint resume with a real or in-memory saver, preview saves).
- No test launches **real Chrome** with the sandbox on as a non-root user, and none runs inside the built image. The VG-08 test uses a fake Playwright (`_FakePlaywright`), so a sandbox that cannot start in Container Apps is invisible to the suite. There is no container smoke test in the pipeline.
- No test of the HyperFrames subprocess path (`hyperframes_process.run`, `_kill_tree`), `validate_geometry` parsing against real CLI output, or `finalize` with bumpers, credit and music.
- No test asserts that `capture` is bounded in time (the `page.evaluate` hang) or that nested retries stay within a budget.
- Tests referenced in docstrings or docs do not exist: `tests/test_render_runner*.py` (`docs/parallelization.md`), `tests/test_graph_pipeline.py` (`core/graph/node_timing.py:10`), `tests/test_render_segment_live.py` (`adapters/local/render_backend.py:40`).
- `requirements-dev.txt` has no coverage tooling and no `pytest-timeout`, so a hanging test hangs CI.

### 7.8. Gaps, bugs, risks, TODOs and inconsistencies

#### 7.8.1 Reported incident: dev renders stuck "Queued" since VG-08 (merged 18 Dec 03:49 UTC). These are hypotheses from reading the code; none is confirmed.

Reported symptom (from the team, not from this repo):
- The dev agent renders most segments of a job within minutes.
- One segment never produces a clip; in the observed case it was the only REVEAL segment, and the others were ANIMATED.
- No error and no `failed_scene_attempt*.json` is written.
- The record stays "Queued".
- Messages have been dead-lettered after a single delivery (dev queue `MaxDeliveryCount` reportedly 1).

VG-08 touched these files together (working-copy mtimes match): `Dockerfile` (non-root `render` user), `config_render.py` (sandbox default true), `playwright_capture.py` (`chromium_sandbox`, `offline=True`, env allow-list), `config_secret_env.py` plus `worker.py:90` (drop secrets), `config_keyvault.py` (`KEY_VAULT_AUTH`) and `azure-pipelines.yml`.

- **H1 (most consistent with the symptom). The sandboxed capture browser cannot start, and the failure is hidden by requeue plus `MaxDeliveryCount`.**
  - `playwright_capture.py:128-130` launches system Chrome with `chromium_sandbox=True`, so Playwright does not pass `--no-sandbox`.
  - As a non-root user in a container, Chrome's Linux sandbox needs either unprivileged user namespaces, which container seccomp profiles and runtimes often block, or the setuid `chrome-sandbox` helper, which fails under `no_new_privs` or a `nosuid` filesystem. Container Apps' runtime settings are not visible from this repo.
  - If the launch fails, the chain is as follows:
    1. It becomes `RenderFailed`, which is retryable.
    2. tenacity retries it `MAX_RETRIES` times inside the semaphore (`render_backend.py:83-90`).
    3. The LangGraph node retries `MAX_RETRIES` times on top of that (`node_registration.py:41-46`), so there are MAX_RETRIES² launch attempts, all quick.
    4. The graph raises.
    5. `settle_failure` with `attempt=1 < MAX_RETRIES` saves **`status=QUEUED, error=None`** and **abandons** (`job_failure.py:41-52`).
    6. With the broker's `MaxDeliveryCount=1`, the abandon dead-letters the message immediately. No execution ever sees attempt 2, so `RetriesExhausted` (`render_gate.py:38`) never fires and the record stays QUEUED with no error.
  - This matches every observed signal:
    - Only the Tier 0/1 segment fails; Tier 2 uses HyperFrames' own Chrome launch, whose sandbox flags this repo does not control.
    - There is no `failed_scene_attempt` file, because a `RenderFailed` is not a `CompositionInvalid`.
    - There is no error on the record.
    - The record shows "Queued".
  - **How to confirm:**
    - Search the agent logs for `launching the browser with its sandbox on (VG-08)` or Chrome's "No usable sandbox".
    - Or set `RENDER_BROWSER_SANDBOX=false` on the dev job (the provided escape hatch) and re-run.
    - `docs/render-handoff.md §5` itself warns: "Keep the queue's `MaxDeliveryCount` above `MAX_RETRIES`".
- **H2. A capture that hangs with no timeout.**
  - `page.evaluate(_SEEK, …)` (`playwright_capture.py:94`) awaits `Promise.all(pending)` with no Playwright timeout, and `new_context()`/`new_page()` have none either.
  - If a page's `hf-seek` `waitUntil` promise never resolves, or the browser/CDP wedges (for example a sandboxed renderer that never becomes ready), the capture blocks indefinitely while **holding the backend semaphore**. With `RENDER_MAX_CONCURRENCY=1`, as infra reportedly uses, that would also stall every other segment queued behind it.
  - Known promise-producer: the `frost_sequence` block calls `waitUntil(frost.waitForGpu())`, which depends on WebGPU and could plausibly never resolve in software-GPU Chrome. The local copy of the stuck job's segment 1 (`artifacts/_agent_run/2a6abed2…/segments/1/composition/index.html`) contains no frost block, so H2 is weaker for that particular job.
  - The only outer bound is `RENDER_DEADLINE_S` (80 min). If the Container Apps Job `replicaTimeout` (an infra setting) is shorter, the replica is killed first: SIGTERM leads to abandon, which leads to dead-letter at `MaxDeliveryCount=1`, and the record is left RUNNING (or QUEUED) forever.
- **H3. The message lock is lost during long renders.**
  - Dead-lettering after one delivery even for jobs that succeed suggests lock renewal does not hold, so `complete` hits `MessageLockLostError`, which is silently swallowed (`job_queue.py:124-127`).
  - The `AutoLockRenewer` has no `on_lock_renew_failure` callback (`job_queue.py:106-107`), so a renewal failure is not logged.
  - Any long synchronous work on the event loop (Jinja composition, `shutil.copyfile`, `dest.write_text`, pydantic dumps of large records) or AMQP link idling could starve renewals.
  - Independently of VG-08, this makes the dead-letter queue useless as a failure signal and turns any abandon into a permanent loss.
- **H4. Resource exhaustion (OOM kill) without an error.**
  - `RENDER_WORKERS=auto` lets each HyperFrames render start several Chrome workers. Together with the capture Chrome, `hyperframes check` Chrome instances and concurrency up to `RENDER_MAX_CONCURRENCY`, this can exceed 8 GiB.
  - An OOM-killed container writes nothing, so the record stays RUNNING and the message is redelivered or dead-lettered.
  - Turning the sandbox on also changes Chrome's process model (zygote and sandboxed renderers), which slightly increases memory.
- **Not a cause of the hang, but it makes things worse:** a requeue stores no error, so even after H1 is fixed every transient failure is invisible on the record. Persist `last_error` (or a `last_attempt_error` field) on requeue too. Note that `VideoJob` is `extra="forbid"` in both repos, so a new field needs a coordinated deploy.

#### 7.8.2 Dockerfile trailing whitespace (verified)
- `Dockerfile:55` reads `    && apt-get update \   `, with **three trailing spaces after the backslash** (confirmed with `cat -A`: `\   $`).
- BuildKit's Dockerfile parser accepts whitespace after the escape character for line continuation (its continuation regex allows trailing `[ \t]*`), so the image very likely still builds. This could not be verified here, because builds and network calls were out of scope.
- It is fragile: some linters, editors that strip whitespace inconsistently, and copy-pasting into a shell (where `\ ` becomes an escaped-space argument and the `&&` chain breaks) all treat it differently.
- Fix: remove the trailing spaces.

#### 7.8.3 Bugs and correctness risks
1. **SMTP password env var name is misspelled and inconsistent.**
   - The code reads `SMTP_PAaSSWORD` (`config_email.py:40`) and drops the same name in `config_secret_env.py:21`.
   - The `SmtpEmailSender` docstring says `SMTP_PASSWORD` (`adapters/azure/smtp_email_sender.py:3-4`).
   - `docs/render-handoff.md §5` says the password is a **Key Vault secret** named by `SMTP_PASSWORD_SECRET_NAME` and fetched with managed identity. No code does that.
   - The local `.env` defines `SMTP_PASSWORD_SECRET_NAME`, not `SMTP_PAaSSWORD`.
   - Effect: with `ENABLE_EMAIL_NOTIFICATIONS=true` and `SMTP_HOST` set, startup raises `RuntimeError: SMTP_PAaSSWORD is not set` inside `worker.main`, **before any message is claimed**, so every execution fails. Because this happens before the claim, it would also leave jobs "Queued". Check the deployed env.
2. **Storage container env name typo:** `AZURE_STORAGE_VIDOES_CONTAINER` (`config.py:82`). It works only because the infra uses the same typo, which is a trap for anyone configuring a new environment.
3. **Unused/misnamed settings:**
   - `FRAME_BUDGET` is required (`worker.py:82`) but never used.
   - The `.env` sets `AZURE_OPENAI_MAX_CONCURRENCY`, but the code reads `LLM_MAX_CONCURRENCY` (`config_llm.py:32`).
4. **Nested and multiplicative retries.** `MAX_RETRIES` applies at every layer:
   - broker deliveries × LangGraph node retries × tenacity backend retries × per-LLM-call retries;
   - plus HyperFrames' own timeouts (render ≥180 s) and ffmpeg's (300 s).
   
   One deterministic failure can run for MAX_RETRIES³ attempts. Because the semaphore is held across tenacity backoff, other segments are starved. A deterministic error (for example a sandbox launch failure) should not be classified as transient.
5. **No timeout on several awaits:**
   - `page.evaluate`, `new_context` and `new_page` (`playwright_capture.py:83-97`);
   - `ffprobe` `communicate()` (`mux/probe_duration.py:179`);
   - Key Vault `get_secret` (runs in a thread, uses the SDK default);
   - narration downloads.
   
   Only the 80-minute deadline bounds them.
6. **The ffmpeg timeout is a flat 300 s** (`mux/ffmpeg_run.py:19`), including `concat_segments` re-encoding a whole video at 1080p (`-preset veryfast`) and `mix_music`. A long video (7+ minutes) on a 4-vCPU job could plausibly exceed it. The result is `RenderFailed`, which leads to node retries that redo the whole concat.
7. **`concat_segments` assumes every input has an audio stream** (`[i:a]`, `mux/concat_segments.py:163`). A silent intro or outro bumper would make ffmpeg fail at finalize, every time.
8. **Cancel and SIGTERM paths abandon.** At `MaxDeliveryCount=1` this dead-letters, and the record stays RUNNING because the `CancelledError` handler does not update it (`render_runner.py:241-246`).
9. **`settle_unexpected_failure` errors are swallowed** (`render_runner.py:251-261`, `contextlib.suppress(Exception)`). The message then stays locked and renewed until the process exits.
10. **Resume uses stale job state.** On resume (`first_attempt=False`, `render_graph_run.py:64-77`), the graph's `job` is the one from the first attempt's seed, so changes the api made to non-storyboard fields in between (for example `background_music`, `include_subtitles` or `owner_preferred_username`) are ignored. Every preview save also overwrites the SQL record with the graph's copy.
11. **Scene recovery recaptures storyboards with subtitles always on**: `capture_storyboard_still` calls `compose_scene` without `include_subtitles` (`core/graph/nodes/capture_storyboard.py`).
12. **Possible path injection via `ImageRef.asset_id`.** `image_filename` builds `f"image_{asset_id}{ext}"` (`rendering/image_ref.py`) and writes it into the composition dir. Verify that `ImageRef` validation forbids `/`, `..` or similar.
13. **Network egress from the Tier-2 Chrome is not restricted.** VG-08's `offline=True` applies only to the Playwright browser. HyperFrames' Chrome (Tier 2, lint, check) still runs LLM-influenced scene JavaScript with network access. Its env is allow-listed, but nothing blocks outbound requests.
14. **Event history leak in loop mode.** `LocalEventChannel._history` grows per job forever (documented in the code) and has no consumers in this repo. `artifacts/_agent_run/<job>` is never cleaned up either, which matters in `--loop` mode.
15. **SQL schema setup runs DDL on first use per process** (`adapters/azure/sql_documents.py:18-31`, with `sp_getapplock`). The agent's identity therefore needs permission to run the `IF OBJECT_ID … CREATE TABLE` batch.
16. **Every SQL call opens a new `pyodbc` connection** (`sql_client.py:78-92`). This is acceptable at current volumes but is chatty with mid-run preview saves.
17. **`scripts/clear_render_checkpoint.py:132` brute-forces 200 thread ids**, and its docstring describes the old `"<job_id>:render"` id scheme.

#### 7.8.4 CI/CD inconsistencies
- **The lint step can never pass as written.** CI installs only `requirements.txt` (`azure-pipelines.yml:28`), but ruff is in `requirements-dev.txt`, so `ruff check` is likely "command not found" on `ubuntu-latest`.
- **The 200-line ceiling step would fail today.** 12 files exceed 200 lines:
  - `core/video_job.py` 267
  - `rendering/block_timing.py` 248
  - `adapters/azure/keyvault_bearer_llm_provider.py` 239
  - `rendering/compose.py` 216
  - `adapters/local/render_backend.py` 216
  - `core/graph/nodes/scene_author.py` 213
  - `core/graph/nodes/finalize.py` 209
  - `rendering/still_plan.py` 209
  - tests: `test_visual_blocks.py` 446, `test_render_usage.py` 253, `test_frame_fit.py` 226, `test_data_blocks.py` 201
  
  Either CI is not running or it is red.
- **Triggers are `main` only** (`azure-pipelines.yml:13-16`). The team reportedly integrates on other branches (e.g. a `dev` branch), so either another pipeline deploys dev or this file is stale. Prod deploys automatically after dev with only an environment approval gate.
- **No image smoke test** (start the container, launch Chrome with the sandbox, run `hyperframes doctor`), and no vulnerability scan.
- **Non-reproducible builds:**
  - Python deps are `>=` floors with no lock file. Only `playwright==1.64.0` is pinned.
  - `langgraph>=0.2.60` is far below what the code uses (`context_schema=`, `Runtime`, `durability=` need a much newer langgraph).
  - NodeSource `setup_24.x` and `google-chrome-stable` float. A Chrome update can change sandbox and headless behaviour under a pinned Playwright.

#### 7.8.5 Documentation and code-comment drift
- `docs/` is gitignored ("Local docs (not committed)") and dockerignored, yet `CLAUDE.md` calls `docs/render-handoff.md` the contract "read it before changing anything that crosses the boundary". The contract is not versioned with the code.
- `docs/render-handoff.md` is written from the **api repo's** perspective ("This repo (**api**)"). §6 says "everything this repo's image deliberately lacks". §3 says usage includes "the render's compute seconds × the job's size", which contradicts D7 and `render_usage.py:3-7`.
- `README.md`/`CLAUDE.md` say to `cp .env.example .env`, and every missing-var error says the same, but **`.env.example` does not exist** in the repo.
- `CLAUDE.md` "Layout" says `--loop`, but loop mode is also implied by `APP_MODE=LOCAL`. `decisionlog.md` D4 describes a `RUNTIME_ENV=local|azure` switch; `config_runtime.py` says there is no such switch and that `RUNTIME_ENV` is ignored.
- Stale docstrings copied from the monorepo or api:
  - `config_render.py:6-13` ("The final render is the separate agent repo's job").
  - `config_secret_env.py:11` (mentions `api/main.py`).
  - `config_keyvault.py:2` (mentions `config_image.py`, which does not exist).
  - `stage_events.py:3` ("publishes on the same Service Bus topic"; it is in-process only).
  - `servicebus_client.py:5` (events topic roles).
  - `hyperframes_check.py:8-11` (`ContainerAppsRenderBackend` stub, removed per D4).
  - `render_scene.py:1-3` and `state.py` (mention `author_scene`, `collect_scenes` and `synthesize_segment`, which are not in this repo).
  - `job_queue.py:26` (default 3600 s, while config passes deadline+600).
  - `concat_segments.py:57-59` (`WIPE_S = 0.55` "must match the 0.28s tween").
- **Dead code (not imported by non-test code):** `adapters/azure/gateway_errors.py`, `adapters/azure/llm_provider.py`, `adapters/azure/skill_registry.py`, `adapters/local/email_sender.py`, `adapters/local/job_queue.py`, `core/tier_resolver.py` and `core/frame_budget.py` (runtime), and the `interfaces/tts_provider.py`/`vector_store.py` ABCs. The ~1,100-line vendored `frost.js` is also present.
- Stray empty file `'2026-10-23'].name` at the repo root.

#### 7.8.6 Operational and security notes
- The local `.env` holds a service-principal client secret and a SQL connection string in plain text (gitignored and dockerignored; values not reproduced). `KEY_VAULT_AUTH=managed_identity` exists to remove the client secret but is not the default.
- Progress events go nowhere. The api's only liveness signal is `updated_at` on `job.json`, which is written only at node ends, so a long single segment shows no progress.
- Running locally: the code always needs real Azure (Service Bus, Blob, SQL, Key Vault, LLM gateway); no offline mode exists. On Windows behind TLS inspection, HyperFrames needs `HYPERFRAMES_BROWSER_PATH` pointed at a local Chrome. A failed `--job-id` direct run saves FAILED over the shared dev record.

#### 7.8.7 Suggested priorities for the reviewer
1. Confirm H1 from logs, or toggle `RENDER_BROWSER_SANDBOX=false`. Add a startup self-test that launches Chrome and fails fast with a clear error. Add an image smoke test to CI.
2. Set queue `MaxDeliveryCount` greater than `MAX_RETRIES`. Log `on_lock_renew_failure`. Persist the last error on requeue.
3. Add per-call timeouts to `page.evaluate`/`new_context`, wrap each capture in `asyncio.wait_for`, and move retries outside the semaphore. Classify deterministic launch failures as non-transient.
4. Fix the `SMTP_PAaSSWORD` vs `SMTP_PASSWORD_SECRET_NAME` contract, the `VIDOES` typo, the `.env.example` absence, the CI ruff install, the line-ceiling violations and the Dockerfile:55 whitespace.
5. Pin Python deps with a lock file and raise the `langgraph` floor. Version the `docs/` contract.

---

## 8. videogen-ui

> Scope: the `videogen-ui` repository only (front end). `node_modules/` and `.next/` were ignored. All line numbers refer to the working tree as read for this review. Secret values were never copied: environment variables are listed **by name only**, and tenant/client IDs, keys, emails and internal hostnames are written as `<REDACTED>`.

### 8.1. Purpose and tech stack

`videogen-ui` is the browser front end of VideoGen, a "prompt to explainer video" product. A signed-in user creates a **project** (either a *video* project or a *course* project), types a topic (optionally grounded on uploaded documents/images), watches the backend pipeline generate an outline, narration, storyboard and scenes over a live progress stream, **reviews and approves the script and storyboard** (the one human-in-the-loop step), and then watches the rendered MP4 (with subtitles, SCORM export, per-segment inspection). Course projects generate a section/unit/lesson hierarchy where each lesson gets content, a video, a quiz and an AI "trainer" chat. Superadmins also get **Admin** (users and groups) and **Billing** (usage cost) pages.

It is one of three repos (per `README.md:7-11`):

| Repo | Azure "box" | Owns |
|---|---|---|
| `ui` (this repo) | Frontend (Web) Container App | Browser UI + server-side forwarder |
| `api` | API / Orchestrator (FastAPI + LangGraph) | Script/storyboard generation, review endpoints, `openapi.json` contract; storyboard approval hands the job to Service Bus |
| `agent` | Background Processing (Container Apps Jobs) | Final render (`render_scene`, `finalize`, ffmpeg) |

The UI never talks to the agent. It sees render progress only through the job record and the SSE stream served by the API.

**Runtime shape:** Next.js App Router running as a Node server (`next start`). Every page is effectively a client-rendered SPA page (route components are `'use client'`). The only server code is: the root layout (reads the session), the NextAuth route handler, a generic `/api/[...path]` **forwarder to the backend**, and `/healthz`.

**Language/tooling:** plain JavaScript/JSX (no TypeScript), ES modules (`"type": "module"`), path alias `@/* -> ./src/*` (`jsconfig.json:3`), Tailwind CSS v4 via PostCSS, Prettier (no semicolons, single quotes, width 100, Tailwind class sorting), ESLint 10 flat config.

#### Dependencies (`package.json:13-45`)

| Package | Version range | Role |
|---|---|---|
| `next` | `^16.4.2` | Framework (App Router), `output: 'standalone'` |
| `react` / `react-dom` | `^19.2.8` | UI |
| `next-auth` | `^5.0.0-beta.32` | Auth.js v5 (**beta**), Microsoft Entra ID provider, JWT sessions |
| `@tanstack/react-query` | `^5.102.8` | Server state / caching / polling |
| `zustand` | `^5.0.15` | Small client stores (toasts, theme, sidebar, milestones) |
| `openapi-fetch` | `^0.17.0` | Typed-ish fetch client over the OpenAPI paths (used untyped, JS) |
| `motion` | `^13.2.0` | Animation (`motion/react`, `LazyMotion` + `domMax`) |
| `@dnd-kit/core` / `sortable` / `utilities` | `^6.3.1` / `^10.0.0` / `^3.2.2` | Drag-and-drop (asset reordering) |
| `@radix-ui/react-dialog` | `^1.1.23` | Accessible dialog primitive |
| `@radix-ui/react-dropdown-menu` | `^2.1.24` | Account menu etc. |
| `@radix-ui/react-tabs` | `^1.1.21` | Tabs |
| `@radix-ui/react-tooltip` | `^1.2.16` | Tooltips |
| `@fontsource-variable/bricolage-grotesque`, `geist`, `jetbrains-mono` | `^5.3.0` each | Self-hosted fonts (display / sans / mono) |
| `clsx` | `^2.1.1` | Class composition |
| `tailwind-merge` | `^3.6.0` | Tailwind class conflict resolution |

Dev dependencies: `@eslint/js ^10.0.1`, `eslint ^10.9.1`, `eslint-plugin-react-hooks ^7.1.1`, `globals ^17.12.0`, `@tailwindcss/postcss ^4.3.3`, `tailwindcss ^4.3.3`, `postcss ^8.5.0`, `prettier ^3.9.6`, `prettier-plugin-tailwindcss ^0.8.1`.

**Not declared but used:** `vitest`, `@testing-library/jest-dom` (imported by `src/test/setup.js:1`), `@testing-library/react` (used by 9 `*.test.jsx` files), a DOM environment (`jsdom`/`happy-dom`). None of these are in `package.json`, `package-lock.json` or `node_modules`. See section 10.

#### npm scripts (`package.json:6-12`)

| Script | Command |
|---|---|
| `dev` | `next dev -p 3000` |
| `build` | `next build` |
| `start` | `next start` (default port 3000) |
| `lint` | `eslint .` |
| `format` | `prettier --write .` |

`CLAUDE.md:8-9`, `README.md:34` and `azure-pipelines.yml:45` all reference `npm test` and `npm run api:fetch`; **neither script exists**.

#### Environment variables (names only)

| Name | Where read | Meaning |
|---|---|---|
| `API_BASE_URL` | `src/app/api/[...path]/route.js:20` | Backend origin the server forwards to; defaults to `http://localhost:8080` |
| `AUTH_SECRET` | implicit (Auth.js) | Encrypts the session JWT cookie |
| `AUTH_URL` | implicit (Auth.js) | Pins the deployment origin for OAuth callbacks (documented in README, **not set by the pipeline**) |
| `AZURE_AD_CLIENT_ID` | `src/auth/config.js:20` | Entra app registration client ID |
| `AZURE_AD_CLIENT_SECRET` | `src/auth/config.js:21` | Confidential client secret |
| `AZURE_AD_TENANT_ID` | `src/auth/config.js:22` | Tenant (or `common`) |
| `AZURE_AD_API_SCOPE` | `src/auth/config.js:23` | Scope name; must match API's `ENTRA_REQUIRED_SCOPE` |
| `LOG_LEVEL` | `src/auth/config.js:101` | `debug` enables token logging (see bug in section 10) |
| `OPENAPI_FILE`, `OPENAPI_URL` | `scripts/fetch-openapi.mjs:16` | Source for refreshing `openapi.json` |

A local `.env` file is present in the working copy (git-ignored by `.gitignore:25`) containing values for `API_BASE_URL`, `AUTH_SECRET`, `AZURE_AD_CLIENT_ID`, `AZURE_AD_CLIENT_SECRET`, `AZURE_AD_TENANT_ID`, `AZURE_AD_API_SCOPE`, `LOG_LEVEL` (values `<REDACTED>`). There is **no `.env.example`**, although `README.md:31` says `cp .env.example .env.local` and `.gitignore:27` whitelists it.

### 8.2. Directory layout

| Path | Contents |
|---|---|
| `CLAUDE.md`, `AGENTS.md` | AI-assistant instructions (layout rules; Next.js "this is not the Next.js you know" auto-generated block) |
| `README.md` | Architecture overview, env table, build/deploy notes |
| `package.json`, `package-lock.json` | Dependencies (lockfile is listed in `.gitignore:41`, see section 10) |
| `next.config.mjs` | `output: 'standalone'`, `experimental.agentUpgrade`, `/` -> `/projects` redirect, three security headers |
| `eslint.config.js` | Flat config + the architectural `no-restricted-imports` seam |
| `jsconfig.json`, `postcss.config.mjs`, `.prettierrc.json` | Tooling |
| `Dockerfile`, `.dockerignore` | Two-stage `node:24-alpine` image |
| `azure-pipelines.yml` | CI (install/lint/test/build) + Dev/Prod deploy via `az acr build` and `az containerapp update` |
| `openapi.json` | Reference copy of the backend contract (OpenAPI 3.1.0, FastAPI, 76 paths) |
| `scripts/fetch-openapi.mjs` | Copies/downloads `openapi.json` |
| `public/` | `favicon.png`, `audio/background-music-preview.mp3` |
| `src/app/` | Next.js App Router: `layout.jsx`, `providers.jsx`, `not-found.jsx`, thin `page.jsx` wrappers, `api/[...path]/route.js` (forwarder), `api/auth/[...nextauth]/route.js`, `healthz/route.js` |
| `src/App.jsx` | Client app shell: top bar, sidebar, sign-in gate, toaster, global loading overlay |
| `src/auth/config.js` | NextAuth/Entra config, refresh-token rotation (server only) |
| `src/api/` | `client.js` (openapi-fetch instance, base `/api`), `endpoints.js` (every backend call), `artifact-urls.js` (URL builders for media/downloads), `events-source.js` (EventSource), `errors.js` (`ApiError`), `base-url.js` |
| `src/adapters/` | DTO -> view-model mappers + request wrappers, one file per domain (job, stage, project, asset, learning, assessment, trainer, usage, voice, config, admin, scene, auth) |
| `src/domain/` | Pure helpers and view-model docs (job status, stages/phases, learning progress, project rollups, durations, languages, tiers, `artifact-links` re-export) |
| `src/features/` | Feature modules: `achievements`, `admin`, `assets`, `auth`, `dashboard`, `errors`, `jobs`, `learning`, `player`, `progress`, `projects`, `segments`, `storyboard`, `submission`, `usage`, `voice-language` |
| `src/components/` | Shared UI primitives (Button, Card, Dialog, DropdownMenu, Tabs, Tooltip, Toaster, Sidebar, Skeleton, Pill, StatusPill, StatDonut, ThemeToggle, icons, motion tokens) + zustand stores (`toast-store`, `theme-store`, `sidebar-store`) |
| `src/routes/` | Page components used by `src/app/**/page.jsx` |
| `src/query-client.js` | Singleton `QueryClient` + query-key factories |
| `src/index.css` | Tailwind v4 `@theme` design tokens, dark theme, page-level CSS (~1060 lines) |
| `src/test/setup.js` | Imports `@testing-library/jest-dom/vitest` |
| `src/**/*.test.js(x)` | 32 Vitest test files |

Not present: `middleware.js` / `proxy.js`, `vitest.config.*`, `.env.example`, `PRODUCT.md`, `DESIGN.md` (both git-ignored and absent though README references them), any generated OpenAPI types.

### 8.3. Pages, routes and the user journey

All `src/app/**/page.jsx` files are one-line re-exports of a component in `src/routes/` (except `/login`, implemented inline). `next.config.mjs:7-9` redirects `/` to `/projects` (temporary).

| URL | Component | What the user does |
|---|---|---|
| `/` | redirect | Goes to `/projects` |
| `/login` | `src/app/login/page.jsx` | Animated marketing panel + "Login with AD credentials" button (Entra). Waits for role check; if `ready` redirects to `/`; if backend 403 (not provisioned / inactive) signs out and shows an inline rejection message (`login/page.jsx:221-239`). Rendered without the sign-in gate or sidebar (`App.jsx:44-56`). |
| `/projects` | `ProjectsPage` | Home. Grid of project cards with rollups (counts, statuses) computed from `/projects`, `/jobs`, `/learning/topics`. Shows a notice for legacy items not in any project. "Create new project". |
| `/projects/new` | `NewProjectPage` | Step 1: choose kind (video or course; immutable). Step 2: name + defaults (language, voice, source files). On success navigates to the matching composer. |
| `/projects/[projectId]` | `ProjectPage` -> `ProjectOverview` | Project dashboard: items list, rollup tiles, settings panel, export all videos as zip (`/projects/{id}/export`), retry failed videos. |
| `/projects/[projectId]/videos/new` | `NewProjectItemPage kind="video"` -> `PromptComposer` | Type title/topic, duration slider (bounded by `/config/video-duration`), language + voice picker (with voice preview audio), background music toggle with preview, tick project source files, upload extra docs/images. Submit is blocked while uploads are pending/analysing. Submit -> `POST /jobs` -> navigate to `/jobs/{jobId}`. |
| `/projects/[projectId]/courses/new` | `NewProjectItemPage kind="course"` -> `LearningTopicComposer` | Create a course from a topic and/or uploaded sources (`POST /learning/topics`, abortable). |
| `/jobs` | `DashboardPage` -> `JobList` | "Your videos": list of all jobs with status, polling while any are active. Sidebar label "Single video". |
| `/jobs/[jobId]` | `StudioPage` -> `JobStageLoader` -> `JobStage` | The core studio. Renders by status: `queued`/`running` -> `LiveProgress` (SSE-driven clip track, waveform, phase captions, cancel); `awaiting_storyboard_approval` -> `StoryboardReview` (per-segment screenshot + narration; request changes / rewrite narration / regenerate, upload or pick library image; accept/reject proposals; "update script for changed images"; subtitle toggle; Approve -> render); `succeeded` -> `JobResult` (custom `VideoPlayer`, downloads incl. SCORM, wrap report, usage cost) + reopen storyboard + read-only storyboard; `failed` -> `JobFailure` (resume/regenerate) + reopen; `cancelled` -> `CancelledJob`; legacy `awaiting_script_approval` -> `InterruptedJob`. `SegmentInspector` drawer shows per-segment clip/scene tree. Breadcrumb links back to course/lesson when the job belongs to one. |
| `/learning` | `LearningPage` | Lists legacy courses created before projects existed. |
| `/learning/[topicId]` | `LearningTopicPage` | Course overview: progress donuts, section/unit/lesson hierarchy tree with add/edit/delete, "create all lesson videos", regenerate failed, course SCORM download, settings (music etc.). |
| `/learning/[topicId]/lessons/[lessonId]` | `LearningLessonPage` | Lesson content (generated on demand), lesson video panel (create/regenerate/watch, marks watched), quiz (generate questions, submit attempts, summary), trainer chat (LLM Q&A rendered by safe mini-Markdown), previous/next pager. |
| `/library` | `LibraryPage` -> `AssetUploadPanel` | Document library (upload, rename, exclude sections, reorder, delete). **Not linked from the sidebar** (orphan route). |
| `/admin` | `AdminPage` | Superadmin only (client-side check): Users tab (list/add/edit role and active flag) and Groups tab. |
| `/billing` | `BillingPage` | Superadmin only (client-side check): usage cost by user/group for a date range. |
| `*` | `not-found.jsx` -> `NotFoundPage` | 404 with "Back to studio". |
| `/healthz` | `src/app/healthz/route.js` | Returns `ok` (probe target). |
| `/api/auth/*` | NextAuth handlers | Sign-in, callback, session, sign-out, CSRF. |
| `/api/*` (everything else) | Forwarder | Proxies to `API_BASE_URL`. |

Sidebar (`src/components/Sidebar.jsx:13-22`): Home (`/projects`), Courses (`/learning`), Single video (`/jobs`); plus Admin and Billing when `isSuperadmin`. Sidebar only renders when auth status is `ready` (`App.jsx:33-36`).

#### User journey: sign-in to watching a video

```mermaid
flowchart TD
    A[Browser opens any URL] --> B{SignInGate: useAuth status}
    B -- signed-out --> L[/login page/]
    L -->|Login with AD credentials| E[Entra ID authorize via /api/auth/signin]
    E -->|code callback /api/auth/callback| S[NextAuth jwt callback stores access+refresh token in encrypted JWT cookie]
    S --> L2[/login, status checking/]
    L2 -->|GET /api/users/me/role| R{Backend role?}
    R -- 403 --> X[Sign out + show 'not authorized' or 'inactive']
    R -- other error or refresh failure --> F[Gate shows 'You don't have access' + retry]
    R -- 200 --> H[/projects home/]
    B -- ready --> H
    H --> NP[/projects/new: pick kind + defaults/]
    NP --> PC[/projects/id/videos/new: PromptComposer/]
    H --> PC
    PC -->|upload docs: POST /api/assets, poll until analysed| PC
    PC -->|POST /api/jobs| ST[/jobs/jobId StudioPage/]
    ST -->|status queued/running| LP[LiveProgress: EventSource /api/jobs/id/events + 15s poll]
    LP -->|graph pauses| SR[StoryboardReview: awaiting_storyboard_approval]
    SR -->|feedback / narration rewrite / image swap| P[Proposal per segment: accept or reject]
    P --> SR
    SR -->|POST storyboard/approve| Q[queued: handed to agent via Service Bus]
    Q --> LP2[LiveProgress: render + finalize events]
    LP2 -->|terminal status succeeded| V[JobResult: VideoPlayer GET /api/jobs/id/video Range, subtitles track, SCORM download]
    LP2 -->|failed| JF[JobFailure: resume or regenerate]
    V -->|Reopen storyboard| SR
```

### 8.4. Authentication flow

**Provider and session** (`src/auth/config.js`):
- `NextAuth({...})` with `MicrosoftEntraID` provider, `clientId`/`clientSecret` from env, `issuer: https://login.microsoftonline.com/${TENANT_ID}/v2.0` (`:83-88`).
- Requested scope (`:28`): `openid profile email offline_access api://${CLIENT_ID}/${API_SCOPE}`. `offline_access` is required for a refresh token. Note this assumes the API scope is exposed on **the same app registration** as the UI client.
- `session: { strategy: 'jwt' }`, `pages: { signIn: '/login' }`, `trustHost: true` (`:90-96`). Tokens live inside the encrypted Auth.js session cookie; no database.
- Exports `handlers, auth, signIn, signOut`. `handlers` are mounted at `src/app/api/auth/[...nextauth]/route.js` (the literal `auth` segment beats the generic `[...path]` forwarder).

**Callbacks** (`config.js:97-123`):
- `jwt`: on first sign-in (`account` present) copies `access_token`, `refresh_token`, `expires_at` into the token. Afterwards, if `now < expiresAt - 60s` returns the token unchanged; if there is no refresh token sets `error: 'RefreshAccessTokenError'`; otherwise calls `refreshAccessToken`.
- `refreshAccessToken` (`:36-68`): POSTs `grant_type=refresh_token` with client secret to `https://login.microsoftonline.com/${TENANT_ID}/oauth2/v2.0/token`; stores new access token, new expiry, rotated refresh token (falls back to the old one). On failure logs to `console.error` and sets `error: 'RefreshAccessTokenError'`.
- `session`: copies `token.accessToken` and `token.error` onto the session object (`:116-122`). **This makes the access token part of the client-visible session** (see section 10).

**Attaching the token server-side:** the forwarder calls `auth()` on every request (`route.js:55-58`) and sets `Authorization: Bearer <accessToken>` when a token exists and there is no session error. The browser itself only sends the same-origin Auth.js cookie. `apiClient`, `fetchJson`, `EventSource`, `<video src>`, `<a href>` all hit `/api/*` same-origin, which is how header-less consumers (SSE, video, downloads) are authenticated.

**Session in the client:** `src/app/layout.jsx:14-25` (server component) calls `auth()` and passes the full session to `<Providers session={session}>`, which hands it to `next-auth/react`'s `SessionProvider` (`providers.jsx:13-27`) so first paint already knows the user.

**Authorization / gating (client-side only):**
- `useAuth()` (`src/adapters/auth-adapter.js:60-85`) combines `useSession()` with a TanStack query for `GET /api/users/me/role` (`retry: false`) and derives one of five statuses: `checking`, `signed-out`, `ready`, `unauthorized` (403 from role endpoint), `failed` (refresh error or other role-check error). `isSuperadmin = role === 'superadmin'`.
- `SignInGate` (`src/features/auth/SignInGate.jsx:22-62`) wraps every page except `/login`: `ready` renders children; `signed-out`/`unauthorized` `router.replace('/login')`; `checking` shows "Signing you in..."; `failed` shows "You don't have access" with a re-sign-in button. It also scopes the milestones localStorage key to the account.
- `/login` handles `unauthorized` by signing out (`redirect: false`) and showing `describeAuthRejection` copy (inactive vs not provisioned).
- `AdminPage`/`BillingPage` check `isSuperadmin` in the component.

**Middleware protection: none.** There is no `middleware.js` (or Next 16 `proxy.js`). Pages are served to anyone (they are client shells that render nothing useful until the gate resolves), and `/api/*` forwards **unauthenticated** requests to the backend without an `Authorization` header (or with whatever `Authorization` the caller supplied, see section 10). All real enforcement is therefore delegated to the backend API.

### 8.5. The `/api/[...path]` forwarder

File: `src/app/api/[...path]/route.js` (113 lines). Exports the same `proxy` function for `GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS`, `dynamic = 'force-dynamic'`.

Behaviour:
1. **Target URL** (`:20, :45-46`): `BACKEND = (API_BASE_URL || 'http://localhost:8080')` with trailing slashes stripped; `target = BACKEND + pathname.replace(/^\/api/, '') + search`.
2. **Request headers** (`:24-35, :49-53`): copies every incoming header except hop-by-hop (`host, connection, keep-alive, transfer-encoding, upgrade, te, trailer`) plus `origin`, `referer`, `accept-encoding`; forces `accept-encoding: identity` so Range responses stay byte-exact. **Cookies, `x-forwarded-*`, and any client-supplied `authorization` are forwarded.**
3. **Auth** (`:55-58`): overwrites `authorization` with the session bearer when available.
4. **Body** (`:65-66`): for non-GET/HEAD the `request.body` ReadableStream is passed straight through with `duplex: 'half'` (no parsing, no size limit) — covers JSON, multipart uploads (`FormData` from `uploadAsset`, `uploadSegmentImage`, `replaceAssetContent`), and JSON-to-audio (`/voices/preview`).
5. **Redirects** (`:68`): `redirect: 'manual'`, so a backend 302 to a blob-storage SAS URL is passed to the browser; a `Location` that starts with `BACKEND` is rewritten to `/api...` (`:100-101`).
6. **Cancellation** (`:69, :72-75`): `signal: request.signal`; client abort -> logs `ABORTED by client`, returns 499.
7. **Network failure** (`:76-77`): logs `FAILED (<code>)` and returns `502 {"detail":"The backend could not be reached."}`.
8. **Response headers** (`:81-90`): copies all except `connection, keep-alive, transfer-encoding, upgrade`; `set-cookie` preserved individually via `getSetCookie()`; if `content-encoding` is present it is removed along with `content-length` (undici already decoded).
9. **SSE** (`:96-99`): for `text/event-stream`, sets `cache-control: no-cache, no-transform` and `x-accel-buffering: no` so Next's compression and the Container Apps ingress don't buffer (avoids `ERR_HTTP2_PROTOCOL_ERROR`).
10. **Range video**: `Range` request header forwarded, `206` + `content-range` passed back, body streamed (`upstream.body`) — enables seeking.
11. **Logging** (`:38-42, :79`): one `console.log` per call: `[backend] GET http://<backend>/jobs -> 200 OK (43ms)`. Logs the full backend URL including query string; never logs headers or bodies.

Calls that use it: all of `src/api/endpoints.js` (JSON via `openapi-fetch`, plus raw `fetch` for `/users/me/role`, `/admin/*`, `/assets/{id}/extracted|images`, `/jobs/{id}/segments/{i}/scene`, `/voices/preview`), all URLs from `src/api/artifact-urls.js` (video, subtitles, SCORM, thumbnails, segment audio/clip/storyboard/images, library images, project export zip, asset content), and the SSE stream `/api/jobs/{id}/events`.

### 8.6. `api/` + `adapters/` mapping layer and `openapi.json`

**Layering rule (lint-enforced):** `eslint.config.js:18-37` forbids `src/features/**`, `src/components/**`, `src/routes/**` from importing `**/api/*`, `**/api` or `openapi-fetch`. UI code must go through `@/adapters/*` (or `@/domain/artifact-links`, which re-exports `artifactUrls`). Verified: no feature/component/route imports `@/api` directly; only `src/domain/artifact-links.js:6` re-exports from `@/api/artifact-urls`.

**`src/api/`:**
- `base-url.js`: `API_BASE_URL = '/api'` (same-origin, also avoids clashing with page routes like `/jobs`).
- `client.js`: `createClient({ baseUrl: '/api' })` from `openapi-fetch`. No auth middleware. No generated `paths` type is supplied (plain JS), so path strings are not type-checked against the spec.
- `endpoints.js` (~620 lines): one function per backend operation. `unwrap(action, call)` throws `ApiError(action, status, body)` on non-2xx. `fetchJson`/`sendJson`/`fetchBlob` bypass `apiClient` for routes the author considered untyped.
- `artifact-urls.js`: URL builders consumed directly as `src`/`href`, with `?v=` cache-busting versions for storyboard images/thumbnails.
- `events-source.js`: `new EventSource('/api/jobs/{id}/events', { withCredentials: true })`; event name is `stage`.
- `errors.js`: `ApiError extends Error { status, body }`.

**`src/adapters/`** (one per domain): each imports from `@/api/endpoints`, re-exports `ApiError`, and exposes `toXView(dto)` mappers plus `xRequest()` wrappers that return view models. Mappers **destructure every field explicitly** (no spreads) so a renamed/removed backend field breaks in exactly one place (e.g. `toJobView`, `job-adapter.js:29-80`), convert snake_case to camelCase and apply defaults (`createdAt` -> epoch if missing, `includeSubtitles ?? true`, `storyboardVersion ?? 0`). Request mappers build snake_case bodies (`createJob`, `job-adapter.js:90-106`). `stage-adapter.js` parses SSE payloads into `{kind: 'status'|'transition'|'unknown'}` and never throws. `scene-adapter.js` turns the untyped `scene` dict into a generic tree for the inspector. `auth-adapter.js` is the auth seam (`useAuth`).

**`src/domain/`** documents which backend fields are STABLE / SEMI-STABLE / VOLATILE (`domain/job.js:1-20`) and holds pure logic (stage-to-phase mapping in `domain/stage.js`, learning progress, project rollups, etc.).

**`openapi.json`:** OpenAPI 3.1.0, title `FastAPI`, version `0.1.0`, 76 paths. It is a **reference copy only**: nothing is generated from it and nothing reads it at build/run time. `scripts/fetch-openapi.mjs` refreshes it from `OPENAPI_URL` (HTTP GET a running API), else `OPENAPI_FILE`, else `../api/openapi.json` — but there is no `api:fetch` npm script wiring it up. Cross-check: every `apiClient.<METHOD>('<path>')` in `endpoints.js` exists in the spec. Spec paths not called through `apiClient` are either consumed as raw URLs (media, SCORM, events, export, `/users/me/role`, `/admin/*`, `/voices/preview`) or unused by the UI (`GET /auth/me`, `POST/DELETE /auth/session` — leftovers of the old MSAL/cookie-exchange design; `GET /assets/{asset_id}/analysis`).

### 8.7. State management, SSE, errors, accessibility, design system

**Server state — TanStack Query** (`src/query-client.js`): a single module-level `QueryClient` with `staleTime 5 min`, `gcTime 10 min`, `retry 1`, `refetchOnWindowFocus false`. Key factories: `authKeys`, `adminKeys`, `jobKeys` (`list`, `detail`, `stages`, `usage`), `projectKeys`, `assetKeys` (`lists`, `list(projectId|'all')`, `sections`), `learningTopicKeys`, `trainerKeys`, `assessmentKeys`. Mutations mostly **write the returned entity straight into the cache** (`setQueryData(jobKeys.detail(...))`) and invalidate list/usage keys (`features/jobs/use-jobs.js:58-300`); `useMarkLessonVideoWatched` is optimistic with rollback (`use-learning.js:122-155`).

**Polling** (`src/features/jobs/poll-policy.js`): job detail polls every 15 s until a settled status (`succeeded, failed, cancelled, awaiting_script_approval, awaiting_storyboard_approval`); job list polls every 10 s while any job is queued/running, slowing to 60 s if all active jobs have been quiet for 30 min; polling stops only on permanent errors 401/403/404. Learning topics and assets have their own `refetchInterval` while generating/analysing.

**Client state — zustand:** `toast-store` (queue; `Toaster` auto-dismisses after 5 s), `theme-store` (persisted `videogen-theme` in localStorage, applied to `document.documentElement.dataset.theme` in `useLayoutEffect`; default light, never follows OS), `sidebar-store` (collapsed by default, not persisted), `features/achievements/seen-store` (persisted acknowledged milestone IDs, storage key re-scoped per account `videogen-milestones:<user id or email>`).

**SSE handling** (`src/features/progress/use-job-stream.js`):
- Opens only if the cached job is not already terminal/awaiting approval (lazy initial state).
- Listens to the named `stage` event (never `onmessage`). Events parsed by `toStageEvent` and **batched per animation frame** into the `events` array.
- On `open`: connection `open`, invalidates the job detail (refetch ground truth after reconnects).
- On a transition `end`: invalidates job detail.
- On a terminal `status` event: flushes immediately, invalidates the list, then **re-fetches the job** and closes the stream only if the job is no longer queued/running (history replay can contain stale terminal events from earlier runs).
- On `error`: counts errors in a 30 s window; 3 or more -> `reconnecting` (UI shows "Reconnecting..." pill), else `connecting`. EventSource auto-retries; 401s are indistinguishable from network errors.
- `use-progress-model.js` derives current phase / completed phases / per-phase progress / active segments from events + job; `use-smooth-progress.js` smooths the bar; `WaveScope` draws a canvas waveform with a fallback.

**Error handling:**
- `ApiError` carries `status` and parsed body; callers branch on status (404 -> "No such video"/"Project not found", 409 conflict handlers for cancel/resume, 422 -> voice/language message).
- Feature-specific message mappers: `features/jobs/submit-error.js`, `features/storyboard/storyboard-error.js`, `features/assets/asset-error.js`, `features/admin/admin-error.js`, `features/auth/auth-error.js`. Failures surface as toasts (`tone: 'bad'`) or `ApiErrorCard`/`EmptyState`.
- Video playback: `VideoPlayer.onVideoError` re-requests a fresh `src` up to 2 times when a SAS-signed blob URL expires, resuming at the same time.
- Global: `GlobalLoadingOverlay` shows the brand logo while any first-load query (excluding the `auth` key) or any mutation is in flight. No React error boundary (`error.jsx`) exists in `src/app/`.

**Accessibility:** Radix primitives for dialog/dropdown/tabs/tooltip; `MotionConfig reducedMotion="user"` plus five `prefers-reduced-motion` CSS blocks; custom video player is a focusable `role="region"` with keyboard shortcuts (Space/K, arrows +/-5 s, M, F) and labelled range inputs with `aria-valuetext`; `aria-current="page"` in the sidebar; `aria-expanded` on disclosure buttons; `role="alert"` on login rejection and billing date error; colour tokens tuned for >= 5:1 contrast for muted text (`index.css` comments). Gaps: the `Toaster` container has no `aria-live`/`role="status"` (toasts are not announced); several decorative animations run continuously on `/login`.

**Design system** (`src/index.css`, Tailwind v4 `@theme`): fonts Bricolage Grotesque (display), Geist (sans), JetBrains Mono (mono); surfaces `ground`, `paper-0/1/2`; text `ink-900/700/500/300`; brand `accent` (indigo `#4f46e5`), `pop` (fuchsia), `signal-run/ok/warn/bad`, `tier-0/1/2`, navy `chrome` family for top bar/sidebar; shadows `--shadow-1/2`; radii 7/10/14 px; durations 120/220/420 ms; `--vg-brand` gradient. Dark theme redefines all tokens under `:root[data-theme='dark']`, so components never use `dark:` classes. Motion tokens in `components/motion-tokens.js`. `classNames` helper = clsx + tailwind-merge.

### 8.8. Important code (verbatim)

**8.1 Forwarder: target, header filtering, bearer attachment** — `src/app/api/[...path]/route.js:20-58`. The single choke point between browser and backend; defines what the backend sees.

```js
const BACKEND = (process.env.API_BASE_URL || 'http://localhost:8080').replace(/\/+$/, '')

// Hop-by-hop headers, plus `origin`/`referer` (this is now a server-to-server call) and
// `accept-encoding` (forced to identity below so Range responses stay byte-exact).
const DROP_REQUEST = new Set([
  'host',
  'connection',
  'keep-alive',
  'transfer-encoding',
  'upgrade',
  'te',
  'trailer',
  'origin',
  'referer',
  'accept-encoding',
])
const DROP_RESPONSE = new Set(['connection', 'keep-alive', 'transfer-encoding', 'upgrade'])

function log(method, url, outcome, startedAt) {
  console.log(
    `[backend] ${method} ${url} -> ${outcome} (${Math.round(performance.now() - startedAt)}ms)`,
  )
}

async function proxy(request) {
  const { pathname, search } = new URL(request.url)
  const target = `${BACKEND}${pathname.replace(/^\/api/, '')}${search}`
  const startedAt = performance.now()

  const headers = new Headers()
  request.headers.forEach((value, name) => {
    if (!DROP_REQUEST.has(name)) headers.set(name, value)
  })
  headers.set('accept-encoding', 'identity')

  const session = await auth()
  if (session?.accessToken && !session.error) {
    headers.set('authorization', `Bearer ${session.accessToken}`)
  }
```

**8.2 Forwarder: response shaping, SSE and redirects** — `src/app/api/[...path]/route.js:79-104`. Makes SSE unbuffered and rewrites backend `Location` headers.

```js
  log(request.method, target, `${upstream.status} ${upstream.statusText}`.trim(), startedAt)

  const out = new Headers()
  upstream.headers.forEach((value, name) => {
    if (name !== 'set-cookie' && !DROP_RESPONSE.has(name)) out.append(name, value)
  })
  for (const cookie of upstream.headers.getSetCookie()) out.append('set-cookie', cookie)
  // Undici transparently decodes a compressed body; the original length/encoding no longer apply.
  if (out.has('content-encoding')) {
    out.delete('content-encoding')
    out.delete('content-length')
  }
  // An SSE stream must reach the browser byte-for-byte as it is written. Next's own gzip
  // middleware (on by default under `next start`) and the Container Apps ingress both buffer or
  // re-encode a `text/event-stream` body unless told not to; the stream then stalls, and the
  // ingress eventually cuts it mid-frame, which Chrome/Edge report as `ERR_HTTP2_PROTOCOL_ERROR`.
  // `no-transform` makes the compression middleware skip the response.
  if (out.get('content-type')?.startsWith('text/event-stream')) {
    out.set('cache-control', 'no-cache, no-transform')
    out.set('x-accel-buffering', 'no')
  }
  const location = out.get('location')
  if (location?.startsWith(BACKEND)) out.set('location', `/api${location.slice(BACKEND.length)}`)

  return new Response(upstream.body, { status: upstream.status, headers: out })
}
```

**8.3 Entra refresh-token rotation** — `src/auth/config.js:36-68`. Auth.js does not refresh Entra tokens itself; this keeps long-lived pages working.

```js
async function refreshAccessToken(token) {
  try {
    const response = await fetch(TOKEN_ENDPOINT, {
      method: 'POST',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
      body: new URLSearchParams({
        client_id: CLIENT_ID,
        client_secret: CLIENT_SECRET,
        grant_type: 'refresh_token',
        refresh_token: token.refreshToken,
        scope: SCOPE,
      }),
    })
    const refreshed = await response.json()
    if (!response.ok) throw refreshed

    return {
      ...token,
      accessToken: refreshed.access_token,
      expiresAt: Math.floor(Date.now() / 1000) + refreshed.expires_in,
      // Entra rotates the refresh token on every use; fall back to the old one on the rare
      // response that omits a new one rather than dropping it.
      refreshToken: refreshed.refresh_token ?? token.refreshToken,
      error: undefined,
    }
  } catch (error) {
    console.error('Could not refresh the Entra access token', error)
    // Surfaced through `callbacks.session` as `session.error` -- the proxy then sends the request
    // on with no Authorization header rather than a stale one, and the sign-in gate asks for an
    // interactive sign-in instead of failing every call in a way that looks like a network outage.
    return { ...token, error: 'RefreshAccessTokenError' }
  }
}
```

**8.4 NextAuth callbacks (contains a logging bug)** — `src/auth/config.js:97-123`. Note lines 101-103: brace-less `if` — the full access token is printed when `LOG_LEVEL=debug`, and `logAccessTokenClaims` runs on **every** sign-in regardless of the indentation. Also `session.accessToken` is exposed to the client session.

```js
  callbacks: {
    async jwt({ token, account }) {
      // First sign-in only: `account` carries what Entra just issued.
      if (account) {
        if (process.env.LOG_LEVEL?.toLowerCase() === 'debug')
          console.log(account.access_token);
          logAccessTokenClaims(account.access_token)
        return {
          ...token,
          accessToken: account.access_token,
          refreshToken: account.refresh_token,
          expiresAt: account.expires_at,
        }
      }
      // A minute of slack so a request in flight doesn't race a token about to expire.
      if (Date.now() < (token.expiresAt - 60) * 1000) return token
      if (!token.refreshToken) return { ...token, error: 'RefreshAccessTokenError' }
      return refreshAccessToken(token)
    },
    async session({ session, token }) {
      // Read server-side only, by the proxy (`app/api/[...path]/route.js`) attaching this to
      // every backend call -- see that file for why nothing in the browser needs to.
      session.accessToken = token.accessToken
      session.error = token.error
      return session
    },
  },
```

**8.5 Root layout passes the whole session to the client** — `src/app/layout.jsx:14-25`. Avoids a "Signing you in" flash, but serialises `session.accessToken` into the RSC/HTML payload.

```jsx
export default async function RootLayout({ children }) {
  const session = await auth()
  return (
    <html lang="en">
      <body>
        <div id="root">
          <Providers session={session}>{children}</Providers>
        </div>
      </body>
    </html>
  )
}
```

**8.6 Auth status derivation** — `src/adapters/auth-adapter.js:23-43`. The backend role endpoint, not Entra, decides whether a user may use the app.

```js
function useRoleQuery(authenticated) {
  return useQuery({
    queryKey: authKeys.role(),
    queryFn: getMyRole,
    enabled: authenticated,
    retry: false,
  })
}

function deriveStatus(sessionStatus, session, roleQuery) {
  if (sessionStatus === 'loading') return 'checking'
  if (sessionStatus === 'unauthenticated') return 'signed-out'
  if (session?.error) return 'failed'
  if (roleQuery.isPending) return 'checking'
  if (roleQuery.isError) {
    return roleQuery.error instanceof ApiError && roleQuery.error.status === 403
      ? 'unauthorized'
      : 'failed'
  }
  return 'ready'
}
```

**8.7 Client-side sign-in gate** — `src/features/auth/SignInGate.jsx:22-37`. The only route protection in the app.

```jsx
export function SignInGate({ children }) {
  const router = useRouter()
  const { status, user, signIn } = useAuth()

  useEffect(() => {
    if (status === 'ready') scopeSeenMilestonesToAccount(user?.id ?? user?.email)
  }, [status, user])

  useEffect(() => {
    if (status === 'signed-out' || status === 'unauthorized') router.replace('/login')
  }, [status, router])

  if (status === 'ready') return <>{children}</>

  // Mid-redirect to /login -- nothing to render here for that one tick.
  if (status === 'signed-out' || status === 'unauthorized') return null
```

**8.8 SSE stage listener and terminal handling** — `src/features/progress/use-job-stream.js:100-135`. Guards against closing on replayed stale terminal events; error burst detection.

```js
      if (event.kind === 'status' && event.terminal) {
        // Flush immediately rather than wait for the next frame -- the stream closes right
        // after this, and an unmount before the next rAF would otherwise drop the terminal
        // transition from the visible log.
        flushPending()
        queryClient.invalidateQueries({ queryKey: jobKeys.list() }, { cancelRefetch: false })
        // A reconnect replays history, and history ends in the terminal event of an earlier run
        // (a cancelled or failed job that was then resumed). Closing on that stale event would
        // cut off the live run behind it -- so close only if the job really is finished.
        queryClient
          .fetchQuery({
            queryKey: jobKeys.detail(jobId),
            queryFn: () => fetchJob(jobId),
            staleTime: 0,
          })
          .then((fresh) => {
            if (fresh.status === 'queued' || fresh.status === 'running') return
            source.close()
            setConnection('closed')
          })
          .catch(() => {
            source.close()
            setConnection('closed')
          })
      }
    })

    source.addEventListener('error', () => {
      const now = Date.now()
      errorTimestamps.current = [...errorTimestamps.current, now].filter(
        (t) => now - t < ERROR_BURST_WINDOW_MS,
      )
      setConnection(
        errorTimestamps.current.length >= ERROR_BURST_THRESHOLD ? 'reconnecting' : 'connecting',
      )
    })
```

**8.9 SSE payload parsing (never throws)** — `src/adapters/stage-adapter.js:22-52`. Defines the SSE wire contract the UI relies on (`job_status`, `terminal`, `node`, `stage`, `segment_index`, `segment_title`, `at`).

```js
  if (
    typeof obj.job_status === 'string' &&
    (obj.job_status === 'succeeded' ||
      obj.job_status === 'failed' ||
      obj.job_status === 'cancelled')
  ) {
    // Missing `terminal` defaults to true (assume closed) rather than false (assume open) -- a
    // UI that thinks a finished stream is still live hangs forever; one that thinks a live
    // stream finished just misses a later update, which the next poll corrects.
    return {
      kind: 'status',
      status: obj.job_status,
      terminal: obj.terminal !== false,
      at: resolvedAt,
    }
  }
  if (typeof obj.node === 'string' && (obj.stage === 'start' || obj.stage === 'end')) {
    const { phase, label } = phaseForNode(obj.node)
    return {
      kind: 'transition',
      node: obj.node,
      phase,
      label,
      edge: obj.stage,
      segmentIndex: typeof obj.segment_index === 'number' ? obj.segment_index : undefined,
      segmentTitle: typeof obj.segment_title === 'string' ? obj.segment_title : undefined,
      at: resolvedAt,
    }
  }
  return { kind: 'unknown', raw, at: resolvedAt }
}
```

**8.10 Polling policy** — `src/features/jobs/poll-policy.js:33-65`. The fallback when SSE fails; determines when a finished job becomes visible.

```js
// 404: the job was deleted. 401/403: the session lapsed. None of these fix themselves by waiting.
const PERMANENT = new Set([401, 403, 404])

function isPermanentError(query) {
  return query.state.status === 'error' && PERMANENT.has(query.state.error?.status)
}

export function isSettled(status) {
  return SETTLED.has(status)
}

export function isActive(job) {
  return job.status === 'queued' || job.status === 'running'
}

function isQuiet(job, now) {
  const touched = Date.parse(job.updatedAt ?? job.createdAt)
  return !Number.isNaN(touched) && now - touched >= QUIET_AFTER_MS
}

/** `refetchInterval` for one job's detail. */
export function jobPollInterval(query) {
  if (isPermanentError(query)) return false
  return isSettled(query.state.data?.status) ? false : POLL_MS
}

/** `refetchInterval` for the job list: only while some job is still queued or running. */
export function jobListPollInterval(query, now = Date.now()) {
  if (isPermanentError(query)) return false
  const active = (query.state.data ?? []).filter(isActive)
  if (active.length === 0) return false
  return active.every((job) => isQuiet(job, now)) ? SLOW_POLL_MS : LIST_POLL_MS
}
```

**8.11 Job submission mapping** — `src/adapters/job-adapter.js:90-106`. The exact `POST /jobs` body the UI sends.

```js
export async function createJob(input) {
  return toJobView(
    await submitJob({
      topic: input.topic,
      // Left out when blank: the backend then has the render agent write one.
      ...(input.title && { title: input.title }),
      target_duration_ms: input.targetDurationMs,
      include_summary: true,
      project_id: input.projectId,
      // Always sent: an omitted list means "no uploads", never "everything in the project".
      source_asset_ids: input.sourceAssetIds ?? [],
      ...(input.language !== undefined && { language: input.language }),
      ...(input.voice !== undefined && { voice: input.voice }),
      ...(input.backgroundMusic !== undefined && { background_music: input.backgroundMusic }),
    }),
  )
}
```

**8.12 Uniform error unwrapping** — `src/api/endpoints.js:9-21`. Every typed call funnels through this.

```js
async function unwrap(action, call) {
  const { data, response } = await call
  if (!response.ok) {
    let body
    try {
      body = await response.clone().json()
    } catch {
      body = null
    }
    throw new ApiError(action, response.status, body)
  }
  return data
}
```

**8.13 Expired SAS video recovery** — `src/features/player/VideoPlayer.jsx:116-138`. Video bytes are served by a redirect to signed blob storage; this handles token expiry mid-playback.

```jsx
  /** A `<video>` left paused past the SAS token's TTL (`STREAMED_SAS_TTL_S` in the API repo)
   * resumes by issuing a Range request straight at the already-resolved, now-expired blob URL --
   * the browser caches that redirect target for the session instead of re-hitting
   * `artifactUrls.video` for a fresh one. Browsers report that failure as a generic network/decode
   * error, not a 403, so this can't distinguish an expired token from a real outage; it just
   * forces a new `src` (and so a fresh redirect) and resumes where playback left off. */
  function onVideoError() {
    const video = videoRef.current
    const code = video?.error?.code
    if (code !== MediaError.MEDIA_ERR_NETWORK && code !== MediaError.MEDIA_ERR_SRC_NOT_SUPPORTED) {
      return
    }
    if (reloadAttemptsRef.current >= MAX_RELOAD_ATTEMPTS) {
      push(
        'The video link expired and could not reconnect. Refresh the page to keep watching.',
        'bad',
      )
      return
    }
    reloadAttemptsRef.current += 1
    resumeRef.current = { time: video.currentTime, playing: !video.paused }
    setReloadToken((n) => n + 1)
  }
```

**8.14 Architectural lint seam** — `eslint.config.js:18-37`.

```js
  {
    // The architectural seam (see src/domain/job.js's own comment block): everything outside
    // src/api/ and src/adapters/ talks to the API client only through domain/ types. This is
    // what makes that a lint-checked rule instead of a convention nobody remembers.
    files: ['src/features/**', 'src/components/**', 'src/routes/**'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          patterns: [
            {
              group: ['**/api/*', '**/api', 'openapi-fetch'],
              message:
                'features/, components/, and routes/ may not import src/api/ or openapi-fetch directly -- go through src/domain/ (mapped view models) or src/adapters/ (the mappers themselves). This keeps API contract churn out of the UI layer.',
            },
          ],
        },
      ],
    },
  },
```

**8.15 Container image** — `Dockerfile:1-23`.

```dockerfile
FROM node:24-alpine AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .

# No build-time auth values (T38A): AUTH_SECRET/AZURE_AD_* are all server-only runtime env vars,
# set on the Container App itself, never baked into the image.
RUN npm run build

# Production: Run Next.js production server
FROM node:24-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY --from=build /app/.next ./.next
COPY --from=build /app/public ./public
USER node
EXPOSE 3000
CMD ["npm", "start"]
```

### 8.9. Tests

32 test files (Vitest syntax, `describe/it/expect/vi`):
- Adapters: `job-adapter`, `project-adapter`, `scene-adapter`, `stage-adapter`, `usage-adapter` (`*.test.js`).
- Domain: `assessment`, `job-status`, `learning`, `nav-active`, `project`, `short-title`, `stage`, `usage`.
- Features (logic): `milestone-rules`, `asset-tree`, `poll-policy`, `submit-error`, `use-progress-model`, `use-smooth-progress`, `wave-shape`, `storyboard-error`, `attached-assets`.
- Components (React Testing Library, `.test.jsx`): `AssetListItem`, `LearningSourceUpload`, `LearningTopicComposer`, `QuizSummary`, `use-learning`, `WaveScope`, `SegmentImageStrip`, `PromptComposer`, `UsageCostPanel`.
- Forwarder integration test `src/app/api/[...path]/route.test.js` (`@vitest-environment node`): spins up a real local HTTP server and asserts path/query/Range forwarding, `origin` stripping, `set-cookie` passthrough, request body streaming, SSE not buffered (< 350 ms first chunk), SSE headers, 502 on unreachable backend, and log format.

**Test gaps / problems:**
- **The suite cannot run as checked in:** no `test` script, no `vitest` / `@testing-library/*` / DOM environment in `package.json` or lockfile, and no `vitest.config.*` to resolve the `@/` alias or load `src/test/setup.js`. CI's `npm test` step (`azure-pipelines.yml:45`) will fail with "Missing script: test".
- `route.test.js` imports `./route`, which imports `@/auth/config` (real NextAuth). `auth()` is not mocked; outside a Next request context it may throw or return null — the test's `Authorization: Bearer t` assertion only passes because a **client-supplied** Authorization header is forwarded unchanged when there is no session (`route.test.js:54, :64`), i.e. the test codifies the header-passthrough behaviour flagged in section 10.
- No tests for `src/auth/config.js` (refresh logic, expiry slack, error propagation), `useAuth`/`SignInGate`/`/login` state machine, `use-job-stream` (SSE reconnect / terminal close), `VideoPlayer`, admin/billing gating, or any end-to-end (Playwright/Cypress) flow.
- No lint/type check for API path strings against `openapi.json` (no generated types, JS only).

### 8.10. Gaps, bugs, risks and inconsistencies

#### Security

| # | Severity | Finding | Location |
|---|---|---|---|
| S1 | High | **Access token is exposed to the browser**, contradicting README ("The access token never reaches the browser", `README.md:57-58`) and code comments. `callbacks.session` puts `accessToken` on the session object; Auth.js returns that object from `GET /api/auth/session` (used by `useSession()`), and `layout.jsx` serialises it into the HTML/RSC payload via `SessionProvider`. Any XSS or browser extension can read a bearer token for the API. Fix: keep the token only in the JWT (read it in the forwarder with `getToken()`/`auth()` server-side) and strip it in `session()`. | `src/auth/config.js:116-121`, `src/app/layout.jsx:15-20`, `src/app/providers.jsx:13` |
| S2 | High | **Access token logged in plaintext** when `LOG_LEVEL=debug` (`console.log(account.access_token)`), and the local `.env` defines `LOG_LEVEL`. Also a brace-less `if` with misleading indentation: `logAccessTokenClaims` runs on every sign-in in every environment (logs claim names and `aud/iss/tid/scp/roles` via `console.debug`), and it would throw on a non-JWT token, breaking sign-in. A stray `;` shows it bypassed Prettier/lint review. | `src/auth/config.js:101-103`, `:72-79` |
| S3 | High | **No server-side route protection**: no `middleware.js`/`proxy.js`. The forwarder forwards unauthenticated requests to the backend; Admin/Billing gating is purely client-side (`isSuperadmin`). Security depends entirely on the backend enforcing auth and role on every route. | `src/app/api/[...path]/route.js:55-58`, `src/routes/AdminPage.jsx:17`, `src/routes/BillingPage.jsx:24` |
| S4 | Medium | **Client-supplied `Authorization` header passes through** when there is no session or `session.error` is set (only overwritten when a valid session exists). A caller can present arbitrary bearer tokens to the backend via the app origin. Should always `headers.delete('authorization')` first. | `route.js:49-58`; codified in `route.test.js:54,64` |
| S5 | Medium | **Browser cookies are forwarded to the backend**, including the Auth.js session cookie (an encrypted JWE that contains the access *and refresh* token). Any backend request logging/tracing that captures headers would store it. `x-forwarded-*`, `x-real-ip`, etc. from the client also pass through unvalidated. Prefer an allow-list of request headers (`content-type`, `range`, `accept`, `if-*`, `last-event-id`). | `route.js:24-35, :50-52` |
| S6 | Medium | **Backend `Set-Cookie` and CORS headers pass to the browser on the app origin**: the backend can set/overwrite cookies (including `authjs.*`) for the UI domain. Also `access-control-*` headers from the backend are meaningless/misleading on a same-origin proxy. | `route.js:82-85` |
| S7 | Low | **SSRF / path traversal:** host is fixed to `BACKEND` and the path always begins with `/`, so the forwarder cannot be pointed at another host. WHATWG URL parsing normalises `..` and `%2e%2e`, but `%2f`-encoded slashes are passed through un-decoded; the forwarder exposes the **entire backend surface** (every path, every method incl. `OPTIONS`) with the user's token, not just the routes the UI uses. Consider an allow-list of path prefixes. No request body size limit or timeout on the upstream fetch (SSE needs none, but JSON calls could hang indefinitely). | `route.js:45-46, :62-70` |
| S8 | Medium | `trustHost: true` with `AUTH_URL` not set by the pipeline: Auth.js builds callback URLs from the incoming `Host`/`X-Forwarded-Host`. README says `AUTH_URL` is "set per environment" but `azure-pipelines.yml:79-85, :116-122` never sets it. | `src/auth/config.js:96`, `azure-pipelines.yml` |
| S9 | Low | No env validation: if `AZURE_AD_TENANT_ID` or `AZURE_AD_API_SCOPE` are unset, the issuer becomes `.../undefined/v2.0` and the scope `api://<id>/undefined` silently. With tenant `common` (allowed by README) Auth.js issuer validation typically fails because tokens carry the real tenant issuer. | `src/auth/config.js:20-30, :86` |
| S10 | Low | Missing security headers: no `Content-Security-Policy`, no `Strict-Transport-Security`, no `Permissions-Policy` (only `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`). | `next.config.mjs:10-21` |
| S11 | Low | Refresh-token race: rotation happens inside `auth()` on whatever request first notices expiry. Concurrent requests (SSE + 15 s poll + video Range + thumbnails) can refresh simultaneously with the same rotating refresh token; and `auth()` called from a Route Handler/Server Component may not be able to persist the updated cookie, so the refresh may repeat on every request. Needs verification against next-auth 5 beta behaviour. | `src/auth/config.js:111-114`, `route.js:55` |
| S12 | Low | The milestones localStorage key includes the user's email (`videogen-milestones:<email>`) when `user.id` is absent (Auth.js does not put `id` on the session user by default). PII in localStorage keys. | `src/features/auth/SignInGate.jsx:27`, `src/features/achievements/seen-store.js:37-41` |
| S13 | Low | Video/subtitle elements use `crossOrigin="use-credentials"`; after the forwarder passes a 302 to a blob SAS URL, the storage account's CORS must return the exact origin with credentials allowed, otherwise playback/subtitles fail (README mentions storage CORS issues). Comment still refers to cross-origin API calls and `WEB_ORIGINS`, which no longer apply. | `src/features/player/VideoPlayer.jsx:189-199` |

Positive: no `dangerouslySetInnerHTML`/`innerHTML`; LLM trainer output is rendered by a tiny Markdown-to-React-elements renderer (`src/components/ChatMarkdown.jsx:1-5`), so it cannot inject HTML. Client secret is only used server-side; nothing is `NEXT_PUBLIC_*`. `.dockerignore` excludes `.env*` and `*.pem`. Pipeline uses `secretref:` for secrets.

#### Build, deploy and tooling

| # | Finding | Location |
|---|---|---|
| B1 | **Port mismatch:** README says the image runs `next start` on **8080**; Dockerfile `EXPOSE 3000` and `npm start` = `next start` (default 3000, no `-p`, no `PORT` env). Container App ingress target port must be 3000 or probes fail. | `README.md:64`, `Dockerfile:22-23`, `package.json:9` |
| B2 | `/healthz` **does exist** (`GET` returns `ok`), so the README claim is correct on that point; but there is no Dockerfile `HEALTHCHECK` and probes are configured in the infra repo (not visible). | `src/app/healthz/route.js:1-3` |
| B3 | **`npm test` and `npm run api:fetch` do not exist** in `package.json` but are documented (`CLAUDE.md:8-9`, `README.md:34,39`) and `npm test` is a CI step — CI will fail at the Test step, so DeployDev/DeployProd never run from this pipeline as written. | `package.json:6-12`, `azure-pipelines.yml:45-46` |
| B4 | **Test dependencies missing** (`vitest`, `@testing-library/react`, `@testing-library/jest-dom`, `jsdom`) and no `vitest.config.*` (needed for `@/` alias and `setupFiles`). | `package.json`, `src/test/setup.js:1` |
| B5 | **`package-lock.json` is git-ignored** (`.gitignore:41`) yet `Dockerfile:4,17` copy it and run `npm ci`, and CI runs `npm ci`. If it is not committed, `az acr build` and CI fail; if it is, the ignore rule is misleading. Also builds are non-reproducible with caret ranges + beta `next-auth`. | `.gitignore:41`, `Dockerfile:4-5,17-18` |
| B6 | `output: 'standalone'` is configured but unused: the image copies all of `.next` and reinstalls production `node_modules` instead of copying `.next/standalone` + `.next/static` and running `node server.js`. Larger image, slower cold start. `npm` as PID 1 also handles `SIGTERM` poorly. | `next.config.mjs:3`, `Dockerfile:14-23` |
| B7 | **No `.env.example`** although README tells developers to copy it. | `README.md:31`, `.gitignore:27` |
| B8 | Pipeline triggers only on `main` (CI and deploy), and the "promotion to prod" stage rebuilds the image with `az acr build` instead of promoting the exact Dev image digest (comment says "same image build"). | `azure-pipelines.yml:26-29, :88-122` |
| B9 | `next-auth` is a **beta** (`5.0.0-beta.32`); `experimental.agentUpgrade` is an experimental Next flag. | `package.json:28`, `next.config.mjs:4-6` |
| B10 | Running locally requires Entra (client ID/secret/tenant) and a reachable API: there is no dev/offline auth bypass ("sign-in is always on", `README.md:59-60`). A laptop without corporate Entra access cannot get past `/login` without code changes or a separate app registration in a personal tenant plus a locally running API configured to accept it. | `src/auth/config.js`, `src/features/auth/SignInGate.jsx` |

#### Documentation inconsistencies

| # | Finding | Location |
|---|---|---|
| D1 | README says the `agent` repo is "_Not built yet_"; per the project owner the agent exists and renders videos. | `README.md:11` |
| D2 | README "Design context" points to `PRODUCT.md`, `DESIGN.md`, `.impeccable/`, `.claude/skills/impeccable` — all git-ignored and absent from the repo. | `README.md:70-73`, `.gitignore:32-36` |
| D3 | `CLAUDE.md:13` calls `src/api/` a "generated client"; nothing is generated from `openapi.json` (hand-written `endpoints.js`, untyped `openapi-fetch`). | `CLAUDE.md:13`, `src/api/client.js:11` |
| D4 | Stale comments in `endpoints.js`: "`openapi.json` has no `/users/me/role`" and "`/admin/*` routes ... also absent from `openapi.json`" — both are present in the spec. Comment at `:372-373` refers to "the bearer middleware in `client.js`", which no longer exists. | `src/api/endpoints.js:272-278, :372-373` |
| D5 | README says the access token "never reaches the browser" — false (S1). | `README.md:57-58` |
| D6 | README Environment table omits `LOG_LEVEL`; mentions storage CORS port 5173 legacy. | `README.md:42-52, :37-39` |

#### Code-level bugs and smells

| # | Finding | Location |
|---|---|---|
| C1 | Brace-less `if` + stray semicolon (see S2). | `src/auth/config.js:101-103` |
| C2 | `BillingPage` calls `useAdminUsageQuery(range)` **before** the `isSuperadmin` check, so every non-superadmin who visits `/billing` triggers `GET /admin/usage` (expected 403). The query should be `enabled: isSuperadmin`. | `src/routes/BillingPage.jsx:18-30`, `src/features/admin/use-admin.js:20-27` |
| C3 | `/library` route is not linked from the sidebar or anywhere else (orphan). | `src/components/Sidebar.jsx:13-17`, `src/routes/LibraryPage.jsx` |
| C4 | Dead code: `generateAllProjectVideos` and `getAssetImages` are exported but never used; backend `GET /auth/me`, `POST/DELETE /auth/session`, `GET /assets/{id}/analysis` unused. | `src/api/endpoints.js:344-345, :607-613` |
| C5 | Module-level singleton `QueryClient` is also instantiated on the server during SSR of client components; TanStack recommends a per-request client on the server to avoid cross-request cache sharing. Low impact today because queries do not run during SSR. | `src/query-client.js:3-12`, `src/app/providers.jsx:4,15` |
| C6 | UTF-8 BOM at the start of 12 source files (before `'use client'` in several route files), e.g. `src/routes/DashboardPage.jsx:1`, `LibraryPage.jsx`, `LearningPage.jsx`, `LearningLessonPage.jsx`, `NewProjectPage.jsx`, `NewProjectItemPage.jsx`, `ProjectsPage.jsx`, `src/features/auth/SignInGate.jsx`, `src/features/jobs/JobHeader.jsx`, `src/features/projects/ProjectOverview.jsx`, `src/components/HeroBanner.jsx`, `src/index.css`, plus `.dockerignore`. Usually tolerated by SWC, but fragile for the `'use client'` directive and noisy in diffs. | listed files |
| C7 | No React error boundaries (`app/error.jsx`, `global-error.jsx`); a render exception blanks the page. | `src/app/` |
| C8 | `Toaster` has no `aria-live` / `role="status"`, so error toasts are invisible to screen readers. | `src/components/Toaster.jsx:35-45` |
| C9 | `useJobStream` disables `react-hooks/exhaustive-deps` deliberately (excludes `job`); correctness relies on the comment's reasoning. | `src/features/progress/use-job-stream.js:144-148` |
| C10 | Forwarder returns non-standard status `499` to the client on abort (harmless; nobody reads it). | `src/app/api/[...path]/route.js:72-75` |
| C11 | Theme is persisted in localStorage and applied in `useLayoutEffect`; the server always renders light, so dark-mode users can get a hydration mismatch on theme-dependent markup (e.g. `ThemeToggle` icon). | `src/components/theme-store.js:11-32` |
| C12 | Hard-coded marketing claims on `/login` ("Export-ready video in minutes") and copy "Login with AD credentials" — product copy, not a defect, but worth a brand review. | `src/app/login/page.jsx:114-130, :272-308` |

#### Questions for the reviewer to confirm against the backend

1. Does the API enforce auth + role on **every** route, including media, SSE, SCORM, export and `/admin/*`, given the UI forwards unauthenticated calls?
2. Does the API ignore/strip cookies and log headers? (S5)
3. Is the API scope exposed on the same app registration as the UI (`api://<REDACTED client id>/<scope>`)? (`src/auth/config.js:28`)
4. Is `AUTH_URL` set on the Container App by the infra repo? (S8)
5. Is `package-lock.json` actually committed? (B5)

---

## 9. Configuration and environment variables (names only)

All values are supplied at runtime: from the Container App or Job environment, from `secretref:` secrets, or from Key Vault. In local development a gitignored `.env` file supplies them. **None of the three repos commits a `.env.example`, although every README tells you to copy one.**

| Variable | api | agent | ui | Notes |
|---|:-:|:-:|:-:|---|
| `AZURE_SQL_CONNECTION_STRING` | ✓ | ✓ | | ODBC string. `ActiveDirectoryMsi` when deployed. Startup fails if it is unset |
| `AZURE_STORAGE_ACCOUNT_NAME` | ✓ | ✓ | | Blob, through `DefaultAzureCredential` |
| `AZURE_STORAGE_VIDEOS_CONTAINER` | ✓ | | | The api spells it correctly |
| `AZURE_STORAGE_VIDOES_CONTAINER` | | ✓ | | **Typo in the agent**, matched by infra |
| `AZURE_STORAGE_MASTER_CONTAINER` | ✓ | ✓ | | Shared read-only library assets |
| `AZURE_SERVICE_BUS_NAMESPACE`, `AZURE_SERVICE_BUS_QUEUE` | ✓ | ✓ | | Render queue, no connection string |
| `AZURE_VAULT_URL`, `SECRET_NAME` | ✓ | ✓ | | Key Vault secret that holds the gateway bearer key |
| `TENANT_ID`, `CLIENT_ID`, `CLIENT_SECRET` | ✓ | ✓ | | Service principal used for the one Key Vault read. `KEY_VAULT_AUTH=managed_identity` exists but is not the default |
| `GATEWAY_URL`, `MODEL` | ✓ | ✓ | | Internal AI gateway and chat model |
| `IMAGE_MODEL`, `IMAGE_FALLBACK_MODEL`, `TEXT_EMBEDDING_MODEL` | ✓ | | | |
| `ENABLE_GUARDRAILS`, `GUARDRAIL_MODEL`, `GUARDRAIL_TIMEOUT_S` | ✓ | | | Upload content guardrail, which fails closed |
| `AZURE_SPEECH_ENDPOINT`, `AZURE_SPEECH_KEY`, `AZURE_SPEECH_REGION`, `AZURE_SPEECH_USE_KEY`, `DEFAULT_AZURE_SPEECH_VOICE` | ✓ | | | TTS |
| `AZURE_AD_TENANT_ID`, `AZURE_AD_CLIENT_ID`, `AZURE_AD_API_SCOPE` | ✓ | | ✓ | Entra. The api also has optional `AZURE_AD_ALLOWED_TENANTS` and `AZURE_AD_REQUIRED_APP_ROLE` (**not set**) |
| `AZURE_AD_CLIENT_SECRET`, `AUTH_SECRET`, `AUTH_URL` | | | ✓ | NextAuth. **The pipeline doesn't set `AUTH_URL`** |
| `API_BASE_URL` | | | ✓ | Where the proxy forwards to |
| `WEB_ORIGINS` | ✓ | | | CORS |
| `FPS`, `FRAME_BUDGET`, `RENDER_WORKERS`, `RENDER_QUALITY`, `RENDER_MAX_CONCURRENCY` | ✓ | ✓ | | Rendering. In the agent, `FRAME_BUDGET` is required but never used |
| `RENDER_WIDTH`, `RENDER_HEIGHT`, `CAMERA_PLANNING_ENABLED` | ✓ | | | **Nothing reads these** |
| `RENDER_BROWSER_SANDBOX`, `RENDER_DEADLINE_S`, `HYPERFRAMES_BROWSER_PATH`, `WORKER_MODE`, `APP_MODE` | | ✓ | | Agent runtime. The sandbox has been on by default since VG-08 |
| `MIN_VIDEO_DURATION_S`, `MAX_VIDEO_DURATION_S`, `STALE_RUNNING_MINUTES` | ✓ | | | Read from the environment inside `core/` and `api/`, which breaks the "config only at the edge" rule |
| `GENERATE_ILLUSTRATIONS` | ✓ | ✓ | | **Must match** on both services |
| `MAX_RETRIES` | ✓ | ✓ | | One shared retry budget. Must be less than the queue's `MaxDeliveryCount` |
| `LLM_MAX_CONCURRENCY` | | ✓ | | `.env` sets `AZURE_OPENAI_MAX_CONCURRENCY` instead, which **nothing reads** |
| `ENABLE_EMAIL_NOTIFICATIONS`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_FROM` | ✓ | ✓ | | Email |
| `SMTP_PAaSSWORD` | ✓ | ✓ | | **The code reads this misspelled name.** The agent's `.env` and the hand-off doc use `SMTP_PASSWORD_SECRET_NAME` instead |
| `AZURE_SDK_HTTP_LOGGING`, `LOG_LEVEL`, `USAGE_LOG_PATH` | ✓ | ✓ | ✓ | Logging. In the UI and the api gateway adapter, `LOG_LEVEL=debug` **logs credentials** |

---

## 10. Security and identity (summary)

**Design intent:**

- Sign-in is always on. Entra ID uses a confidential Web client.
- The UI acts as a BFF: the browser only talks to the UI origin, and the UI server attaches the bearer token.
- The api verifies every token itself: JWKS cache, RS256 pinned, issuer, audience, tenant, scope and `oid` are all checked, and any failure returns a flat 401.
- Authorization has two layers:
  - a token-level scope;
  - app-level provisioning and roles in `dbo.users` (`user` or `superadmin`).
- Every resource is owner-scoped by `oid`, and "not yours" returns 404.
- Managed identity is used for Blob, Service Bus and SQL.
- The gateway key lives in Key Vault.
- The render processes run as a non-root user. Chrome's sandbox is on, the capture browser is offline, and secrets are stripped from the child process environment (VG-08).
- LLM-authored content never becomes HTML directly. It fills a strict schema, which Jinja templates then render.

**Where the implementation falls short** (details and line numbers are in §6.12, §7.8 and §8.10):

1. **The UI exposes the API access token to the browser.** `session()` copies it onto the session object, so `/api/auth/session` returns it and `SessionProvider` serialises it.
2. **Tokens and keys are logged** when `LOG_LEVEL=debug`: the access token in the UI, and the gateway bearer key inside a curl dump in the api. A brace-less `if` also logs token claims on every sign-in.
3. **The login gate isn't enforced server-side.** `dbo.users` provisioning and `is_active` are checked only on `/users/me/role` and `/admin/*`. Any valid tenant token with the scope can create jobs and spend LLM, TTS and image budget.
4. **The UI proxy has these weaknesses:**
   - It passes a client-supplied `Authorization` header through when there is no session.
   - It forwards every cookie, including the encrypted session cookie that holds the refresh token.
   - It passes the backend's `Set-Cookie` back to the browser.
   - It exposes every backend path.
   - The UI has no middleware, so page protection happens only in the browser.
5. Uploads have no size limit. `POST /voices/preview` triggers billed TTS but accepts the cookie principal.
6. There's a prompt-injection surface: uploaded document text and OCR output are interpolated into prompts. The guardrail is off by default.
7. `pypdf` is pinned to a version with 14 CVEs, which the pipeline suppresses. Process isolation mitigates them.
8. `sql/add_user.sql` commits a real person's name and email as default values.
9. Tier-2 HyperFrames Chrome runs LLM-influenced scene JavaScript **with network access**.
10. A service-principal client secret is used for Key Vault where managed identity could be.
11. The UI sets `trustHost: true` and the pipeline doesn't set `AUTH_URL`, so callback URLs come from the request host.
12. The UI sends no CSP or HSTS header.

---

## 11. Build, deploy and CI/CD

| Repo | Image | Pipeline (Azure DevOps `azure-pipelines.yml`) |
|---|---|---|
| api | `python:3.11-slim-bookworm`, then msodbcsql18 with ODBC pooling, pip install, then `playwright install --with-deps chromium`; runs as non-root `app`; `uvicorn api.main:app --port 8080` | CI runs `pip install`, `ruff check`, `ruff format --check`, the boundary greps, the 200-line check, a pytest subset and an `openapi.json` dump. Then DeployDev → DeployProd with an approval gate, each doing `az acr build` and `az containerapp update` |
| agent | `python:3.11-slim-bookworm` + ffmpeg + Node 24 (NodeSource) + `google-chrome-stable` + msodbcsql18 + `npm ci` (HyperFrames, `ONNXRUNTIME_NODE_INSTALL_CUDA=skip`) + pip + `playwright install-deps`; runs as non-root `render`; `python worker.py` | The same shape. The Job's queue trigger, `maxExecutions`, CPU/RAM and `replicaTimeout` are set in infra |
| ui | Multi-stage `node:24-alpine`: `npm ci`, `next build`, then a runtime stage with `npm ci --omit=dev`; `USER node`; `EXPOSE 3000`; `npm start` | `npm ci`, `npm run lint`, `npm test`, `npm run build`, then deploy |

Deployment details:

- Secrets go to the Container App as `--secrets` plus `secretref:`, and never as Docker build args.
- The service connection is expected to use workload identity federation.
- Every environment-specific value lives in a variable group per repo per environment.

**Known CI/CD problems:**

- **Not all CI gates can pass as configured:**
  - api: 32 ruff errors, 40 files that need reformatting, and 19 non-test modules over 200 lines.
  - agent: ruff isn't installed in CI, and 12 files are over 200 lines.
  - ui: `npm test` doesn't exist, and vitest isn't installed.
  - So either CI isn't running these steps or it is failing.
- **Only 3 of 110 api test files and 3 of 49 agent test files** run in CI.
- **Triggers are on `main` only**, but the team integrates on `sprint1` → `dev` → `release` branches (§12). Either another pipeline is in use, or these files are out of date.
- **Prod rebuilds the image** instead of promoting the exact dev image digest (ui).
- **Builds aren't reproducible:**
  - Python dependencies are `>=` floors with no lock file.
  - `langgraph>=0.2.60` is far below the APIs the code uses.
  - `google-chrome-stable` and NodeSource float.
  - The ui's `package-lock.json` is **gitignored**, yet `npm ci` needs it.
- There's no container smoke test (start the image, launch Chrome with the sandbox, run `hyperframes doctor`) and no image vulnerability scan.
- In the agent Dockerfile, line 55 has trailing whitespace after a line-continuation backslash.

---

## 12. Development workflow and conventions

- **Repos:** there are three separate Azure DevOps Git repositories. The branch flow is: feature branch → PR into `sprint1` → PR "Sprint1" into `dev` → PR "Dev" into `release`. No branch policies are configured, and developers complete their own PRs into `sprint1`.
- **Task tracking:** security remediation items are tracked as `VG-xx` tickets (for example VG-01 diagram script injection, VG-02 Pillow, VG-08 render-process isolation). Earlier work uses `T`-numbered tasks and `D`-numbered decision-log entries, which code comments cite.
- **Documentation per repo:**
  - `README.md` and `CLAUDE.md` hold the rules and commands that don't change.
  - `decisionlog.md` holds ADR-style entries and is appended to, never rewritten.
  - `docs/` holds the contracts.
  - **Gap:** in the api repo, `CLAUDE.md`, `decisionlog.md`, `docs/`, `tasks.md` and `handoff.md` are gitignored or missing. In the agent repo `docs/` is gitignored. More than 20 docstrings point to files that don't exist.
- **AI-assisted development:** the repos are designed to be worked on with an AI coding assistant. That's why there are `CLAUDE.md` files, versioned prompt packs, and a pre-write hook that enforces the `core/` boundary in the original monorepo.
- **Code sharing:** shared models and interfaces are **copied** between api and agent. For example, `VideoJob` is `extra="forbid"` in both, so adding a field needs a coordinated deploy.
- **Running locally:** nothing runs without the corporate Azure tenant (SQL, Blob, Service Bus, Key Vault, AI gateway, Entra). There is no offline or dev mode. The api's local runs share the **dev** queue and storage. Behind a TLS-inspecting proxy, HyperFrames needs `HYPERFRAMES_BROWSER_PATH`.

---

## 13. Testing (summary)

| Repo | Test files | Runner | Status |
|---|---|---|---|
| api | 110 files, about 1,926 tests | pytest (hermetic conftest; fakes implement the interfaces) | All pass locally (about 33 browser tests skipped with `SKIP_BROWSER_TESTS=1`). CI runs only 3 files |
| agent | 49 files, about 285 tests | pytest, using `asyncio.run` per test | CI runs 3 files. No real-Chrome, image or Service Bus tests |
| ui | 32 files | Vitest syntax | **Can't run:** no `test` script, vitest isn't installed, no config |

**Untested in any repo:**

- token verifier, admin/role gate, tier resolver, SQL checkpointer, Service Bus queue and config wiring (api);
- `worker.py`, lock renewal, real Chrome with the sandbox, the HyperFrames subprocess, `finalize` with bumpers and music, and capture timeouts (agent);
- the auth refresh logic, SSE reconnect, admin gating, and any end-to-end browser flow (ui).

No `pytest-timeout` is configured, so a test that hangs would hang CI.

---

## 14. Consolidated gaps and risks (ranked)

Severity reflects our own assessment. Please challenge it.

| # | Sev. | Area | Finding | Status | Where |
|---|---|---|---|---|---|
| 1 | Critical | Reliability | **Dev renders stuck "Queued" since VG-08.** One REVEAL/STATIC segment never finishes, nothing is written and the record is never settled. The leading hypothesis: Chrome's sandbox can't start as the non-root user in Container Apps. The error is retryable, so the job goes back to QUEUED with no error, the message is abandoned, and `MaxDeliveryCount=1` dead-letters it | Hypothesis | §7.8.1 |
| 2 | High | Reliability | The queue's `MaxDeliveryCount` (1 in dev) is ≤ `MAX_RETRIES`, so every abandon becomes a permanent loss and a dead-letter doesn't mean failure. Lock renewal failures aren't logged (there's no `on_lock_renew_failure`), and lock-lost errors are swallowed | Confirmed in code, plus dev observation | §7.3, §7.8 |
| 3 | High | Security | The UI exposes the API access token to the browser through the session | Confirmed | §8.10 S1 |
| 4 | High | Security | Access token and gateway key are logged at debug level, and a brace-less `if` logs claims on every sign-in | Confirmed | §8.10 S2, §6.12 |
| 5 | High | Security | The `dbo.users` login gate isn't enforced on most API routes | Confirmed | §6.12.1 |
| 6 | High | Security | The UI proxy passes client `Authorization` through, forwards all cookies and passes back `Set-Cookie`, and there's no server-side route protection | Confirmed | §8.10 S3–S6 |
| 7 | High | Reliability | An approved job gets stuck in QUEUED if the Service Bus send fails, and resume won't accept it. A double approve can enqueue twice | Confirmed in code | §6.12.2 |
| 8 | High | Reliability | Several awaits have no timeout (`page.evaluate`, `new_page`, ffprobe, Key Vault). Retries happen *inside* the render semaphore, so one hang stalls every segment | Confirmed in code | §7.8.3 |
| 9 | High | CI/CD | No gate can pass as configured, about 3% of tests run in CI, the UI tests can't run at all, and the UI lockfile is gitignored | Confirmed | §11 |
| 10 | Medium | Reliability | Retries multiply across 3–4 layers (up to MAX_RETRIES³ attempts, each billed) | Confirmed in code | §6.12.2, §7.8.3 |
| 11 | Medium | Reliability | The api's failure handler saves a stale job snapshot and publishes "failed" even when it will retry. A requeue stores no error | Confirmed in code | §6.12.2, §7.8.1 |
| 12 | Medium | Scalability | The api is pinned to **one replica** (in-process pipeline tasks, events, locks, staleness detection). A restart kills every in-flight pipeline | By design, undocumented risk | §4.3, §6.12.2 |
| 13 | Medium | Config | `SMTP_PAaSSWORD` doesn't match `SMTP_PASSWORD_SECRET_NAME` in the agent. With email on, every execution fails at startup before claiming a message. Other mismatches: `VIDOES` typo, `FRAME_BUDGET` unused, `AZURE_OPENAI_MAX_CONCURRENCY` vs `LLM_MAX_CONCURRENCY` | Confirmed | §7.8.3, §9 |
| 14 | Medium | Resources | Event history, scratch dirs, LangGraph checkpoints and segment blobs are never cleaned up. Uploads have no size limit | Confirmed in code | §6.12 |
| 15 | Medium | Mux | ffmpeg has a flat 300 s timeout, including the whole-video concat. Concat assumes every input has audio, so a silent bumper breaks finalize | Confirmed in code | §7.8.3 |
| 16 | Medium | Security | Tier-2 HyperFrames Chrome has network egress. There's a prompt-injection surface from uploads. `pypdf` has suppressed CVEs | Confirmed | §6.12.1, §7.8.3 |
| 17 | Medium | Data | Metadata is JSON documents in one SQL table plus hand-maintained index documents, with listing done in Python. `schema.sql` is destructive, there are no migrations, and the auto-created table drifts from `schema.sql` | Confirmed | §6.12.3 |
| 18 | Low | Docs | Stale READMEs (`RUNTIME_ENV=local`, agent "not built yet", port 8080). No `.env.example`. Contract docs aren't committed. More than 20 docstrings reference missing files | Confirmed | §6, §7, §8 |
| 19 | Low | Hygiene | Dead adapters and settings, BOM-prefixed files, a duplicate requirement, a stray empty file at the agent root, trailing whitespace in the agent Dockerfile | Confirmed | §6.12.3, §7.8 |
| 20 | Low | UI | No error boundaries, toasts aren't announced to screen readers, `/billing` queries before checking the role, an orphan `/library` route, and a possible theme hydration mismatch | Confirmed | §8.10 |

---

## 15. Questions for the reviewer

1. **Stuck renders:** given §7.3, §7.6 and §7.8.1, is H1 (Chrome's sandbox fails, the error is hidden by requeue plus `MaxDeliveryCount=1`) the most likely cause? What else could make one REVEAL segment hang without writing anything? What's the right fix: `--no-sandbox` with other isolation, a seccomp profile, or a user-namespace setting on Container Apps?
2. **Settlement design:** is "save QUEUED with no error, then abandon" sound? How should failure state, message settlement and lock renewal be restructured so that a job can never be left non-terminal with no visible error?
3. **Retry architecture:** propose a single retry layer, decide where the render semaphore should sit, and say which errors should be non-retryable.
4. **Auth:** review the BFF proxy and the NextAuth configuration. Should the login gate be a FastAPI dependency on every route, or an Entra app role (`AZURE_AD_REQUIRED_APP_ROLE`)?
5. **Scaling the api:** what's the smallest change that allows more than one replica? Options include moving the pipeline phases onto the queue, putting events on a topic, Redis or Web PubSub, and distributed locks.
6. **Data model:** is the "JSON documents keyed by storage path in one SQL table" design sustainable? What should become relational first?
7. **Code duplication:** api and agent copy models and interfaces. Is a shared versioned package worth the deployment coupling, or are contract tests enough?
8. **CI:** what's a realistic minimum gate set to enforce now? For example, the full pytest suite, ruff, an image smoke test that launches Chrome, and a vitest setup.
9. **LLM safety:** are strict-schema output plus Jinja templates plus an offline capture browser enough isolation for LLM-influenced HTML and JS? What about the Tier-2 HyperFrames browser?
10. Anything in the "Important code" snippets that looks wrong, racy or non-idempotent.

---

## Appendix A: Glossary

| Term | Meaning |
|---|---|
| Segment | One narrated unit of the video. It has measured audio (`duration_ms`) and one scene |
| Scene / block | The visual composition of a segment, built from typed blocks (flowchart, timeline, grid, chart, code panel, sequence, swimlane and so on) filled by the LLM and rendered by Jinja templates |
| Tier 0 / 1 / 2 | STATIC (one still) / REVEAL (stills crossfaded) / ANIMATED (HyperFrames frame-by-frame) |
| Storyboard | The screenshot per segment shown for human review before rendering |
| Approved storyboard segments | The frozen per-segment data handed to the agent. It's immutable after approval |
| HyperFrames | A Node CLI (`npx hyperframes render|lint|check|doctor`) that renders HTML+GSAP compositions to video with headless Chrome |
| Skill pack | A versioned prompt file in `runtime_skills/`, loaded through `SkillRegistry` |
| Scene recovery | The agent re-asks the LLM to re-author a scene that fails validation at render time |
| BFF | Backend-for-frontend: the Next.js server that holds the session and proxies to the API |
| `oid` / `owner_id` | The Entra object ID. It's the stable per-user identifier that scopes all data |
| D / T / VG IDs | Decision-log entries, task-list items and security-remediation tickets cited in code comments |
