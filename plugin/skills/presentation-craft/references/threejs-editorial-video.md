# Three.js editorial video reference

Use this reference when building a story-driven `2–4 min` technical video (`1920x1080`, `30 fps` MP4) that combines a persistent 3D physical metaphor (such as a cel-shaded diorama on warm studio paper) with authentic verbatim human artifacts (chat threads, real monitoring charts), hand-drawn comedic margin callouts, and deterministic local rendering.

Pick **Three.js editorial video** over HyperFrames when the story revolves around a physical system metaphor that benefits from expressive 3D characters, cameras, or shaders, while alternating cleanly with calm editorial typography and real transcripts.

## 1. Prototype the tone before building the full timeline

Never commit to a `4,000–7,000`-frame full encode before proving the visual style and metaphor:

1. **Test the visual hook in 30–40 seconds first.** Build a short style prototype covering 4 to 6 key moments (opening metaphor, tension escalation, artifact reveal, resolution) and inspect a `2560x1440` contact board before writing the full script.
2. **Abandon weak metaphors fast.** Literal machinery (turbines, server racks) and dark-void neon blooms often look generic or fight readability. Switching early to a tactile warm-paper diorama with matte cel-shaded ink-outlined characters usually clarifies both the system architecture and the humor.
3. **Keep prior renders immutable.** Version outputs (`out/film-v1.mp4`, `v2.mp4`, ...) and never overwrite an approved cut when iterating on a new version.

## 2. Storytelling and comedic pacing architecture

Great engineering stories hold attention through **contrast, honesty, and comedic timing**, not constant motion or louder music.

### Build a clear six-part narrative arc
1. **State the real point on frame one (`0:00–0:04`).** Open with what the viewer is about to learn (for example, delegating major work while focusing on other things, not just a clever metaphor title) plus a quiet subtitle naming the concrete change.
2. **Earn tension honestly (`15–35s`).** Show the system working "mostly fine", the approved plan nobody had time to build, and engineers piling on taped-on workarounds (`TEMP FIX`, `HACK #3`, `RETRY x5`) with escalating micro-glitches (RGB chromatic split flickers, scan-slice stutters, jittering tags) before traffic spikes.
3. **Break the visual pattern once for peak chaos, then drop to exact silence.** Keep 90% of the film clean and deadpan on warm paper with zero persistent HUD chrome so a **single surreal chaos break** (animated liquid-oil shader, protesting characters, flaming incidents, and a deadpan `"System status: Normal"` badge over a climbing real counter) hits hard. End the chaos on a **hard, completely silent `1.0–1.5s` freeze frame** before snapping straight back to warm paper.
4. **Alternate 3D metaphors with verbatim human artifacts.** Show real prompts, DMs, or CLI sessions **untouched, typos intact**, paired with concise real replies and real production charts (such as minute-by-minute migration cutover metrics).
5. **Annotate real moments with hand-drawn margin jokes.** Animate curved ink sketch arrows and angled handwritten margin notes (`Bradley Hand` or equivalent) that draw on stroke-by-stroke, circle or underline a real typo or phrase, hold cleanly for `3–6s`, and fade out before the next beat.
   - Use them to signal authenticity (`"actual real prompt, typos and all"`, `"proof a human actually typed this"`), poke fun at messy prompts (`"look at this elite prompting technique, beautiful"`, `"elite context engineering"`), or highlight the human reality behind an automated rollout.
   - **Place every joke on the exact beat where it is factually true.** An office-walking joke about replacing the live core belongs over the live production cutover, not while PRs are merely being opened.
6. **Prove the outcome, then close with reusable lessons.** Follow a quiet 4-pillar proof screen (including a concrete human detail, such as another team running migrations mid-swap without noticing) with a **borderless hairline editorial takeaway screen** (3 to 4 concrete habits the audience can copy tomorrow) and a calm closing line.

### Transition discipline
- Use **soft warm-paper dips** between narrative chapters so scenes breathe.
- Preserve **hard cuts and match cuts** for deadpan punchlines, chaos breaks, and the silent freeze snap-back.

## 3. Single-source-of-truth script module

Keep all copy, beat windows, phrase marks, margin annotations, proof stats, and recap lessons in **one pure JS data module** (`src/script.js`) shared by the 3D/DOM renderer, the audio generator, and the keyframe capture harness:

```js
export const BEATS = {
  openTitle: { start: 0.0, end: 4.0, headline: '...', sub: '...' },
  // ...
  proof:     { start: 195.0, end: 203.5, kicker: '...' },
  lessons:   { start: 203.5, end: 221.5, title: 'What made this work', mark: 'this work' },
  closeTitle:{ start: 221.5, end: 227.8, headline: '...', sub: '...' },
};

// Derive total duration from the final beat so adding an ending scene never shifts earlier cues.
export const DURATION = BEATS.closeTitle.end + 0.2;
```

Rules for the script module:
- **Lint copy automatically** before rendering: reject AI-isms, em/en dashes, curly quotes, and unverified numbers.
- **Keep verbatim artifacts strictly untouched** (typos, lowercase, shorthand) while polishing narrator intertitles to plain, active English.
- **Target exact substrings** in `DM_ANNOTATIONS` (`dmId`, `msgIndex`, `targetWord`, `side`, `start`, `end`, `note`) and fail fast in QA if a `targetWord` does not exist in its target message.

