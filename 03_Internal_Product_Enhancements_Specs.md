# Phase 2 & 3: Internal Enterprise Product Enhancement Specs (For Claude Code)

> **Product Lens:** VideoGen is an **internal enterprise L&D & technical explainer studio**.
> Skip external SaaS billing/multi-tenant white-labeling. Focus on the **5 highest-ROI enhancements** that make internal SMEs, instructional designers, and engineering/delivery teams choose VideoGen over generic slide decks or external avatar tools.

---

## Spec A — Content-Addressed Delta Segment Re-Rendering (Highest Immediate ROI)

**Why:** In internal training, 70% of work is *updating* existing videos when a policy, metric, or product workflow changes. Currently, reopening a storyboard clears all `clip_key`s (`render_graph_run.py:1832`) and re-renders every segment from scratch (5–10 min). Delta caching cuts single-segment edits down to **15–30 seconds** and cuts compute spend ~80%.

### Technical Design
1. **Pure hash function in `core/segment_fingerprint.py` (both `api` and `agent`):**
   - Compute deterministic `segment_render_hash(segment, *, fps, include_subtitles, template_version)` using canonical JSON (`sort_keys=True`) of:
     - `segment.scene` (dict)
     - `segment.tier.value`
     - `segment.duration_ms`
     - `segment.word_marks`
     - `segment.narration` (or SHA-256 of `narration.wav` bytes)
     - `fps`, `include_subtitles`, and a `TEMPLATE_VERSION` constant bumped when Jinja templates change.
2. **Cache storage key:** `{job_id}/clip_cache/{render_hash}.mp4` (in Blob Storage, videos container).
3. **Agent behavior (`render_scene.py` & `render_graph_run.py`):**
   - Do **not** blindly nuke reusable clips on reopen. Compute `h = segment_render_hash(...)`.
   - Before invoking Playwright/HyperFrames, check `await storage.exists(f"{job_id}/clip_cache/{h}.mp4")`.
   - **Cache hit:** Copy/download cached clip to local segment path, set `segment.clip_key = cache_key`, log `"segment %d: cache hit (%s)"`, emit SSE stage event with `cached: true`, and skip rendering completely!
   - **Cache miss:** Render normally, upload to `{job_id}/clip_cache/{h}.mp4`, and set `segment.clip_key`.
4. **UI indicator (`LiveProgress.jsx`):** Show a subtle `"Reused cached clip"` badge on unchanged segments so reviewers immediately feel the speed boost!

### Claude Code Prompt (Run in `videogen-agent`, then add UI badge in `videogen-ui`)
```text
Implement Content-Addressed Delta Segment Re-Rendering in `videogen-agent`:
1. Create a pure, vendor-free module `core/segment_fingerprint.py` with `TEMPLATE_VERSION = "v1"` and `segment_render_hash(segment, *, fps, include_subtitles, narration_sha256) -> str` returning a 16-char SHA-256 hex digest over canonical JSON of scene, tier, duration_ms, word_marks, narration_sha256, fps, include_subtitles, and TEMPLATE_VERSION.
2. In `core/graph/nodes/render_scene.py`, compute the fingerprint using the downloaded `narration.wav` bytes. Check if `{job_id}/clip_cache/{digest}.mp4` exists in `context.storage`.
   - On cache hit: skip compose/lint/check/render/mux, set `clip_key` to that cache key, and return the segment immediately (`finalize` already restores missing local clips from `clip_key`).
   - On cache miss: render & mux as usual, upload to `{job_id}/clip_cache/{digest}.mp4`, and set `clip_key`.
3. Add pytest tests verifying: (a) identical segment produces identical hash and skips `RenderBackend` on second run, (b) changing a single word in `scene`, toggling `include_subtitles`, changing `tier`, or changing `narration.wav` bytes invalidates only that segment's cache, (c) `finalize` restores cached clips cleanly.
```

---

## Spec B — Live Interactive HTML/GSAP Storyboard Preview + Direct Inline Editing

**Why:** Today reviewers inspect **one static PNG** per segment and must type free-text LLM feedback to fix a single typo. Yet VideoGen *already* generates self-contained HTML + GSAP timelines (`window.__timelines`) + `narration.wav`! Turning Storyboard Review into a **real-time interactive studio** eliminates guesswork and closes the UX gap with Gamma, Napkin AI, and Remotion.

