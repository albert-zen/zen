# Renaming the current conversation while the save is pending

Baseline: [the merged ZenX #761 renderer at `9e65c349`](https://github.com/albert-zen/zen/commit/9e65c3493b668e25d34c3942974716b7360b2e7e). Before/after here compares that baseline with a local candidate limited to the header's title form and its pending label style (`c9c1b536af7498693dfd73215c8070c6af0dedd8134096e8cb570b8ca6a8cd19`). The original snapshots are evidence only; no product code is included.

## Actual interaction and result

Choose the pencil beside the current thread name, enter a new name, press Enter, then try Escape or click Cancel before the title service replies. In the merged version the form closes and shows the old name, but the already-submitted request still commits and the heading changes on reply. Despite the UI closing, **that is not a cancellation**. Passing the other tests on baseline does not negate this reproduced transition.

The candidate keeps the form visible and read-only, with a readable localized Saving label and inactive Cancel, until the existing operation settles. Escape and repeated submission cannot cancel or duplicate a sent title change. Editing without saving can still be cancelled, without any title-service call. A refused save leaves the editor and proposed name intact with the existing error; Enter retries. Successful keyboard submission restores focus to the pencil if the user stayed in the form. A click on the inactive button in Chromium can blur the input but does not dismiss the editor. Navigating to another thread while saving is still allowed; the new title applies only to the thread that requested it. Neither unrelated draft was modified, and no conversation message was sent. This is metadata feedback, not a new prompt or a confirmation step.

## Original PNGs

| Actual action while response is held | Merged Zen | Isolated candidate | Outcome |
| --- | --- | --- | --- |
| 1280 × 800 dark English, press Escape | [Baseline](base-dark-02-after-cancel-attempt.png) | [Candidate](isolated-dark-02-after-cancel-attempt.png) | [Candidate, rejection leaves editor open](isolated-dark-04-rejected.png) |
| 960 × 760 light, Simplified Chinese chrome, click Cancel | [Baseline](base-light-02-after-cancel-attempt.png) | [Candidate](isolated-light-02-after-cancel-attempt.png) | [Candidate, successful reply](isolated-light-03-saved.png) |

Cloud Linux Chromium 131, real renderer, Graphite explicitly selected through Settings, DPR 1, synthetic threads and delayed/rejected title bridge; offline, no external requests or page exceptions, not Electron or native screen-reader validation. Two exact-baseline reproductions and four candidate cases (two isolated and two with the local integration stack) completed. Renderer TypeScript and touched-file Prettier passed. Candidate patch not pushed.

**Reference:** Zen's existing sidebar rename already disables Cancel while saving and changes the submit label to Saving. The [pinned T3 Code sidebar source](https://github.com/pingdotgg/t3code/blob/66c4b889e26b103b825469669bb61c2f08e264e3/apps/web/src/components/Sidebar.tsx#L1608-L1633) removes the rename field on submission and gives feedback on failure, without displaying a false Cancel after submission. Zen follows the same distinction between editing and an already submitted change, not its early dismissal. A [T3 macOS report](https://github.com/pingdotgg/t3code/issues/27195) documents lack of feedback on a different version and a different failure, not this race. These are source and issue evidence, not newly run external screenshots. No external or whole-app scoring.
