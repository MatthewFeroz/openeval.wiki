# Status report: December 1, 2026 (End of Sprint 4)

Sprint 4: November 11 – December 2. Reporting period: November 24 – December 2. Author: Matthew Feroz. Prepared December 2 from the repository, pull request, issue, npm and CI records.

## Overall status: AMBER

A lot of product work landed at the end of the sprint. The evaluation runtime moved to Harbor 0.27.0, MCP setup comparisons and tool previews were merged, and `@mattferoz/openeval` 0.4.0 was published under the MIT license. The Final Presentation deck (27 slides) was finished and submitted on Canvas on December 2; presentations are in person in Burchard 714 at 6:30 PM. The committed acceptance checks (#16, #17) and their close-out issues were marked completed the same evening, but no new evidence was posted after the November 16 notes that the real-account steps had not been run and that production Convex was returning "Server Error". Until that evidence exists, those items are not treated as done.

## Completed November 24 – December 2

- Nov 25: Opened and merged PR #35. It upgrades the evaluation runtime from Harbor 0.24.0 to 0.27.0, keeps Merge runs equivalent to 0.24, and documents the 0.25–0.27 changes that affect results. Local verification included a packed-CLI Oracle 1/1 setup smoke on Harbor 0.27.0 and the connected evaluation end-to-end check in a Linux container. No model-backed evaluation was run (no Merge key on that machine).
- Nov 25: Opened PR #36 (Compare MCP setups: one harness, model and vendor, two MCP configurations) and PR #37 (side-by-side MCP tool-list preview in the comparison builder, stacked on #36). PR #36 includes a real Merge-credit evaluation on the 5-task TBLite smoke set (Claude Code + `anthropic/claude-sonnet-5`, no MCP vs Context7, both 5/5) and a recording check that counted Context7 tool calls.
- Nov 26 – Dec 1: No commits, pull requests or issue updates were recorded in the repository.
- Dec 2: Follow-up fixes on the MCP branches (credential redaction, cancellation during the probe, tool-preview size limits), then merged PR #36 and PR #37. Both were normal merges. CI on main passed after the merges, including verify, cli, and Connected evaluation end to end.
- Dec 2: Published `@mattferoz/openeval` 0.4.0 to npm (MIT license; tarball SHA-1 `cc6b0d420c981f52826ba2644b9f8f0c49a12b3a`) and merged PR #38, so connected workers can run the new MCP comparison code. `npm view` on December 2 shows version 0.4.0 and license MIT. The published-package smoke test is recorded in the PR.
- Dec 2: Opened and merged PR #39, which turns the MCP tool list into card and collapsible-tree layouts. The evaluation UI smoke test was extended for both layouts.
- Dec 2: Finished the 27-slide Final Presentation deck and submitted it on Canvas. Presentations are in person in Burchard 714 at 6:30 PM.
- Dec 2: Closed #9, #11, #16, #17, #29, #30, #31, #33 and #34 as completed, within about a minute of each other. #31 (wiki refresh) had already been finished on November 16, pending review. #34 is supported by the 0.4.0 publish in PR #38, though the issue itself has no go-ahead or evidence comment. #16, #17, #29, #30 and #33 were closed with no new comments; their last notes (November 16 for the acceptance issues; none for #33) do not include the required real-account evidence, a backup demo recording, or a production rehearsal record.

## Sprint 4 outcome

- Delivered: wiki refresh and PR #27/#28 merges (week 1); Harbor 0.27.0 (#35); Compare MCP setups (#36); MCP tool-list preview (#37, #39); CLI 0.4.0 on npm under MIT (#38); Final Presentation deck submitted on Canvas (#33, slides only).
- Not evidenced (issues were closed anyway): fresh-account first run (#16/#9/#29); real-browser report publish, revoke and role checks (#17/#11/#30); backup demo recording and an end-to-end production rehearsal linked from #33. The November 16 production Convex "Server Error" has no later comment confirming a fix.

Main is at 9e4bfeb (December 2). CI on that revision passed (verify, cli, Connected evaluation end to end).

## Feature status

| Feature | Status |
| --- | --- |
| Harbor 0.27.0 runtime (#35) | Developed, tested and merged. Source and the published CLI 0.4.0 now require Harbor 0.27.0 |
| Compare MCP setups (#36) and tool-list preview (#37, #39) | Developed, tested, merged to main, and shipped to workers in CLI 0.4.0 |
| CLI | 0.4.0 is on npm under MIT. The published smoke test in #38 passed |
| Hosted sign-in, worker pairing, private reports and sharing | Automated and simulated checks still pass, as of November 16. Real-account acceptance (#16, #17) was closed on December 2 without new evidence on the issues |
| Final Presentation (#33) | 27-slide deck submitted on Canvas on December 2. No backup recording or production rehearsal is linked from the issue |

**Resource utilization:** Matthew Feroz, sole developer. Claude Code assisted with PRs #35 and #36; Claude Opus 5.5 in Claude Code assisted with PRs #38 and #39. No hours log is kept.

**Team activities:** One-person project, no meetings. Working sessions on November 25 (Harbor upgrade and MCP PRs) and December 2 (merges, CLI 0.4.0, tool-view UI, issue close-out and presentation submission) are recorded in the PRs, npm registry and Canvas. No repository activity was recorded November 26 – December 1.

## Changes and decisions

- Sprint 4's optional CLI republish (#34) was done as 0.4.0, which also ships MCP comparisons to workers and moves the published CLI onto Harbor 0.27.0.
- MCP comparison work was added during the sprint. It was not in the Sprint 4 plan (the plan listed paid model studies and new collaboration features as out of scope; the #36 verification used Merge credits on a smoke set).
- The remaining acceptance issues were closed as completed on December 2 without the evidence those issues required. This report does not treat them as accepted.
- The Sprint 3 and Sprint 4 milestones are still open in GitHub, with no open issues left in either.

**Links:** [PR #35](https://github.com/MatthewFeroz/openeval/pull/35) · [PR #36](https://github.com/MatthewFeroz/openeval/pull/36) · [PR #37](https://github.com/MatthewFeroz/openeval/pull/37) · [PR #38](https://github.com/MatthewFeroz/openeval/pull/38) · [PR #39](https://github.com/MatthewFeroz/openeval/pull/39) · [Sprint 4 milestone](https://github.com/MatthewFeroz/openeval/milestone/4) · [Sprint 4 plan](Sprint-4) · [#16](https://github.com/MatthewFeroz/openeval/issues/16) · [#17](https://github.com/MatthewFeroz/openeval/issues/17) · [#33](https://github.com/MatthewFeroz/openeval/issues/33) · [#34](https://github.com/MatthewFeroz/openeval/issues/34)