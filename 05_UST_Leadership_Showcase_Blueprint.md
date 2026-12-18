# UST Leadership Showcase Blueprint: "Claude Motion" Polish + Azure DragonHD Voices

> **Hard Constraints Respected:**
> - **100% Existing Azure Subscription** — ZERO new vendor licenses, ZERO third-party voice/video SaaS subscriptions.
> - **100% UST Brand Compliant** — preserves UST palette tokens, Aptos typography, UST motif, UST logos/bumpers, brand illustration rules, and "Generated with AI" disclosures.
> - **Near-$0 Extra Cost** — ~$0.02 extra per 3-minute video (and **net lower** total cost once paired with LLM Prompt Caching & Model Tiering!).

---

## Why This Impresses Leadership

**Claude Motion** looks extraordinary not because it uses expensive diffusion video models, but because it uses **code-driven HTML/SVG/GSAP motion graphics** with crisp visual hierarchy, physics-based easing, camera focus, and pacing. **VideoGen already runs on HyperFrames + GSAP + Jinja + word-level timestamps** — you already have 80% of the exact same engine!

And for the "dull speech" problem: your existing **Azure AI Speech** subscription already includes **Azure DragonHD Neural Voices (`DragonHDLatestNeural`)** and **Multi-Talker HD (`en-Multitalker:DragonHDLatestNeural`)**, which use LLM-backed contextual prosody to automatically deliver warm, human, conversational intonation — while preserving `WordBoundary` events for VideoGen's exact animation sync!

---

## Pillar 1 — Fix "Dull Speech" Using Only Existing Azure Speech (~1.7¢ Extra / Video)

### What Changes
1. **Upgrade to Azure `DragonHDLatestNeural` voices:**
   - Standard Neural TTS (`~$15/1M chars`) reads every sentence with uniform cadence.
   - `DragonHDLatestNeural` (`~$22/1M chars` — only **~$0.055 vs $0.038** for a 3-minute video!) natively interprets semantic emotion, emphasis, and phrasing, and supports `WordBoundary` events natively.
   - Example voices to expose in `api/voices.py` (verify availability in your Azure Speech region via `list_voices` first):
     - `en-US-Ava:DragonHDLatestNeural` (warm, modern presenter — great default!)
     - `en-US-Andrew:DragonHDLatestNeural` (confident executive explainer)
     - `en-US-Emma:DragonHDLatestNeural` / `en-US-Brian:DragonHDLatestNeural`
     - Regional/multilingual HD variants supported in your Azure region.
2. **Add Optional "Two-Host Conversational Mode" (NotebookLM Feel, 100% Azure):**
   - Azure's `en-Multitalker:DragonHDLatestNeural` supports native `<mstts:dialog><mstts:turn speaker="ava|andrew">` SSML inside a single call — turning dry policy/architecture docs into engaging 2-person executive conversations!
   - *(Verify `WordBoundary` behavior on `MultiTalker` in your region; if `MultiTalker` emits sentence-only or omits word offsets, synthesize alternating turns with `Ava:DragonHDLatestNeural` + `Andrew:DragonHDLatestNeural` and stitch WAVs cleanly with 200 ms turn pauses so `word_marks` stay 100% exact!)*
3. **Rewrite `runtime_skills/house-style.md` & `scripting.md` for the Ear (Not the Page):**
   - Replace dense essay sentences with **spoken storytelling cadence**: crisp 8–14 word sentences, hook questions ("Why do 70% of migrations stall here?"), rhythmic contrast, and intentional SSML pauses (`<break time="300ms"/>` before big reveals).
   - Add a **UST Pronunciation Glossary** (`<sub alias="...">` / `<phoneme>`) in `adapters/azure/tts_provider.py` so internal acronyms, product names, and client terms are always pronounced crisply.

### Claude Code Prompt 1 — Run in `videogen-api` (Azure DragonHD Voice & Script Cadence Upgrade)

