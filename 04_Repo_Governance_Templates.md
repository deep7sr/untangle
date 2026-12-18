# Repo Governance Templates (`docs/render-handoff.md`, `CLAUDE.md`, `.env.example`)

> **Why commit these:** In the current working trees, `docs/render-handoff.md`, `CLAUDE.md` (in `api`), and `.env.example` (in all 3 repos) are either gitignored or missing—causing contract drift and broken onboarding. Copy these clean templates into your repos on your office laptop and **un-gitignore `docs/`** (ignore only `docs/local/`).

---

## 1. Cross-Repo Contract: `docs/render-handoff.md` (Commit identically in `videogen-api` & `videogen-agent`)

```markdown
# Render Hand-Off Contract (`videogen-api` <-> `videogen-agent`)

> **Single source of truth** for the boundary between `videogen-api` (orchestrator) and `videogen-agent` (render worker). Read this before changing any field on `VideoJob`, `Segment`, storage keys, queue messages, or status transitions.

## 1. Ownership & State Machine

`queued -> running -> awaiting_storyboard_approval -> (approve) -> queued -> running -> succeeded | failed | cancelled`

- **Before approval:** `videogen-api` is the sole writer of `jobs/{owner_id}/{job_id}/job.json`.
- **On approval:** `videogen-api` freezes `approved_storyboard_segments`, generates `{job_id}/outro_credit.wav`, clears any cancel marker, saves `status=queued, storyboard_status=approved`, and sends **one** Service Bus message.
- **After hand-off:** `videogen-agent` is the **sole writer** of `job.json`. The only API exceptions are:
  - **Cancel:** API writes blob `jobs/{owner_id}/{job_id}/cancel_requested` (agent polls & settles `cancelled`).
  - **Resume / Reopen:** Allowed only when the job is `failed`, `cancelled`, `succeeded` (reopen bumps `storyboard_version`), or stale `running`.

## 2. Service Bus Message Contract

- **Producer:** `videogen-api` only (`api/render_handoff.py`).
- **Consumer:** `videogen-agent` only (`adapters/azure/job_queue.py`).
- **Properties:** `message_id = job_id`.
- **Body (JSON):**
  ```json
  {
    "owner_id": "<entra-oid>",
    "owner_preferred_username": "<email-or-null>"
  }
  ```
- **Queue Infra Invariant:** `MaxDeliveryCount` MUST be strictly greater than `MAX_RETRIES + 1` (recommended: `MAX_RETRIES=3`, `MaxDeliveryCount=6`).
- **Container Timeout Invariant:** ACA Job `replicaTimeout` MUST be strictly greater than `RENDER_DEADLINE_S + 120` (recommended: `RENDER_DEADLINE_S=4800`, `replicaTimeout=5400`).

## 3. Schema Evolution Rules (`VideoJob`, `Segment`)

- Both `videogen-api` and `videogen-agent` MUST set `model_config = ConfigDict(extra="ignore")` on persisted `job.json` models (`VideoJob`, `Segment`, `RenderOutcome`).
- Every new field MUST be optional with a safe default so `api` and `agent` can deploy independently without downtime.
- Keep `extra="forbid"` strictly on LLM structured-output schemas and HTTP request bodies.

## 4. Storage Key Contract

| Key | Store | Producer | Consumer | Notes |
|---|---|---|---|---|
| `jobs/{owner}/{job}/job.json` | Azure SQL (`dbo.documents`) | api -> agent | both | Single source of truth |
| `jobs/{owner}/{job}/usage.json` | Azure SQL (`dbo.documents`) | api | api | Model/TTS usage only (no compute metering) |
| `jobs/{owner}/{job}/usage_render.json` | Azure SQL (`dbo.documents`) | agent | api | Scene-recovery LLM usage only (written even when empty) |
| `jobs/{owner}/{job}/cancel_requested` | Azure Blob (videos) | api | agent | Deleted by agent upon settling `cancelled` |
| `{job}/segments/{i}/narration.wav` | Azure Blob (videos) | api | agent | Required before render starts |
| `{job}/outro_credit.wav` | Azure Blob (videos) | api | agent | Optional; written BEFORE `job.json` approval save |
| `{job}/segments/{i}/clip.mp4` or `{job}/clip_cache/{hash}.mp4` | Azure Blob (videos) | agent | api / agent | Per-segment muxed clip |
| `{job}/final.mp4` (`tag: artifact=final`) | Azure Blob (videos) | agent | api | Final rendered video |
| `{job}/final.srt` (+ `final.vtt`) | Azure Blob (videos) | agent | api | Subtitles when `include_subtitles=true` |
| `library/...`, `intro.mp4`, `outro.mp4`, `background_music.mp3` | Azure Blob (master) | ops | both | Shared read-only container |

## 5. Shared Environment Invariants

- `GENERATE_ILLUSTRATIONS` MUST match on `api` and `agent`.
- `FPS` MUST match on `api` and `agent`.
- `RENDER_BROWSER_SANDBOX=false` on Azure Container Apps (Linux containers without `CLONE_NEWUSER`).
- `SMTP_PASSWORD` (legacy fallback `SMTP_PAaSSWORD`) MUST be configured consistently whenever `ENABLE_EMAIL_NOTIFICATIONS=true`.
```

