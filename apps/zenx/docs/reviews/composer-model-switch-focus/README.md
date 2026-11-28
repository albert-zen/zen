# Change an existing thread's model without losing keyboard focus

Baseline is the merged #761 renderer at `9e65c3493b668e25d34c3942974716b7360b2e7e` (tree `6982b4f87a4f65af15f46a98120eb22ffeb107d4`). The candidate is that same renderer plus an isolated, **unmerged** ComposerModelMenu change. Original screenshots from the full renderer in Linux Chromium 131.0.6778.0 with synthetic thread, model catalog and protocol replies, in an offline browser context. No native desktop shell, OS accessibility technology, real Host/provider, network, or actual message send in this comparison.

| State | Merged | Local candidate |
| --- | --- | --- |
| Awaiting response · 1280×820 · light · Chinese UI | [PNG](light-exact-01-pending.png) | [PNG](light-candidate-01-pending.png) |
| Request rejected · 960×820 · dark · English UI | [PNG](dark-exact-02-failed.png) | [PNG](dark-candidate-02-failed.png) |
| Retry accepted · 960×820 · dark · English UI | [PNG](dark-exact-03-applied.png) | [PNG](dark-candidate-03-applied.png) |

Open the existing synthetic thread; leave a draft. Keyboard into the model menu, filter duplicate “Text Stable” entries by the second version date and press Enter on it. Hold the single settings request unresolved. Merged drops focus to the page body during the wait and leaves it there after either result. Candidate keeps the focus ring on the original temporarily inactive control. Enter, Space, both vertical arrows and a pointer click during the wait do not reopen the menu or repeat the request.

Reject the first request: both preserve the old checked model, the unsent draft and the existing error. The candidate can reopen directly with Enter and retry; merged needs focus moved back explicitly. Resolve the second through the existing native-shaped settings event, and confirm the exact second version is now checked; the closed model label intentionally remains “Text Stable” for both versions. Finally, select a third model, move to the draft before the response, and confirm the successful update does not steal focus. Both themes passed this sequence in both versions; no send occurred and the draft matched exactly. The waiting-state outline is visible in the PNGs; actual focus and request counts were checked in the browser, not inferred from pixels.

Interaction reference: [W3C APG on focusability of disabled controls](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/#focusabilityofdisabledcontrols). Adopt the temporarily inactive but distinguishably focused control, not a wider menu or a new retry button. The earlier Cherry Studio duplicate-name example concerns version recognition, not focus while waiting for an existing thread to change model. Same-state external app run, native screen reader check and independent score: not available. This documentation does not ship the change.