## 4. Deterministic `window.__seek(t)` rendering pipeline

Never record Three.js videos via live screen capture (frames drop, WebGL jitters, and audio drifts). Render deterministically frame by frame:

1. **Pure time function:** Drive every 3D mesh transform, shader uniform, camera move, DOM text reveal, and SVG stroke draw from a single `renderAt(t)` function exposed on `window.__seek(t)`. Zero `Date.now()`, zero unseeded `Math.random()`, zero wall-clock `requestAnimationFrame` drift during capture.
2. **Headless Playwright + FFmpeg pipe:** Launch headless Chromium at `1920x1080` (`deviceScaleFactor: 1`), step `frame = 0 .. Math.round(DURATION * 30) - 1` calling `await page.evaluate(t => window.__seek(t), frame / 30)`, screenshot each frame cleanly, and pipe raw PNGs directly into `ffmpeg`:
   ```sh
   ffmpeg -y -f image2pipe -vcodec png -r 30 -i pipe:0 -i out/audio.wav \
     -map 0:v -map 1:a -c:v libx264 -pix_fmt yuv420p -crf 17 -preset medium \
     -c:a aac -b:a 192k -ar 48000 -ac 2 -movflags +faststart out/film.mp4
   ```
3. **Preserve text sharpness after noisy frames:** Heavy full-screen shaders (like a liquid-oil chaos break) can consume x264 rate-control budget right before a clean light-mode chat screen. Use low CRF (`16–18`) and inspect decoded MP4 frames right after the chaos break to confirm sharp text.

## 5. Layout craft for DMs, sketch arrows, and takeaways

- **Hide or clear the 3D stage behind DMs.** Chat threads should sit on clean warm paper with zero moving planets or 3D meshes behind the text.
- **Grow DM cards per turn.** Size the chat card dynamically to fit only the messages revealed so far instead of leaving large awkward empty boxes waiting for future turns.
- **Measure live bounding boxes for sketch arrows.** Locate the exact rendered pixel rect of `targetWord` inside the message DOM (`Range.getClientRects()`), place the angled handwritten note in the open paper margin (`>= 26px` from the card, `>= 30px` from viewport edges), draw the curved shaft, arrowhead, and target circle/underline in sequence, and ensure zero ink strokes cross glyphs.
- **Never put ending takeaways in cramped boxed grids.** Heavy uniform borders with dark badge squares feel generic beside cel-shaded 3D art. Use a **borderless hairline editorial ledger** on warm paper:
  - Generous outer margins (`140px+` left/right, `88px+` top/bottom).
  - Subtle uppercase kicker + bold display title with a hand-drawn ink underline.
  - 3 to 4 horizontal rows separated only by `1.5px` hairlines drawing across as each row enters: large accent numeral (`01`–`04`, no filled pill box), bold 1-line headline, and comfortable body copy.
  - Leave generous open footer whitespace below the final row if adding a closing handwritten margin callback.

## 6. Beat-locked programmatic audio synthesis

Generate a deterministic `48 kHz` stereo WAV directly from the shared script module so every sound cue lands on the exact frame:

- **Warm minimal score** matching the tactile studio mood: gentle plucked/felt motifs during calm beats, subtle rhythmic tension during workarounds/migrations, dissonant swell into chaos, and a resolved cadence on takeaways and close.
- **Exact silent freeze:** Zero out every audio sample across the exact freeze window (e.g. `62,400` silent samples per channel for a `1.300s` freeze at `48 kHz`).
- **Tactile micro-SFX:** Soft typing/pop ticks on DM turns, light pencil-scratch ticks (`~0.7–0.8s`) synchronized to each hand-drawn sketch arrow, and crisp short static/glitch ticks synced to visual glitch bursts.
- **Loudness discipline:** Target `-16` to `-18 dBFS` mean, true peak below `-0.5 dBTP`, zero clipped samples, and a clean ending fade.

## 7. Pre-delivery QA gate

Run both a **pre-encode visual gate** and a **post-encode media gate** before sharing any MP4:

1. **Keyframe contact board + native full-res PNGs (before encoding):** Capture a `2560x1440` contact board covering all new/changed scenes PLUS standalone `1920x1080` PNGs of dense typography and margin-callout frames. Visually inspect every frame before spending time on a full encode.
2. **Automated 30fps geometry check:** Script headless Chromium to step through every active annotation and glitch exposure at `30 fps`, asserting zero browser console/page errors, exact text match against the script module, zero ink-on-text collisions, and safe margins from cards and viewport edges.
3. **Full decode & audio verification (after encoding):**
   ```sh
   ffmpeg -v error -xerror -i out/film.mp4 -f null -
   ```
   Verify exact decoded frame count (`Math.round(DURATION * 30)`), `1920x1080` @ `30 fps`, H.264 + `48 kHz` stereo AAC, audio mean/peak/0-clipping stats, exact silent sample count across any freeze beat, and frame spot-checks decoded directly from the final MP4.
4. **Receipt and privacy audit:** Confirm every displayed number has a verified source and zero secrets, personal data, private hostnames, or internal tracking IDs appear on screen.
