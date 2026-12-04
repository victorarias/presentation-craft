# presentation-craft

A Claude Code plugin for technical presentations and explainer videos that feel authored rather than generated.

`/presentation-craft` separates four concerns cleanly so story, visual style, and rendering backend do not bleed into each other:

1. **Story and dramaturgy**: beat sheet, tonal register (straight, deadpan/candid, or celebratory), reading-speed budgets, diegetic artifacts vs. margin notes, and takeaway hierarchy.
2. **Look development**: six selectable visual styles proved on full-resolution style frames before animating.
3. **Shared video production**: animatic/blocking pass, picture lock, relative-duration script modules, deterministic `f(frame)` rendering, audio spotting, and pre/post-encode QA gates.
4. **Delivery backends**: offline 16:9 live HTML decks, local [HyperFrames](https://www.npmjs.com/package/hyperframes) 2D MP4 videos, or local Three.js 3D MP4 videos rendered via Playwright + FFmpeg.

## Install

```text
/plugin install presentation-craft --marketplace victorarias/presentation-craft
```

On older Claude Code versions, add the marketplace first:

```text
/plugin marketplace add victorarias/presentation-craft
/plugin install presentation-craft@presentation-craft
```

To try it without installing, clone the repository and start Claude Code with
`claude --plugin-dir ./plugin`.

## What is included

- `plugin/skills/presentation-craft/SKILL.md`: four-stage workflow (`beat sheet` -> `style frames` -> `blocking/picture lock/build` -> `verification`), lookdev picker, and backend router.
- `plugin/skills/presentation-craft/references/storytelling.md`: format-agnostic dramaturgy, beat sheets, tonal registers, diegetic vs. non-diegetic layers, margin notes, reading-speed budgets, and borderless takeaway layouts.
- `plugin/skills/presentation-craft/references/styles.md`: six selectable lookdev styles (**Contrast Reveal**, **Warm Editorial**, **Swiss Technical**, **Studio Dark**, **Tactile Paper & Ink**, and **Cel-Shaded Tactile Studio**) plus anti-slop rules.
- `plugin/skills/presentation-craft/references/video-production.md`: shared video pipeline across HyperFrames and Three.js (style frames, animatic, picture lock, relative-duration timelines, `f(frame)` determinism, audio spotting, and decode QA).
- `plugin/skills/presentation-craft/references/live-html-deck.md` and `references/templates/live-deck-starter.html`: offline single-file 16:9 deck architecture, presenter keyboard controls, URL hash state, `?still`/`?flat` fallbacks, and headless verification checklist.
- `plugin/skills/presentation-craft/references/hyperframes-video.md` and `references/templates/hyperframes-starter/`: HyperFrames multi-scene contract, GSAP clock determinism, box-clipped wipes, live DOM-measured canvas connectors, and FFmpeg music muxing.
- `plugin/skills/presentation-craft/references/threejs-video.md`: Three.js deterministic `window.__seek(t)` stage contract, toon/lookdev compositing with DOM/SVG overlays, Playwright + FFmpeg frame-stepped capture, and WebGL/x264 QA.

## Requirements

- **Live HTML decks**: any modern browser (zero runtime network dependencies).
- **HyperFrames videos**: Node.js 22+ and FFmpeg (`npx hyperframes`).
- **Three.js videos**: Node.js 22+, Playwright (headless Chromium), and FFmpeg.

## Develop

Validate the plugin and marketplace manifests with Claude Code:

```sh
claude plugin validate ./plugin
claude plugin validate .
```

## License

MIT
