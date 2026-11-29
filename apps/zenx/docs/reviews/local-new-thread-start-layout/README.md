# Start a new local conversation from one focal point

**Evidence only.** Baseline: [ZenX #761 squash commit](https://github.com/albert-zen/zen/commit/9e65c3493b668e25d34c3942974716b7360b2e7e). Candidate: isolated local changes to the new-draft layout and heading-picker bounds. No product source is included in this evidence directory or its commit.

| State | Merged ZenX | Local candidate |
| --- | --- | --- |
| 1279 × 800, Graphite light, English, selected project and empty draft | [Original PNG](light-baseline-empty.png) | [Original PNG](light-candidate-empty.png) |
| 1280 × 800, Graphite dark, English, after typing two lines without sending | [Original PNG](dark-baseline-typed.png) | [Original PNG](dark-candidate-typed.png) |
| 960 × 680, Graphite light, Chinese, heading project chooser opened with a two-line draft | [Original PNG](zh-baseline-project-picker.png) | [Original PNG](zh-candidate-project-picker.png) |
| 360 × 560, Graphite light, English, with a 20-line draft scrolled to its end | [Original PNG](compact-baseline-long.png) | [Original PNG](compact-candidate-long.png) |

## Comparable reference

[T3 Code #29798](https://github.com/pingdotgg/t3code/pull/29798), [original author PNG](https://github.com/OlegBezr/t3code/blob/72505d223959c524f6fc8d52adccfba1c69583ae/pr-29798-evidence/after.png), an actual development-app image from an unmerged proposal. We inspected the original (blob `01c6c6cbaaf712014a87f8aab9b79d1e7e78003e`); it is linked, not republished. The English state matches the blank, selected-project draft and 1279 × 800 light viewport. Theme, projects, provider and app shell naturally differ. T3 was not rerun here, and its screenshot neither proves current T3 behavior nor covers typing, narrow widths or remote targets.

T3 puts its heading and input in the same visual group, followed by project/branch controls. This candidate borrows that grouping only. It keeps Zen's existing project chooser, separate drafts, machine selection and composer settings. No new confirmation, destination, project directory rule or conversation-creation path.

## Measured in the ZenX renderer

Linux Chromium 131, DPR 1, actual Zen App and components under a synthetic bridge with blocked external network. Not a native macOS/Windows recording. For the compact case, start at a wider size to set Graphite in Appearance, open a new draft, then resize to 360 × 560.

- At 1279 × 800, heading-to-composer gap is **260.5 → 24 CSS px**. When adding a second line, the merged heading rises 6 px; the candidate heading and composer's top edges stay fixed. The group uses the pane height, not draft text length, for placement. The title is 24 px at desktop widths and 20 px within panes at most 460 CSS px wide. The chooser rows retain their previous text size and weight.
- In the four viewport/theme/language combinations above, open the heading project chooser by keyboard, verify focus reaches the search and its center receives pointer hits, then press Escape. Focus returns to the initiating button. The composer-area project chip also opens and closes by keyboard. Both menus remain separate from sending. A long draft scrolls inside the editor; no horizontal overflow was found in the local candidate.
- At 1279 × 800, switch from This machine to a synthetic remote catalog and back. The text and machine-trigger focus survive both changes; no thread is created and nothing is sent in either renderer path. The remote-target state and an existing-conversation control have byte-identical paired PNGs between baseline and isolated candidate. Switching into that existing thread and back also restores the unsent draft.
- Four focused tests passed: projectless directory allocation only on valid first Send and admission of one ordinary turn, projectless root, Fleet target ownership/locking, and machine keyboard focus. Renderer typecheck and formatting passed. Four renderer paths also passed in the cumulative local stack, alongside three earlier project-search paths. These are not native provider, IME, screen-reader or CI acceptance.

## Independent visual scores

Both reviewers received the same neutral A/B/C stills (app names were still visible) with the same six dimensions. Only the matched light English blank state was scored. Last column is the affordances **visible on the still**, not the actual interaction; behavior was N/O in this comparison. No scores are extrapolated to the full app.

| Reviewer | Still | Hierarchy | Color | Surface consistency | Legibility | Attention allocation | Visible affordances |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.2 Sol | Merged ZenX | 6.5 | 8 | 8.5 | 7.5 | 6.5 | 7.5 |
| GPT-6.2 Sol | Local candidate | 8.5 | 8 | 8.5 | 8 | 9 | 7.5 |
| GPT-6.2 Sol | T3 author image | 9 | 8 | 8.5 | 8.5 | 8.5 | 8.5 |
| GPT-6.1 Terra | Merged ZenX | 6.5 | 7.5 | 8 | 7.5 | 6 | 7 |
| GPT-6.1 Terra | Local candidate | 8 | 7.5 | 8 | 7.5 | 8 | 7 |
| GPT-6.1 Terra | T3 author image | 8.5 | 8 | 8 | 8 | 8.5 | 7.5 |

Both reviewers saw better hierarchy and attention in the candidate than in the merged baseline. Both still found Zen's empty top bar less informative than T3's `server / New thread` breadcrumb and its small machine/folder labels less obviously interactive. Sol also noted T3's bright sidebar competing with its canvas. The improved grouping is not a fix for the top bar or the discoverability of scope controls.

## PNG integrity
```text
cdecc738f8dd5ba623dde9f311dcc3bab2c09644379d94a1779ff75a8a62b491  compact-baseline-long.png
131acf393f457210fd6e7e7dfc0dc05b429d5598352a4a30c9d92cc3489c96a1  compact-candidate-long.png
8b0b4befe872ff867d9721cc1d97772d35b5042e5d8685ec2085bdb7be5c380f  dark-baseline-typed.png
6ee572bfe912fc96f2e15df60842265b578279f8a6e0119a0daea6d4384c5500  dark-candidate-typed.png
d00df5a0a8afb687a63252c05494022dcc88abecd6ee18927b913d70fb96403f  light-baseline-empty.png
1ee14fee825accfc526a00f41a8b8bd880ece668654285b250dc2b2bc521bcc7  light-candidate-empty.png
1f30284d8c641f8ad0ceb65e740e0e3da4c47c60c7a0ab26d317fa1c693f70b0  zh-baseline-project-picker.png
886c24a2493aa1ba868ae25ea728b8335e7657c55c78ee74daffc1926f43cc3c  zh-candidate-project-picker.png
```
