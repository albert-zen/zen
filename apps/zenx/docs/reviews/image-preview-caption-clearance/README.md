# Opening and closing a sent screenshot

**Scope:** production ZenX ThreadView and image preview from merged [#761](https://github.com/albert-zen/zen/commit/9e65c3493b668e25d34c3942974716b7360b2e7e), plus an isolated CSS candidate. Only these synthetic screenshots and this note are published; candidate code is not merged or pushed. Linux Chromium 131 (offline, zoom 100%, DPR 1). The native Windows/Linux caption is deliberately simulated as a 138 × 44 CSS px hit-test overlay derived from the app's titlebar configuration. The background header is fixture chrome. These are genuine renderer screenshots, **not native Windows/Linux screenshots**.

| Same synthetic sent image | Merged product CSS | Isolated layout |
| --- | --- | --- |
| 1366 × 768, Graphite Dark, English | [Open](1366-baseline.png) | [Open](1366-candidate.png) · [Click and return to chat](1366-return.png) |
| 960 × 620, Graphite Light, Chinese | [Open](960-baseline.png) | [Open](960-candidate.png) |

## Findings

- The preview X is a 44 × 44 DOM button. With the Windows and Linux renderer platform flags, its original bounds are y=16–60 and its center is inside the simulated y=0–44 system caption. In the reproduction, a click in the center hits the simulated system controls, not the preview. Escape can still close the preview. This shows overlapping geometry, **not** that a real ZenX process closed.
- The isolated layout moves the preview X to y=60–104, 16 px below the caption. Full-media fit also reserves space, so the controls are not over the screenshot. At 1366 × 768 the 1920 × 1080 source fits to 1194.66 × 672 before and 1116.44 × 628 after (6.5% smaller in that viewport); at 960 × 620, 912 × 513 to 853.33 × 480. The image does not crop. At 390 × 600 the 366 px media width is unchanged.
- Enter opens a sent thumbnail. The candidate pointer click dismisses the viewer without hitting simulated system controls. With a draft attachment, Tab remains in the viewer, a smaller viewport keeps the image within bounds, and Escape returns focus to the original attachment. Across the tests the draft text is unchanged and nothing is sent. The dark macOS-renderer control at 1366 × 768 is byte-for-byte unchanged; it is not a native macOS run. No actual Host, network request or provider ran.
- Native Windows/Linux caption hit-testing and full-screen transitions remain unverified.

## Design reference

[T3 Code #13919](https://github.com/pingdotgg/t3code/pull/13919) addressed the same distinction after [a Windows user's report](https://github.com/pingdotgg/t3code/issues/12930): separate the viewer X from the caption, then refit the media. The author reports a Linux Electron synthetic check at 1366 × 768 and 1920 × 1080: the viewer button moved from y=28–52 to y=68–96 under a 40 px caption, and clicking it closed only the preview. The verified merge is [27bf560](https://github.com/pingdotgg/t3code/commit/27bf560fb261396d99a9b92b23945477ad76cd1c). The author's linked PNGs did not load in this review, and we did not independently run T3 Code. The author report supports the interaction pattern, not a same-state visual score.

## PNG integrity

SHA-256 of the five unedited renderer PNGs:

```text
bcb9830c3fe66129b816f73927f4a7f85cab3e8ffeda9ca67f06065406600ec1  1366-baseline.png
11fd60aec000570d9b04b76469755f2d92368924da91e27ed76db20fee8813f5  1366-candidate.png
eda02580f30c0a635365c1e61a9492d7f4509134c59c8d3d7bd55750529bdd5c  1366-return.png
ed6135fcce44fe3710068a54920bc230c3427bfbb4f06bae8617cb0313d7b0b8  960-baseline.png
af94524f74c92cd454252323159825eb4613ef32981d116264fffc1faabd8f9f  960-candidate.png
```
