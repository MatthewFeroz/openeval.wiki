# Solution Overview

## Purpose and application type

Heval is a browser-based evaluation and reporting application with a companion command-line runner. It helps developers and researchers compare coding-agent stacks using controlled programming tasks. A stack consists of a coding harness, a model, a serving provider, and an execution environment. Changing any of those can change the outcome, so Heval records their provenance alongside the result.

The initial study compares Codex, Claude Code, and Pi using DeepSeek V4.1 Flash through Merge Gateway. That is an experiment configuration, not a hard-coded product restriction. The broader source supports other approved harness profiles. Results from small smoke tests establish integration, not a general leaderboard or statistically conclusive ranking.

## Users and access

| User | Main activities | Access boundary |
| --- | --- | --- |
| Evaluator / developer | Configure experiments, inspect trials, compare quality, duration, and cost | Signs in; owns machines, experiments, and reports |
| Worker operator | Pair a Linux worker, approve task profiles, supply model credentials, maintain Docker | Controls the worker and its local configuration; initially the evaluator can fill this role |
| Report collaborator | Review or edit a saved report | Explicit viewer/editor membership; editing presentation does not change trial outcomes |
| Shared-report reader | Read an intentionally published report, including during a class review | Possesses a revocable share link; does not gain machine or private-export access |
| Maintainer | Maintain source, CI, cloud settings, and worker installation | Administrative responsibility rather than an unrestricted public execution role |

## Overall architecture and hosting

The chosen approach separates a **hosted control plane** from a **user-controlled execution worker**. The frontend is React and TypeScript, built with Vite and served on Vercel. WorkOS handles sign-in. Convex hosts backend functions, realtime data subscriptions, durable job state, report data, and sharing permissions.

A paired Linux worker runs the Node.js Heval daemon. It initiates outbound HTTPS requests to Convex to advertise approved profiles, claim queued work, and return status and results. A separate local supervisor launches Harbor and manages deadlines and completion. Harbor orchestrates disposable Docker task environments, the coding harness, and the task's executable verifier. Model calls go through the configured provider, initially Merge Gateway.

The current development environment is an Arch Linux ARM guest in Try Omarchy on a macOS MacBook. The demonstrated worker is a Linux container on the Mac's Docker Desktop, with sibling task containers managed through Docker. This is Linux execution on a Mac-hosted Docker engine; the connected runner is not a native macOS application. The Mac must remain awake for that worker to operate. SSH is an administration channel, not the hosted queue transport. A dedicated Linux machine or VM can replace this development worker.

Private PNG/ZIP presentation exports use a separate path: Convex schedules a rendering action, a Vercel Sandbox runs Chromium, and the result is stored in private Vercel Blob storage. An authenticated Vercel endpoint checks current report access before downloading it. **Sandbox is used for presentation rendering, not for the current Harbor evaluation worker.**

## End-to-end workflow

1. The operator pairs a Linux worker with a one-time code and approves local task/harness/model profiles. Model credentials stay on the worker.
2. The evaluator signs in, selects a compatible worker and evaluation matrix, and submits an experiment. Convex records the experiment and child runs.
3. The daemon claims work. Profile/task digests protect against executing a changed configuration under an old selection; task files are snapshotted for the claimed run.
4. The supervisor runs Harbor. Each trial is one agent/model attempt on one task. Docker supplies the environment, and the task's verifier supplies the outcome.
5. Raw job files remain on the worker. The daemon uploads a normalized, sanitized report; the backend assembles reportable child results into the experiment report.
6. The evaluator inspects the report and edits its charts in Studio. Saving a draft and publishing a report are separate operations. Publishing creates an intentionally shareable revision, and its link can be revoked.

For example, three harnesses × five tasks × two attempts produces 30 trials. A model's statement that it finished does not establish success; the verifier result does. Errors, timeouts, and missing cost data must remain visible rather than being silently counted as successful or free runs.

## Data and trust boundaries

