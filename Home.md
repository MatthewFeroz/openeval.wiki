# OpenEval project wiki

OpenEval (named Heval until October 27, 2026) is a web workspace for comparing coding agents on the same programming tasks. The website at [openeval.howaiworks.io](https://openeval.howaiworks.io) coordinates the work; a connected Linux worker runs the evaluation. OpenEval collects verifier outcomes and turns them into private reports that the owner can choose to publish.

- Source: [MatthewFeroz/openeval](https://github.com/MatthewFeroz/openeval), MIT License since October 28, 2026.
- CLI: `@mattferoz/openeval` 0.4.0 under the MIT license (`npx @mattferoz/openeval@latest setup --harnesses codex`). Registry version 0.3.1 was published before the license change and still reports `UNLICENSED`.
- Stack: React and Vite on Vercel, Clerk sign-in, Convex backend, Bun 1.4.2, Harbor 0.27.0 on the worker. See [Technology stack](Technology-Stack).

## Status reports

Stakeholder status reports are posted once and not edited afterward.

- [December 1, 2026](Status-Report-2026-12-01): End of Sprint 4, overall AMBER; prepared December 2.
- [November 17, 2026](Status-Report-2026-11-17): Sprint 4 week 1, overall RED; prepared November 16.
- [November 10, 2026](Status-Report-2026-11-10): End of Sprint 3, overall AMBER; prepared November 16.
- [November 3, 2026](Status-Report-2026-11-03): Sprint 3 week 1, overall AMBER; prepared November 16.
- [October 27, 2026](Status-Report-2026-10-27): End of Sprint 2, overall AMBER; prepared November 16.
- [October 20, 2026](Status-Report-2026-10-20): Sprint 2 week 1, overall AMBER.
- [October 13, 2026](Status-Report-2026-10-13): End of Sprint 1, overall AMBER; prepared October 14.
- [October 6, 2026](Status-Report-2026-10-06): Sprint 1 week 1, overall GREEN.

## Current acceptance

- [December 1, 2026 status report](Status-Report-2026-12-01): Sprint 4 close-out, including Harbor 0.27.0, CLI 0.4.0, and the status of the real-account checks.
- [October 21 acceptance review](Acceptance-2026-10-21): measured Oracle, upgrade/rollback verification, UI captures, and remaining real-account checks as of that date.
- Dated Oracle guide and release checklist from the October 21 review: [reproducible Oracle example](https://github.com/MatthewFeroz/openeval/blob/6bd47be82952b2509a83766b04cd394ddc8fc46d/docs/reproducible-evaluation.md) and [release checklist](https://github.com/MatthewFeroz/openeval/blob/6bd47be82952b2509a83766b04cd394ddc8fc46d/docs/publishing-cli.md#coordinated-release-evidence-and-rollback).

## Sprints

- [Sprint 4](Sprint-4): November 11 through December 2, ending with the Final Presentation.
- [Sprint 3](Sprint-3): October 28 through November 10.
- [Sprint 2](Sprint-2): October 14-27, hosted acceptance and reproducible release.
- [Sprint 1](Sprint-1): September 30 through October 13.
- [Recovery validation](Reconnect-Cancellation-Validation): completed Sprint 1 reconnect/cancellation evidence.

Fresh-account onboarding ([#16](https://github.com/MatthewFeroz/openeval/issues/16)) and real-browser report access ([#17](https://github.com/MatthewFeroz/openeval/issues/17)) were closed in GitHub on December 2, 2026 without the evidence those issues required. The [December 1 status report](Status-Report-2026-12-01) does not treat them as accepted. The Sprint 3 and Sprint 4 milestones are still open, with no open issues left in either.

## Week 5 assignment artifacts

- [Prototypes](Prototypes): current automated public-UI captures, controls, recovery states and the archived September review.
- [How an evaluation works](How-an-Evaluation-Works): a numbered example, sequence diagram, component responsibilities, and failure behavior.
- [Sprint 1](Sprint-1): the two-week work plan, issues, completion criteria, and project board.
- [Week 5 submission notes](Week-5-Submission-Notes): assignment summary and Canvas-ready text.

## Architecture pages

- [Solution overview](Solution-Overview): purpose, users, hosting, data boundaries, and decisions.
- [Technology stack](Technology-Stack): technologies and their responsibilities.
- [Architecture diagrams](Architecture-Diagrams): context, containers, and execution sequence.
- [Automation](Automation): existing CI, release checks, and evaluation automation.

## Review and revision record

| Date | Feedback or finding | Change and evidence |
| --- | --- | --- |
| 2026-12-02 | Sprint 4 shipped Harbor 0.27.0, CLI 0.4.0 (MIT on npm), and MCP comparisons (#35–#39). Home still listed CLI 0.3.1/`UNLICENSED` and Harbor 0.24.0, and omitted the December 1 and November 17 status reports | Refreshed Home and Technology stack against `9e4bfeb` (CI green on main). Linked the December 1 and November 17 reports. Dated reports keep their original wording |
| 2026-11-16 | Product renamed to OpenEval (#23, #25), MIT license (#26), legal pages (#28) | Rebranded current pages, moved repository links to `MatthewFeroz/openeval`, refreshed Home and Technology stack against `c83e993`. Dated reports keep their original wording |
| 2026-10-21 | Released Clerk/Harbor 0.24 workflow and run database | Refreshed current references and automated captures; linked measured Oracle and rechecked upgrade evidence; preserved account acceptance gaps |
| 2026-09-23 | Initial architecture baseline | Context/container diagrams and solution/stack/automation pages |
| 2026-09-30 | The author reports week 4 feedback was to explain how the system works better | Added a concrete run walkthrough and sequence diagram; identified the component responsible for each step; explained reconnects, cancellation, and private/public reports |
| 2026-09-30 | Public source advanced beyond the original baseline | Checked public revision `3567263`; updated CLI version, live monitoring, configurable run resources, and CI descriptions; removed developer-specific machine details and obsolete product limits |
| 2026-09-30 | Initial drawn prototypes did not match the application's visual layout | Replaced the mockups with eleven collaborative-preview captures of the public React UI; added source links and documented simulated state and synthetic results |

The feedback above is the author's paraphrase, not a claimed quotation from the instructor. No additional week 4 comments were supplied.

Source documentation describes implementation at the linked revision. It does not prove that every deployment or installed worker runs that revision. Prototype values are illustrative, not benchmark results.