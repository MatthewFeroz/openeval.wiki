# Prototypes

UI review for the week 5 assignment, captured September 30, 2026. These images render the actual public Heval application at [revision `3567263`](https://github.com/MatthewFeroz/openeval/tree/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38). They replace the earlier drawn mockups, which did not follow the implemented layout closely enough.

The React components, CSS, fonts, icons, and chart renderer are unchanged. A temporary local adapter supplies a signed-in example account, simulated worker/run state, and the repository's [synthetic demo results](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/results/harbor/demo-evaluation.json). These are local UI captures, not evidence of a deployed account or a new evaluation. The report's 120 invented trials are a separate example from the three-trial setup configuration.

## Navigation between screens

![Heval navigation using the implemented routes](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes/07-navigation.png)

Home opens Evaluations directly. A new user first connects a worker through Runner setup. Starting an experiment opens its saved monitoring page. Completed results can be inspected there and opened as a report. The report opens Studio, which returns through View report. The sidebar reopens Evaluations, Runner setup, and the report library. Creating a share link exposes a published report at `/share#token`. The diagram's [editable SVG](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes/07-navigation.svg) documents these links; it is not an application screenshot.

## Home

![Actual Heval home screen](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes/01-home.png)

The landing page explains the coding-agent comparison workflow. Create an evaluation is the main action. Explore the code opens GitHub; Open your report library returns to saved results. The terminal panels below the hero are the application's scripted demonstrations.

Source: [App](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/src/App.tsx) and [LandingHero](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/src/landing/LandingHero.tsx).

## Runner setup and connected computers

![Actual four-step setup screen](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes/02-setup.png)

Setup follows Machine, Connection, Provider, and First evaluation. The first screen provides a copyable CLI command and a Setup is open button. Later steps connect the Linux worker and its local model provider. The capture preserves the source's notice about requiring a setup-enabled CLI build until the next release.

![Actual connected-computers screen with a simulated Linux worker](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes/02-machines.png)

An established account sees Your computers. Each row shows connection/readiness, the number of evaluation options, an enable switch, a menu, and Model provider. Create evaluation and Add computer are separate actions. Disconnect confirmation explains cancellation and the limits of controlling an offline computer.

Source: [RunnerApp](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/src/runners/RunnerApp.tsx), [MachineRow](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/src/runners/MachineRow.tsx), and [FirstSmokeTest](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/src/onboarding/FirstSmokeTest.tsx).

## Evaluation configuration

![Actual worker, benchmark, and harness selection](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes/03-configure.png)

The form is one scrolling column. It selects a worker, installed benchmark, harnesses, and models. This example selects Codex CLI, Claude Code, and Pi for the one-task Heval connection smoke benchmark. The form distinguishes checking a connection from measuring coding capability.

![Actual model picker and provider detail table](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes/03-models.png)

The model list sits beside a detail panel with token rates, context/output limits, capabilities, and provider routes. The example selects DeepSeek V4.1 Flash through particle. Rates are values from the captured catalog, not a current pricing recommendation.

![Actual experiment summary and start control](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes/03-summary.png)

Advanced settings precede the run summary at the bottom. The summary names the experiment and lists three combinations, one trial per harness, and a ten-minute deadline. Start experiment becomes available after the required selections and name are valid. The actual form explains provider charges and unknown billing data.

Source: [EvaluationApp](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/src/runners/EvaluationApp.tsx) and [ModelPicker](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/src/runners/ModelPicker.tsx).

## Saved experiment and monitoring

![Actual experiment screen with simulated live task activity](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes/04-monitor.png)

The saved experiment uses Configure, Run, Inspect, and Publish steps. Each harness/model has an expandable run card. Here one simulated run is active, one completed, and one queued. Task activity and live log expands a trial table and lifecycle events. Prompts, terminal output, and credentials stay on the worker. Cancel unfinished runs is below the cards.

![Actual worker-offline recovery screen](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes/04-offline.png)

When the heartbeat expires, the same page shows Worker offline and explains that queued work waits while local execution may continue. It retains recorded progress. The UI also has a separate Monitoring delayed state when telemetry is stale but the worker is connected.

Source: [EvaluationApp](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/src/runners/EvaluationApp.tsx) and [LiveRunMonitor](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/src/runners/LiveRunMonitor.tsx).

## Report and sharing

![Actual saved report showing the synthetic dataset](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes/05-report.png)

The report identifies owner access and the saved draft version. It shows trial/task counts, a model filter, and the chart. Edit chart in Studio opens the editor. The repository's invented six-model dataset supplies every outcome, timing, token count, and cost shown here.

![Actual report chart, private sharing state, and team access controls](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes/05-sharing.png)

Below the chart, Inspect trial results expands the evidence. Public link off is the initial sharing state. Create share link publishes the saved draft. The owner can also create an editor/viewer invitation. A published link adds copy/open/revoke controls. No public link or invitation was created for these captures.

Source: [ReportsApp](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/src/reports/ReportsApp.tsx) and [ProjectReportView](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/src/reports/ProjectReportView.tsx).

## Studio

![Actual Heval Studio with synthetic data](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes/06-studio.png)

Studio has its own full-width workspace. The left panel controls the recipe, grouping, color, faceting, metric, aggregation, sorting, labels, and intervals. The main area shows summary metrics, filters, and the rendered chart. Chart, Table view, Vega-Lite spec, and Raw trials inspect the same data. The top bar offers View report, Save draft, Project, Bundle, SVG, and PNG export. Saving a draft and publishing it are distinct actions.

Source: [Studio](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/src/studio/Studio.tsx) and [HostedStudio](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/src/reports/HostedStudio.tsx).

## Capture method and next review

The public checkout ran through Vite with Bun. A temporary adapter derived from [evaluation-ui-smoke.ts](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/scripts/evaluation-ui-smoke.ts) replaced authentication and Convex responses only. T3 Code's collaborative preview captured the PNGs, which were visually inspected before publication. No real worker or model request ran. The [capture manifest](https://raw.githubusercontent.com/wiki/MatthewFeroz/openeval/assets/prototypes/capture-manifest.json) records routes, source revision, and image hashes.

The images use the implementation's [workspace layout](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/src/reports/WorkspaceLayout.tsx) and [tokens](https://github.com/MatthewFeroz/openeval/blob/3567263b3f9d36763d9fcb52f6ee84e2dbd06d38/src/tokens.css), including its dark panels, neutral primary buttons, and actual navigation labels. [Sprint 1](Sprint-1) will review the first-run path, keyboard access, and narrow-screen behavior. Those checks are not claimed complete here.

See [How an evaluation works](How-an-Evaluation-Works) for the component responsibilities behind these screens.
