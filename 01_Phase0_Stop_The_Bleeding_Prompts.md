# Phase 0: Stop-the-Bleeding Claude Code Prompt Pack (Days 1–5)

Each prompt below is self-contained and scoped to **one atomic PR**. Paste the prompt directly into **Claude Code** inside the named repository on your office laptop.

---

## PR 0.1 — Unblock Dev Renders (VG-08 Chrome Sandbox + Queue Config + Startup Self-Test)

### Step A: Azure Infra Repo / Dev Portal Changes (Immediate)
Apply these infra settings in dev (and verify in prod variable groups / IaC):
1. **Service Bus Queue (`videogen` render queue):** Set `maxDeliveryCount = 6` (must be strictly greater than `MAX_RETRIES + 1`).
2. **`videogen-agent` Container Apps Job:**
   - Set `RENDER_BROWSER_SANDBOX=false` (Azure Container Apps restricts `CLONE_NEWUSER` / `no_new_privs` for non-root Chromium sandbox).
   - Verify `replicaTimeout >= 5400` (must exceed `RENDER_DEADLINE_S` = `4800` + 600s buffer).
   - Verify `RENDER_MAX_CONCURRENCY=1` (or `2` only if RAM >= 8 GiB and `RENDER_WORKERS=2`, never `auto` with high concurrency).
3. **`videogen-api` Container App:**
   - Set `RENDER_BROWSER_SANDBOX=false` so `capture_storyboard` does not hit the exact same non-root Chromium sandbox crash in ACA.

### Step B: Claude Code Prompt — Run in `videogen-agent`

```text
Context: Dev renders have been stuck in QUEUED since VG-08 enabled non-root USER render + RENDER_BROWSER_SANDBOX=true. Azure Container Apps blocks unprivileged user namespaces (CLONE_NEWUSER), causing Playwright's Chrome launch to fail on Tier 0/1 (STATIC/REVEAL) segments while Tier 2 (HyperFrames) succeeds.

Please make the following focused changes in videogen-agent, respecting all architectural rules (core/ vendor-free, adapters/ translate errors, <=200 lines per .py file where possible, ruff clean):

1. In `adapters/local/playwright_capture.py`:
   - Pass `args=["--disable-dev-shm-usage"]` to `chromium.launch(...)` so containerized Chrome never wedges on small `/dev/shm`.
   - Classify deterministic browser launch failures (e.g., "No usable sandbox", "Failed to move to new namespace", "Executable doesn't exist", "Permission denied", `FileNotFoundError`) as a NON-retryable `ProviderMisconfigured` (from `interfaces/errors.py`) instead of retryable `RenderFailed`, so a broken sandbox fails fast and loudly instead of burning MAX_RETRIES^3 attempts and hiding behind requeue.
   - Ensure `session = await browser.new_context(offline=True)` is always closed in a `try/finally` block so contexts cannot leak in `--loop` mode.

2. Add a `--self-test` flag to `worker.py` (or a small helper module invoked before `build_adapters()` / queue claim):
   - Launches the Playwright Chrome capture engine (using `RENDER_BROWSER_SANDBOX`), opens a minimal `data:text/html,<h1>ok</h1>` page offline, verifies capture works, closes cleanly.
   - Runs `hyperframes doctor` (or checks the hyperframes binary + `HYPERFRAMES_BROWSER_PATH` exists and is executable).
   - Exits 0 on success or exits 1 with a clear actionable diagnostic naming `RENDER_BROWSER_SANDBOX` / `HYPERFRAMES_BROWSER_PATH` on failure.
   - This flag must NOT require Azure SQL, Blob, Service Bus, or Key Vault env vars so CI can run `docker run --rm <image> python worker.py --self-test`.

3. Fix the 3 trailing spaces after the line-continuation backslash on `Dockerfile` line 55 (`&& apt-get update \   ` -> `&& apt-get update \`).

4. Add/update pytest unit tests covering:
   - Deterministic sandbox launch error translates to `ProviderMisconfigured` (non-retryable), while a transient CDP crash still translates to `RenderFailed`.
   - `--disable-dev-shm-usage` is passed to `chromium.launch`.
   - `session.close()` is called even when `goto` or `screenshot` fails.
   - Keep existing VG-08 isolation tests passing (`offline=True`, `render_process_env()`, non-root `USER render`).

Run `ruff check .` and `pytest` and report the exact results.
```

### Step C: Claude Code Prompt — Run in `videogen-api`