### Technical Design
1. **API endpoints (`videogen-api`):**
   - `GET /jobs/{job_id}/segments/{index}/preview.html`: Composes the segment via `rendering/compose.py` with inline/relative asset URLs pointing through `/api/jobs/{job_id}/segments/{index}/preview-assets/{filename}` (same-origin authenticated, zero external CDN calls). Include a tiny 20-line `postMessage` bridge script listening for `{type: 'seek', seconds}` and calling `window.__timelines[id].seek(seconds)`.
   - `PATCH /jobs/{job_id}/storyboard/segments/{index}/scene`: Validates an edited `ComposedScene` payload against the strict Pydantic block schemas, saves it, bumps `storyboard_version`, and returns the updated `VideoJob` (zero LLM cost!).
   - `PUT /jobs/{job_id}/storyboard/order`: Reorders segments (updates `index`), deletes or duplicates a segment, or overrides `segment.tier` (`STATIC`/`REVEAL`/`ANIMATED`) during `AWAITING_STORYBOARD_APPROVAL`.
   - **Pronunciation Glossary (Project-level):** Add `pronunciation_glossary: dict[str, str]` on `Project` (e.g., `{"UST": "U S T", "PyODBC": "pie O D B C"}`), applied automatically as SSML `<sub alias="...">` tags inside `adapters/azure/tts_provider.py` during narration synthesis!
2. **UI Studio (`videogen-ui`):**
   - In `StoryboardReview`: replace the static PNG card with a toggleable **Live Preview (`<iframe sandbox="allow-scripts">` synced via `requestAnimationFrame` to `<audio src="/api/jobs/{id}/segments/{i}/audio">`)** + Play/Pause/Scrub bar.
   - Add a **Quick Edit Drawer** next to the preview for editing block headlines, bullets, labels, chart values, and code blocks directly (hitting `PATCH .../scene` with instant iframe reload — no waiting 15s for an LLM!).
   - Wire `@dnd-kit` (already in `package.json`!) to let users drag-reorder segments in the storyboard strip, delete unwanted segments, and toggle each segment's Render Tier (`STATIC` / `REVEAL` / `ANIMATED`).
   - Add **Source Citations badge** per segment by persisting `(asset_id, filename, page_or_slide)` from `source_context.py` onto `Segment.source_refs: list[SourceRef]`.

---

## Spec C — One-Click Multi-Language Video Localization

**Why:** Global organizations (like UST across US/EU/India/LATAM/APAC) produce training once in English and need localized versions fast. Because VideoGen separates structured scene JSON from HTML/CSS rendering, translating a video produces **pixel-crisp localized charts, flowcharts, labels, and synced voices**—far cleaner than pixel-inpainting dubbing tools.

### Technical Design
1. **API endpoint:** `POST /jobs/{job_id}/translate` accepting `{target_language, target_voice, preserve_terms: list[str]}` (requires `status == SUCCEEDED` or `AWAITING_STORYBOARD_APPROVAL`).
2. **Localization pipeline (`core/localization.py`):**
   - Clones the source job into a new `VideoJob` with `source_job_id = parent.job_id`, preserving all uploaded/generated `ImageRef.storage_key`s, layout structure, block types, and visual motif.
   - Runs a strict structured-output LLM translation pass over each segment's `narration` + user-visible text fields in `scene` (preserving `preserve_terms` like product names/acronyms, code syntax, and diagram IDs).
   - Runs `synthesize_segment` (Azure Neural TTS in `target_voice`) to **re-measure exact `duration_ms` and `word_marks`** in the target language!
   - Re-maps anchor phrases and lands at `AWAITING_STORYBOARD_APPROVAL` (or auto-approves into render queue).
3. **UI (`JobResult.jsx`):** Add a **"Translate Video"** button in the finished studio header with language + neural voice picker (reusing existing `VoiceLanguagePicker`), linking sibling localized versions together on the project card!

---

## Spec D — Internal Team Workspaces (`dbo.user_groups`), SME Review & Approval Audit

**Why:** `dbo.user_groups` already exists for billing rollups, yet projects/jobs are strictly single-owner (`owner_id = oid`). In real enterprise L&D, an Instructional Designer creates the draft, an SME reviews/comments, and a Lead approves.

### Technical Design
1. **Workspace Visibility (`Project.visibility: "private" | "group"`):**
   - When `visibility == "group"`, any active user in the same `dbo.users.group_id` can view projects, play videos, and leave per-segment review comments; owners and `group_admin`/`superadmin` can edit and approve.
   - Keep `owner_id` on storage keys unchanged (no massive Blob migration needed!) — enforce group membership checks via a relational `dbo.projects` / `dbo.jobs` lookup table (see Spec E).
2. **Per-Segment Review Comments & Approval Audit:**
   - Add `POST /jobs/{job_id}/storyboard/segments/{index}/comments` (`author_username`, `body`, `resolved`, `created_at`).
   - Record immutable `approval_audit: {approved_by, approved_at, storyboard_version}` on `VideoJob` when `POST /storyboard/approve` succeeds.
