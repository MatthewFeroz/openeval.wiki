# Sprint 4 plan: OpenEval

> **This is a plan.** It was written up late, on November 16, 2026. Items are not marked done without linked evidence.

Sprint 4 runs from November 11 to December 2, 2026 (course weeks 11–13) and ends with the Final Presentation. Owner: Matthew Feroz (solo; coding agents assist and are disclosed in each PR).

[Milestone: Sprint 4](https://github.com/MatthewFeroz/openeval/milestone/4) · [Project](https://github.com/users/MatthewFeroz/projects/2)

## Sprint goal

Close the remaining acceptance gates with real evidence, get the docs and wiki current under the OpenEval name, and prepare the Final Presentation.

## Committed

| # | Item | Issue | Owner | Estimate |
| --- | --- | --- | --- | --- |
| 1 | #16 (parent #9): first run with a fresh Clerk account on openeval.howaiworks.io: sign up, pair an isolated worker, run the no-model check and an Oracle evaluation, following `docs/sprint-1-acceptance.md`. No paid model runs. | [#29](https://github.com/MatthewFeroz/openeval/issues/29) (carried over from Sprint 3) | Matthew Feroz | 6 h |
| 2 | #17 (parent #11): live report checks in real browsers using `tests/fixtures/report-sharing.json`: publish, open as owner/editor/viewer/anonymous, remove membership, revoke the share link, and confirm history and downloads are denied afterward. | [#30](https://github.com/MatthewFeroz/openeval/issues/30) (carried over from Sprint 3) | Matthew Feroz | 6 h |
| 3 | Wiki refresh: rebrand Heval → OpenEval, fix MatthewFeroz/heval links, update Home and Technology Stack, add status reports for weeks 9–12, and write real Sprint 3 and Sprint 4 pages. | [#31](https://github.com/MatthewFeroz/openeval/issues/31) (carried over from Sprint 3) | Matthew Feroz | 4 h |
| 4 | Merge PR #27 (launch-blocker docs) and PR #28 (privacy and terms pages; the run database loads without blocking the homepage). | [#32](https://github.com/MatthewFeroz/openeval/issues/32) (carried over from Sprint 3) | Matthew Feroz | 2 h |
| 5 | Final Presentation prep, due December 2: slides, a live demo path (homepage run database → sign-in → worker setup → Oracle run → report sharing), and a backup recording. | [#33](https://github.com/MatthewFeroz/openeval/issues/33) | Matthew Feroz | 8 h |

Carried-over items 1–4 keep their Sprint 3 issues (milestone due November 22, which falls inside this sprint) so their history stays in one place.

## Optional (only if time allows, and only with an explicit go-ahead to publish)

| # | Item | Issue | Owner | Estimate |
| --- | --- | --- | --- | --- |
| 6 | Republish the CLI following `docs/publishing-cli.md` so npm shows the MIT license (0.3.1 still shows UNLICENSED). Publishing needs Matthew's npm two-factor approval. | [#34](https://github.com/MatthewFeroz/openeval/issues/34) | Matthew Feroz | 2 h |

## Capacity and sequence

About 26 committed hours plus contingency over three weeks (estimates are planning judgments, not logged time). The acceptance checks go first because they need Matthew's own accounts and machine:

- Week 1 (Nov 11 – 17): merges (#27, #28), wiki refresh, start #16/#17.
- Week 2 (Nov 18 – 24): finish #16 and #17 with evidence; start presentation.
- Week 3 (Nov 25 – Dec 2): presentation slides, demo rehearsal and backup recording; optional CLI republish.

## Done criteria

- #16/#17: as defined on the [Sprint 3 plan](Sprint-3#done-criteria); each closed issue links a tested revision, its check results, sanitized evidence and remaining limitations.
- Final Presentation: slide deck and backup demo recording exist and are linked from the issue before December 2; the live demo path has been rehearsed end to end at least once on production.
- Optional CLI republish: a new version is on npm with `"license": "MIT"` and the packaged LICENSE, installed and smoke-tested from the registry, following the coordinated release checklist. Not started without Matthew's explicit OK.

Anything without evidence stays open and is reported as such in the final presentation.

## Out of scope

Paid model studies, new collaboration features, and deployment changes beyond what merging to main already does.

## Outcome at sprint end (recorded December 2, 2026)

This section is an addendum. The plan text above is unchanged.

Per the [December 1 status report](Status-Report-2026-12-01) and public evidence checked on December 2:

- PRs [#35](https://github.com/MatthewFeroz/openeval/pull/35) (Harbor 0.27.0), [#36](https://github.com/MatthewFeroz/openeval/pull/36), [#37](https://github.com/MatthewFeroz/openeval/pull/37), [#38](https://github.com/MatthewFeroz/openeval/pull/38) (CLI 0.4.0) and [#39](https://github.com/MatthewFeroz/openeval/pull/39) merged. CI on `main` at `9e4bfeb` is green ([run](https://github.com/MatthewFeroz/openeval/actions/runs/47000931526)).
- `@mattferoz/openeval` 0.4.0 is on npm with license MIT (optional item 6 / [#34](https://github.com/MatthewFeroz/openeval/issues/34)). `npm view @mattferoz/openeval@0.3.1 license` still reports `UNLICENSED`.
- The Final Presentation deck was submitted on Canvas on December 2 ([#33](https://github.com/MatthewFeroz/openeval/issues/33)). This addendum does not re-check the Canvas submission.
- [#16](https://github.com/MatthewFeroz/openeval/issues/16), [#17](https://github.com/MatthewFeroz/openeval/issues/17), [#29](https://github.com/MatthewFeroz/openeval/issues/29), [#30](https://github.com/MatthewFeroz/openeval/issues/30), [#31](https://github.com/MatthewFeroz/openeval/issues/31) and #33 were closed as completed on December 2. The December 1 status report states that #16, #17, #29 and #30 were closed without the evidence those issues required, and does not treat them as accepted. #31 (wiki refresh) was also closed that evening; when checked on December 2, Home and Technology stack still described CLI 0.3.1 / Harbor 0.24.0 and Home omitted the December 1 and November 17 status reports.
- The Sprint 4 milestone is still open, with no open issues left in it.