```text
In `videogen-api`, mirror the container Playwright stability fix from `videogen-agent`:
1. In `adapters/local/playwright_capture.py` (or wherever `chromium.launch` is called for storyboard capture):
   - Add `args=["--disable-dev-shm-usage"]`.
   - Translate deterministic sandbox/executable launch failures ("No usable sandbox", "Failed to move to new namespace", "Executable doesn't exist") to non-retryable `ProviderMisconfigured` instead of retryable `RenderFailed`.
   - Ensure `browser.new_context(offline=True)` is always closed in a `finally` block.
2. Add focused unit tests for these behaviors.
Run `SKIP_BROWSER_TESTS=1 pytest -q` on the affected test files and `ruff check` on modified files.
```

---

## PR 0.2 — Close P0 Security Leaks & SSE Bug in `videogen-ui`

### Claude Code Prompt — Run in `videogen-ui`

```text
We need an urgent security + SSE correctness PR in `videogen-ui`. Read `src/auth/config.js`, `src/app/layout.jsx`, `src/app/providers.jsx`, `src/app/api/[...path]/route.js`, `src/app/api/[...path]/route.test.js`, and `src/adapters/stage-adapter.js` first.

Fix these confirmed issues without breaking the UI layering seam (eslint `no-restricted-imports`):

1. **S1 — Stop exposing `accessToken` to the browser:**
   - In `src/auth/config.js`, REMOVE `session.accessToken = token.accessToken` from `callbacks.session`. Only expose safe user metadata (`user.name`, `user.email`, `user.id` if available) and `session.error`.
   - In `src/app/api/[...path]/route.js`, read the Entra `accessToken` strictly server-side using Auth.js `getToken({ req: request, secret: process.env.AUTH_SECRET })` (or a server-only helper in `src/auth/server-token.js` that decodes the NextAuth JWT cookie server-side without putting `accessToken` on the client session). Verify that `GET /api/auth/session` and `layout.jsx` RSC payload NEVER contain `accessToken` or `refreshToken`.
   - Guard `token.expiresAt` in `callbacks.jwt`: if `typeof token.expiresAt === 'number' && Date.now() < (token.expiresAt - 60) * 1000`, return `token`.

2. **S2 — Remove plaintext token logging & brace-less `if` bug:**
   - In `src/auth/config.js` lines ~99-105, completely DELETE `console.log(account.access_token);` and remove/gate `logAccessTokenClaims` properly with braces `{ ... }` so it NEVER logs raw tokens and ONLY runs when `LOG_LEVEL=debug` (and never throws on malformed tokens).

3. **S3–S6 — Harden the `/api/[...path]` BFF proxy (`src/app/api/[...path]/route.js`):**
   - Reject unauthenticated requests immediately with `401 {"detail": "Authentication required"}` when there is no valid server-side `accessToken` or when `token.error` is set (except allow `GET /api/healthz` if needed).
   - Replace the request header blocklist with a strict **allow-list**: `accept`, `content-type`, `content-length`, `range`, `if-none-match`, `if-modified-since`, `last-event-id`. NEVER forward `cookie`, client-supplied `authorization`, or spoofable `x-forwarded-*` headers. Always set `accept-encoding: identity` and server-derived `authorization: Bearer <token>`.
   - On upstream responses, NEVER forward `set-cookie` or `access-control-*` headers back to the browser. Preserve SSE headers (`cache-control: no-cache, no-transform`, `x-accel-buffering: no`) and `location` rewrite for backend-origin redirects while leaving Blob SAS 302s intact.
   - Add a path-prefix allow-list matching the routes the UI actually uses (`/jobs`, `/projects`, `/learning`, `/assets`, `/library`, `/voices`, `/config`, `/users`, `/admin`) and return `404` for anything outside it (blocks legacy `/auth/session` exposure).
   - Update `src/app/api/[...path]/route.test.js` to mock the server-side token helper cleanly and test: (a) 401 when unauthenticated even if client sends `Authorization: Bearer fake`, (b) `cookie` is stripped before reaching backend, (c) backend `set-cookie` is stripped before returning to browser, (d) disallowed path prefix returns 404, (e) Range & SSE streaming still work unbuffered.

4. **N2 — Fix SSE dropping `awaiting_storyboard_approval`:**
   - In `src/adapters/stage-adapter.js`, include `'awaiting_storyboard_approval'` in the recognized `job_status` values so `use-job-stream.js` cleanly refetches the job and closes the EventSource when storyboard generation pauses for review (instead of entering a reconnect loop until the 15s poll fires).
   - Add a test case in `src/adapters/stage-adapter.test.js` for `{"job_status": "awaiting_storyboard_approval", "terminal": true}`.

5. **Minor quick wins while touching UI:**
   - In `src/routes/BillingPage.jsx` / `src/features/admin/use-admin.js`, gate `useAdminUsageQuery` with `enabled: isSuperadmin` so non-superadmins don't fire 403 requests.
   - In `src/components/Toaster.jsx`, add `role="status"` / `aria-live="polite"` (and `aria-live="assertive"` for `bad` tone) for accessibility.

Run `npm run lint` and `npm run build` and verify everything passes cleanly.
```

