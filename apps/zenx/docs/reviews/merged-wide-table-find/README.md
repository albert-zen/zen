# Find the last column of one wide Markdown table

The same 30-turn synthetic conversation, completed assistant reply, and two 14-column tables. Chromium 131.0.6778.0 on Linux at DPR 1, offline production ZenX renderer from #761 (`9e65c3493b668e25d34c3942974716b7360b2e7e`). The comparison disables only the already-merged table-reveal change from `3163e537043d8d13d0a193a8210307227724fab1`, leaving the exact same #761 renderer, Find behavior and fixture otherwise. It is not an old released build. No native app, live provider, real data, or external requests. PNGs are original viewport captures.

| Viewport | Old Find logic, last column | Exact #761, last column | Exact #761, leftmost column again |
|---|---|---|---|
| Light 1280 × 800 | [PNG](light-before-01-result.png) | [PNG](light-exact-01-result.png) | [PNG](light-exact-02-back.png) |
| Dark 960 × 820 | [PNG](dark-before-01-result.png) | [PNG](dark-exact-01-result.png) | [PNG](dark-exact-02-back.png) |

1. Open Thread one with an unsent draft and use Ctrl+F to look for `左端定位26`. Scroll the second table horizontally by 80px, using a wheel gesture while over that table. It must stay there for the rest of the test.
2. Search for `仅此命中26`, in the last column of the first table. Both builds report 1/1, resolve the same connected highlight and keep the same vertical position. The old logic leaves the highlight clipped off to the right; #761 scrolls only the first table by 169px in light and 321px in dark. The complete highlight is inside the horizontal viewport and pointer-hit-testable. The second table remains at 80px and the page at zero horizontal offset.
3. In #761, search for the leftmost phrase again; the first table alone returns to offset 0. Search the last column once more, then press Escape. The viewport and both tables retain their offsets, the highlight disappears, and focus returns to the unchanged composer draft. The baseline also preserves focus on close; the visual difference here is whether it reveals the last column while Find is open.

Independent reference: [T3 Code #39295, author captures and recording](https://github.com/pingdotgg/t3code/pull/39295#evidence), Linux x64 browser, `80cf4f7945` before and `f0d34dd3fa` after. The author demonstrates the same last-column Find task. Their fixture is an expanded user message with an English diagnostics table, not a Chinese assistant reply with two tables. T3 moves marked enclosing viewports; Zen has one wrapper per Markdown table and moves only the containing wrapper. This is an interaction comparison, not a same-content visual rating, local T3 run, or native app result. No new product patch or independent design score.
