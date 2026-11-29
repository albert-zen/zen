# New local thread: show what can be changed before sending

**Evidence only.** This is an A/B of two local renderer variants, not a change to the product branch. Both use the exact merged [ZenX #761](https://github.com/albert-zen/zen/commit/9e65c3493b668e25d34c3942974716b7360b2e7e) source underneath the earlier [grouped heading and composer experiment](https://github.com/albert-zen/zen/tree/d3d264f5949f1e49be1829cad6fe79c7d25b5294/apps/zenx/docs/reviews/local-new-thread-start-layout); the second variant adds a quiet title-row path and visible dropdown cues to existing selectors.

| State | Prior layout experiment | Scope candidate |
| --- | --- | --- |
| 1279 × 800 Light, English, empty local draft with project selected | [Original PNG](light-before-selected.png) | [Original PNG](light-after-selected.png) |
| 1280 × 800 Dark, English, two-line unsent draft | [Original PNG](dark-before-typed.png) | [Original PNG](dark-after-typed.png) |
| 960 × 680 Light, Chinese, keyboard selection of 无项目 | [Original PNG](zh-before-no-project.png) | [Original PNG](zh-after-no-project.png) |
| 360 × 560 Light, English, deliberately long synthetic project name | [Original PNG](compact-before-long-name.png) | [Original PNG](compact-after-long-name.png) |

## Reference

[T3 Code #29798](https://github.com/pingdotgg/t3code/pull/29798), [author’s same-state 1279 × 800 PNG](https://github.com/OlegBezr/t3code/blob/72505d223959c524f6fc8d52adccfba1c69583ae/pr-29798-evidence/after.png), an unmerged development-app proposal. We inspected the original author image; this is not our T3 run or proof of current T3 behavior. T3 makes the current path explicit with `server / New thread`; Zen borrows that readable placement and keeps Zen's two existing scope controls directly below the input. T3’s checkout and branch labels describe different capabilities, so a Fleet machine control should not be inferred or scored as implemented by T3. The author PNG is linked, not rehosted.

## Verified behavior in ZenX

Actual App in offline Linux Chromium 131, Graphite, synthetic bridge. `win32`, `linux` and `darwin` are renderer platform flags, not native OS sessions.

- At desktop widths, the project short name and localized `New thread` occupy the otherwise empty conversation title row. The path is informational and adds no focus stops; it does not show a raw filesystem path. Two existing project triggers remain. Small chevrons make the two composer-area dropdowns recognizable.
- Open the project chip with Enter, check search focus, then select No project and another project with the keyboard. The title and chip agree in English and Chinese. Return to the original project and the same unsent two-line draft is present. None of this creates, sends or changes first-Send semantics.
- Switch local → synthetic Fleet target → local. The local title path is absent on the remote form, which already has its own heading. The draft text and machine focus survive both changes. In the 1279 px control, the prior and candidate remote screenshots are byte-identical; so are the two screenshots of an existing conversation.
- At 360 × 560, the one sidebar opener still opens with Enter and the drawer closes via the scrim, under tested Windows and macOS layout flags. A very long project is shortened visually, preserving the page title and full project name in the chooser. The compact candidate keeps the project chip inside the viewport in the matching long-name state. The long-name inline picker remains usable with Enter and Escape. Changing back restores the original draft.
- Five focused tests for Fleet and projectless first-Send rules passed; five A/B renderer cases and the same five in the cumulative copy passed, along with renderer typecheck and formatting. No actual sends, native accessibility review, platform-window controls test or CI rerun.

## Independent visual scoring

Two reviewers received identical neutral A/B/C files. The brand remains visible. This is a new scoring pass with visible scope adjustability emphasized in the last dimension, not a reuse of the previous grouping scores. The last dimension measures what the controls **look like** from stills; actual interaction is N/O on the scored images and tested separately in ZenX above.

| Reviewer | Still | Hierarchy | Color | Surface consistency | Legibility | Attention | Visible scope affordances |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.2 Sol | Prior Zen layout | 8 | 8 | 8 | 8 | 9 | 6 |
| GPT-6.2 Sol | Scope candidate | 8 | 8 | 8 | 8 | 8 | 9 |
| GPT-6.2 Sol | T3 author still | 8 | 7 | 7 | 8 | 7 | 5 |
| GPT-6.1 Terra | Prior Zen layout | 8 | 8 | 9 | 8 | 8 | 6 |
| GPT-6.1 Terra | Scope candidate | 8 | 8 | 9 | 8 | 8 | 8 |
| GPT-6.1 Terra | T3 author still | 8 | 8 | 8 | 8 | 8 | 5 |

Both saw a clearer workspace context and recognized the two dropdowns instead of reading them as passive status. Both also saw repetition: the project name already occurs in the sidebar, heading and selector. Sol marked attention one point lower. That is a trade-off between fast orientation and keeping the page quiet, not an overall App score or a claim that the T3 controls fail.

## PNG integrity
```text
dc6c35d09c874db89c7b34b83136d714b9708978783c2a302520cfe96137dd91  compact-after-long-name.png
d52a2cfcd4e61fff601a2fba930b4125961763359c45e0419672cb7f5a8b7d6c  compact-before-long-name.png
fff4bea853b9e14f8f770e25013a8fe2d117c99437322cfb3919581eaff1277f  dark-after-typed.png
a82867eb02dae8bd85dbc89c6dfe2ccb057fec3b655c60df6cf7f43c2a3eb786  dark-before-typed.png
e5fd6069341ffab0826dad6c1e4ea02afa500890413406af459f6ab644684082  light-after-selected.png
1ee14fee825accfc526a00f41a8b8bd880ece668654285b250dc2b2bc521bcc7  light-before-selected.png
787ffdc7f0d8f88a2913a43ae0590706935a80bd9a78e7197b40cb625818327d  zh-after-no-project.png
c8ecd87b708ca340c7ad67cb856a2ac8da6f9fba998c7efe17924c56050ac7bc  zh-before-no-project.png
```