---

## PR 0.3 — Close P0 API Security, Auth Gate & Approval/Failure Bugs in `videogen-api`

### Claude Code Prompt — Run in `videogen-api`

```text
We need a P0 security + reliability PR in `videogen-api`. Read `api/auth.py`, `api/token_verifier.py`, `api/user_roles.py`, `api/admin_users.py`, `api/storyboard.py`, `api/render_handoff.py`, `api/pipeline_task.py`, `api/job_failure.py`, `api/graph_drive.py`, `api/voices.py`, and `adapters/azure/keyvault_bearer_llm_provider.py` first.

Keep every architectural invariant intact (`core/` vendor-free, `config*.py` only names concrete adapters, keep modified files <=200 lines by extracting small focused modules if needed, ruff clean).

Implement these fixes:

1. **Critical #5 — Enforce `dbo.users` provisioning & `is_active` login gate on EVERY authenticated route:**
   - Currently only `GET /users/me/role` and `require_superadmin` check `dbo.users`; any tenant user (or deactivated user!) can call `POST /jobs` directly.
   - Enforce active user verification inside `Authenticator.principal()` in `api/auth.py` (calling `user_roles` to verify the user exists and `is_active == True`, returning HTTP 403 if not provisioned or deactivated; allow a clean bypass/fake in tests via the existing dependency override pattern).
   - Add a lightweight in-memory TTL cache (e.g., 60 seconds keyed by `preferred_username` / `oid`) on the user-role check so high-frequency media/segment GETs don't hammer Azure SQL, and **invalidate that cache entry** on `PATCH /admin/users/{preferred_username}` and `POST /admin/users` so deactivation takes effect immediately.
   - Change `POST /voices/preview` in `api/voices.py` from `CurrentPrincipal` to `MutatingPrincipal` (bearer-only, since it triggers a billed TTS call).

2. **S2 — Stop logging the live gateway bearer key:**
   - In `adapters/azure/keyvault_bearer_llm_provider.py`, redact the `Authorization` header (replace with `Authorization: Bearer <REDACTED>`) inside `_as_curl()` before logging, regardless of `LOG_LEVEL`.

3. **N8 — Prevent raw `IndexError` & `ValidationError` leaking out of `KeyVaultBearerLLMProvider`:**
   - Check `if not completion.choices:` before indexing `completion.choices[0]` and raise `StructuredOutputError`.
   - Ensure `schema.model_validate(data)` is wrapped in `try ... except pydantic.ValidationError as exc:` and translated to `StructuredOutputError`.

4. **N11 — Add PyJWT clock-skew leeway & sanitize persisted user-facing errors:**
   - In `api/token_verifier.py`, pass `leeway=30` to `jwt.decode(...)` to prevent spurious 401s on minor clock drift.
   - In `api/job_failure.py`, keep full exception details in structured server logs (with `job_id`), and sanitize `job.error` so raw ODBC connection errors, SQL table names, or internal gateway URLs are not exposed to end users.

5. **#11, #12, #13, N6 — Fix approval hand-off & failure bookkeeping races:**
   - In `api/storyboard.py` (`approve_storyboard`) and `api/pipeline_task.py` (auto-approve):
     a) Generate `outro_credit.wav` (`store_outro_credit`) and `clear_cancel` **BEFORE** saving `job` with `status=QUEUED, storyboard_status=APPROVED`, so a TTS hiccup never wedges a job in `QUEUED`.
     b) If `adapters.render_queue.enqueue(...)` fails after `job_store.save(job)`, attempt to roll `job.status` back to `AWAITING_STORYBOARD_APPROVAL` (or mark `FAILED` with a resumable error) so the job is NEVER stranded in unresumable `QUEUED`.
     c) Wrap `notifier.notify(..., RENDER_QUEUED)` in `try/except Exception` (log warning, never fail an already-enqueued approval with HTTP 500!).
   - In `api/job_failure.py`:
     a) Reload the latest `job` from `store` before saving the failure/requeue update so mid-run `segments` previews and `source_asset_ids` are NOT overwritten with the stale pre-attempt snapshot.
     b) Publish `{"job_status": update["status"].value, "terminal": final}` (so non-final retries publish `"queued"`, NOT `"failed"`).
   - In `api/graph_drive.py`:
     a) Sort `segments` explicitly by `segment.index` before calling `complete_script_phase` / `begin_storyboard_review` (`sorted(snapshot.values["segments"].values(), key=lambda s: s.index)`).
     b) Throttle mid-run preview saves during fan-out (e.g., save at most once every 2 seconds or on non-fanout node completion) to cut redundant SQL writes.
   - In `api/pipeline_task.py`:
     a) When `advanced == Phase.STORYBOARD` (auto-approved & handed to render agent), do NOT kill the SSE stream prematurely if `job_events.py` uses it to relay agent progress; otherwise verify `job_events.py` handles post-handoff polling cleanly.

6. Write targeted pytest tests for every single fix above (including `EntraTokenVerifier` leeway, `_as_curl` redaction, `dbo.users` 403 gate + cache invalidation on deactivation, `approve_storyboard` SMTP failure resilience & enqueue rollback, `job_failure` stale snapshot preservation, and empty `choices` handling).

Run `SKIP_BROWSER_TESTS=1 pytest -q` and `ruff check` on all changed files.
```

