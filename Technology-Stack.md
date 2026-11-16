# Technology stack

Checked against public `main` at `c83e993` on November 16, 2026 (the merge of #28). Versions come from the manifests and the frozen `bun.lock`. They describe what the source requires, not a fresh check of every installed worker. The hosted address and redirect were checked with a live request on November 16.

| Technology | Source baseline | Responsibility |
| --- | --- | --- |
| React / TypeScript / Vite | React 19.2.8, TypeScript 5.9.3, Vite 8.2.2 (lockfile) | Browser UI and production frontend bundle |
| Bun | `bun@1.4.2`, also pinned in the Vercel install and build commands | Dependency installation, build scripts, unit tests, local tooling |
| Node.js | CLI requires 22+; CI uses Node 22, release checks also run Node 24 | Installed CLI, daemon, detached supervisor, hosted actions |
| OpenEval CLI | `@mattferoz/openeval` 0.3.1, bins `openeval` and `heval` (alias) | Pairing, setup, provider connection, daemon, local result viewing |
| Clerk | `@clerk/react` 6.17.5; production instance on `howaiworks.io`, issuer `https://clerk.howaiworks.io` | Sign-in and identity tokens. The production sign-in page offers GitHub, Google, and email and password (seen signed out on November 16) |
| Convex | `convex` 1.45.0 | Backend functions, transactions, subscriptions, durable queue state, reports, permissions and report deletion |
| Vercel | Managed service; production at `openeval.howaiworks.io` | Frontend hosting, legal pages, authenticated export download endpoint. `heval.howaiworks.io` returns a 308 redirect to the new address |
| Cloudflare | DNS for `howaiworks.io` | `openeval` CNAME to Vercel and Clerk's DNS records |
| Vercel Web Analytics / Sentry | `@vercel/analytics` 2.0.1 / `@sentry/react` 11.9.0, both optional | Public-route usage counts and filtered error reports, active only when configured |
| Linux | Required for the connected runner | Operator-controlled execution worker |
| Python / Harbor | Python 3.12+ / Harbor 0.24.0 ([pin](https://github.com/MatthewFeroz/openeval/blob/c83e993a01f58b2459379dc9d13af8e9c83bd700/harbor/toolchain.json)) | Portable task, harness, environment, trial and verifier orchestration |
| Docker Engine / Compose | Available to the worker account | Disposable task environments; record actual image and engine identifiers for reproducibility |
| Coding harnesses | Approved profiles; record actual versions | Agents under evaluation, including Codex, Claude Code, Pi, OpenCode, Terminus 2; Oracle checks reference execution |
| Model providers / Merge Gateway | Selected model and serving vendor | Remote inference; credentials stay on the worker |
| Vega / Vega-Lite / Vega Embed | 6.4.0 / 6.4.3 / 7.1.0 manifest | Shared chart recipes and browser/report rendering |
| Vercel Sandbox / Blob | SDK 3.3.0 / 2.8.0 manifest | Chromium presentation rendering and private export storage |
| GitHub Actions / ESLint / Bun tests / Vitest / Playwright | ESLint 10.9.1, Vitest 5.0.1, Playwright 1.62.1 (lockfile) | Automated verification, connected-evaluation CI, installed-package checks, browser behavior |
| Markdown / Mermaid C4 and sequence | GitHub-managed renderer | Architecture and assignment artifacts |

## License and package

OpenEval's own code is under the [MIT License](https://github.com/MatthewFeroz/openeval/blob/c83e993a01f58b2459379dc9d13af8e9c83bd700/LICENSE) since #26 (October 28, 2026). Third-party dependencies, fonts, harness logos and Harbor keep their own licenses. The source CLI manifest says `MIT`, but the published registry version 0.3.1 still reports `UNLICENSED` (checked with `npm view` on November 16). The next CLI release is the first to ship under MIT; see [publishing the CLI](https://github.com/MatthewFeroz/openeval/blob/c83e993a01f58b2459379dc9d13af8e9c83bd700/docs/publishing-cli.md).

Onboarding command shown by the hosted site: `npx @mattferoz/openeval@latest setup --harnesses codex`.

## Notes

Harness installation dependencies, mutable base image tags and provider model aliases are not frozen by a source dependency pin. Keep task hashes and record actual execution versions for published comparisons. Public synthetic examples are demonstrations, not measured results.

Some `heval` names remain on purpose because saved files, existing installs or production read them: `HEVAL_*` environment variables, the `heval` CLI alias, `~/.heval` state, the `heval-worker` container and artifact type names. #25 lists them.

There is no separately operated Postgres, Redis, Kubernetes cluster or central raw-artifact archive in the primary path. Managed comparisons (added in #23) are in limited beta. The older Bun HTTP/WebSocket workbench and direct Harbor workflows remain separate supporting paths.

[Application manifest](https://github.com/MatthewFeroz/openeval/blob/c83e993a01f58b2459379dc9d13af8e9c83bd700/package.json), [Bun lockfile](https://github.com/MatthewFeroz/openeval/blob/c83e993a01f58b2459379dc9d13af8e9c83bd700/bun.lock), [CLI manifest](https://github.com/MatthewFeroz/openeval/blob/c83e993a01f58b2459379dc9d13af8e9c83bd700/packages/cli/package.json), [worker requirements](https://github.com/MatthewFeroz/openeval/blob/c83e993a01f58b2459379dc9d13af8e9c83bd700/docs/connected-runners.md), [Clerk setup](https://github.com/MatthewFeroz/openeval/blob/c83e993a01f58b2459379dc9d13af8e9c83bd700/docs/clerk-auth.md), and [launch polish (analytics, Sentry, deletion)](https://github.com/MatthewFeroz/openeval/blob/c83e993a01f58b2459379dc9d13af8e9c83bd700/docs/launch-polish.md).

## Acceptance evidence

The [October 21 acceptance review](Acceptance-2026-10-21) links the Oracle guide, the installed-worker upgrade and rollback record, and the remaining account checks. Fresh-account onboarding (#16) and real-role report access (#17) are still open; see [Sprint 3](Sprint-3). Optional legacy WorkOS verification in `convex/auth.config.ts` supports ownership migration when configured; it is not the browser sign-in.