```text
We want to dramatically improve narration warmth and naturalness using ONLY our existing Azure AI Speech subscription (zero new vendors). Read `api/voices.py`, `adapters/azure/tts_provider.py`, `runtime_skills/house-style.md`, `runtime_skills/scripting.md`, and `core/usage_prices.json` first.

Make these clean, backward-compatible upgrades (preserving `core/` vendor-free rules and keeping all existing tests passing):

1. **Curate Azure DragonHD voices (`api/voices.py`):**
   - Add Azure HD Neural voices (`en-US-Ava:DragonHDLatestNeural`, `en-US-Andrew:DragonHDLatestNeural`, `en-US-Emma:DragonHDLatestNeural`, `en-US-Brian:DragonHDLatestNeural`, plus any region-supported DragonHD voices) to the curated voice list, marked with a clean display label (e.g. "Ava (HD Studio)") while retaining legacy neural voices for backward compatibility.
   - Update `core/usage_prices.json` with accurate per-million-character list pricing for `DragonHDLatestNeural` (~$22/1M chars) so `/jobs/{id}/usage` and `/admin/usage` stay accurate.

2. **SSML Pacing & Pronunciation Lexicon (`adapters/azure/tts_provider.py`):**
   - Support an optional pronunciation dictionary (config/project-level `pronunciation_glossary: dict[str, str]`, with safe regex word-boundary substitution into SSML `<sub alias="...">` tags, properly XML-escaped so SSML never breaks).
   - Convert natural pause markers or paragraph breaks (`\n\n` or `...`) into tasteful SSML `<break time="280ms"/>` tags so DragonHD breathes naturally between visual beats.
   - Keep `WordBoundary` event capture intact and verify `word_marks` offsets map cleanly back to the plain narration text (stripping SSML tags before offset mapping if needed).

3. **Spoken-Cadence Skill Pack Polish (`runtime_skills/house-style.md` & `runtime_skills/scripting.md`):**
   - Refine prompting guidance to favor short, vivid spoken sentences (avg 10–15 words), clear narrative hooks in Segment 0, conversational transitions ("Now look at what happens when..."), and natural pause rhythm — while keeping strict UST enterprise tone and factual grounding intact.

4. Add unit tests for SSML escaping, pronunciation `<sub alias>` substitution, break insertion, and voice catalog validation.
Run `SKIP_BROWSER_TESTS=1 pytest -q` and `ruff check` on modified files.
```

---

## Pillar 2 — "Claude Motion" Craftsmanship Inside Strict UST Branding ($0 Extra API Cost)

The secret to matching **Claude Motion** while staying 100% UST-branded is upgrading **five visual craft layers** inside your existing `rendering/templates/` + GSAP + HyperFrames pipeline:

1. **UST Motion Design Grammar (Strict Brand Compliance):**
   - **Colors:** Use *only* UST's approved brand tokens from `_tokens.html` / brand palette (high-contrast clean surfaces + a curated "UST Executive Dark" mode using UST's deep dark neutral + UST primary accent glow for leadership keynotes).
   - **Typography:** Keep **Aptos** strictly, but upgrade typographic hierarchy — big, confident display headlines (56–72 px, tight tracking `-0.02em`), crisp small uppercase eyebrow badges (`14 px`, `0.12em` tracking), generous whitespace (**30–40% breathing room** on canvas — never pack slides wall-to-wall with text!).
   - **Physics-based GSAP Easing:** Replace generic linear/fade-in tweens with crisp studio curves (`power3.out` for entrances, `power2.inOut` for camera moves, masked vertical clip-path reveals for headlines: `clipPath: "inset(0% 0% 100% 0%)" -> "inset(0% 0% 0% 0%)"`).
2. **Revive `CAMERA_PLANNING_ENABLED` (Virtual 2D GSAP Camera Rig):**
   - On multi-node diagrams (`flowchart`, `swimlane`, `timeline`, `grid`, `architecture`), smoothly zoom (`scale: 1.0 -> 1.35`) and pan the `.vg-camera` stage onto each active node right when the narrator speaks its anchor word (`word_marks`), dimming unfocused nodes to `opacity: 0.32` and adding a crisp UST-accent border highlight + subtle shadow elevation on the active node, then pulling back to `scale: 1.0` for the summary beat!
3. **Living Diagrams & Micro-Motion (Zero Frozen Frames):**
   - **Ambient UST Backdrop:** Very subtle, deterministic GSAP-animated low-contrast UST brand geometric grid / soft radial light drift (`opacity: 0.06–0.12`) so the canvas feels alive and modern without distracting from content.
   - **Self-Drawing SVG Connectors & Data Pulses:** Flowchart/architecture arrows draw themselves via `stroke-dashoffset` right before the target node reveals, with a tiny glowing UST-accent pulse dot gliding along active paths.
   - **Animated KPIs & Charts:** Numbers smoothly count up (`0 -> 94%`, `$0 -> $2.4M`) synced to speech; chart bars/lines animate smoothly on `power3.out` with staggered 80 ms offsets.
   - **Ken Burns Motion on `IMAGE_PANEL`:** Slow deterministic GSAP scale (`1.0 -> 1.07`) + gentle pan inside an `overflow: hidden` rounded frame so UST brand illustrations feel editorial and dynamic.
