# Prototypes

Initial week 5 UI designs, created September 30, 2026. These are editable screen sketches based on the public Heval workflow, not screenshots of a deployed application. All displayed users, metrics, and run selections are illustrative. They use neutral Heval styling and contain no private study results.

## Navigation between screens

![Navigation between Home, Machines, Evaluation setup, Experiment, Report and Studio](https://raw.githubusercontent.com/wiki/MatthewFeroz/heval/assets/prototypes/07-navigation.png)

A ready evaluator moves from Home to Evaluations. A new evaluator first visits Machines to pair/check a worker. The saved experiment leads to its report when all child runs finish. Studio opens from a report and returns to that report. Reports and Evaluations reopen saved work. The report owner can publish a read-only share link or revoke it; public readers cannot control workers.

## Home

![Home screen prototype](https://raw.githubusercontent.com/wiki/MatthewFeroz/heval/assets/prototypes/01-home.png)

Shows the product purpose and the setup-to-report path. Primary controls are Create an evaluation and Connect a runner. Persistent navigation exposes Evaluations, Machines, Reports, and Studio. An unauthenticated user signs in before private workspace operations.

## Machines and setup

![Machines screen prototype](https://raw.githubusercontent.com/wiki/MatthewFeroz/heval/assets/prototypes/02-machines.png)

Shows worker name, pairing instructions, health, online state, approved profile readiness, and the no-model setup check. Controls create a pairing code, run the Oracle check, open Evaluations, or disconnect. Codes expire. Disconnecting requires clear consequences; an offline worker cannot guarantee immediate task cleanup. The execution worker requires Linux.

## Evaluation configuration

![Evaluation configuration prototype](https://raw.githubusercontent.com/wiki/MatthewFeroz/heval/assets/prototypes/03-configure.png)

Shows online worker, approved task set, harness/model/vendor selection, experiment name, and a live matrix/trial summary. Advanced settings hold attempts, concurrency, retries, resources, and deadline. Starting uses worker compute and may use provider credits. Unsupported/stale combinations and offline workers block launch with an explanation. The current first-smoke flow can run an Oracle preflight before its model task.

## Saved experiment and monitoring

![Saved experiment monitoring prototype](https://raw.githubusercontent.com/wiki/MatthewFeroz/heval/assets/prototypes/04-monitor.png)

Shows each child run's status, provisional task counts, expandable activity details, and available diagnostic reports. The image deliberately shows the offline recovery state. The detailed design also distinguishes a live worker with delayed telemetry. Cancel unfinished runs marks queued work cancelled and waits for acknowledgment on active work. Closing the browser does not stop execution; reopening retrieves saved state. No automatic duplicate run is promised.

## Report and publication

![Report screen prototype](https://raw.githubusercontent.com/wiki/MatthewFeroz/heval/assets/prototypes/05-report.png)

Shows verifier outcomes, sample sizes, provenance, timing and cost interpretation, and diagnostic errors. Controls open Studio, publish a revision, or revoke a public link. Reports start private. Unknown metrics remain unknown. The library also imports normalized Harbor JSON. A small setup task establishes integration rather than general coding capability.

## Studio and exports

![Studio screen prototype](https://raw.githubusercontent.com/wiki/MatthewFeroz/heval/assets/prototypes/06-studio.png)

Shows chart recipe/group/metric/theme controls, sample sizes, chart preview, presentation saving, export status, download, and return to report. Presentation edits preserve trial outcomes. The public Studio keeps Heval's neutral design. Hosted rendering is a separate job and can complete after the browser closes.

## Design decisions and next validation

Keep the primary evaluation lifecycle on the saved experiment page. Put worker maintenance in Machines and presentation controls in Studio. Use text labels with status colors. Show an explicit reason when launch is unavailable, and distinguish an unknown metric from zero. Avoid displaying raw provider secrets or logs.

These initial images are desktop sketches. Sprint 3 will validate the first-run path and record keyboard/narrow-screen findings; these images do not claim completed accessibility or mobile validation. The editable SVG files are beside each PNG in `assets/prototypes/`. Reproduction uses their HTML wrappers in a browser at the same aspect ratio.

See [How an evaluation works](How-an-Evaluation-Works) for system behavior and [Sprint 3](Sprint-3) for the validation work.