---

## PR 0.4 — Fix Silent Render Bugs, Timeouts, Lock Renewal & Semaphore in `videogen-agent`

### Claude Code Prompt — Run in `videogen-agent`

```text
We need a focused reliability PR in `videogen-agent`. Read `render_runner.py`, `render_cancel.py`, `job_failure.py`, `render_graph_run.py`, `adapters/azure/job_queue.py`, `adapters/local/playwright_capture.py`, `adapters/local/render_backend.py`, `mux/probe_duration.py`, and `render_inputs.py` first.

Respect all repo rules (`core/` vendor-free, adapters translate vendor exceptions, keep files <=200 lines where possible, ruff clean).

Implement these fixes:

1. **N3 — Stop transient Blob poll errors from cancelling healthy renders (`render_cancel.py`):**
   - Inside `_wait_for_cancel`, catch transient storage errors (`Exception`), log a warning, and continue polling on the next interval rather than letting the watcher task crash.
   - In `run_cancellable`, verify `watcher.done() and not watcher.cancelled() and watcher.exception() is None` before raising `RenderCancelled`.

2. **N4 — Stop failure/cancel settlement from wiping rendered `clip_key`s (`render_runner.py` & `job_failure.py`):**
   - In `settle_failure` and `settle_cancelled` (or right before calling them in `render_runner.py`), reload the latest `job.json` from `store` (falling back to the in-memory `job` only if reload fails) before updating `status`/`error`, so mid-run `clip_key` and `render_outcome` progress saved during the attempt is preserved.

3. **N9 & H3 — Harden `ServiceBusJobQueue` (`adapters/azure/job_queue.py`):**
   - Fix `attempt = (message.delivery_count or 0) + 1` so a `None` AMQP delivery_count never throws `TypeError` and leaks the lock.
   - Key `_in_flight` and `_renewers` by `str(message.lock_token)` (unique per delivery) instead of `f"{message_id}:{delivery_count}"`.
   - Pass an `on_lock_renew_failure` callback to `AutoLockRenewer` that logs the failure at ERROR level and signals a per-receipt `asyncio.Event` (or invokes a registered callback) so `RenderRunner` can abort a zombie render cleanly instead of silently clobbering `job.json` after lock loss.
   - Ensure `renewer.close()` is always awaited in `complete()` and `fail()` inside a `try/finally`.

4. **#8 — Add missing timeouts & move render semaphore INSIDE retry backoff:**
   - In `adapters/local/playwright_capture.py`: wrap `new_context`, `new_page`, `page.evaluate(_SEEK, ...)`, and `page.screenshot(...)` with explicit timeouts (e.g., `asyncio.wait_for(..., timeout=self._browser_timeout_ms / 1000)` on `evaluate`/`new_context`/`new_page`, and `timeout=self._browser_timeout_ms` on `screenshot`).
   - In `adapters/local/render_backend.py`: move `async with self._semaphore:` **inside** the tenacity retry callback (so retries release the semaphore while sleeping in exponential backoff, preventing one failing segment from starving all other segments).
   - In `mux/probe_duration.py`: add an explicit timeout (e.g., 30s) to `ffprobe` `proc.communicate()`, killing the process on timeout and raising `RenderFailed`.
   - In `render_inputs.py`: bound concurrent narration downloads (e.g., semaphore of 8) and add a per-file timeout so a hung Blob read cannot stall until the 80-minute deadline.

5. **N10 — Sort segments & throttle mid-run preview saves (`render_graph_run.py`):**
   - Ensure segments are sorted by `index` when assembling previews/final job.
   - Throttle preview `store.save(...)` calls during parallel `render_scene` completions (at most once every 2s, plus always on final node) to reduce SQL chattiness.
   - Clean up local `artifacts/_agent_run/{job_id}` scratch dir in a `finally` block after a job settles (unless `KEEP_RENDER_ARTIFACTS=true`), preventing disk leaks in `--loop` mode.

6. Write pytest unit tests for every fix above:
   - Cancel watcher throwing a transient storage error does NOT cancel a healthy render.
   - `settle_failure` reloads and preserves `clip_key`s written mid-run.
   - `ServiceBusJobQueue` handles `delivery_count=None`, unique `lock_token` receipts, and logs/signals on lock renewal failure.
   - `page.evaluate` timeout triggers `RenderFailed` rather than hanging indefinitely.
   - Semaphore is released during tenacity backoff sleep.

Run `pytest -q` and `ruff check` on all modified files.
```

