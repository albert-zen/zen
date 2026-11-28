# Switching Graphite appearance while reading

Same synthetic conversation, with an unsent draft and the reader scrolled above the latest reply. The baseline is the [merged #761 renderer at `9e65c349`](https://github.com/albert-zen/zen/commit/9e65c3493b668e25d34c3942974716b7360b2e7e). The comparison adds only the [previously evaluated Settings return affordance](https://github.com/albert-zen/zen/tree/82fa85c3e30a2eb81d5caf48582c961681266efc/apps/zenx/docs/reviews/settings-return-to-thread) (local patch SHA-256 `51e0c62b4a4b012798df6e2f676ce0d2a3e839bebd9bd4d1a05c92f88595e956`). It changes no color tokens. The product experiment remains unmerged; this directory is evidence only.

Cloud Linux Chromium 131, actual app renderer and a controlled synthetic bridge, English, DPR 1, 1440 × 900 and 960 × 760 CSS px. Offline sandbox; no Electron shell, provider, or real project. The fixture only injects a light/dark attribute at startup, so select **Light** through the actual Appearance controls before the first sample. All samples below explicitly used the production Graphite preset, not the fallback palette. No claimed native macOS/Windows or system-appearance check.

1. Open the synthetic conversation and choose Settings → Appearance → Light. Return, enter a draft without sending, and scroll up with the wheel.
2. Choose Dark. On merged Zen, click the current conversation in the sidebar; in the comparison, select Back to conversation with Enter. Take the original screenshot.
3. Repeat with Light. Compare the same reading marker, draft, colors, and focused element. Type an extra line-end phrase immediately on the comparison; the merged version requires manually focusing the editor after selecting the thread.

In all four runs, the same first visible heading stayed at exactly 37.6875 CSS px (wide) or 326.6875 CSS px (narrow) from the transcript top. The virtualized scroll offset changed on return, so raw scroll offset is not evidence that the text shifted. Draft content survived both switches; editing continued, with no send, external requests, or renderer exceptions. The actual focus difference is sidebar thread button versus composer. The latter correctly shows the existing focus ring, so the two return frames should not be blindly rated as paint alternatives.

| Actual frame | Merged | Return candidate |
| --- | --- | --- |
| 1440 × 900, return in Dark | [Original PNG](base-1440-02-dark.png) | [Original PNG](candidate-1440-02-dark.png) |
| 1440 × 900, return in Light | [Original PNG](base-1440-03-light-return.png) | [Original PNG](candidate-1440-03-light-return.png) |
| 960 × 760, return in Dark | [Original PNG](base-960-02-dark.png) | Same verified surfaces and focus result as wide candidate |
| 960 × 760, return in Light | [Original PNG](base-960-03-light-return.png) | Same verified surfaces and focus result as wide candidate |

At both widths after each explicit selection, sampled sidebar / reading canvas / composer fill were `#F9FAFB / #FFFFFF / #F9F9F9` in Light and `#000000 / #000000 / #1A1A1A` in Dark. The measured unfocused composer top border at 1440 px is `#E1E1E1` (light) or `#292929` (dark); at 960 px it is `#7F899F` or `#5B6170`. Against the *adjacent canvas* these are approximately 1.31 / 1.44 and 3.51 / 3.39 respectively. This records one boundary, not an accessibility conformance claim. Text, focus and send affordances are separate. The lighter line on wide layouts is intentional in the merged stylesheet; we did not change it on the basis of this measurement alone.

Reference: the [T3 Code author’s Chromium 1440 × 900 stock light reading/composer comparison](https://github.com/pingdotgg/t3code/issues/27632) is from nightly `97e35bcf23`, and the after images are a separate unshipped palette. It documents reasoning about distinguishable control boundaries; it is not this theme-switch sequence, a current release assertion, or a target palette. Previously seen author imagery and its [historical limited-scene ratings](https://github.com/albert-zen/zen/pull/759#issuecomment-7124280332) are separate; the author PNG endpoints did not load in this pass. The [T3 official appearance guide](https://github.com/pingdotgg/t3code/blob/main/docs/user/appearance.md) documents Settings and a separate shortcut, not what focus or reading does after switching. No new peer runtime, matched score, or whole-app score.
