# Phase 1: CI/CD, Security & Reliability Hardening Prompts (Weeks 2–4)

Run these PRs after Phase 0 is deployed and dev renders are reliably completing end-to-end.

---

## PR 1.1 — Make `videogen-ui` CI Green, Add Server Middleware & Optimize Docker

### Claude Code Prompt — Run in `videogen-ui`

```text
We need to make `videogen-ui`'s test suite, CI pipeline, auth middleware, and Docker image production-ready. Read `package.json`, `.gitignore`, `next.config.mjs`, `Dockerfile`, `azure-pipelines.yml`, `src/auth/config.js`, `src/test/setup.js`, and `src/app/layout.jsx` first.

Implement these changes cleanly:

1. **B3, B4, B5 — Fix Vitest & Lockfile so CI can run `npm ci && npm run lint && npm test && npm run build`:**
   - Remove `package-lock.json` from `.gitignore` so the lockfile is committed and reproducible.
   - Add devDependencies: `vitest`, `@vitejs/plugin-react`, `@testing-library/react`, `@testing-library/jest-dom`, `jsdom`.
   - Create `vitest.config.mjs` resolving `@` -> `./src`, using `jsdom` environment, and loading `src/test/setup.js`.
   - Add `"test": "vitest run"` and `"api:fetch": "node scripts/fetch-openapi.mjs"` to `package.json`.
   - Run all 32 existing test files via `npm test` and fix any test setup issues (without weakening assertions).
   - Add a lightweight OpenAPI contract test verifying that every route path referenced in `src/api/endpoints.js` exists in `openapi.json`.

2. **S3, S8, S10, S11 — Server-side auth middleware, security headers & single-flight token refresh:**
   - Add `src/proxy.js` (Next.js 16 middleware convention, or `src/middleware.js` — check the exact Next 16 convention installed in `node_modules/next`) that:
     - Redirects unauthenticated visitors to `/login` on protected routes (excluding `/login`, `/healthz`, `/api/*`, `_next/*`, `favicon.png`).
     - Triggers session refresh once per navigation so refreshed Auth.js cookies persist properly.
   - In `src/auth/config.js`:
     - Validate required env vars (`AZURE_AD_CLIENT_ID`, `AZURE_AD_CLIENT_SECRET`, `AZURE_AD_TENANT_ID`, `AZURE_AD_API_SCOPE`) at startup instead of silently building `.../undefined/...`.
     - Add an in-process single-flight refresh map (`Map<string, Promise>`) keyed by `token.sub || token.email` inside `refreshAccessToken()` so simultaneous parallel requests (SSE + poll + thumbnails) share ONE refresh request to Entra instead of racing and revoking the rotating refresh token.
   - In `next.config.mjs`: add `Strict-Transport-Security`, `Permissions-Policy`, and a practical `Content-Security-Policy` (allowing `self`, Azure Blob `*.blob.core.windows.net` for `media-src`/`img-src`, and `blob:`/`data:` where needed).
   - In `azure-pipelines.yml`:
     - Pass `AUTH_URL` to the Container App environment in Dev and Prod.
     - Trigger CI on PRs to `sprint1`, `dev`, and `release` (not just `main`).
     - Promote the exact Dev image digest (`@sha256:...` or tagged Dev build image) to Prod instead of rebuilding in Prod.

3. **B6, C6, C7, C11 — Container & UI polish:**
   - Update `Dockerfile` to actually use Next.js `output: 'standalone'` (`COPY --from=build /app/.next/standalone ./`, `COPY --from=build /app/.next/static ./.next/static`, `COPY --from=build /app/public ./public`, `CMD ["node", "server.js"]`) and align `README.md` port docs to `3000`.
   - Strip UTF-8 BOM (`U+FEFF`) from the 12 BOM-prefixed files (`DashboardPage.jsx`, `SignInGate.jsx`, `index.css`, `.dockerignore`, etc.).
   - Add `src/app/error.jsx` and `src/app/global-error.jsx` React error boundaries with a clean "Try again / Back to projects" recovery UI.
   - Add a `.env.example` documenting all required env var names (no secrets).

Run `npm run lint`, `npm test`, and `npm run build` and report full pass/fail output.
```

---

## PR 1.2 — Make Python CI Real & Green (`videogen-api` + `videogen-agent`)

### Claude Code Prompt — Run in `videogen-api`

```text
We are fixing `videogen-api`'s CI pipeline so every PR actually runs linting, formatting, security audits, and the full hermetic pytest suite. Read `azure-pipelines.yml`, `pyproject.toml`, `requirements.txt`, `sql/add_user.sql`, and `sql/schema.sql` first.

1. **Fix lint, formatting, and security audit blockers:**
   - Upgrade `pypdf` in `requirements.txt` to `>=6.21.4` (or latest patched 6.x) and REMOVE the 14 ignored pypdf CVEs from `azure-pipelines.yml`.
   - Add `requirements-dev.txt` pinning `pytest`, `pytest-timeout`, `ruff`, `pip-audit`.
   - Run `ruff check --fix .` and `ruff format .`, then manually resolve any remaining ruff warnings so `ruff check .` and `ruff format --check .` pass with zero errors.
   - For the 200-line ceiling check in `azure-pipelines.yml`: exclude `tests/` and `scripts/` from the line check, and either split the oversized production files (>200 lines) cleanly or raise the production ceiling in `azure-pipelines.yml` & `CLAUDE.md` to 280 lines with a documented note (prefer splitting files >250 lines cleanly without breaking public imports).

2. **Run the FULL pytest suite in CI (not just 3 files!):**
   - Update `azure-pipelines.yml` to install `requirements-dev.txt` and run `SKIP_BROWSER_TESTS=1 pytest --timeout=30 -q` (covering all ~1,900 hermetic tests!).
   - Fix branch triggers in `azure-pipelines.yml` so PR validation runs against `sprint1`, `dev`, `release`, and `main`.
   - Promote the exact Dev ACR image digest to Prod rather than rebuilding.

3. **Close critical test & security hygiene gaps:**
   - Remove the hardcoded personal name and email defaults from `sql/add_user.sql` (replace with placeholder parameters like `'<user@company.com>'` and `'<Display Name>'`).
   - Add missing unit tests for: `core/tier_resolver.py`, `api/token_verifier.py` (RS256 pinning, wrong alg, expired, wrong audience, tenant allow-list, missing `oid`, clock leeway), `config_secret_env.drop_secrets_from_environment`, and `api/admin_users.py` (`require_superadmin`).
   - Fix `core/duration_bounds.py` and `api/job_staleness.py` reading `os.environ` directly so the "config only at entrypoints" architectural rule holds cleanly.
   - Add an upload size limit (default `MAX_UPLOAD_MB=25`, configurable via env in `api/main.py`) to `POST /assets`, `PUT /assets/{id}/content`, and `POST /jobs/{id}/storyboard/segments/{i}/images/{b}/upload` using streamed chunk reads instead of unbounded `await file.read()`, returning HTTP 413 when exceeded. Also verify `project_id` belongs to the caller on `POST /assets`.

Run `ruff check .`, `ruff format --check .`, and `SKIP_BROWSER_TESTS=1 pytest --timeout=30 -q`.
```

### Claude Code Prompt — Run in `videogen-agent`

```text
We are fixing `videogen-agent`'s CI pipeline, dependency pinning, and container smoke testing. Read `azure-pipelines.yml`, `Dockerfile`, `requirements.txt`, `requirements-dev.txt`, `pyproject.toml`, and `.gitignore` first.

1. **Fix broken CI & run ALL 49 test files:**
   - Update `azure-pipelines.yml` to install `requirements-dev.txt` (including `ruff`, `pytest`, `pytest-timeout`), run `ruff check .` and `ruff format --check .`, and run `pytest --timeout=60 -q` across ALL 49 test files (not just 3).
   - Fix any existing ruff errors and formatting issues.
   - Exclude `tests/` from the 200-line ceiling check in `azure-pipelines.yml` (and split the 8 production files currently between 209–267 lines, or adjust the ceiling consistently with `videogen-api`).
   - Fix branch triggers (`sprint1`, `dev`, `release`, `main`) and promote the Dev ACR image digest to Prod instead of rebuilding.

2. **Add a real Docker container smoke test to CI:**
   - In `azure-pipelines.yml` (or a dedicated CI step after building the image), run:
     `docker run --rm -e RENDER_BROWSER_SANDBOX=false <image> python worker.py --self-test`
     so Chrome launch + `hyperframes doctor` under the non-root `render` user is verified on every PR!

3. **Pin dependencies reproducibly:**
   - Raise `langgraph` floor in `requirements.txt` to match the version actually used (`context_schema=`, `Runtime`, `durability=`, e.g., `langgraph>=1.2.15,<2.0`) and generate/commit pinned `requirements.txt` versions matching `videogen-api`'s tested stack so builds never drift silently.
   - Remove `docs/` from `.gitignore` (keep only `docs/local/` ignored if needed) so `docs/render-handoff.md` is versioned in Git!

Run `ruff check .`, `ruff format --check .`, and `pytest --timeout=60 -q`.
```

---

## PR 1.3 — Hardened Settlement, Retry Consolidation, Tier-2 Egress Isolation & FFmpeg Fixes

> **Prerequisite:** Verify **PR 0.5** (`extra="ignore"` on `VideoJob`/`Segment`) is already deployed in **both** `videogen-api` and `videogen-agent`!

### Claude Code Prompt — Run in `videogen-agent` (then mirror fields in `videogen-api`)

```text
PR 0.5 (`extra="ignore"`) is now live in both `videogen-api` and `videogen-agent`. Let's harden render settlement, collapse multiplicative retries, block Tier-2 Chrome network egress, and fix FFmpeg edge cases.

Read `core/video_job.py`, `job_failure.py`, `render_gate.py`, `core/graph/retry_policy.py`, `adapters/local/render_backend.py`, `adapters/local/hyperframes_process.py`, `rendering/image_ref.py`, `mux/ffmpeg_run.py`, `mux/concat_segments.py`, `mux/audio_mux.py`, and `core/graph/nodes/capture_storyboard.py` first.

1. **Persist retry diagnostics so no failure is ever invisible (`core/video_job.py` + `job_failure.py`):**
   - Add optional fields to `VideoJob` (with safe defaults): `attempt_count: int = 0`, `last_error: str | None = None`, `last_error_at: datetime | None = None`, `heartbeat_at: datetime | None = None`.
   - When `settle_failure` requeues a job (`status=QUEUED`), persist `last_error = sanitized_error`, `last_error_at = now_utc`, and `attempt_count = queued.attempt` instead of wiping error visibility completely. Clear `last_error` only on `SUCCEEDED`.
   - Mirror these exact optional fields onto `VideoJob` in `videogen-api` (safe additive change thanks to `extra="ignore"`).

2. **Collapse multiplicative retries (`MAX_RETRIES^3` -> bounded single-responsibility model):**
   - Remove redundant LangGraph `RetryPolicy` on `render_scene` where `render_backend` already retries transient `RenderFailed` (or cap `render_backend` tenacity retries at 2 attempts with 1–5s jitter and LangGraph `RetryPolicy` at 1 attempt / disabled, letting the Service Bus queue handle container-level crash retries up to `MAX_RETRIES=3` with `MaxDeliveryCount=6`).
   - Document the exact retry math in a concise comment in `core/graph/retry_policy.py`.

3. **VG-08 Closure — Block network egress from Tier-2 HyperFrames Chrome & validate `ImageRef.asset_id`:**
   - In `adapters/local/hyperframes_process.py`, inspect whether HyperFrames/Puppeteer honors Chrome extra args or proxy env vars (e.g., `HTTP_PROXY=http://127.0.0.1:1`, `HTTPS_PROXY=http://127.0.0.1:1`, `NO_PROXY=` in the child env, or HyperFrames browser args `--proxy-server=http://127.0.0.1:1 --host-resolver-rules="MAP * ~NOTFOUND"`). Block outbound HTTP/HTTPS and Azure IMDS (`169.254.169.254`) from Tier-2 Chrome while keeping local `file://` / `127.0.0.1` rendering working. Add a test verifying the child process env/args block external egress.
   - In `rendering/image_ref.py`, strictly validate `asset_id` against `^[a-zA-Z0-9_-]{1,128}$` and verify the resolved image path stays inside `composition_dir.resolve()` (prevents path traversal).

4. **Fix FFmpeg Performance, Playback & Recovery Edge Cases (Skip custom forks like `deckard-ffmpeg`; optimize standard Debian FFmpeg):**
   - **Zero-re-encode concat (`-c copy`) & `-movflags +faststart`:** Standardize every segment clip encoder (`mux/frames_to_clip.py`, HyperFrames render output, `mux/audio_mux.py`) plus cached normalized `intro.mp4`/`outro.mp4` bumpers to identical stream parameters (`1920x1080`, `FPS`, `yuv420p`, `libx264`, `48000 Hz` stereo AAC, matching timebase `1/90000`). Then update `mux/concat_segments.py` to use the FFmpeg concat demuxer with `-c copy -movflags +faststart` whenever all inputs match (falling back to filter-graph re-encode only if a mismatch is detected). This drops final concat time from minutes to ~1–2 seconds and makes `<video>` Range playback start instantly over Blob SAS!
   - **Video stream copy during music mixing:** In `mux/mix_music.py`, ensure ducking background music uses `-c:v copy -c:a aac -movflags +faststart` so video frames are never re-encoded a second time.
   - **Dynamic FFmpeg timeout:** In `mux/ffmpeg_run.py` / `mux/concat_segments.py`, accept a dynamic `timeout_s` scaled to total video duration (`max(300, int(total_duration_s * 3))`) instead of a flat 300s timeout whenever re-encoding is needed.
   - **Silent bumper safety:** In `mux/concat_segments.py`, probe each input (including `intro.mp4` and `outro.mp4`) for an audio stream; if a bumper has no audio stream, inject `anullsrc=channel_layout=stereo:sample_rate=48000` trimmed to the bumper's duration so a silent bumper never breaks `finalize`.
   - **Subtitles on recovery:** In `core/graph/nodes/capture_storyboard.py`, pass `include_subtitles=job.include_subtitles` during scene-recovery storyboard recapture instead of always forcing subtitles on.

5. **Add a DLQ Sweeper entrypoint (`python worker.py --sweep-dlq`):**
   - Peeks/receives messages from the Service Bus dead-letter subqueue (`sub_queue=ServiceBusSubQueue.DEAD_LETTER`), loads `job.json`, and if the job is still `QUEUED` or `RUNNING`, marks it `FAILED` with the DLQ `dead_letter_reason` / `dead_letter_error_description`, releases locked assets, sends the `RENDER_FAILED` email, and completes the DLQ message. This guarantees no job can ever stay stuck non-terminal even if an execution OOM-kills repeatedly.

Write thorough pytest tests for every change and run `ruff check .` + `pytest --timeout=60 -q`.
```
