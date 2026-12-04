# Video production pipeline (shared)

Shared production workflow, timeline engineering, audio spotting, and QA gates for all local 1920x1080 MP4 video formats (**HyperFrames** and **Three.js**). Load this before either renderer backend reference.

## 1. Pre-production gates before full encoding

Encoding thousands of frames is the slowest part of the loop. Catch visual, layout, and pacing mistakes on cheap stills and short cuts first:

1. **Beat sheet**: Lock story turns, evidence, tonal register, and reading-speed budgets (see [storytelling.md](storytelling.md)).
2. **Style frames**: Render `3-5` full-resolution `1920x1080` stills using **real copy** (opening frame, primary visual metaphor, dense artifact or margin-note frame, and closing takeaway). Check contrast, wrapping, and hierarchy before writing animation code.
3. **Animatic / blocking pass**: Build a rough, fast-rendering timed sequence (or 30-40s representative vertical slice) to verify camera framing, transitions, and reading holds. Iterate here, not on final full-length renders.
4. **Picture lock**: Freeze beat durations, copy, and shot cuts before finalizing audio spotting and full-length encoding.
5. **Spotting sheet**: Map every music transition, micro-SFX cue, and intentional silence window directly from the locked beat timestamps.
6. **Polishing pass and final render**: Add secondary motion, collision/margin checks, final audio mix, and run the full decode QA gate.

Keep previous approved MP4s immutable (`out/video-v1.mp4`, `v2.mp4`, ...). Never overwrite a working cut while iterating.

## 2. Single-source-of-truth script and relative timelines

Keep all copy, beat durations, highlights, margin notes, and proof data in **one pure data module** shared by the renderer, the audio generator, and the automated QA checks.

Prefer **relative beat durations** compiled into cumulative start/end timestamps rather than hand-maintained global seconds, so inserting or lengthening a beat in the middle automatically shifts every downstream visual and audio cue:

```js
const RAW_BEATS = [
  { id: 'open',      duration: 4.0, headline: '...' },
  { id: 'setup',     duration: 9.5, ... },
  { id: 'takeaways', duration: 18.0, ... },
  { id: 'close',     duration: 6.5, headline: '...' },
];

export const BEATS = {};
let cursor = 0;
for (const b of RAW_BEATS) {
  BEATS[b.id] = { ...b, start: cursor, end: cursor + b.duration };
  cursor += b.duration;
}
export const DURATION = Number((cursor + 0.2).toFixed(3));
```

Rules for the script module:
- Derive total `DURATION` from the compiled beat cursor, never a duplicate magic constant.
- Reference target substrings in annotations/marks by exact string and fail fast in QA if a target substring is missing from its parent text.
- Run a quick automated copy lint before rendering (no unverified placeholders, no private hostnames/secrets, consistent punctuation).

## 3. Deterministic frame-derived rendering (`f(frame)`)

Every local MP4 backend must compute frame `N` as a pure function of `frame` (or `t = frame / fps`):

- **No wall-clock timing**: Do not drive animations with `Date.now()`, `performance.now()`, `setTimeout`, CSS `@keyframes` / CSS `transition`, or free-running `requestAnimationFrame` clocks during capture.
- **No unseeded randomness**: Use a deterministic PRNG seeded by frame or element ID so re-rendering frame `N` produces identical pixels every time.
- **Arbitrary seeking**: Seeking directly to any `t` must render the exact resting or mid-transition state without depending on prior frames.

## 4. Audio modes and spotting

Choose the audio mode in Stage 1:

### Mode A: Visual-first with shaped music bed or programmatic score (default)
- **Shaped instrumental track (FFmpeg)**: Low-pass or attenuate during calm opening beats, crossfade to full spectrum on major pivots, and fade cleanly over the final `4.0-5.0s`.
- **Beat-locked programmatic WAV (`48 kHz` stereo)**: Synthesize harmonic transitions, subtle UI/typing/drawing ticks, and exact silence windows directly from the compiled `BEATS` spotting sheet so every hit lands on the exact frame.
- **Intentional silence**: If a beat calls for a silent freeze, zero every sample across the exact `[start, end]` window (`Math.round((end - start) * 48000)` silent samples per channel).

### Mode B: Voiceover + synced SFX (when narration is essential)
- Write in a calm engineer register: plain declaratives, varied sentence lengths, understatement.
- Record or generate VO clips per scene first, measure exact clip lengths with `ffprobe`, add `0.3-0.4s` lead-in and `0.5-0.8s` breathing tail, and derive each beat's `duration` from its measured audio length.
- Mix VO in foreground (`-16` to `-18 dBFS`), keep any music bed quiet underneath (`volume=0.05-0.08`), and place sparse one-shot SFX at exact visual action timestamps.

### Loudness targets (all modes)
- Mean volume: `-16` to `-18 dBFS`.
- Peak / true peak: safely below `-0.5 dBTP` (use a soft limiter such as `alimiter=limit=0.95:level=false`).
- Clipped samples: `0`.

## 5. Pre- and post-encode QA gates

### Pre-encode visual gate (required before a full render)
1. **Contact board + native stills**: Capture a contact sheet (`2560x1440`) spanning resting and mid-transition frames PLUS full-resolution `1920x1080` PNGs of every new or dense typography/callout frame. Inspect every image visually before encoding the MP4.
2. **Automated geometry and runtime check**: Step headless Chromium across active transitions and callouts at `30 fps`, asserting zero console/page errors, exact script text parity, `>= 4.5:1` contrast, zero ink/graphic overlap on text glyphs, and safe viewport margins.

### Post-encode media gate (required before sharing)
1. **Strict full-frame decode**:
   ```sh
   ffmpeg -v error -xerror -i out/video.mp4 -f null -
   ```
   Confirm exact decoded frame count (`Math.round(DURATION * fps)`), `1920x1080`, target `fps`, `yuv420p`, H.264 video + `48 kHz` stereo AAC audio.
2. **Decoded frame spot-check**: Extract frames directly from the encoded MP4 right after high-motion or noisy shader beats to confirm compression (`crf 16-18`) kept subsequent text sharp.
3. **Audio verification**: Measure `volumedetect` / `ebur128` (`-16` to `-18 dBFS` mean, peak `< -0.5 dBTP`, `0` clipped samples), verify no unintended dead air (`silencedetect=n=-50dB:d=1.5`), and verify exact silent-sample bounds for any intentional freeze beat.
4. **Immutability and privacy**: Confirm prior version MP4s were not modified and zero private data, secrets, or internal hostnames appear in any frame.