3. **UI:** Add a "Share with my team" toggle in Project Settings, a collapsible Comments thread per segment in `StoryboardReview`, and show "Approved by <name> on <date>" in `JobResult`.

---

## Spec E — Horizontal Scale, Hybrid SQL, LLM FinOps & LMS Modernization

Execute these progressively as internal adoption grows:

### E1. Scale `videogen-api` Beyond 1 Replica + Hybrid SQL
1. Introduce **Alembic** migrations (delete destructive `DROP TABLE` in `sql/schema.sql` and disable runtime auto-DDL in `SqlDocuments`).
2. Add relational index tables while keeping nested `segments`/`scenes` as JSON payload columns:
   - `dbo.jobs` (`job_id PK`, `owner_id`, `group_id`, `project_id`, `status`, `storyboard_version`, `heartbeat_at`, `row_version`, `updated_at`, `payload_json`)
   - `dbo.usage_events` (`id`, `job_id`, `owner_id`, `group_id`, `stage`, `model`, `kind`, `units`, `cost_usd`, `created_at`) — replaces Python JSON rollups in `/admin/usage`.
   - `dbo.job_events` (append-only stage events table) — replaces `LocalEventChannel` so multiple API replicas can stream SSE reliably with zero new Azure services!
3. Move `build_script_graph` + `build_storyboard_graph` onto a Service Bus prep queue (or background worker replica) so `videogen-api` restarts never kill in-flight generations.
4. Add Azure Blob Lifecycle rules (expire intermediate segment blobs after 30–60 days while retaining `tag: artifact=final`) and a scheduled SQL cleanup pruning `dbo.lg_checkpoints` older than 14 days.

### E2. LLM FinOps (Cut Per-Video AI Spend by 40–60%)
1. **Prompt caching:** Place static `house-style.md` + `scene-authoring.md` + shared source grounding at the start of system messages so OpenAI/Anthropic prefix caching triggers across all 20–40 `author_scene` calls per video.
2. **Tiered model routing (`config_llm.py`):** Support `FAST_MODEL` (e.g., GPT-4o-mini / Claude Haiku) for `greeting`, `signoff`, `video_title`, `annotation_author`, `TEXT_PANEL`, and `guardrail`; reserve `MODEL` (frontier) for `outline`, `plan_visuals`, and complex visual diagrams (`flowchart`, `swimlane`, `chart`).
3. **Monthly group budgets:** Add soft-alert / hard-cap monthly USD limits per `dbo.user_groups` row surfaced in `/billing`.

### E3. Modern LMS & Accessibility Upgrades
1. **WebVTT (`.vtt`) + Interactive Transcript:** Generate `final.vtt` alongside `final.srt` in `mux/subtitles.py` (native HTML5 `<track>` compatibility), and render a clickable synced transcript panel beside `VideoPlayer`.
2. **SCORM 2004 + xAPI + In-Video Quizzes:** Embed lesson comprehension questions as interactive pause-points inside the exported player and report scores/completion to your corporate LMS via SCORM 2004 / xAPI.
3. **Re-enable Contrast Validation:** Remove `--no-contrast` from `hyperframes check` (with calibrated thresholds) so generated videos meet WCAG 2.1 AA contrast automatically.
4. **Offline Local Dev Profile:** Wire existing unused adapters (`DiskStorage`, `LocalJobQueue`, `OutboxEmailSender`, SQLite checkpointer, `APP_ENV=local` mock auth refused in Azure) into a `docker-compose.local.yml` so developers never test against shared dev queues.

---

## Spec F — Upgrading Video Quality From "Static Slides" to Immersive & Cinematic (Closing the Gap With Gemini Veo & GPT-6.3 Astra)

**Why VideoGen currently feels static compared to Gemini Cinematic Video Overviews (Gemini + Nano Banana + Veo 3) and GPT-6.3 Astra:**
1. **Slow visual cadence:** Segments run ~28 seconds on a single fixed slide layout (`SINGLE`/`GRID`), whereas immersive explainers shift visual focus or camera framing every **4–7 seconds**.
2. **Zero camera motion:** `CAMERA_PLANNING_ENABLED` is in `.env` but currently unused—elements fade in once and sit completely frozen while the narrator talks.
3. **Abrupt cuts & flat stills:** `concat_segments` hard-cuts between segments, `STATIC`/`REVEAL` tiers hold frozen PNGs, and AI illustrations sit motionless inside rectangular cards.
4. **Flat sound design:** Neutral monotone TTS + one flat music track + zero transition/reveal sound effects (SFX).
5. **No visual self-critique:** `hyperframes check` checks overlap/bounds, not aesthetics or visual storytelling quality.

