# VideoGen Takeover: Day-1 Diagnostic Runbook & Master Sequence

> **Context:** Internal enterprise L&D / explainer video tool (`videogen-api`, `videogen-agent`, `videogen-ui` + Azure Infra).
> **Strategy:** **Stabilize first** (unblock stuck dev renders, close P0 security leaks, get CI green) → **Scale & harden** → **Ship high-ROI internal product enhancements**.
> **How to use this kit on your office laptop:** Copy the `claude_handover_kit/` folder to your office machine. Run the Day-1 diagnostics below first, then feed each PR prompt in `01_Phase0_*`, `02_Phase1_*`, and `03_Internal_Product_*` to **Claude Code** one PR at a time in the exact order shown.

---

## 1. Day-1 Diagnostics (First 60 Minutes on the Office Laptop)

Before changing a single line of code, confirm the exact live state of the **dev** Azure environment so you fix confirmed root causes instead of guessing.

### Check 1 — Confirm H1 (Why Dev Renders Are Stuck in `Queued` Since VG-08)

Run these Azure CLI checks against your **dev** resource group (replace `<RG>`, `<AGENT_JOB>`, `<API_APP>`, `<SB_NS>`, `<SB_QUEUE>`):

```bash
# 1. List recent Container Apps Job executions for videogen-agent
az containerapp job execution list \
  --name <AGENT_JOB> \
  --resource-group <RG> \
  --query "[0:10].{name:name, status:properties.status, start:properties.startTime, end:properties.endTime}" \
  -o table

# 2. Check agent logs (Log Analytics / container logs) for sandbox, SMTP, or lock errors
# Look specifically for:
#   - "launching the browser with its sandbox on (VG-08)"
#   - "No usable sandbox" / "CLONE_NEWUSER" / "Failed to move to new namespace"
#   - "SMTP_PAaSSWORD is not set"
#   - "MessageLockLostError"
az containerapp job logs show \
  --name <AGENT_JOB> \
  --resource-group <RG> \
  --tail 200

# 3. Inspect current env vars & timeout on videogen-agent job
az containerapp job show \
  --name <AGENT_JOB> \
  --resource-group <RG> \
  --query "{replicaTimeout:properties.configuration.replicaTimeout, env:properties.template.containers[0].env[].{name:name, value:value, secretRef:secretRef}}" \
  -o json

# 4. Check videogen-api env vars too (does api ALSO have VG-08 sandbox enabled?)
az containerapp show \
  --name <API_APP> \
  --resource-group <RG> \
  --query "properties.template.containers[0].env[].{name:name, value:value, secretRef:secretRef}" \
  -o table
```

### Check 2 — Inspect Service Bus Queue Settings & Dead-Letter Queue (DLQ)

```bash
# Check maxDeliveryCount, lockDuration, and current active vs dead-letter message counts
az servicebus queue show \
  --resource-group <RG> \
  --namespace-name <SB_NS> \
  --name <SB_QUEUE> \
  --query "{maxDeliveryCount:maxDeliveryCount, lockDuration:lockDuration, activeCount:countDetails.activeMessageCount, dlqCount:countDetails.deadLetterMessageCount}" \
  -o json
```

**What to verify:**
* Is `maxDeliveryCount <= MAX_RETRIES` (e.g., `1`)? If so, every single abandoned message dead-letters immediately while `job.json` stays `QUEUED`!
* Is `replicaTimeout` on `<AGENT_JOB>` shorter than `RENDER_DEADLINE_S` (default `4800` s = 80 min)? `replicaTimeout` must be **greater than** `RENDER_DEADLINE_S + 120` s (e.g., `5400` s), or Container Apps kills the container with SIGTERM before `RenderTimedOut` can mark the job `FAILED`.
* Is `ENABLE_EMAIL_NOTIFICATIONS=true` set on `<AGENT_JOB>` without `SMTP_PAaSSWORD`? That fails startup before any message is claimed.

### Check 3 — Inspect `videogen-ui` Runtime Config & Git Hygiene

```bash
# Check whether AUTH_URL, LOG_LEVEL, and targetPort are configured on videogen-ui
az containerapp show \
  --name <UI_APP> \
  --resource-group <RG> \
  --query "{targetPort:properties.configuration.ingress.targetPort, env:properties.template.containers[0].env[].{name:name, value:value, secretRef:secretRef}}" \
  -o json

# Locally in videogen-ui repo: verify if package-lock.json is tracked despite .gitignore
cd /path/to/videogen-ui
git ls-files package-lock.json
```

