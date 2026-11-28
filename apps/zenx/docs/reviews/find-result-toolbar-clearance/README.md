# Thread Find should not cover its own active result

Original full-renderer PNGs from Linux Chromium 131.0.6778.0, offline, at 960 px before resizing (740 px dark English / 780 px light Chinese). Source for the baseline is merged #761 `9e65c3493b668e25d34c3942974716b7360b2e7e`. The candidate images change only the scroll position used to reveal a Find result, not the Find toolbar, match index, composer, message styling or text. They do not show a shipped fix or native macOS/Windows behavior.

| Same active result | Merged | Isolated local candidate |
| --- | --- | --- |
| Dark | [Original](dark-exact-04-find-head.png) | [Original](dark-fixed-04-find-head.png) |
| Light | [Original](light-exact-04-find-head.png) | [Original](light-fixed-04-find-head.png) |

In the synthetic existing conversation, keep a draft, then use Ctrl+F to find `followup-marker-zen28` in the fenced text near the end of a tall earlier user message. Search for `Acceptance criterion 1:` to navigate upward inside the same message. The baseline counts one hit and paints the range at about y=161, partly under the Find toolbar in both themes. At the center of the range, pointer hit testing reaches the toolbar rather than the message. The candidate reserves the toolbar's measured bottom plus 8 px only when it overlaps the range horizontally, leaving the whole match visible and hit-testable at about y=201 (dark) and y=209 (light), still with search input focus. It resolves any horizontal scroll in a code/table container first, then uses fresh range bounds for vertical placement.

Then search the tail marker again, resize to 1140 px, and confirm the [same highlighted code text remains visible](dark-fixed-02-resized.png). Escape closes Find and returns focus to the draft without changing scroll position. A physical 250 px downward scroll brings the [following answer into view](dark-fixed-03-resume.png), with the draft unchanged. The tall user message is still expanded and scrolls normally. The later workflow also passed on the merged baseline; it is not an improvement claimed for the candidate. Verified both themes on the merged renderer, the isolated candidate, and the broader local stack.

Interaction reference: [T3 Code #39295 author-run Chromium comparison](https://github.com/pingdotgg/t3code/pull/39295#evidence), whose synthetic search found and selected a matching cell in an earlier user message; it demonstrates the distinction between “one match counted” and “match actually on screen.” It fixes a different clipping boundary (the edge of a wide table), not Find's own toolbar. No same-state external run, native accessibility verification or new independent scores. The archive contains evidence only.