**Strategic Principle:** Do **not** abandon HyperFrames for pure pixel-generation (pure Veo/Sora still garbles text, breaks architecture diagrams, and prevents instant editing). Instead, upgrade VideoGen into a **Hybrid Cinematic Motion Studio** across **4 progressive levels**—Levels 1 and 2 require **zero new AI models** and already yield a massive visual leap!

### Level 1 — Cinematic Motion & Virtual Camera Rig Inside Existing HyperFrames/GSAP (Zero New Models)
1. **Revive `CAMERA_PLANNING_ENABLED` (GSAP 2D Virtual Camera):**
   - Wrap the scene stage in a transformable camera container (`<div class="vg-camera">`) controlled by GSAP `scale`, `x`, `y` keyframes synced to `word_marks`.
   - For multi-node blocks (`flowchart`, `swimlane`, `timeline`, `grid`, `architecture`), automatically generate a **camera path**: start on full overview (2s) → smoothly zoom (`1.35x–1.6x`) and pan onto each node as the narrator speaks its anchor phrase (dimming inactive nodes to `opacity: 0.35` with a soft accent glow on the active node) → pull back to full overview at the end.
2. **Continuous Living Micro-Motion ("Nothing Is Ever 100% Frozen"):**
   - **Ambient depth backgrounds:** Subtle animated gradient meshes, soft parallax dot-grids, or gentle drifting geometric light orbs behind every scene (CSS/GSAP transforms driven deterministically by timeline time `t`).
   - **Living diagrams & data:** Animate SVG connector lines with `stroke-dashoffset` drawing + tiny glowing data-packet pulses traveling along flowchart edges; animate KPI numbers counting up smoothly; animate bar/line charts growing smoothly on reveal (`power3.out` easing, never linear).
   - **Ken Burns motion on Tier 0/1 & `IMAGE_PANEL`:** Even on cheap `STATIC`/`REVEAL` segments, apply a gentle 1.0 → 1.07 slow zoom/pan (via GSAP or FFmpeg `zoompan` / smooth crop) so images feel documentary-style rather than PowerPoint-like.
3. **Multi-Beat Visual Pacing (4–7 Second Visual Beats Inside Each Segment):**
   - Extend `ComposedScene` (additive optional field `beats: list[VisualBeat] = []`) so a 25-second segment can sequence **2–3 distinct visual beats** synced to `word_marks` (e.g., *Beat 1:* bold kinetic typography hook [4s] → *Beat 2:* animated diagram / illustration walk-through [15s] → *Beat 3:* high-contrast key takeaway stat [6s]).
4. **Fluid Transitions & Visual Style Presets ("Director Modes"):**
   - Wire clean 0.3–0.4s choreographed transitions (`shape_wipe`, smooth zoom-through, directional slide, or FFmpeg `xfade` dissolve for cross-segment flow—keeping `-c copy` fast path for hard-cut/instant drafts and `xfade` / wipe overlays for polished final exports).
   - Add 3–4 selectable **Director Presets** (while staying on-brand): *Executive Editorial (Vox-style kinetic type & crisp light surfaces)*, *Dark Tech Cinema (high-contrast dark canvas, luminous diagrams, glass depth)*, *Warm Illustrated Story (full-bleed illustrations + floating narrative overlays)*, and *Classic Corporate*.

### Level 2 — Sound Design & Expressive Voice Choreography (Zero New Infrastructure)
1. **Word-Mark-Synced Micro-SFX (`mux/sfx_mix.py`):**
   - Bundle 6–8 subtle, studio-grade royalty-free SFX WAVs in the `master` container (`whoosh_soft.wav`, `pop_reveal.wav`, `tick_stat.wav`, `chime_takeaway.wav`, `swell_title.wav`).
   - During `render_scene` / `finalize`, read the segment's exact reveal timestamps (`still_plan.json` + transition instants) and mix subtle, low-volume (-18 to -24 dB) SFX hits at exact millisecond offsets via FFmpeg `adelay` + `amix`.
2. **Expressive Narration & Two-Host Mode:**
   - Enable Azure Neural SSML `<mstts:express-as>` styles (`narration-professional`, `friendly`, `excited` for hooks), dynamic pauses (`<break time="350ms"/>`), and `<emphasis>` on key anchor words.
   - Add an optional **Two-Voice Conversational Explainer mode** (Host asks a crisp framing question → Expert explains with the visual diagram), proven by NotebookLM to dramatically increase watch-through retention.

