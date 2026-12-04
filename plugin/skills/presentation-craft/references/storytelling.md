# Storytelling and dramaturgy

Format-agnostic narrative craft shared across live HTML decks, HyperFrames videos, and Three.js videos. Align on the story and tonal register before choosing a visual style or writing code.

## 1. Start with a beat sheet, not slides or code

A **beat sheet** is a short list of pivotal story turns and their dramatic jobs, written independently of any renderer or layout.

For each beat, decide four things:
1. **Dramatic job**: setup, friction, turning point, proof, complication, resolution, or takeaway.
2. **Concrete evidence**: the real artifact, metric, log, transcript, or failure that earns the claim.
3. **Target duration or keypress budget**: how long the audience needs to absorb it (see Section 5).
4. **Visual shift**: what changes on stage compared to the previous beat.

Keep the beat sheet loose enough to rearrange. Locking minor details too early produces formulaic structure; if a beat does not move the argument forward, cut it before building visuals.

### Choose a tonal register explicitly

Structure is universal; tone is a choice. Pick one register with the user and hold it consistently:

| Register | Best for | Pacing and commentary mood |
| --- | --- | --- |
| **Straight / analytical** | Postmortems, RFCs, benchmarks, executive briefings | Understated declaratives, dry precision, zero jokes; let the data carry the punch |
| **Deadpan / candid** | Engineering stories, migrations, workflow experiments | Honest before-state, dry contrast between calm labels and messy reality, sparing self-aware asides |
| **Launch / celebratory** | Product launches, developer-tool demos | Crisp friction-to-breakthrough arc, focused spotlight walkthroughs, clean payoff |

Do not inject humor into a straight postmortem or RFC, and do not flatten a candid engineering story into stiff corporate copy.

## 2. Core narrative moves

- **State the real point on frame one**: Open with what the audience is about to learn (plus a quiet subtitle naming the concrete subject), not a cryptic metaphor title that makes viewers guess the topic for 30 seconds.
- **Earn tension from an honest starting state**: Ground the opening in what genuinely worked before showing why cracks appeared (deferred work, piled-on workarounds, slow feedback loops, rising load). Never open with a strawman before-state.
- **Transform one persistent world**: Mutate what is already on screen so viewers track causality directly. When returning to a system later (for example, to show a real production failure), return to the real system rather than shrinking it into a generic box.
- **Use tonal contrast and one deliberate pattern break**: Keep most of the presentation calm, high-contrast, and uncluttered so a single sharp escalation (a dark-shift reveal, an escalating glitch sequence, or a sudden visual overload) lands with disproportionate force. If every slide shouts, nothing lands.
- **Use intentional silence as a reset (video)**: A brief, completely silent freeze (`1.0-1.5s`) immediately after peak tension resets attention harder than louder music. Reserve soft transitions for chapter boundaries and hard cuts for punchlines or sharp pivots.
- **Earn trust with real complications**: Include a genuine caught bottleneck, a failed assumption, or a real limitation that shaped the outcome. Clearly distinguish verified evidence from illustrative reconstructions or compressed timestamps.

## 3. Diegetic artifacts, spatial cues, and margin notes

Borrowing from game UI diegesis theory and print marginalia, keep every on-screen element in one distinct layer so visuals never fight reading:

- **In-world / spatial elements**: The system diagram, 3D metaphor, or architecture moving on stage.
- **Diegetic artifacts (primary evidence)**: Real chat transcripts, terminal runs, spreadsheets, code blocks, or monitoring charts. Render them faithfully (anonymizing colleagues or private customer data where needed). Keep verbatim human prompts or logs untouched rather than polishing away typos or shorthand.
  - When a dense artifact requires active reading, **clear or dim moving backgrounds behind it**. High-urgency text belongs on a flat, legible plane, not tilted inside busy 3D geometry.
- **Non-diegetic commentary (intertitles and margin notes)**:
  - **Intertitles**: One short sentence centered on an empty canvas before a complex stage enters.
  - **Floating spotlight captions**: One unboxed line (`01 Verb phrase` + quiet secondary clause) guiding the eye while an artifact stays rock-steady.
  - **Margin notes (marginalia)**: Short editorial asides anchored in the outer margin with a leader line or sketch arrow pointing to an exact phrase or detail inside the primary artifact. Keep margin notes visually distinct from the artifact itself, show only one at a time, and place every aside on the exact beat where it is factually true.

## 4. Layout hierarchy and takeaways

- **Cut competing chrome**: Put a title on the opening frame only. Drop recurring headers, decorative eyebrows, explanatory paragraphs under self-evident stat cards, and "up next" footers.
- **Keep key equations on one line**: Size graphic lockups (`Input -> Output`) with `white-space: nowrap` so they read as intentional lockups rather than wrapped prose.
- **Prefer borderless typographic hierarchy over boxed grids**: For proof pillars and closing takeaways, heavy uniform boxes with dark badge pills look templated and waste whitespace. Use hairline dividers, large accent numerals (`01`-`04`), bold one-line takeaways, and generous outer margins (`>= 30%` open space).
- **Close with reusable habits**: End with 3 to 4 concrete takeaways the audience can apply tomorrow, backed by the specific evidence they just saw, followed by one calm closing line.

## 5. Reading-speed and cognitive-load budgets

Rushed text is the most common failure in visual-first presentations.

- **Reading budget (self-playing video)**: Budget roughly `140-170 WPM` (`~2.5` words per second) for on-screen prose, plus `0.6-1.0s` for entrance/exit settling. Never hold a full sentence for under `2.0s`, and give multi-turn chat or code spotlights `5.0-7.0s` per beat.
- **Progressive disclosure**: Reveal dense transcripts, code blocks, or multi-step takeaways one turn or row at a time instead of dumping an entire wall of text at once. Grow containers per turn rather than pre-allocating large empty boxes.
- **Presenter pacing (live decks)**: When a beat has a reveal followed by a transformation or docking motion, split them across consecutive keypresses so the speaker controls the pause.

## 6. Copy hygiene and factual boundaries

- Write plain, active sentences. Avoid filler pivots, clichés, and marketing buzzwords.
- Verify every displayed number against real evidence (logs, metrics, diffs, benchmarks). No invented counts or placeholder metrics in a final cut.
- Strip secrets, private hostnames, customer data, and internal tracking IDs from every visible surface.