4. **Faster Visual Rhythm (4–7s Visual Beats, Shorter Segments):**
   - Tune `outline.md` / duration planner to favor punchier **15–20s segments** (or 2–3 distinct choreographed visual beats inside longer segments) so the viewer gets a fresh visual event every 4–7 seconds.
   - Upgrade transitions (`_transition_shape_wipe` / subtle directional slide-fade) so segments flow seamlessly like a single continuous presentation rather than abrupt PowerPoint cuts.
5. **Vision-LLM Aesthetic Guard (`core/visual_critic.py` — Uses Existing Internal Gateway):**
   - After `capture_storyboard`, send storyboard PNGs to your existing gateway Vision-LLM with a strict UST design rubric (text density, whitespace, hierarchy, alignment, readability). Auto-refine any cluttered segment *before* leadership ever sees it!

### Claude Code Prompt 2 — Run in `videogen-agent` & Sync Templates to `videogen-api` ("Claude Motion" UST Visual Upgrade)

```text
We want to elevate VideoGen's HTML/GSAP motion graphics to a crisp "Claude Motion" / executive keynote standard while strictly preserving UST branding (Aptos typography, UST color tokens, UST motif/logo, existing strict JSON schemas, VG-01 diagram security, and zero external network assets).

Read `rendering/compose.py`, `rendering/block_timing.py`, `rendering/anchors.py`, `rendering/templates/` (base layout, `_tokens*`, `_block_flowchart*`, `_block_timeline*`, `_block_grid*`, `_block_image_panel*`, chart/stat blocks), and `config_render.py` first.

Implement these deterministic GSAP upgrades:

1. **Revive `CAMERA_PLANNING_ENABLED` (`config_render.py` -> `GraphContext` -> `compose.py`):**
   - Wire `CAMERA_PLANNING_ENABLED` properly (default `true` for Tier 2 `ANIMATED`).
   - Wrap the main scene content in a `.vg-camera` stage (`transform-origin: center center; will-change: transform`).
   - For multi-item diagrams (`flowchart`, `timeline`, `grid`, `swimlane`), compute deterministic GSAP camera keyframes from each item's anchor timestamp (`word_marks`) and bounding slot coordinates: start wide (`scale: 1.0`), smoothly glide/zoom (`scale: 1.28`–`1.38`, `ease: "power2.inOut"`, `duration: 0.75`) to spotlight each active item while softening sibling items (`opacity: 0.35`), and return to `scale: 1.0` for the final 1.5s. Ensure nothing ever clips outside the safe caption zone.

2. **Studio-Grade Typography & Entrance Choreography:**
   - Upgrade headline/title reveals to smooth masked upward sweeps (`clipPath` + slight `y: 18 -> 0`, `ease: "power3.out"`) instead of flat opacity fades.
   - Upgrade card/item staggers to `power3.out` with soft elevation/depth tokens using existing UST brand CSS variables.
   - Add a subtle, deterministic GSAP ambient background layer (very soft UST-brand radial gradient drift / hairline grid motion, low contrast so text contrast stays >= WCAG AA).

3. **Living Diagrams, KPI Counters & Ken Burns Illustrations:**
   - Animate SVG connector paths (`stroke-dashoffset` line draw) + optional subtle flowing dot pulse along active connectors.
   - Animate numeric KPI/metric blocks with deterministic GSAP value count-up tweens tied to `window.__timelines` (so seeking to `t` always renders the exact deterministic number!).
   - On `IMAGE_PANEL`, apply a subtle deterministic Ken Burns motion (`scale: 1.0 -> 1.07`, gentle `x`/`y` drift inside `overflow: hidden`) across the segment duration.

4. **Security & Determinism Verification:**
   - Every animation MUST be registered on the paused GSAP timeline (`window.__timelines`) with zero `setInterval`/`requestAnimationFrame` clocks so HyperFrames deterministic seeking works frame-perfectly.
   - Keep `rendering/templates/` synced identically between `videogen-agent` and `videogen-api` so storyboard previews match final renders 1:1.
   - Run all existing template, frame-fit, anchor, VG-01 diagram injection, and `hyperframes lint/check` tests plus new tests verifying camera keyframes and `CAMERA_PLANNING_ENABLED=false` toggle.
```