### Level 3 — Hybrid Generative Video B-Roll (The "Gemini Veo" Secret Sauce)
1. **New `VideoClipProvider` Port (`interfaces/video_provider.py`):**
   - Follow VideoGen's exact Ports & Adapters pattern: add `VideoClipProvider.animate_image(image_bytes, motion_prompt, duration_s=5) -> bytes` backed by an **Image-to-Video (I2V)** model routed through your internal LiteLLM / Azure AI Foundry gateway (e.g., **Veo 3**, **Sora 2**, or self-hosted open-weight **Wan 2.2 / LTX-2.5**).
2. **Selective Hero Animation (Control Cost & Keep Text Crisp):**
   - Animate only **2–4 key hero visuals per video** (the opening 5s hook, major section openers, or abstract conceptual metaphors)—turning your already-generated brand illustrations (`generate_images.py`) into living 5-second motion loops!
   - Embed the resulting MP4 clip directly inside HyperFrames `<video>` layers (deterministic frame-seeking via `video.currentTime = t % duration`) behind crisp HTML/GSAP titles, callouts, and kinetic captions!
   - **Automatic graceful fallback:** Just like `generate_images.py`, if `VideoClipProvider` is disabled or fails, seamlessly fall back to Level-1 Ken Burns animated still—never failing the job.
3. **Also support Uploaded Screen Recordings (`VIDEO_PANEL` block):** Let internal engineers upload a 10–20s MP4 software/UI screen recording and frame it inside an animated device mockup with word-synced zoom callouts!

### Level 4 — Vision-LLM Creative Critique Loop & Bespoke Motion Diagrams (The "GPT-6.3 Astra" Edge)
1. **Automated Aesthetic QA (`core/visual_critic.py`):**
   - After `capture_storyboard`, optionally send the captured PNGs (or keyframe filmstrip) to a multimodal Vision-LLM (via your existing `LLMProvider.generate(..., images=[...])`!) with a strict rubric scoring visual hierarchy, whitespace balance, text density, contrast, and diagram clarity (1–5). Auto-reauthor any segment scoring `< 3.5` *before* the human reviewer even sees it.
2. **Bespoke Declarative SVG Scene Block (`CUSTOM_MOTION_SVG`):**
   - For abstract conceptual segments where standard card grids fall short (like 3Blue1Brown or Kurzgesagt visuals), allow the LLM to author a strict, sanitized declarative SVG + GSAP keyframe spec (validated by an SVG allow-list sanitizer—no `<script>`, no external `<image href>`, no event handlers—plus `hyperframes check` + Vision-LLM check).

### Starter Claude Code Prompt — Level 1 Motion Upgrade (Run After Phase 1)
```text
We want to make VideoGen's rendered videos feel significantly more dynamic and immersive (Vox / Kurzgesagt motion-graphics feel) using our existing Jinja + GSAP + HyperFrames stack, with zero new AI models required.

Read `rendering/compose.py`, `rendering/block_timing.py`, `rendering/templates/` (base layout, `_block_flowchart`, `_block_timeline`, `_block_grid`, `_block_image_panel`), and `config_render.py` first.

Implement Level 1 Cinematic Motion (keeping `core/` vendor-free and all existing tests green):
1. **Revive `CAMERA_PLANNING_ENABLED`:** Wire it properly through `config_render.py` -> `GraphContext` (default `true` for Tier 2 `ANIMATED`). Add a `.vg-camera` GSAP transform wrapper around the stage in the base HTML layout. For multi-item diagrams (`flowchart`, `timeline`, `grid`), generate deterministic GSAP camera zoom/pan keyframes (`scale` 1.0 -> 1.32 -> 1.0) synced to each item's `word_marks` anchor timestamp, softly dimming inactive items (`opacity: 0.38`) and highlighting the active item.
2. **Continuous ambient depth & micro-motion:** Add a subtle, deterministic GSAP-driven background layer (soft animated radial gradient drift / low-contrast parallax grid) so no frame is completely frozen, add SVG `stroke-dashoffset` line-draw animations on flowchart connectors, and add smooth number count-up tweens for KPI/stat blocks.
3. **Ken Burns on `IMAGE_PANEL`:** Apply a subtle deterministic GSAP scale (`1.0 -> 1.08`) + slow pan on image panels (clipped cleanly with `overflow: hidden`) so AI illustrations feel alive instead of pasted slides.
4. **Deterministic tests:** Add pytest tests verifying generated HTML includes `.vg-camera` keyframes when `camera_planning_enabled=True`, respects `camera_planning_enabled=False`, and passes `hyperframes lint` / existing diagram script-injection security tests (VG-01).
```
