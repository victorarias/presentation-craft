---
name: presentation-craft
description: Design and build audience-facing technical presentations (live interactive HTML slide decks) and local 1920x1080 MP4 demo, launch, or story videos with HyperFrames or Three.js. Use when the user asks to create a presentation, slide deck, talk visuals, live demo deck, demo or launch video, product walkthrough video, HyperFrames video, or Three.js motion-graphics explainer video. Do not use for personal explainers, static HTML reading pages, architecture diagrams, or prose explanations meant to help the user understand a topic rather than present it to an audience.
---

# Presentation craft

Build presentations and explainer videos that feel authored, memorable, and alive. Keep four layers cleanly separated so story, visual style, and delivery runtime never bleed into each other:

1. **Story and dramaturgy** ([references/storytelling.md](references/storytelling.md)): beat sheet, tonal register, reading-speed budgets, diegetic artifacts vs. non-diegetic commentary, and takeaway hierarchy.
2. **Look development (lookdev)** ([references/styles.md](references/styles.md)): selectable palette, typography, shading, and surface mood, independent of story and renderer.
3. **Video production pipeline** ([references/video-production.md](references/video-production.md)): shared across all MP4 formats (style frames, animatic/blocking pass, picture lock, relative-duration timelines, deterministic `f(frame)` rendering, audio spotting, and decode QA).
4. **Delivery backends**:
   - **Live HTML deck** ([references/live-html-deck.md](references/live-html-deck.md)): single self-contained offline 16:9 browser presentation for live talks (`3-5 min`).
   - **HyperFrames video** ([references/hyperframes-video.md](references/hyperframes-video.md)): local HTML/CSS/GSAP/Canvas 1080p MP4 via `npx hyperframes` (`60-120s` UI, code, and diagram walkthroughs).
   - **Three.js video** ([references/threejs-video.md](references/threejs-video.md)): local WebGL 3D + DOM/SVG 1080p MP4 via Playwright + FFmpeg (`2-4 min` narrative stories built around a spatial 3D metaphor).

## 1. Work in four stages (never skip straight to final production)

Read existing project files and source evidence first so you only ask what the user must decide.

### Stage 1: Agree the beat sheet and register
Load [references/storytelling.md](references/storytelling.md). Align on:
1. **Delivery backend and budget**: Live HTML deck (`3-5 min`), HyperFrames video (`60-120s`), Three.js video (`2-4 min`), or a paired deck + video from one shared beat sheet.
2. **Audience, takeaway, and tonal register**: What the audience already knows, the single shift in thinking you want, and whether the register is **straight / analytical**, **deadpan / candid**, or **launch / celebratory**.
3. **Beat sheet and honest evidence**: The major story turns, starting from what genuinely works today rather than a strawman, anchored in real metrics, logs, code, transcripts, or UI screens.
4. **Audio mode (video only)**: Default to **visual-first** (shaped instrumental bed or beat-locked programmatic score); offer **voiceover + synced SFX** when spoken narration is essential.

### Stage 2: Lock lookdev with style frames
Load [references/styles.md](references/styles.md).
1. **Pick one lookdev style**: Propose 2 to 3 fitting styles from the table below (recommended default first) and commit fully to one palette, typography, and motion mood.
2. **Design one or two signature visual metaphors**: Spatial transformations, in-place artifact mutations, or live-workspace reveals tailored to the story rather than generic slide templates.
3. **Prove the look on style frames**: Before animating a full timeline, verify `2-4` full-resolution stills using real copy (opening frame, key metaphor, and one dense artifact or takeaway frame) so contrast, wrapping, and hierarchy are locked early.

### Stage 3: Block, lock picture, and build
Load the backend reference for your chosen format (plus [references/video-production.md](references/video-production.md) for any MP4):
- **Live HTML deck**: [references/live-html-deck.md](references/live-html-deck.md) + starter [references/templates/live-deck-starter.html](references/templates/live-deck-starter.html).
- **HyperFrames video**: [references/hyperframes-video.md](references/hyperframes-video.md) + starter [references/templates/hyperframes-starter/index.html](references/templates/hyperframes-starter/index.html).
- **Three.js video**: [references/threejs-video.md](references/threejs-video.md).

For videos, iterate on a rough **animatic / blocking pass** (or 30-40s slice) until timing and copy reach **picture lock**, then finalize audio **spotting** and the **polishing pass** before encoding the full-length MP4.

### Stage 4: Verify before sharing
Run both visual and runtime checks before handing any output to the user:
1. **Inspect resting and mid-transition frames** (plus full-resolution stills of dense text and margin-note frames). Catch clipped borders, misaligned connectors, text collisions, ghosting, or low-contrast transitions before the user sees them.
2. **Check contrast and reading budgets**: Confirm composited contrast stays `>= 4.5:1` across resting and transition states, and text holds meet the reading budget in [references/storytelling.md](references/storytelling.md).
3. **Verify factual and privacy boundaries**: Confirm every displayed number has a real source, colleagues are anonymized where appropriate, and zero secrets, private hosts, or customer records appear on screen.
4. **Run backend-specific gates**:
   - **Live HTML deck**: offline `file://` load, keyboard navigation, reload hash persistence, timer cancellation on rapid advance, `?still` / `?flat` / `prefers-reduced-motion`, headless `1600x900` and `1280x720` screenshots.
   - **HyperFrames video**: `npx hyperframes check` (`ok: true`, `0` warnings), mid-transition keyframes, and [video-production.md](references/video-production.md) audio/decode QA.
   - **Three.js video**: contact board + native `1920x1080` stills before full encode, 30fps overlap/margin/browser-error checks, `ffmpeg -v error -xerror` full decode, post-shader text sharpness check, and [video-production.md](references/video-production.md) audio/immutability QA.
5. **Refine on feel with the user**: Share a local preview URL or versioned MP4, gather pacing and clarity feedback, and iterate cleanly without overwriting prior approved cuts.

## 2. Selectable lookdev styles

Load [references/styles.md](references/styles.md) in Stage 2 for full palettes, typography, and signature techniques:

| Style | Visual arc and mood | Best for |
| --- | --- | --- |
| **Contrast Reveal** | Crisp light mundane opening dropping into deep obsidian with luminous accents and subtle depth | Architecture shifts, technical breakthroughs, launch demos with a before/after twist |
| **Warm Editorial** | Warm newsprint paper alternating with deep charcoal slate, display serif + monospace data annotations | Operational walks, postmortems, metric investigations, executive briefings |
| **Swiss Technical** | Matte chalk canvas, deep ink, hairline grids, tabular numerals, one sharp signal accent | Engineering RFCs, benchmarks, systems design |
| **Studio Dark** | Deep matte dark canvas throughout, restrained elevation cards, one vivid accent, crisp UI replicas | Product walkthroughs and feature demos where the app UI is the star |
| **Tactile Paper & Ink** | Warm ivory, espresso ink, terracotta and forest accents, generous whitespace | Strategy stories, design reviews, human-centered narratives |
| **Cel-Shaded Tactile Studio** | Warm studio paper, matte toon-shaded ink-outlined 3D forms, optional handwritten margin notes | Spatial 3D metaphors paired with verbatim artifacts and editorial typography |
