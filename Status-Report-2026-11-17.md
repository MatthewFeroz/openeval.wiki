# Status report: November 17, 2026 (Sprint 4, week 1)

Sprint 4: November 11 – December 2. Reporting period: November 11 – 17. Author: Matthew Feroz. Prepared November 16 from the repository, pull request, issue and CI records.

## Overall status: RED

A lot landed this week. The two open pull requests were merged, the wiki was brought up to date under the OpenEval name, and Sprint 3 and Sprint 4 were planned in GitHub. But on November 16, a post-merge check found that every query to the production Convex backend returns "Server Error". The public homepage and legal pages load, but signed-in data and shared report links do not. Until that is fixed, the two remaining acceptance checks (#16, #17) cannot be run. The Final Presentation is December 2.

## Completed November 11 – 17

- Nov 13: Opened PR #28. It adds Privacy Policy and Terms of Service pages linked from the footer and lazy-loads the run database so the header and headline render first, with a reload message if the download fails. It also shortens the hero copy, adds the MCP-Atlas six-model study to the studies rail and adds 2 Playwright tests. CI passed on the PR.
- Nov 16: Merged PR #27 (launch-blocker docs: license and onboarding command marked resolved) and PR #28. Both were normal merges with all checks green. CI on main passed after the merge. On production, the homepage, /privacy-policy and /terms-of-service loaded.
- Nov 16: Refreshed the wiki. Current pages now use the OpenEval name, every MatthewFeroz/heval link points to MatthewFeroz/openeval, and Home and Technology Stack were rewritten against the current main branch (c83e993). Dated reports got link fixes only. Added status reports for October 27, November 3 and November 10 (prepared late), plus full Sprint 3 and Sprint 4 plan pages.
- Nov 16: Created the Sprint 3 milestone (due Nov 22) and the Sprint 4 milestone (due Dec 2). Opened issues #29–#34 with done criteria, all assigned to Matthew Feroz, and moved #16 and #17 into Sprint 3. Closed #32 ("Merge PR #27 and PR #28") with links to the merges.
- Nov 16: Ran every check for #16/#17 that does not need a real account, on a clean checkout of c83e993. All passed: 78 unit tests, 62 CLI tests (1 skipped), 108 backend tests, 7 export-authorization tests, 40 Playwright tests, and the onboarding, evaluation, export and run-viewer browser checks (simulated sign-in and backend). The packed 0.3.1 CLI setup check on Docker Desktop passed Oracle 1/1 with no model calls and no account pairing. Results and step-by-step manual lists are posted on #16 and #17. Neither issue was closed.

## Feature status

| Feature | Status |
| --- | --- |
| Legal pages and non-blocking homepage loading (#28) | Developed, tested, merged and loading in production |
| Hosted sign-in, worker pairing, private reports and sharing | Integrated, and automated tests pass with simulated sign-in and backend. Real-account acceptance (#16, #17) is blocked by the production backend errors |
| CLI | 0.3.1 setup check passes. npm still shows 0.3.1 as UNLICENSED; republishing under MIT is optional Sprint 4 work (#34) |

**Resource utilization:** Matthew Feroz, sole developer. Claude Code (through T3 Code) assisted with PR #28 and the November 16 merges, wiki, planning and automated checks. No hours log is kept.

**Team activities:** One-person project, no meetings. Working sessions on November 13 (PR #28) and November 16 (merges, wiki refresh, sprint planning and automated acceptance checks) are recorded in the PRs, issues and wiki history.

## Changes and decisions

- Sprint 3's unfinished items (#16, #17, wiki refresh, PR merges) carried into Sprint 4. The merges and wiki refresh were finished on November 16.
- #16 and #17 moved from the Sprint 2 milestone to Sprint 3, with new close-out issues #29 and #30.
- Added privacy and terms pages before wider launch.
- New blocker: production Convex returns "Server Error" for all queries (found November 16). The merged PRs did not change the backend code, and the build log shows the Convex functions deployed, so the cause is still unknown.

**Next week:** fix the production backend, then run the fresh-account first run (#16) and the real-browser report access checks (#17) with my own accounts and worker, and start Final Presentation prep (#33).

**Links:** [PR #27](https://github.com/MatthewFeroz/openeval/pull/27) · [PR #28](https://github.com/MatthewFeroz/openeval/pull/28) · [Sprint 3 milestone](https://github.com/MatthewFeroz/openeval/milestone/3) · [Sprint 4 milestone](https://github.com/MatthewFeroz/openeval/milestone/4) · [Sprint 3 plan](Sprint-3) · [Sprint 4 plan](Sprint-4) · [#16](https://github.com/MatthewFeroz/openeval/issues/16) · [#17](https://github.com/MatthewFeroz/openeval/issues/17)
