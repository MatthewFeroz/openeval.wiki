# Sprint 3 plan: OpenEval

> **This is a plan.** It was written up late, on November 16, 2026, replacing the earlier stub. Work that already landed is listed as delivered; items still open are due November 22, 2026. Nothing here is marked done without linked evidence.

Sprint 3 covers course weeks 9–10 (October 28 – November 10, 2026). Owner: Matthew Feroz (solo; coding agents assist and are disclosed in each PR).

[Milestone: Sprint 3](https://github.com/MatthewFeroz/openeval/milestone/3) · [Project](https://github.com/users/MatthewFeroz/projects/2)

## Sprint goal

Get OpenEval launch-ready under its new name and finally close the two real-account acceptance gates (#9/#16 and #11/#17) that carried over from Sprints 1 and 2.

## Starting point (October 28)

- Main was at `2907cfd`; CI green.
- Production had been redeployed on October 27 on openeval.howaiworks.io with Clerk configured (PR #23), which removed the blocker on #16/#17.
- Sprint 2 closed #18, #19 and #20 with evidence; #16 and #17 stayed open.

## Delivered in Sprint 3 (merged October 28, CI passing)

| PR | What it delivered |
| --- | --- |
| [#24](https://github.com/MatthewFeroz/openeval/pull/24) | Launch polish: 1200×630 social share card, optional privacy-limited analytics/Sentry, and owner-controlled report deletion (typed-title confirmation; backend removes report data, drafts, evidence, access records and exports) |
| [#25](https://github.com/MatthewFeroz/openeval/pull/25) | Renamed the remaining heval names to openeval wherever nothing external depends on them (env vars, saved artifact types and worker state keep the old names on purpose) |
| [#26](https://github.com/MatthewFeroz/openeval/pull/26) | Licensed OpenEval under MIT (LICENSE in root and CLI package; packing fails without it) |
| [#22](https://github.com/MatthewFeroz/openeval/pull/22) | Fixed the hosted-export browser test for the neutral theme |

## Committed, still open

| # | Item | Issue | Owner | Estimate |
| --- | --- | --- | --- | --- |
| 1 | First run with a fresh Clerk account (#16, parent #9), following `docs/sprint-1-acceptance.md`, Oracle only, no paid model runs | [#29](https://github.com/MatthewFeroz/openeval/issues/29) | Matthew Feroz | 6 h |
| 2 | Live report publish, revoke and owner/editor/viewer/anonymous role checks in real browsers (#17, parent #11), using `tests/fixtures/report-sharing.json` | [#30](https://github.com/MatthewFeroz/openeval/issues/30) | Matthew Feroz | 6 h |
| 3 | Wiki refresh: rebrand Heval → OpenEval, fix links to MatthewFeroz/heval, update Home and Technology Stack, add the missing status reports | [#31](https://github.com/MatthewFeroz/openeval/issues/31) | Matthew Feroz | 4 h |
| 4 | Merge the launch-blocker doc update (PR #27) and the legal pages + lazy-loaded run database (PR #28) | [#32](https://github.com/MatthewFeroz/openeval/issues/32) | Matthew Feroz | 2 h |

Total committed: 18 h of estimates (planning judgments, not logged time).

## Done criteria

1. **Fresh-account first run:** a new Clerk account (never used before) signs up on openeval.howaiworks.io with email verification, pairs an isolated worker, passes the no-model worker check and completes one Oracle evaluation whose result appears in the account. Evidence: tested revision, date, sanitized screenshots/log excerpts, and any defects filed. No paid model calls.
2. **Report access:** using the `report-sharing.json` fixture, a report is published and opened as owner, editor, viewer and anonymous user in separate real browser sessions; membership removal and share-link revocation are performed and the removed/anonymous users are then denied the report, its history and its downloads. Evidence: tested revision, per-role result table, sanitized screenshots.
3. **Wiki refresh:** no current-facing page says Heval or links to MatthewFeroz/heval (historical dated reports keep their content); Home and Technology Stack match current main; status reports for weeks 9–12 exist.
4. **Merges:** #27 and #28 merged with CI green, no force-push, and production checked after merge.

Anything without evidence stays open and moves to Sprint 4 rather than being marked done.

## Sequence

- Week 1 (Oct 28 – Nov 3): launch polish, rename and licensing (delivered Oct 28, above).
- Week 2 (Nov 4 – 10): acceptance checks #16 and #17, then wiki refresh and merges.

## Out of scope

npm publication (optional, Sprint 4), paid model studies, and new collaboration features.

## Outcome at sprint end (recorded November 16)

Per the [November 10 status report](Status-Report-2026-11-10), the delivered items above landed in week 1; items 1–4 did not move during November 4–10 and carried into [Sprint 4](Sprint-4). Their issues stay in this milestone with the November 22 due date.
