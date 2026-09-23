# Heval — Solution Architecture

Heval is a web workspace for comparing coding agents on the same programming tasks. It coordinates reproducible evaluations on a connected Linux worker, collects test-based outcomes, and turns those outcomes into reports that can be inspected and shared.

**Architecture review · September 23, 2026 · Initial semester baseline**

This baseline describes source revision `0f9315e`, checked after refreshing `origin/main`. “Implemented” means present in that source; it does not imply that every deployment or published CLI package runs the same revision. Future decisions are labeled explicitly.

## Architecture pages

- [Solution Overview](Solution-Overview) — users, workflow, hosting, design decisions, and tradeoffs.
- [Technology Stack](Technology-Stack) — technologies, versions, responsibilities, and infrastructure.
- [Architecture Diagrams](Architecture-Diagrams) — Mermaid C4 context and container views with a key and explanatory notes.
- [Automation](Automation) — existing builds, tests, evaluation execution, deployment scripts, and next steps.

## A short presentation route

1. Start with the problem: comparing agents fairly requires the same tasks, model, environment, and limits.
2. Show the context diagram: who uses Heval and which outside services it depends on.
3. Show the container diagram: the cloud coordinates work; a connected Linux machine executes it.
4. Explain the result path: task verifier → normalized data → private report → optional published revision.
5. Close with the main tradeoff: managed web services simplify delivery, while worker setup and reproducibility remain explicit responsibilities.

## Review and revision record

| Date | Decision or feedback | Follow-up |
| --- | --- | --- |
| 2026-09-23 | Initial architecture documented from the current implementation | Present the context/container views and collect instructor feedback |
| Next review | Instructor feedback pending | Record each comment, decision, affected page, and validation evidence here |

The immediate review questions are whether the worker/cloud split is clear, whether the semester scope is manageable, and which reliability improvement should take priority. No instructor feedback has been received or incorporated into this baseline yet.
