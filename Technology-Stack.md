# Technology Stack

This inventory is based on `package.json`, `bun.lock`, `packages/cli/package.json`, `harbor/toolchain.json`, and deployment files at source revision `0f9315e`. Versions below are resolved lockfile versions or explicitly labeled requirements/pins, not claims about the latest public release or every installed machine.

## Main application and infrastructure

| Technology | Version / baseline | Use in Heval | Reason / consideration |
| --- | --- | --- | --- |
| TypeScript | 5.9.3 | Frontend, backend functions, CLI, report tools, shared schemas | Common language and checked interfaces |
| React / React DOM | 19.2.8 | Evaluation UI, reports, runner setup, and Studio | Reusable interactive components |
| Vite | 8.2.2 | Frontend development and production bundling | Static web assets for Vercel |
| HTML / CSS | Web standards | Responsive layout, accessible controls, presentation styles | Browser-native UI styling |
| Bun | `bun@1.4.0` in project manifest | Dependency installation, build scripts, local server and unit tests | Reproducible project tooling with a frozen lockfile |
| Node.js | CLI requires 22+; CI tests 22 and 24 | Installed CLI, worker daemon/supervisor; hosted export actions | Workers do not need Bun for an already-built CLI |
| Heval CLI | Source package `0.2.0-preview.0` | Pair workers, manage profiles, run daemon, inspect local results | Source preview includes runner commands; docs identify published 0.1.0 as viewer-only |
| Convex | SDK 1.45.0; managed service | Backend functions, transactions, subscriptions, queue state, reports and access control | No separately operated Postgres or Redis in the primary path |
| WorkOS AuthKit | React SDK 0.16.2; managed service | Sign-in and identity tokens | Backend verifies identity and applies authorization |
| Vercel | Managed platform; no fixed service version | Frontend hosting and authenticated export-download function | Evaluation compute remains on the worker |
| Vega / Vega-Lite / Vega Embed | 6.4.0 / 6.4.3 / 7.1.0 | Shared chart specifications, interactive previews, SVG-based exports | One definition of the plotted values |
| Vercel Sandbox | SDK 3.3.0 | Isolated Chromium rendering for hosted PNG/ZIP exports | Separate from Harbor/Docker evaluation execution |
| Vercel Blob | SDK 2.8.0 | Private rendered export storage | Authorized downloads; not a raw-log warehouse |
| Git / GitHub | Service/tool versions not pinned here | Source history, reviews, CI, architecture Wiki | Changes and architecture decisions remain reviewable |

## Evaluation execution

| Technology | Version / baseline | Use |
| --- | --- | --- |
| Linux | Required by connected runner; distro not fixed | Worker host or VM; development also uses a Linux worker container on Docker Desktop |
| Python | 3.12+ in runner guide; worker image uses 3.12 | Harbor runtime |
| Harbor | 0.23.0 | Installs/runs harnesses, creates task environments, executes attempts and verifiers |
| Docker Engine / Desktop and Compose | Toolchain records 29.7.2; worker Docker CLI image uses major 29 | Disposable task environments; record actual engine and image digests for each study |
| Codex | Toolchain pin 0.151.0 | Coding harness under evaluation |
| Claude Code | Toolchain pin 2.1.251; manifest also records a prior 2.1.252 drift | Coding harness; resolve and record the actual in-task version before comparing results |
| Pi | 0.84.4 project dependency / toolchain pin | Coding harness under evaluation |
| OpenCode / Terminus 2 / Oracle | Additional supported profiles; exact study versions depend on profile | Broader adapter support; Oracle runs the reference-solution setup check without model calls |
| Merge Gateway | Remote API; model and serving-vendor identifiers recorded per study | Routes inference for selected model/harness combinations |
| DeepSeek V4.1 Flash | Intended initial study model; use the validated catalog identifier in the profile | Hold model/vendor constant while comparing harness behavior |
| Task verifiers | Versioned with task files; content digest recorded | Executable grading independent of the agent's self-report |
| JSON and worker files | Heval schemas / task digests | Normalized reports, profile definitions, local execution state and raw artifacts |

A dependency pin is not proof that an older installed worker uses that version. The Docker Desktop worker image still copies Bun 1.3.14 for its tooling, while the project build manifest requests Bun 1.4.0. The Node-based installed runner is a separate runtime. Align the build environment before rebuilding on that worker; record actual versions in evaluation provenance.

## Quality and documentation tools

| Technology | Version / baseline | Use |
| --- | --- | --- |
| GitHub Actions | Workflow in `.github/workflows/ci.yml` | Build/test jobs on pushes and pull requests |
| ESLint | Lockfile-resolved, manifest uses `latest` | Static analysis; install with the frozen lockfile |
| Vitest / convex-test | 5.0.1 / 0.0.58 | Backend, permissions, export queues, and regression tests |
| Bun test runner | Project Bun baseline | CLI, chart/domain, and server tests |
| Playwright | 1.62.1 resolved | Browser checks, packaged CLI smoke tests, Chromium rendering |
| Markdown / Mermaid C4 | GitHub-managed rendering version | Wiki pages and directly rendered context/container diagrams |

## Supporting paths and future choices

The repository contains a Bun HTTP/WebSocket fixture runner and a Docker Compose/Caddy deployment option. They support older/local workflows and are not required services of the primary Vercel–Convex–connected-worker architecture. PostgreSQL, Redis, Kubernetes, automatic cloud evaluation provisioning, and a central raw-artifact archive are not part of the implemented primary stack.

If the project grows, evaluate artifact storage and retention, managed worker provisioning, stronger workload isolation, and a more explicit version-upgrade policy. Choose these after measuring needs and incorporating architecture-review feedback.

## Sources

[Application manifest](https://github.com/MatthewFeroz/heval/blob/0f9315e/package.json) · [Frozen dependency versions](https://github.com/MatthewFeroz/heval/blob/0f9315e/bun.lock) · [CLI manifest](https://github.com/MatthewFeroz/heval/blob/0f9315e/packages/cli/package.json) · [Evaluation toolchain](https://github.com/MatthewFeroz/heval/blob/0f9315e/harbor/toolchain.json) · [Worker image](https://github.com/MatthewFeroz/heval/blob/0f9315e/deploy/docker-desktop-worker/Dockerfile)
