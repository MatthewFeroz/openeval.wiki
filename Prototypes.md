# Prototypes

Current UI reference, captured October 21, 2026 against public [source `6bd47be`](https://github.com/MatthewFeroz/openeval/blob/6bd47be82952b2509a83766b04cd394ddc8fc46d/package.json). The [September 30 review](Prototypes-2026-09-30) and its original images remain archived. These current captures replace it as the reference for setup, reports and recovery.

> Note added November 16, 2026: these captures predate the October 27 rename to OpenEval (#23), so the screens still show the Heval name, and the CLI notes describe the 0.2.0 packages of that date. They have not been recaptured.
>
> Note added December 2, 2026: these captures also predate Harbor 0.27.0, CLI 0.4.0, and the MCP comparison and tool-preview UI from PRs #35–#39. They have not been recaptured.

## What these images establish

The homepage, chart, Clerk form and unavailable-link screen were captured from production without signing in. Setup, evaluation and Studio captures use the real public components with simulated authentication and Convex responses. The report is synthetic. Those images establish layout and controls, not real account acceptance or a worker result.

The separately [measured Oracle result](Acceptance-2026-10-21) came from Harbor/Docker on isolated Linux state. Fresh Clerk signup and real editor/viewer/removal/download acceptance remain open. No model call ran for this review.

## Home and run database

![Current homepage](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes-2026-10-21/01-home.png)

![Current cost versus agent-time chart](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes-2026-10-21/02-cost-time.png)

The database contains the approved sanitized 260-trial snapshot from two published studies. Select a study, filter outcomes and models, then select two runs for an A/B comparison. Arrow keys move between chart dots; Enter selects. Cost provenance and missing values remain visible. These small studies do not establish a general model ranking.

## Sign-in and setup

![Actual Clerk sign-in form](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes-2026-10-21/03-login.png)

![Current installation step, simulated account](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes-2026-10-21/04-install.png)

![Standalone worker check before model credentials, simulated worker](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes-2026-10-21/05-worker-check.png)

`/login` uses Clerk. Runner setup has Machine, Connection, Provider and First evaluation steps. The standalone Oracle worker check can run before connecting a model provider. The setup-enabled source CLI and the registry package can both report 0.2.0 while requiring different Harbor versions. Follow the [first-evaluation guide](https://github.com/MatthewFeroz/openeval/blob/6bd47be82952b2509a83766b04cd394ddc8fc46d/docs/first-evaluation.md) and record the actual artifact, not just its version string.

![Installation at 390 CSS pixels, simulated account](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes-2026-10-21/11-mobile-install.png)

## Saved report and publication

![Synthetic saved report and owner-only sharing controls](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes-2026-10-21/06-saved-report.png)

The saved report opens from setup, Evaluations or Report library. Edit chart in Studio changes presentation, not outcomes. The owner creates a public link, explicitly publishes later saved changes and can revoke the link. Editor and viewer invitations do not grant worker controls. Membership removal and link revocation affect different access paths. Previously downloaded copies cannot be recalled.

![Unavailable link, actual anonymous production request without a token](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes-2026-10-21/10-unavailable-link.png)

This image verifies incorrect-link guidance only. The [dated hosted check](https://github.com/MatthewFeroz/openeval/blob/6bd47be82952b2509a83766b04cd394ddc8fc46d/docs/evidence/hosted-clerk-2026-10-20.md) records earlier publication and revocation observations. It does not complete real teammate-role acceptance.

## Studio and exports

![Neutral Studio, synthetic data and simulated export history](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes-2026-10-21/09-studio.png)

Studio offers Analysis and Presentation. Social images choose a question and White or Black style. Saving and publication are separate. Export history survives reload. The browser check exercises authenticated download transport with simulated completion; the local Node/Chromium renderer separately generated real PNG and ZIP output. This is not a claim that a real Clerk session downloaded an export.

## Recovery

![Offline guidance with a simulated worker](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes-2026-10-21/07-offline.png)

![Incompatible-selection guidance with simulated profiles](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes-2026-10-21/08-incompatible.png)

An offline worker disables Start experiment and links Runner setup. An incompatible selection explains what to change. Missing-profile and unhealthy setup states offer worker-check/provider recovery; the browser scripts exercise those states. Closing the browser does not stop worker execution.

## Navigation and capture method

Home opens `/evaluations`, `/machines` handles setup, `/reports` lists saved reports, and `/studio?report=REPORT_ID` edits a saved report. Public readers use `/share#TOKEN`; tokens are omitted from this documentation. See [How an evaluation works](How-an-Evaluation-Works) for execution order.

[Capture manifest](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes-2026-10-21/capture-manifest.json) records routes, state, source revision, dimensions and hashes. Playwright Chromium automated the captures after the collaborative preview twice returned `Preview automation snapshot timed out after 15000ms.` Images were visually inspected. Static evidence uses reduced motion; capture-only hooks wait for chart SVG and prevent a fixed header from covering long forms. Source UI and styles were unchanged.

Scripts: [setup](https://github.com/MatthewFeroz/openeval/blob/6bd47be82952b2509a83766b04cd394ddc8fc46d/scripts/first-smoke-ui-smoke.ts), [evaluation](https://github.com/MatthewFeroz/openeval/blob/6bd47be82952b2509a83766b04cd394ddc8fc46d/scripts/evaluation-ui-smoke.ts), [exports](https://github.com/MatthewFeroz/openeval/blob/6bd47be82952b2509a83766b04cd394ddc8fc46d/scripts/hosted-export-ui-smoke.ts). The export script needed a functional assertion fix because neutral themes omit model-logo markup. [Acceptance review](Acceptance-2026-10-21) records the check results and remaining limits.