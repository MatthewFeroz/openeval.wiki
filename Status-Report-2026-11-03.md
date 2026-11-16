# Status report: November 3, 2026 (Sprint 3, week 1 of 2)

Sprint 3: October 28 – November 10. Reporting period: October 28 – November 3. Author: Matthew Feroz. Prepared late, on November 16, from the repository, pull request and issue records.

## Overall status: AMBER

All of the week's code work landed on October 28 and CI on main passed. OpenEval is now MIT-licensed, fully renamed where it is safe to rename, and has share cards and report deletion. The two real-account acceptance checks (#9/#16 and #11/#17) were not run this week and remain open. No repository changes were recorded October 29 – November 3.

## Completed October 28 – November 3 (all merged October 28)

- PR #24 Launch polish: a 1200×630 social share card; optional hosted telemetry (Web Analytics only on public routes, and Sentry limited to exception types and code locations, both off until configured); and owner-controlled report deletion. Owners type the report title to confirm. The backend deletes report data, drafts, evidence, access records and exports in one step, keeps evaluation history and used share tokens, and refuses to delete baselines, active evaluations or exports still rendering.
- PR #25 Renamed the remaining "heval" names to "openeval" in links, package and type names, events, test hosts and docs. Names that saved files, installed workers or production still read (HEVAL_* env vars, the `heval` CLI alias, artifact types, ~/.heval state) were kept on purpose.
- PR #26 Licensed OpenEval under MIT (LICENSE in the root and the CLI package; packing now fails without it). Versions up to 0.3.1 already on npm stay UNLICENSED until the next CLI release.
- PR #22 Fixed the hosted-export browser test for the neutral public theme (test-only change).
- Opened PR #27 (docs): marks the license and onboarding-command launch blockers resolved. The published `npx @mattferoz/openeval@latest setup --harnesses codex` (0.3.1) was run on macOS Docker Desktop from an empty directory; it built and started the worker and served the setup page. It stopped before account pairing, which needs a real sign-in.

**Testing:** After #24 and #26 were combined on main: ESLint, tsc, 78 unit tests, 62 CLI tests (1 skipped) and 108 backend tests passed, and the packed CLI contains the MIT LICENSE. #24 also passed 38 Playwright tests and a clean Docker setup smoke test (Oracle 1/1, restart/recovery) with no model calls. #25 passed lint, tsc, build, 76 unit, 104 backend, 62 CLI, 44 server and 15 proxy tests plus the packed CLI smoke test.

**Feature status:** Report deletion, share cards and MIT licensing are developed, tested and integrated. Hosted sign-in, worker pairing and report sharing are integrated, but real-account acceptance (#16, #17) is still pending. Nothing was published to npm.

**Resource utilization:** Matthew Feroz is the sole developer. Claude Code assisted on PRs #24–#27, and Codex in T3 Code assisted on PR #22 (disclosed in each PR). No hours log is kept.

**Team activities:** One-person project, no team meetings. A single working session on October 28 produced PRs #24–#26 and #27 and merged #22.

## Changes and decisions

- Chose the MIT License so OpenEval can be called open source at launch. Apache-2.0 was tried in #24 first and dropped in favor of MIT.
- Kept legacy `heval` identifiers where renaming would break saved reports, installed workers or production.
- Telemetry is opt-in by configuration and strips user state and private URLs.

**Next week:** run #16 and #17 against production, merge PR #27, and refresh the wiki for the OpenEval name.

**Links:** https://github.com/MatthewFeroz/openeval/pull/24 · https://github.com/MatthewFeroz/openeval/pull/25 · https://github.com/MatthewFeroz/openeval/pull/26 · https://github.com/MatthewFeroz/openeval/pull/22 · https://github.com/MatthewFeroz/openeval/pull/27
