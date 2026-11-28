# Editing a draft while reading earlier messages

The [merged ZenX renderer at `9e65c349`](https://github.com/albert-zen/zen/commit/9e65c3493b668e25d34c3942974716b7360b2e7e) already preserves the earlier reading position as a multiline draft grows. No new product code was needed or included in this directory. The Zen before/after below are **interaction states of the same build**, not software revisions.

## In the same window

Offline Linux Chromium 131, actual Zen renderer, synthetic conversations and no real host/model or personal data, DPR 1, explicitly selected production Graphite. In a completed conversation, enter two lines without sending, scroll back with the wheel, then Shift+Enter and type a third line. The textarea grows from 48 to 69 CSS px. The same visible paragraph and transcript offset stay exactly fixed in all three cases:

| Window | Theme | Paragraph top before and after |
| --- | --- | ---: |
| 1024 × 640 (English) | Dark | 141.484 CSS px |
| 1280 × 800 (English) | Dark | 511.484 CSS px |
| 960 × 760 (Simplified Chinese) | Light | 228.484 CSS px |

Going to 16 draft lines caps the editor at 136 CSS px; reducing to one goes back to 36 px, also with the same paragraph position. Wheel over the long draft scrolls only the editor, even at its top boundary; wheel over the transcript changes reading position. Clicking the existing down-arrow returns to latest without changing the draft, and it is no longer shown at latest. On the two extended fixtures, the final list line remained approximately 55.5 CSS px above the dock. Switching sessions preserves the edited draft text; the editor's internal scroll/caret were not restored, and this check makes no claim otherwise. No send calls, unintended external requests, or page exceptions. No native shell, OS IME, or native accessibility claims.

## Originals, not crops

| Original | Before adding a line | After adding a line |
| --- | --- | --- |
| Zen, 1024 × 640 dark | [Two lines](matched-dark-paused-01-two.png) | [Three lines, scored](matched-dark-paused-02-three.png) |
| Zen, 960 × 760 light | [Two lines](full-light-paused-01-two.png) | [Three lines, not scored](full-light-paused-02-three.png) |
| T3 Code author, 1024 × 640 dark | [Unfixed, after the same action, incorrectly at latest](https://raw.githubusercontent.com/caezium/t3code/b1125348f2761e191d3eafdbb3ca483556090fb3/pr-assets/5234/before-result.png) | [Author’s candidate, earlier reading position preserved, scored](https://raw.githubusercontent.com/caezium/t3code/b1125348f2761e191d3eafdbb3ca483556090fb3/pr-assets/5234/after-result.png) |

Zen follow-ons: [editor at its height limit while still in history](matched-dark-paused-03-capped.png) and [at latest after scrolling the transcript and clicking the down arrow](matched-dark-07-return-live.png).

The [T3 Code authors’ browser evidence](https://github.com/pingdotgg/t3code/pull/5234) compares their upstream then-current result vs. PR head `911cd655735ced73ad5f2d6c8ecef29b1d73f38f`. Their editor grew about 21 CSS px, and their author-reported scroll offset changed 652.08 → 1252.08 px upstream, versus a fixed 652.08 px with the candidate. PR #5234 is closed and was not merged; this is not a claim about today's T3 Code release. Both author originals were inspected, and their blob hashes match the pinned links. We did not independently run T3 for this capture.

## Independent scoring of the two task-matched after frames

Both reviewers received the same original 1024 × 640 dark frames with neutral labels, matching task/interaction notes, and no target score. UI logos remain visible in the uncropped originals. Projects, transcripts, fonts, provider availability and overlay behavior were not controlled across apps. The T3 after image has visible text overlaid near its composer; that affects ratings of this frame, not a judgment about the normal or current T3 app. Both after builds kept the reader's place. Interaction ratings reflect visible affordances in addition to this shared observed result.

| Model | Frame | Hierarchy | Color | Material consistency | Legibility | Attention | Interaction |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT‑6.2 Sol | Zen merged | 8 | 7.5 | 8 | 8.5 | 7 | 8 |
| GPT‑6.2 Sol | T3 author candidate | 7 | 7.5 | 6 | 5.5 | 6 | 7 |
| GPT‑6.1 Terra | Zen merged | 8 | 7.5 | 8 | 8 | 7 | 7.5 |
| GPT‑6.1 Terra | T3 author candidate | 7 | 7.5 | 7 | 5.5 | 6 | 6 |

Both read Zen's larger body text and opaque editor more easily. Both found Zen’s small down-arrow overlays the last visible line and some secondary text is muted. The arrow is an intentional floating affordance and was not moved; its direct return-to-latest was verified. T3's colored status cues help scanning, but its overlay and small labels in this frame reduced legibility. Sol additionally noted literal newline escapes in the external sample. These are scene ratings, not a product average or release ranking.