---

## 2. `CLAUDE.md` Guardrails for Claude Code (Add to Repo Roots)

### A. `videogen-api/CLAUDE.md` & `videogen-agent/CLAUDE.md` (Core Guardrails)

```markdown
# Claude Code Instructions — VideoGen Python Services

## Architectural Invariants (Non-Negotiable)
1. **`core/` is 100% vendor-free.** Never import `adapters.`, `azure`, `openai`, `playwright`, `pyodbc`, or `os.environ` inside `core/`. `langgraph` is allowed ONLY inside `core/graph/`.
2. **Ports & Adapters.** Business logic calls ABCs in `interfaces/`. Only `config*.py` may name concrete adapter classes. Only entrypoints (`api/main.py`, `worker.py`, `cli.py`) read environment variables.
3. **Exception Translation.** Vendor SDK exceptions NEVER leave an adapter. Translate all external failures into `interfaces/errors.py` classes, clearly distinguishing retryable (`RateLimited`, `ProviderUnavailable`, `RenderFailed`) vs. non-retryable (`ProviderMisconfigured`, `StructuredOutputError`, `ObjectNotFound`).
4. **Structured Output vs. Persisted Models.**
   - LLM schemas & HTTP request schemas: MUST use `extra="forbid"`.
   - Persisted `job.json` models (`VideoJob`, `Segment`, `RenderOutcome`): MUST use `extra="ignore"` with additive-only optional fields (see `docs/render-handoff.md`).
5. **Security Invariants.**
   - NEVER log bearer tokens, Key Vault secrets, cookies, connection strings, or SMTP passwords at any log level (including `DEBUG`).
   - All `videogen-api` routes MUST enforce both Entra JWT verification AND active `dbo.users` provisioning (`is_active=1`). State-changing or billed routes MUST be bearer-only (`MutatingPrincipal`).
   - Browser/HyperFrames child processes MUST run non-root with allow-listed env (`render_process_env()`), secrets dropped from `os.environ`, and external network egress blocked.
   - Always validate `ImageRef.asset_id` and keep composition file writes inside `composition_dir.resolve()`.
6. **Code Hygiene.**
   - No `utils.py`, `helpers.py`, `common.py`, or `misc.py`.
   - Keep production modules concise and cohesive; avoid UTF-8 BOMs.
   - Always write/update hermetic pytest tests before finishing a task.

## Standard Verification Commands
- API: `ruff check . && ruff format --check . && SKIP_BROWSER_TESTS=1 pytest --timeout=30 -q`
- Agent: `ruff check . && ruff format --check . && pytest --timeout=60 -q`
- OpenAPI sync (after API route/schema changes): `python -m scripts.dump_openapi`
```

### B. `videogen-ui/CLAUDE.md` (Key Additions)

```markdown
# Claude Code Instructions — `videogen-ui`

## Architectural & Security Invariants
1. **BFF Token Boundary:** The Entra `accessToken` and `refreshToken` MUST stay strictly server-side inside the encrypted Auth.js JWT cookie. NEVER copy `accessToken` onto `callbacks.session` or pass it to client components.
2. **Proxy Hygiene (`src/app/api/[...path]/route.js`):**
   - Reject unauthenticated calls with `401`.
   - Use an explicit request-header allow-list (NEVER forward `cookie`, client `authorization`, or spoofed `x-forwarded-*`).
   - Strip upstream `set-cookie` and `access-control-*` response headers.
   - Enforce an explicit backend path-prefix allow-list.
3. **Never Log Secrets:** Never log `access_token`, `refresh_token`, or raw Auth headers at any log level.
4. **Layering Seam (ESLint-enforced):** `src/features/`, `src/components/`, and `src/routes/` MUST NEVER import `src/api/` or `openapi-fetch` directly. Always go through `src/adapters/` or `src/domain/`.
5. **Lockfile & Tests:** Keep `package-lock.json` committed. Never use UTF-8 BOMs (especially before `'use client'`).

## Standard Verification Commands
- `npm run lint && npm test && npm run build`
```

---

## 3. Clean `.env.example` Templates (Names Only — Zero Secrets)