### Check 4 — Baseline Local Repo Health (Run in Each Repo)

```bash
# videogen-api
cd /path/to/videogen-api
SKIP_BROWSER_TESTS=1 pytest -q
ruff check . --statistics

# videogen-agent
cd /path/to/videogen-agent
pytest -q
ruff check . --statistics

# videogen-ui
cd /path/to/videogen-ui
npm run lint
npm run build
```

---

## 2. Master Execution Order (Respect Deployment Dependencies!)

Follow this exact PR order so cross-repo contracts never break during rolling deployments:

| Order | PR ID | Repo(s) | Goal | Deploy Dependency |
|---|---|---|---|---|
| **1** | **PR 0.1** | `infra` + `agent` + `api` | Unblock dev renders (`RENDER_BROWSER_SANDBOX=false`, `--disable-dev-shm-usage`, `MaxDeliveryCount=6`, `replicaTimeout >= 5400`, `--self-test`) | None — do **Day 1** |
| **2** | **PR 0.2** | `ui` | Close P0 BFF/Auth leaks (`accessToken` out of client session, strip debug log, tighten proxy headers/auth, fix SSE `awaiting_storyboard_approval`) | None — independent |
| **3** | **PR 0.3** | `api` | Close P0 API security & settlement bugs (enforce `dbo.users` gate on all routes, redact `_as_curl`, wrap approve SMTP + outro-credit ordering, fix `job_failure` stale snapshot, guard LLM `choices[0]` & `ValidationError`, PyJWT `leeway=30`) | None — independent |
| **4** | **PR 0.4** | `agent` | Fix silent render bugs (cancel-poll exception bug, stale snapshot wiping `clip_key`s, `delivery_count or 0` & `lock_token`, explicit timeouts on `page.evaluate`/`ffprobe`, semaphore inside retry backoff, `on_lock_renew_failure`, Dockerfile:55 whitespace) | None — independent |
| **5** | **PR 0.5** | `api` + `agent` | Config cleanup (`SMTP_PAaSSWORD` compatibility, `VIDOES` fallback, `LLM_MAX_CONCURRENCY`) + **switch persisted `VideoJob`/`Segment` to `extra="ignore"` + `schema_version`** | **MUST deploy to both repos BEFORE PR 1.3 adds `last_error` / `attempt_count`!** |
| **6** | **PR 1.1** | `ui` | Make UI CI green (`package-lock.json`, Vitest + RTL, `npm test`), add Next.js `proxy.js` middleware + `AUTH_URL` + CSP/HSTS + single-flight refresh + `standalone` Dockerfile | After PR 0.2 |
| **7** | **PR 1.2** | `api` + `agent` | Make Python CI real & green (full pytest + `pytest-timeout`, ruff fixes, `pypdf >= 6.21.4`, Docker `--self-test` smoke test, immutable image promotion, remove PII in `sql/add_user.sql`, commit `docs/` & `.env.example`) | After PR 0.3–0.5 |
| **8** | **PR 1.3** | `agent` + `api` + `infra` | Hardened settlement (`last_error`, `attempt_count`), retry consolidation, DLQ sweeper job, Tier-2 Chrome egress blocking, upload byte limits, FFmpeg `-c copy` fast concat + `-movflags +faststart` + silent-bumper handling | **After PR 0.5 is live in both repos** |
| **9** | **Phase 2 & 3** | All | **UST Leadership Showcase (`05_UST_Leadership_Showcase_Blueprint.md`: Azure DragonHD voices + "Claude Motion" UST GSAP choreography + micro-SFX)**, Delta re-rendering (Spec A), Live HTML/GSAP storyboard preview + inline editing (Spec B), 1-click localization (Spec C), `group_id` team workspaces (Spec D), API multi-replica & LLM FinOps (Spec E) | After Phase 1 CI is green |

---

## 3. Rules for Working With Claude Code on These Repos

Always start a new Claude Code session per PR (or `/clear` between PRs) and remind Claude of the repo's invariants:
1. **`core/` stays 100% vendor-free** (no `adapters.`, `azure`, `openai`, `playwright`, or `os.environ` imports).
2. **Only `config*.py` names concrete adapter classes**; only entrypoints read env vars.
3. **Never touch `extra="forbid"` on LLM schemas or HTTP request bodies** — only relax it on persisted storage models (`VideoJob`, `Segment`).
4. **Never log tokens, cookies, connection strings, or API keys** at any log level.
5. **Write regression tests for every bug fixed** and run `ruff check` + `pytest` (or `npm run lint` + `npm test`) before committing.
