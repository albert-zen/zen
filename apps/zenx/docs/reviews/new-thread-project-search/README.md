# Selecting the matching project in a new conversation

**Evidence only.** ZenX merged [#761](https://github.com/albert-zen/zen/commit/9e65c3493b668e25d34c3942974716b7360b2e7e) and an isolated renderer candidate. Actual App and new-thread composer, Linux Chromium 131 offline, Graphite, DPR 1; projects and calls are synthetic. This is not a native macOS or Windows recording. No product candidate code is published here.

| State | Baseline | Candidate |
| --- | --- | --- |
| 960 × 680, light Chinese, search for 无项目 from the input-area chip | [One option and a contradictory empty message](light-baseline-match.png) | [The matching option, no empty message](light-candidate-match.png) |
| 1280 × 800, dark English; press Enter on the only matching No project option from the heading picker | [Search remains open](dark-baseline-enter.png) | [Picker closes and draft context is No project](dark-candidate-enter.png) |
| Return to the original project | — | [The original text is back](dark-candidate-return.png) |
| Search that matches nothing | — | [The actual empty state stays](light-candidate-no-match.png) |

- The published ZenX chooser already supports Arrow Down/Enter. It does not select from the search field itself. The isolated candidate accepts plain Enter only if a nonblank query leaves exactly one selectable choice. With multiple candidates it still waits for an explicit choice; there is no guessing between paths. No project participates in the same choice count. Add project remains a separate action.
- Searching the full path picks the intended project. A composer chip and the heading agree. We explicitly wrote different texts under two projects and switched both ways: each reappeared in its own project. A different project with no saved draft shows an empty composer by the existing design; **the original draft is retained in its project, not moved**. No conversation started and nothing was sent.
- RTL and physical IME input were not tested. The two dispatch guards were exercised with synthetic composing Enter and the legacy Enter/229 marker, then a normal Enter. When the change keeps the same draft instance, focus returns to its initiating trigger; Escape similarly returns. When changing to a different draft instance, the trigger remounts and focus can fall to the page on both versions. This candidate does not address that existing transition.

## Reference

- [T3 Code #34166](https://github.com/pingdotgg/t3code/pull/34166) is an unmerged proposal about Add project position, but its author describes in-app searching followed by Enter selecting the highlighted project in the **same new-thread heading journey**. The current study did not rerun T3. Zen accepts Enter only for one visible result rather than adopting automatic first-match selection.
- [T3 Code #29798](https://github.com/pingdotgg/t3code/pull/29798) supplies adjacent actual-dev-app author images in a 1279 × 800 light viewport: [picker with both project and No project plus an Enter hint](https://github.com/OlegBezr/t3code/blob/72505d223959c524f6fc8d52adccfba1c69583ae/pr-29798-evidence/before.png) and [resulting blank project draft](https://github.com/OlegBezr/t3code/blob/72505d223959c524f6fc8d52adccfba1c69583ae/pr-29798-evidence/after.png). Original bytes inspected, not reposted. The proposal addresses whether the picker opens on New thread, not a filtered no-project result or workspace-specific draft retention. These neighboring visuals and the reported keyboard behavior do not constitute a matched visual score.

## PNG integrity

```text
f083663ae1b88ea5432aba612b69c237893ca48673eef549c2b7cf168324956a  dark-baseline-enter.png
8d64f266192e66828c29639e984d82758d2da29e0708627ab3da628f783289d2  dark-candidate-enter.png
7ddec361f0d15aa36caff400665380dd1147a53e8c271896e5f1e7783966a529  dark-candidate-return.png
a14c580f2e862e394709868b0d6538d071b2f081480c0fe5a47e9b047cfce08c  light-baseline-match.png
b5ec504066cfd4933b7e36532eb2f0f0ab0461531c91f24736ee897e18216e77  light-candidate-match.png
59c284b1e88c5b33512f13d26f2196ba026ef13831dacac1b8849262f988adb6  light-candidate-no-match.png
```