### A. `videogen-api/.env.example`
```dotenv
# --- Entra ID Authentication ---
AZURE_AD_TENANT_ID=
AZURE_AD_CLIENT_ID=
AZURE_AD_API_SCOPE=
# Optional: comma-separated tenant allow-list & app role
# AZURE_AD_ALLOWED_TENANTS=
# AZURE_AD_REQUIRED_APP_ROLE=
WEB_ORIGINS=http://localhost:3000

# --- Azure SQL & Blob Storage ---
AZURE_SQL_CONNECTION_STRING=
AZURE_STORAGE_ACCOUNT_NAME=
AZURE_STORAGE_VIDEOS_CONTAINER=videos
AZURE_STORAGE_MASTER_CONTAINER=master

# --- Azure Service Bus (Render Queue) ---
AZURE_SERVICE_BUS_NAMESPACE=
AZURE_SERVICE_BUS_QUEUE=render-jobs

# --- AI Gateway & Key Vault ---
GATEWAY_URL=
MODEL=
IMAGE_MODEL=
IMAGE_FALLBACK_MODEL=
TEXT_EMBEDDING_MODEL=
AZURE_VAULT_URL=
SECRET_NAME=
KEY_VAULT_AUTH=managed_identity
# Only needed when KEY_VAULT_AUTH=service_principal (local dev):
TENANT_ID=
CLIENT_ID=
CLIENT_SECRET=

# --- Azure Speech TTS ---
AZURE_SPEECH_ENDPOINT=
AZURE_SPEECH_REGION=
DEFAULT_AZURE_SPEECH_VOICE=en-US-AvaMultilingualNeural
AZURE_SPEECH_USE_KEY=false
AZURE_SPEECH_KEY=

# --- Pipeline, Rendering & Limits ---
FPS=30
FRAME_BUDGET=1800
MAX_RETRIES=3
GENERATE_ILLUSTRATIONS=true
RENDER_BROWSER_SANDBOX=false
MIN_VIDEO_DURATION_S=30
MAX_VIDEO_DURATION_S=600
MAX_UPLOAD_MB=25
STALE_RUNNING_MINUTES=30

# --- Guardrails & Email ---
ENABLE_GUARDRAILS=true
GUARDRAIL_MODEL=
GUARDRAIL_TIMEOUT_S=15
ENABLE_EMAIL_NOTIFICATIONS=false
SMTP_HOST=
SMTP_PORT=587
SMTP_USERNAME=
SMTP_FROM=
SMTP_PASSWORD=
# CC_EMAILS=

# --- Logging ---
LOG_LEVEL=INFO
AZURE_SDK_HTTP_LOGGING=false
```

### B. `videogen-agent/.env.example`
```dotenv
# --- Runtime & Queue ---
WORKER_MODE=once
WORKER_CLAIM_WAIT_S=30
AZURE_SERVICE_BUS_NAMESPACE=
AZURE_SERVICE_BUS_QUEUE=render-jobs
MAX_RETRIES=3
RENDER_DEADLINE_S=4800

# --- Azure SQL & Blob Storage ---
AZURE_SQL_CONNECTION_STRING=
AZURE_STORAGE_ACCOUNT_NAME=
AZURE_STORAGE_VIDEOS_CONTAINER=videos
AZURE_STORAGE_MASTER_CONTAINER=master

# --- Rendering & Browser ---
FPS=30
RENDER_MAX_CONCURRENCY=1
RENDER_WORKERS=2
RENDER_QUALITY=standard
RENDER_BROWSER_SANDBOX=false
HYPERFRAMES_BROWSER_PATH=/usr/bin/google-chrome-stable
GENERATE_ILLUSTRATIONS=true

# --- AI Gateway & Key Vault (Scene Recovery) ---
GATEWAY_URL=
MODEL=
LLM_MAX_CONCURRENCY=4
AZURE_VAULT_URL=
SECRET_NAME=
KEY_VAULT_AUTH=managed_identity
TENANT_ID=
CLIENT_ID=
CLIENT_SECRET=

# --- Email Notifications ---
ENABLE_EMAIL_NOTIFICATIONS=false
SMTP_HOST=
SMTP_PORT=587
SMTP_USERNAME=
SMTP_FROM=
SMTP_PASSWORD=
# CC_EMAILS=

# --- Logging ---
LOG_LEVEL=INFO
AZURE_SDK_HTTP_LOGGING=false
```

### C. `videogen-ui/.env.example`
```dotenv
# --- Backend BFF Target ---
API_BASE_URL=http://localhost:8080

# --- Auth.js / NextAuth v5 + Microsoft Entra ID ---
AUTH_SECRET=
AUTH_URL=http://localhost:3000
AZURE_AD_CLIENT_ID=
AZURE_AD_CLIENT_SECRET=
AZURE_AD_TENANT_ID=
AZURE_AD_API_SCOPE=

# --- Logging ---
LOG_LEVEL=info
```
