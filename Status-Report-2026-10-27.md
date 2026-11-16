# Status report: October 27, 2026 (End of Sprint 2)

Sprint 2: October 14–27. Reporting period: October 21–27. Author: Matthew Feroz. Prepared late, on November 16, from the repository, pull request and issue records.

## Overall status: AMBER

The product moved forward a lot this week, but the two real-account acceptance checks carried over from Sprint 1 (#9/#16 fresh-account onboarding and #11/#17 report access in real browsers) still have no completion evidence, so Sprint 2 did not fully close. The production blocker from the October 20 report (production lacked Clerk settings) was resolved on October 27 when production was redeployed on the new domain with Clerk configured, so those checks can now run.

## Completed October 21–27

- Oct 21: Merged PR #21 — the homepage now shows a database of 260 measured trials from two published studies, a cost-versus-agent-time chart and shareable A/B comparisons; Bun 1.4.2 pinned for Vercel; dated Oracle, worker upgrade/rollback and partial hosted-acceptance records added.
- Oct 21: Acceptance review posted to the wiki (Acceptance-2026-10-21). Ran the published reproducible-evaluation guide from a clean checkout of exact revision 6bd47be: Oracle reward 1, 1/1 passed (a setup pass, not a model score). Rechecked worker upgrade/rollback artifacts against Harbor 0.24. Closed #12, #18, #19 and #20 with linked evidence. #9/#16 and #11/#17 kept open.
- Oct 21: Opened PR #22 to fix a hosted-export browser test that expected model-logo markup the neutral public theme omits (merged Oct 28).
- Oct 27: Merged PR #23 — rebranded Heval to OpenEval and moved the app to openeval.howaiworks.io. CLI package is now @mattferoz/openeval (with `heval` kept as an alias); setup points to the new domain. Production DNS, the Clerk production domain, the Convex Clerk issuer and the Vercel deployment were updated and redeployed.

**Sprint 2 outcome:** 3 of 5 Sprint 2 issues closed with evidence (#18, #19, #20; Sprint 1 parent #12 was also closed). #16 (fresh Clerk account first run) and #17 (real-browser report publish/revoke/roles) carry into Sprint 3.

**Testing:** CI on main passed. PR #23 local checks: lint, tsc, 76 unit tests, 104 backend tests, 63 CLI tests and the packed CLI smoke test for 0.3.1. Paid model runs were not part of this sprint.

**Resource utilization:** Matthew Feroz is the sole developer. Coding agents (Codex in T3 Code and Claude Code) assisted, and each PR discloses this. No hours log is kept.

**Team activities:** One-person project, no team meetings. Working sessions on Oct 21 (acceptance review and issue closeout) and Oct 27 (rebrand and domain move) are recorded in the PRs.

## Changes and decisions

- Rebranded to OpenEval on a new domain (openeval.howaiworks.io); the old heval.howaiworks.io redirects.
- Production was redeployed with Clerk configured, which removes the blocker on #16/#17.
- The owner chose to continue development without waiting for fresh-account acceptance; #16/#17 stay open and are not marked done.

**Next** (Sprint 3, starting Oct 28): finish launch polish and licensing, run the fresh-account and report-access checks, and refresh the wiki for the OpenEval name.

**Links:** https://github.com/MatthewFeroz/openeval/pull/21 · https://github.com/MatthewFeroz/openeval/pull/23 · https://github.com/MatthewFeroz/openeval/wiki/Acceptance-2026-10-21
