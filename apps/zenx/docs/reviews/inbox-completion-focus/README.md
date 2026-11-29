# Keeping keyboard focus when an Inbox conversation finishes

Production ZenX Sidebar, Inbox, and ThreadView from merged [#761](https://github.com/albert-zen/zen/commit/9e65c3493b668e25d34c3942974716b7360b2e7e). Linux Chromium 131, offline, DPR 1, Graphite. The fixture uses synthetic thread summaries and real read-marker observation. It deliberately finishes one background turn while a different conversation has an unsent draft. Window/Host sync, actual background execution, and native screen readers were not used. The candidate source is not in this evidence commit.

| State | Original renderer PNG |
| --- | --- |
| Same thread keyboard-focused in **In progress**, another thread selected | [1280 × 800 dark](dark-in-progress.png) |
| Completion places it in **Completed**; focus lost in merged version | [1280 × 800 dark](dark-baseline-finished.png) · [960 × 680 light Chinese](light-baseline-finished.png) |
| Identical completion; focus stays with that conversation in candidate | [1280 × 800 dark](dark-candidate-finished.png) · [960 × 680 light Chinese](light-candidate-finished.png) |
| Enter explicitly opens the result and clears its unread dot | [1280 × 800 dark](dark-candidate-opened.png) |

The baseline **does** mark completion unread. Moving the row between two groups remounts its button, so active focus falls to the document body. When the result row lands below the visible part of the list, the baseline stays scrolled up. A subsequent Enter no longer opens the focused conversation. In the isolated candidate, ZenX reestablishes focus on the same row and scrolls the Inbox just enough to bring that row into view. The existing focus ring and row detail card appear, picking up where keyboard navigation left off. Focus and selection remain separate: the selected conversation and unsent draft do not change until an explicit Enter. When the composer already owns focus, neither its caret nor its draft is disturbed. With focus on the row's Manage button, the same button remains focused after the move and Enter opens its menu. These are targeted browser observations, not native desktop certification.

## References and boundaries

- [W3C ARIA APG: predictable and persistent keyboard focus](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/#discernibleandpredictablekeyboardfocus) supports distinguishing focus from selection and retaining logical focus when a focused control is removed.
- [T3 Code #15607](https://github.com/pingdotgg/t3code/pull/15607), merged, is the closest case for a background completion that becomes unread and clears only when visited. The author reports observing this with an actual headless Linux app and real completions. The original images did not load here. That change fixes recognition of a completion, not preserving focus across a move. Zen continues to use its existing actual-tail visibility rule.
- [OpenChamber #2828](https://github.com/openchamber/openchamber/pull/2828), not merged at review time: [dark before](https://github.com/IbrahimKhan12/openchamber/blob/2f4c719a48dfda59525c3f594546202f8863f213/pr-2828/before-dark.png) and [dark after](https://github.com/IbrahimKhan12/openchamber/blob/2f4c719a48dfda59525c3f594546202f8863f213/pr-2828/after-dark.png) are author-provided synthetic application screenshots, checked at original 280 × 760 size. Running changes from an orange filled dot to a ring while unread stays a filled blue dot. Zen already distinguishes running and unread by shape; no new marker design is proposed. These images do not show keyboard focus or a move between groups, so we do not score them as a matched comparison.

## PNG integrity

```text
77625b48c006b29faf6eaaff3fc3083f6c4bcaf1e27e517f0daa27a1b1e43c87  dark-baseline-finished.png
2c1a7a9ccdd1cacb6f319b9ac72f05636c755cbdbd86a27ec8aa002cc57070da  dark-candidate-finished.png
676c6573626860fad470b3e01d1b1c30488988c81f252844affc64733e4fb2d4  dark-candidate-opened.png
e1cff57086566665cac18ad689c8bdf35de95e7387e0141e76315e61d8c19ad0  dark-in-progress.png
0733319a055eb31cd65526d2e20845b9a68df3e1a7649d4d7a38bf5f630bef66  light-baseline-finished.png
8482f45709aee61e2a4d58a8364fdbe7f67ad73c5e881c7e85a5ca1c991e4fc9  light-candidate-finished.png
```