| Location | Data and responsibility |
| --- | --- |
| Convex | User-linked machine records, hashed pairing/runner credentials, run claims, experiments, normalized results, presentation drafts/revisions, memberships, and export metadata |
| Worker filesystem | Local provider secrets, approved profiles, task snapshots, supervisor state, and raw Harbor artifacts |
| Private Vercel Blob | Generated presentation images and ZIP files; not the raw evaluation-log archive |
| Browser | Authenticated UI state and data the current user may access; no Docker socket or worker provider secret |
| Model provider | Receives prompts/task content sent by the coding harness; remote inference is part of the data boundary |

Authorization is enforced by backend ownership/membership checks, not merely hidden buttons. The browser can select advertised profiles; it cannot send arbitrary shell commands or worker paths. The current worker is intended for trusted owners and reviewed tasks. Docker access is powerful, and this design is not yet an open multi-tenant service for arbitrary hostile workloads. The older Bun fixture runner has its own security controls; those must not be assumed to apply to every Harbor task.

## Why this architecture?

| Decision | Reason for choosing it | Alternative and tradeoff |
| --- | --- | --- |
| Hosted UI plus connected worker | Long evaluations outlive browser sessions; existing compute and local credentials can be used | Running everything in web request handlers complicates long jobs and Docker access; workers introduce installation and availability responsibilities |
| React/TypeScript and a modular repository | Shared types and chart recipes reduce inconsistent frontend/backend/report behavior | Many separately deployed microservices would add coordination and operations work before the semester project needs it |
| Convex managed backend | Combines persistent state, transactions, functions, and reactive UI updates | A custom API with Postgres and a separate queue offers more infrastructure control but requires more integration and operations; Convex creates provider coupling |
| Harbor as execution engine | Reuses task, environment, harness, and verifier orchestration | A custom benchmark engine duplicates substantial work; relying on Harbor requires pinning and compatibility checks |
| Explicit local profiles | Gives the operator control over executable tasks, configuration, and credentials | Arbitrary browser-submitted jobs are more flexible but need a much stronger sandbox and policy model |
| Shared normalized data and chart code | Browser reports and exports describe the same trial values | Separate rendering implementations can disagree; normalization must preserve provenance and uncertainty |

## Reliability, scope, and next decisions

Closing a browser does not stop a job. Restarting the polling daemon does not kill its independent supervisor, and reconnection can recover the local outcome. A host reboot is different: execution is interrupted. Claimed work is not automatically replayed elsewhere; only queued work may move to a compatible paired machine. This avoids silently duplicating paid evaluations, but it is not a claim of universal exactly-once execution or seamless failover.

Connected profiles currently allow one agent/model per profile, up to 60 trials, one concurrent trial, and at most a two-hour job deadline. Limits bound runtime and workload size, not exact model spend. Raw artifact durability depends on worker storage; automated archival, retention, and restore drills remain future work.

Semester priorities are a clear configuration-to-report workflow, a repeatable small comparison, accurate provenance, and understandable charts. Managed evaluation-worker provisioning, larger parallel queues, scheduled model sweeps, and stronger isolation are future options. The repository also includes direct Harbor workflows, an account-free local viewer, and an older Bun fixture runner; these are supporting paths, not additional schedulers in the primary hosted flow.

## Implementation references

- [Current evaluation flow](https://github.com/MatthewFeroz/heval/blob/0f9315e/docs/current-evaluation-flow.md) and [connected runner guide](https://github.com/MatthewFeroz/heval/blob/0f9315e/docs/connected-runners.md).
- [Backend schema](https://github.com/MatthewFeroz/heval/blob/0f9315e/convex/schema.ts), [report permissions](https://github.com/MatthewFeroz/heval/blob/0f9315e/convex/reportAccess.ts), and [runner supervisor](https://github.com/MatthewFeroz/heval/blob/0f9315e/packages/cli/src/runner/supervisor.ts).
- [Hosted presentation exports](https://github.com/MatthewFeroz/heval/blob/0f9315e/docs/hosted-presentation-exports.md). Historical deployment notes in source documents are evidence of past checks, not a fresh verification of live services.
