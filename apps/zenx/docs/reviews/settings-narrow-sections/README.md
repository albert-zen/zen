# Narrow Settings: keep the current section and its controls in view

**Evidence only.** [ZenX #761 and its exact merged renderer](https://github.com/albert-zen/zen/commit/9e65c3493b668e25d34c3942974716b7360b2e7e) on one side, an isolated local responsive navigation candidate on the other. Neither this directory nor its commit contains product changes.

| State | Merged ZenX | Local candidate |
| --- | --- | --- |
| General, 390 × 844 CSS px, Light, English, DPR 2 | [Original PNG](light-before-general.png) | [Original PNG](light-after-general.png) |
| General, 560 × 720 CSS px, Dark, Chinese | [Original PNG](zh-dark-before-general.png) | [Original PNG](zh-dark-after-general.png) |
| Section chooser open on General | — | [English original](light-after-section-picker.png) · [Chinese original](zh-dark-after-section-picker.png) |
| Returned to editor after changing sections, with unapplied text | — | [Original PNG](light-after-return-to-workflow.png) |

## Reference and design choice

[T3 Code #36998](https://github.com/pingdotgg/t3code/pull/36998) is an unmerged development-app proposal tested by its author in a 390 × 844 browser viewport. The two unmodified author captures are the [section list](https://github.com/vytorrennan/t3code/blob/87de5536c9a3a96cac9f4ea8825760f3f94896cf/settings-after-list.png) (blob `3c03aa24c0e75d1f72195a1920f19ca11024a21e`) and [General section](https://github.com/vytorrennan/t3code/blob/87de5536c9a3a96cac9f4ea8825760f3f94896cf/settings-after-general.png) (blob `f4f4a23b5287023728d66450b8d707e416743f6a`). We inspected both originals; they are linked rather than reposted. The viewport, locale and opened General state match the comparable Zen images, not the options inside General. We did not rerun T3, verify its current release, or reproduce its host/settings data.

T3 separates category navigation from the space used by the current form. Zen keeps the existing page and Apply workflow; at widths up to 640 CSS px, it replaces ten always-visible tiles with one named section chooser above the scrolling content. This saves space but makes other sections one action less discoverable. The active section remains visible while scrolling and the form does not pass behind the chooser. This is not the modal-versus-page decision and does not add an exit shortcut.

## Measured in ZenX

Actual settings renderer and App under a synthetic bridge, offline Linux Chromium 131. At 390 CSS px, navigation goes from 196 to 72 CSS px and the first General form card starts at y381.80 → y241.80 (140 CSS px higher). The 44 px chooser shows all ten localized categories in one menu, with the current category marked in the list and the form in a separate region. This is not a native Windows/macOS or physical mobile-device run.

- At 390, 560 and 640 px, Enter opens the chooser, Escape returns focus, and Arrow Down plus Enter changes General to Context compaction. It remains pointer-reachable after scrolling the form. Widening an open compact menu to 641 px dismisses it, restores the selected desktop tab and leaves pointer interaction enabled. The 641 and 1280 px General control images are byte-identical to the merged baseline.
- Edit the title prompt in Workflows, move to General and back. The text remains and Apply is still available. The bridge records zero saves and zero conversation sends. This does not adopt T3's separate save-on-leave policy.
- Five viewport cases passed in merged, isolated and cumulative renderers. An additional cumulative check at 390 and 560 px used the **earlier, separate** Back to conversation experiment from an existing thread: the control was hit-testable and Enter returned to the preserved draft with composer focus, without sending. These checks do not newly verify a narrow scroll anchor for the old conversation.
- Four focused existing Node tests passed on both sources, including return-to-top on category change and transient save feedback. A fifth aborts the same way on both versions before its keyboard assertions because it expects the old singular English label “Models & provider”; the renderer already shows “Models & providers.” It was left unchanged. Actual narrow navigation was exercised in the browser separately; no CI was run.

## Independent visual review

Same neutral files; app identities remain visible. Only the unopened chooser / General state is scored. The last column is visible navigation cues, not whether the action works, where it goes, or accessibility conformance. No whole-app score.

| Reviewer | Still | Hierarchy | Color | Surface consistency | Legibility | Attention | Visible category or exit cues |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.2 Sol | Merged ZenX | 7 | 8 | 8 | 8 | 6 | 7 |
| GPT-6.2 Sol | Local ZenX | 8 | 8 | 8 | 8 | 8 | 7 |
| GPT-6.2 Sol | T3 author still | 9 | 9 | 9 | 9 | 9 | 9 |
| GPT-6.1 Terra | Merged ZenX | 7 | 7 | 8 | 8 | 6 | 7 |
| GPT-6.1 Terra | Local ZenX | 8 | 7 | 8 | 8 | 8 | 7 |
| GPT-6.1 Terra | T3 author still | 8 | 8 | 9 | 8 | 8 | 8 |

Both reviewers saw more of the actual form and fewer competing elements after the change. Both noted the trade-off of hiding the category list and repeating “General”; they rated T3's visible split between going up one level and closing Settings more clearly. Those observations do not establish which product restores an active workspace, or which scope should get a close action next.

## PNG integrity
```text
f8d284ad4aac2bff3df5db3e1fe2a08092c7ef0610dd94b52864b948f42f3368  light-after-general.png
946202b24865578ba55e8a775db0b23355b6d6ffd0433d16cb22b6e23273dc20  light-after-return-to-workflow.png
81a6cc29793cd4bd9c17ef4398743d81d1c969b90eda95c1bfadc04d81786354  light-after-section-picker.png
c83bb9a4993e38366ce17c38d0585b0601dfb46e73fe1fcf0969556d1f268233  light-before-general.png
8f5f48ccfc8a0c6e1e5fe99c223413c8006f547f1e002c787e7912a94bb593d2  zh-dark-after-general.png
5b67027969e93780a8acf3a7e190426e480dbbbf64f4fd58515a1abad171c71d  zh-dark-after-section-picker.png
0f6e474ba0cc6d5d01be040b9c46b18d73ee4ab9253fc41ac2e21bd34af29b60  zh-dark-before-general.png
```
