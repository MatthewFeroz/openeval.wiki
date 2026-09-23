# Automation

Heval automates both software delivery and the evaluation lifecycle. The baseline below distinguishes existing repository automation from proposed semester improvements. This architecture documentation update does not itself launch paid model runs or claim a fresh production deployment.

## Implemented development and CI automation

GitHub Actions runs `.github/workflows/ci.yml` on pushes and pull requests. Dependencies install with `bun install --frozen-lockfile`.

| Job / tool | What runs | What it establishes |
| --- | --- | --- |
| Main verification | ESLint, TypeScript/Vite build, server tests, project/chart tests, Convex tests | Static checks and domain/backend regressions |
| Browser verification | Playwright, evaluation UI smoke, deployment build/browser smoke | Core navigation, interaction, and build-mode behavior |
| Docker smoke | Custom worker build and no-model isolation test | Older fixture runner's Docker boundary; does not prove all Harbor tasks are safe |
| CLI matrix | Type-check, CLI tests, package build and browser smoke under Node 22 and 24 | The produced tarball runs in supported Node environments; CI retains package artifacts |
| Connected evaluation | Pinned Harbor 0.23.0, Docker, live daemon, local Convex, Oracle task, combined-report checks | Execution-to-report integration without paid inference |
| Hosted export regression | Vitest with mocked cloud dependencies | Queue, rendering orchestration, access checks and failure handling; not a live cloud availability test |

Useful local entry points include `bun run lint`, `bun run build`, `bun run test:backend`, `bun run cli:test`, `bun run test:e2e`, and `bun run test:evaluations:e2e`. Docker/Harbor/browser prerequisites differ by command. CI executes these checks; whether passing checks are required for merge depends on repository branch-protection settings, which are not asserted here.

## Build and deployment automation

`bun run build` generates social assets, checks TypeScript, and bundles the frontend. `bun run cli:pack` builds and packages the installable CLI. The CLI package has a prepack validation script so release contents can be checked before publication.

Vercel is configured to execute `scripts/vercel-build.ts`. When `CONVEX_DEPLOY_KEY` is configured, that script deploys Convex and supplies the matching `VITE_CONVEX_URL` to the frontend build. Without it, the script builds the frontend only. Hosting integration, credentials, and environment configuration must exist for an actual deployment; a successful local build alone does not deploy the product.

For presentation exports, `bun run exports:snapshot` builds a renderer snapshot, installs Chromium dependencies, and runs a PNG smoke check. Operators create a new snapshot when renderer code/assets change and configure its ID for Convex. Snapshot creation uses cloud resources. It is not an automatic step of every CI run.

Production secrets belong in service environment settings or restricted local configuration, never browser-prefixed `VITE_` secrets or committed Markdown. Preview deployments should use a separate backend/storage environment or leave cloud rendering unconfigured. CLI publication and worker upgrades are deliberate release steps, not automatic effects of every push.

## Evaluation and report automation

1. Pairing and health checks establish an owned, ready worker.
2. The daemon advertises approved profiles and polls for work. Backend claims coordinate dispatch; task/profile digests detect configuration drift.
3. A separate supervisor snapshots tasks, starts Harbor, enforces deadlines, and records a local outcome. Harbor manages the task environment, harness, and verifier.
4. Normalization converts raw trial artifacts into consistent report data. The daemon uploads sanitized child results; the backend assembles the experiment report.
5. Shared chart recipes produce consistent browser and exported views. Missing metrics remain unknown, and published findings should retain sample sizes and limitations.
6. Hosted presentation jobs save immutable inputs, render in Sandbox, store private files, and release resources on completion/failure. A watchdog addresses interrupted render jobs.

The browser can close while the worker continues. The daemon can restart and recover a supervisor's outcome. An interrupted paid evaluation is not automatically retried on a new worker. Timeouts and trial caps do not constitute precise dollar limits. The model-backed compatibility checks remain opt-in; the normal connected CI setup check uses Oracle rather than model credits.

## Code generation and AI assistance

Convex generates API/type bindings in `convex/_generated/` from backend definitions. Builds also produce CLI bundles, web assets, and report/presentation artifacts. Generated bindings should be regenerated through Convex tooling rather than hand-maintained as a second API contract.

Coding agents are the subject of Heval's evaluation: they generate candidate code inside task environments, and executable verifiers assess that code. This is separate from development assistance used to build Heval itself. For project development, the proposed practice is to use AI tools for scoped scaffolding, documentation, and test suggestions, then review the diff and run relevant checks. No autonomous AI merge or deployment workflow is claimed.

## Planned semester improvements

| Priority | Proposed improvement | Completion evidence |
| --- | --- | --- |
| 1 | Incorporate instructor architecture feedback | Dated response and updated Wiki pages/diagrams with reasons for each decision |
| 2 | Formalize reproducibility checks | Detect toolchain/profile drift and retain source, task, image, harness, model, and vendor identifiers with a small repeatable study |
| 3 | Document release gates and rollback | Record required CI checks, matched frontend/backend/CLI versions, staging smoke results, and rollback procedure |
| 4 | Artifact retention and recovery | Defined local/cloud retention policy and a demonstrated restore of a report plus its audit artifacts |
| 5 | Optional scheduled evaluations and alerts | Explicit budget approval, bounded matrix, failure notification, and no unintended duplicate paid runs |

## Implementation references

[CI workflow](https://github.com/MatthewFeroz/heval/blob/0f9315e/.github/workflows/ci.yml) · [Build/deploy script](https://github.com/MatthewFeroz/heval/blob/0f9315e/scripts/vercel-build.ts) · [Connected evaluation test](https://github.com/MatthewFeroz/heval/blob/0f9315e/scripts/connected-evaluation-ci.ts) · [CLI release guide](https://github.com/MatthewFeroz/heval/blob/0f9315e/docs/publishing-cli.md)