---

## Pillar 3 — Subtle Corporate Sound Design ($0 Extra Cost, Pure FFmpeg)

Half of what makes GPT-6.3 Astra and Apple/Vox videos feel "immersive" is **subtle audio-visual feedback**.

### Design (`videogen-agent/mux/sfx_mix.py`)
1. Store 5 restrained, tasteful royalty-free/CC0 WAV micro-SFX in Azure Blob's `master` container under `sfx/`:
   - `sfx/title_swell.wav` (gentle warm chord/swell at Segment 0 opening)
   - `sfx/whoosh_soft.wav` (subtle airy transition between segments)
   - `sfx/pop_reveal.wav` (soft muted UI pop on key diagram node / card reveal)
   - `sfx/tick_metric.wav` (crisp subtle tick when a KPI metric locks in)
   - `sfx/chime_summary.wav` (warm subtle tone on recap/takeaway)
2. During `render_scene` (or `finalize`), read the segment's exact reveal timestamps from `still_plan.json` (already computed!). Cap SFX density at **max 1 subtle cue every 3–4 seconds** (so it feels polished, never noisy or cartoonish!) and mix at `-20 dB` to `-24 dB` under narration using FFmpeg `adelay` + `amix`.
3. Add an opt-out toggle `include_sfx: bool = True` (additive optional field on `VideoJob`, safe after PR 0.5!).

### Claude Code Prompt 3 — Run in `videogen-agent` (Deterministic Word-Synced SFX Mixing)

```text
Add subtle, deterministic micro-SFX mixing to `videogen-agent` (zero external APIs, pure FFmpeg + master Blob container). Read `mux/audio_mux.py`, `mux/mix_music.py`, `rendering/still_plan.py`, and `core/graph/nodes/render_scene.py` first.

1. Create `mux/sfx_mix.py`:
   - Accepts a segment's `narration.wav`, a list of typed cue events `(timestamp_ms, sfx_kind)` derived from `still_plan.json` (capped to at most 1 cue per 3.0 seconds so audio stays clean and executive), and local paths to optional SFX WAV files downloaded from `master` container `sfx/*.wav`.
   - If any SFX file is missing in `master`, gracefully skip it with a single debug log (never fail a render!).
   - Mixes SFX cues at `-21 dB` (`volume=0.09`) using FFmpeg `adelay` + `amix=normalize=0` onto the narration track before `audio_mux` (respecting the `600ms` lead-in offset).
2. Add optional `include_sfx: bool = True` to `VideoJob` (`extra="ignore"`).
3. Write pytest unit tests verifying: (a) cue throttling (<= 1 cue per 3s), (b) graceful no-op when `master` SFX assets are absent or `include_sfx=False`, (c) FFmpeg filter graph syntax and exact duration preservation.
Run `pytest -q` and `ruff check`.
```

---

## Pillar 4 — How to Demo This to UST Leadership (The "Before vs. After" Playbook)

Once Phase 0/1 stability + Pillars 1–3 are live in dev, structure a **5-minute leadership showcase** around one real UST topic (e.g., an internal GenAI offering, cloud modernization playbook, or onboarding module):

1. **Show a 45-second side-by-side "Before vs. After" clip** of the exact same UST topic:
   - *Before:* Legacy neutral voice, static slide-like boxes, hard cuts, silent visuals.
   - *After:* **Azure DragonHD voice** (or 2-host conversational Q&A), **UST-branded Claude Motion choreography** (virtual camera zooming through architecture diagrams, self-drawing connectors, animated KPI counters, Ken Burns brand illustrations), and **subtle micro-SFX**.
2. **Demo Live Edit + 20-Second Delta Re-Render:** Change one metric or bullet in Storyboard Review, hit approve, and show the updated MP4 finish in ~20 seconds instead of 8 minutes (reusing cached clips + `-c copy` concat).
3. **Show the `/billing` Cost Dashboard:** Highlight three executive punchlines:
   - **Zero new vendor licenses** — 100% inside UST's existing Azure subscription & Entra security boundary.
   - **100% UST Brand & Compliance Guarded** — strict brand templates, upload guardrails, zero data leaving Azure.
   - **Lower cost per video than v1** — Prompt Caching + Model Tiering + Delta Caching cut AI & compute costs while dramatically elevating production quality!