---

## PR 0.5 — Safe Schema Evolution (`extra="ignore"`) & Config Hygiene (`videogen-api` + `videogen-agent`)

> **Why this PR MUST deploy to BOTH `videogen-api` and `videogen-agent` BEFORE PR 1.3:**
> Both repos currently set `extra="forbid"` on `VideoJob` and `Segment`. Changing both to `extra="ignore"` first guarantees that adding `last_error`, `attempt_count`, `heartbeat_at`, or `content_hash` in later PRs will NEVER break rolling deployments or rollbacks.

### Claude Code Prompt — Run in BOTH `videogen-api` AND `videogen-agent`

```text
We are preparing for zero-downtime cross-repo schema evolution and cleaning up dangerous config typos. Make these changes carefully:

1. **N1 — Relax `extra="forbid"` on persisted storage models ONLY:**
   - Locate `VideoJob` (`core/video_job.py`) and `Segment` (`core/models.py`) (and any nested persisted models stored inside `job.json`, such as `RenderOutcome`).
   - Change their Pydantic `model_config` from `extra="forbid"` to `extra="ignore"` and add an optional `schema_version: int = 1` field on `VideoJob`.
   - **IMPORTANT:** Do NOT relax `extra="forbid"` on LLM structured-output schemas (`block_schemas_*`, `scene_schemas`, `Outline`, etc.) or FastAPI HTTP request schemas! Only persisted `job.json` boundary models should ignore unknown future fields.
   - Add a unit test verifying `VideoJob.model_validate(...)` and `Segment.model_validate(...)` gracefully ignore an unknown future field (e.g., `{"future_field_v2": "ok"}`).

2. **#13 — Backward-compatible fixes for config typos (zero breaking change for existing infra):**
   - SMTP password (`config_email.py` and `config_secret_env.py`): support reading `SMTP_PASSWORD` first, falling back to legacy `SMTP_PAaSSWORD` with a deprecation warning (and optionally `SMTP_PASSWORD_SECRET_NAME` via Key Vault if that secret helper exists in the repo). Drop BOTH `SMTP_PASSWORD` and `SMTP_PAaSSWORD` in `config_secret_env.py`.
   - Storage container (`videogen-agent` `config.py`): read `AZURE_STORAGE_VIDEOS_CONTAINER` first, falling back to legacy `AZURE_STORAGE_VIDOES_CONTAINER` with a deprecation warning.
   - LLM concurrency (`videogen-agent` `config_llm.py`): read `LLM_MAX_CONCURRENCY` first, falling back to `AZURE_OPENAI_MAX_CONCURRENCY` if set.
   - `FRAME_BUDGET` (`videogen-agent` `worker.py`): make `FRAME_BUDGET` optional with a sensible default (since the agent never uses it at runtime—tiers arrive frozen from the API).

3. **Hygiene quick fixes:**
   - In `videogen-api`: strip the UTF-8 BOM from `api/outro_credit.py`; remove the duplicate `azure-keyvault-secrets` entry in `requirements.txt`; explicitly list `truststore` in `requirements.txt`.
   - In `videogen-agent`: delete the stray empty file `'2026-10-23'].name` at the repo root if present.
   - Add a complete `.env.example` (names + placeholder comments only, ZERO secrets) to the repo root matching every env var read by `config*.py`.

Run `pytest` and `ruff check` and verify all tests pass.
```
