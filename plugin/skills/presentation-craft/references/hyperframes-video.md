# HyperFrames video backend reference

Use this backend when rendering a deterministic `1920x1080` MP4 video from HTML, CSS, GSAP, and 2D `<canvas>` compositions (`60-120s` product demos, UI/code walkthroughs, and 2D system diagrams).

Load [storytelling.md](storytelling.md) and [video-production.md](video-production.md) alongside this file for narrative pacing, pre-production gates, audio spotting, and shared decode QA.

## 1. Tooling: HyperFrames (public CLI)

[HyperFrames](https://www.npmjs.com/package/hyperframes) (`npx hyperframes`) is an open-source local HTML-to-MP4 renderer backed by headless Chrome and FFmpeg (requires Node.js 22+ and FFmpeg).

```sh
npx hyperframes check                              # Lint, layout, runtime, and motion checks
npx hyperframes preview                            # Live browser preview with scrubbing
npx hyperframes render --output out/video.mp4      # Render 1920x1080 MP4 locally
```

Stay strictly local (`check`, `preview`, `render`). Never run remote or cloud publish commands unless the user explicitly asks to upload.

## 2. Multi-scene composition contract

Split the composition into focused scene files sequenced by a root `index.html`:

```
video/
├── hyperframes.json
├── index.html                    # Root timeline sequencing all scenes
└── compositions/
    ├── scene-1-opening.html      # Honest starting state -> friction -> pivot
    ├── scene-2-mechanism.html    # Dedicated beat for the core architectural shift
    ├── scene-3-walkthrough.html  # Steady code or working-prototype UI spotlight
    ├── scene-4-proof.html        # Verified output / metrics / parity proof
    └── scene-5-close.html        # Takeaways or closing lockup + link
```

**Root contract (`index.html`)**
- Fixed viewport: `1920x1080`, `fps: 30`, `overflow: hidden`.
- Mount each scene via a `.scene-host` `<div>` with `data-composition-id`, `data-composition-src`, `data-start`, `data-duration`, `data-track-index="1"`, `data-track-kind="graphics"`, `data-width="1920"`, `data-height="1080"`.
- Register a paused GSAP root timeline spanning total duration (`tl.to({}, { duration: TOTAL }, 0); window.__timelines["main"] = tl; tl.seek(0);`).

**Scene contract (`compositions/scene-*.html`)**
- Wrap each scene in `<template>` with scoped `<style>`, `#root` (`data-composition-id`, `data-width="1920"`, `data-height="1080"`), and `<script>` registering `window.__timelines["scene-id"] = tl; tl.seek(0);`.
- Mark decorative canvases, backdrops, scanlines, and transition overlays with `data-layout-ignore="true"` so `hyperframes check` does not report false overlap warnings.
- Initialize hidden elements deterministically at `t=0` (`tl.set(..., { opacity: 0 }, 0)`) and drive all `<canvas>` draws from a GSAP clock tween (`tl.to(clock, { t: DUR, duration: DUR, ease: "none" }, 0)` with `onUpdate: () => draw(clock.t)`) so arbitrary frame seeking renders identically every time.

## 3. DOM and 2D Canvas motion craft

- **Calm, restrained glides**: Use `expo.out` (`0.65-0.85s`) for major panels and intertitles, `power3.out` (`0.45-0.65s`) for staggered items, and `power2.inOut` (`0.4-0.5s`) for fades and wipes. Reserve `back.out` overshoot for rare celebratory status flips.
- **Live DOM-measured canvas connectors**: Measure element bounds inside `draw(t)` relative to `#root` so bezier curves and signal pulses always touch real card borders cleanly:
  ```js
  function rectOf(id, rr) {
    const el = document.getElementById(id);
    if (!el) return null;
    const r = el.getBoundingClientRect();
    if (r.width <= 0 || r.height <= 0) return null;
    return {
      left: r.left - rr.left,
      right: r.right - rr.left,
      cx: (r.left + r.right) / 2 - rr.left,
      cy: (r.top + r.bottom) / 2 - rr.top,
    };
  }
  ```
- **Box-clipped in-place state wipes**: Transform card A into card B inside rounded borders with zero ghosting:
  1. Stack two opaque panels (`position: absolute; inset: 0;`) inside a container with matching `border-radius` and `overflow: hidden`.
  2. Animate panel A's `clipPath` from `inset(0 0 0 0%)` to `inset(0 0 0 100%)` while animating panel B's `clipPath` from `inset(0 100% 0 0)` to `inset(0 0% 0 0)`.
  3. Glide a narrow scan beam (`data-layout-ignore="true"`) across `x` in lockstep (`power2.inOut`), clipped inside the container.
- **Steady spotlight surfaces**: Bring a code editor or browser replica in once and hold it rock-steady across `3-4` sub-beats (`5.0-7.0s` each), highlighting only the active block (subtle tint + accent left border) while dimming inactive blocks (`opacity: 0.3`), paired side-by-side with live output.

## 4. FFmpeg shaped-music mux recipe

When pairing HyperFrames output with a royalty-free instrumental bed (see [video-production.md](video-production.md) for loudness targets and the optional VO + SFX branch):

```sh
PIVOT=11.0
TOTAL=75.5
FADE_START=71.0

ffmpeg -y -i rendered-visual.mp4 -stream_loop -1 -i music.wav \
  -filter_complex "\
    [1:a]atrim=0:$TOTAL,afade=t=in:d=1.2,afade=t=out:st=$FADE_START:d=4.5,asplit=2[m1][m2];\
    [m1]lowpass=f=650,volume=0.22,atrim=0:$PIVOT,afade=t=out:st=$(echo "$PIVOT - 0.6" | bc):d=0.6[intro];\
    [m2]volume=0.35,atrim=start=$(echo "$PIVOT - 0.6" | bc):end=$TOTAL,asetpts=PTS-STARTPTS,afade=t=in:d=0.6,adelay=$(echo "($PIVOT - 0.6) * 1000 / 1" | bc)|$(echo "($PIVOT - 0.6) * 1000 / 1" | bc)[main];\
    [intro][main]amix=inputs=2:duration=longest:normalize=0,alimiter=limit=0.95:level=false[aout]" \
  -map 0:v -map "[aout]" -c:v copy -c:a aac -b:a 192k -shortest final-video.mp4
```

## 5. HyperFrames-specific QA checks

In addition to the shared gates in [video-production.md](video-production.md):

1. Run `npx hyperframes check` and resolve every lint, layout, runtime, and motion warning (`ok: true`, `0` warnings).
2. Extract mid-transition keyframes (mid-wipe, mid-beam, each spotlight sub-beat, final lockup) from the rendered MP4 and visually verify zero overflow, ghosting, or awkward line wraps.
