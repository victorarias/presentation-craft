# Three.js video backend reference

Use this backend when rendering a deterministic `1920x1080` MP4 video that combines a WebGL 3D stage (Three.js) with crisp DOM/SVG typography, UI artifacts, and margin annotations.

Load [storytelling.md](storytelling.md) and [video-production.md](video-production.md) alongside this file. This reference covers only the Three.js rendering, compositing, and capture mechanics.

## When to pick Three.js over HyperFrames

- Pick **Three.js** when the story benefits from a persistent 3D spatial metaphor (diorama cameras, expressive 3D characters, lighting/shader shifts, orbital or physical system mechanics) layered with HTML/SVG overlays.
- Pick **HyperFrames** ([hyperframes-video.md](hyperframes-video.md)) when the video is primarily 2D UI surfaces, code spotlights, DOM diagrams, and GSAP wipes.

## 1. Deterministic `window.__seek(t)` stage contract

Build the composition as a fixed `1920x1080` (`overflow: hidden`) local web page exposing one pure seek hook:

```js
window.__seek = (t) => {
  updateSceneAt(t);          // Update 3D meshes, camera, shader uniforms, lights
  renderer.render(scene, camera);
  updateDomAndSvgAt(t);      // Update text reveals, cards, charts, SVG sketch overlays
};
```

Hard requirements for deterministic capture:
- Disable autonomous `requestAnimationFrame` loops when `?capture=1` (or step exclusively via `window.__seek(t)`).
- Drive every Three.js `ShaderMaterial` `uTime` uniform, camera interpolation, orbital angle, squash/stretch curve, and DOM/SVG stroke progress strictly from `t`.
- Initialize Three.js with deterministic antialiasing and color management (`renderer.setPixelRatio(1)`, `renderer.setSize(1920, 1080, false)`, `THREE.SRGBColorSpace`) so headless Chromium frames match local preview frames.
- Support interactive local scrubbing (`--serve` mode with a play/pause scrubber bar hidden in capture mode) so the user can inspect feel and timing before encoding.

## 2. Lookdev and 3D-to-DOM compositing

Keep look development decoupled from scene blocking so styles from [styles.md](styles.md) can be swapped cleanly:

- **Graphic cel-shaded lookdev**: Pair `THREE.MeshToonMaterial` + a stepped `THREE.DataTexture` `gradientMap` (`minFilter = magFilter = THREE.NearestFilter`) with inverted-hull outline meshes (`side: THREE.BackSide`, slightly inflated along normals) for readable graphic silhouettes on light paper backgrounds.
- **Hide or clear 3D behind dense text**: When displaying verbatim transcripts, code, or data tables in the DOM layer, transition the 3D stage out (or switch cleanly via a soft dip/cut) so moving 3D meshes never compete behind readable prose.
- **Exact DOM-anchored SVG overlays**: For leader lines, highlights, and margin annotations, measure the target phrase's rendered bounding box (`Range.getClientRects()` relative to the `1920x1080` stage) inside `updateDomAndSvgAt(t)` so arrows always point accurately without crossing glyphs.
- **Per-turn container sizing**: Measure and reveal multi-turn UI cards (such as chat threads) dynamically per turn rather than reserving empty boxes for messages not yet visible.

## 3. Frame-stepped Playwright + FFmpeg capture pipeline

Never record Three.js videos via live screen recording. Step exact `1/fps` frames through headless Chromium and pipe raw PNGs directly into `ffmpeg`:

```js
// Inside scripts/render.mjs (simplified)
const totalFrames = Math.round(DURATION * FPS);
const ffmpeg = spawn('ffmpeg', [
  '-y',
  '-f', 'image2pipe', '-vcodec', 'png', '-r', String(FPS), '-i', 'pipe:0',
  '-i', audioWavPath,
  '-map', '0:v', '-map', '1:a',
  '-c:v', 'libx264', '-pix_fmt', 'yuv420p', '-crf', '17', '-preset', 'medium',
  '-c:a', 'aac', '-b:a', '192k', '-ar', '48000', '-ac', '2',
  '-movflags', '+faststart',
  outputMp4Path,
]);

for (let frame = 0; frame < totalFrames; frame++) {
  await page.evaluate((t) => window.__seek(t), frame / FPS);
  const png = await page.screenshot({ type: 'png' });
  if (!ffmpeg.stdin.write(png)) await once(ffmpeg.stdin, 'drain');
}
ffmpeg.stdin.end();
```

Capture checklist:
- Launch Chromium with WebGL enabled and `viewport: { width: 1920, height: 1080, deviceScaleFactor: 1 }`; fail the build on any `pageerror` or `console` error.
- Expose three CLI modes in the render script:
  - `--keyframes`: capture representative resting + mid-transition frames, compose a `2560x1440` contact board, and save native `1920x1080` PNGs for dense text/callout inspection.
  - `--serve`: serve the local preview with an interactive timeline scrubber (zero production network calls).
  - `--full` (plus `--verify-only`): synthesize beat-locked WAV audio, pipe all frames to `ffmpeg`, and run post-encode decode + audio verification.

## 4. Three.js-specific QA checks

In addition to the shared visual and media gates in [video-production.md](video-production.md):

1. **WebGL readiness**: Verify headless Chromium initializes a real WebGL context (`gl !== null`) with zero shader compilation warnings or lost-context events.
2. **Post-shader compression sharpness**: Full-screen procedural shaders (noise, liquid, glitch bursts) spike x264 bitrate right before a cut. Always decode and visually inspect the first crisp text frame immediately following any heavy shader beat, lowering `-crf` (for example `16`) or adding a clean transition dip if text softens.
3. **3D-to-overlay clearance**: On frames where 3D meshes and DOM/SVG annotations share the screen, verify via alpha/mask bounds or visual inspection at `30 fps` that arrows, labels, and margin notes stay clear of characters, particles, and viewport edges.
4. **Stay strictly local**: Never upload assets or invoke cloud rendering services unless the user explicitly asks.
