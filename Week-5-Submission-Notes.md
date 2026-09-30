# Week 5 submission notes

Prepared September 30, 2026 for the three assignments due September 29. GitHub artifacts are dated honestly; no submission date has been backdated. Canvas submission remains pending. The author supplied the course assignment URL and reported signing in, but the collaborative browser lost its automation connection before submission.

## UI prototypes

Completed artifact: [Prototypes](Prototypes). Six desktop screen images cover Home, Machines/setup, evaluation configuration, experiment monitoring, reports/publication, and Studio/exports. A seventh image explains navigation. Each screen has notes about the information shown, available controls, and recovery/error states. Editable SVG and HTML sources accompany the PNGs. Displayed values are illustrative.

Canvas-ready confirmation:

> I posted Heval's initial UI screen images and navigation diagram to the public project wiki's Prototypes page: https://github.com/MatthewFeroz/heval/wiki/Prototypes. The designs cover Home, worker setup, evaluation configuration, monitoring, reports, and Studio, with notes explaining controls and recovery states.

## Architecture update

Completed artifact: [How an evaluation works](How-an-Evaluation-Works), with revised [Solution overview](Solution-Overview), [Architecture diagrams](Architecture-Diagrams), [Technology stack](Technology-Stack), [Automation](Automation), and the [Home review record](Home).

The author reported that week 4 feedback was to explain how the system works better. The update adds a concrete six-trial example, numbered lifecycle with component/state ownership, submission-to-publication sequence diagram, and recovery table. It clarifies that the browser coordinates work, Convex persists/authorizes it, and an outbound Linux daemon plus detached supervisor run Harbor/Docker and upload sanitized results. It separates provisional telemetry, verifier evidence, local raw artifacts, private drafts, published revisions, and presentation exports. Public source revision `3567263` also corrects outdated version/limit/CI statements and removes developer-specific environment details.

Canvas-ready description:

> I updated Heval's architecture wiki to explain how the system works more clearly, addressing the week 4 feedback. I added a concrete evaluation example, a numbered lifecycle identifying each component's responsibility, a sequence diagram, and a recovery table for browser closure, worker disconnects, delayed monitoring, and cancellation. I clarified the browser/Convex/Linux worker/Harbor boundaries, how verifier results become private reports, and how owners publish or revoke report revisions. I also refreshed stack and automation details against the current public source. The walkthrough is at https://github.com/MatthewFeroz/heval/wiki/How-an-Evaluation-Works.

## Sprint planning

Completed so far: four detailed issues, each assigned to @MatthewFeroz and the Sprint 3 milestone, imported into a public Heval project in Todo. A separate saved Sprint 3 board filters to the milestone. The unrelated project and its views remain unchanged. Dates are September 30 through October 13; commitment is 28 hours plus 4 hours contingency.

- [Issue #9: first-run workflow](https://github.com/MatthewFeroz/heval/issues/9)
- [Issue #10: reconnect and cancellation](https://github.com/MatthewFeroz/heval/issues/10)
- [Issue #11: private/public reports](https://github.com/MatthewFeroz/heval/issues/11)
- [Issue #12: reproducibility and release evidence](https://github.com/MatthewFeroz/heval/issues/12)

[Sprint plan](Sprint-3) · [Milestone](https://github.com/MatthewFeroz/heval/milestone/1) · [Board](https://github.com/users/MatthewFeroz/projects/2/views/2)

Remaining assignment requirement: enable and verify automatic repository issue import in the project's native Workflows settings after browser sign-in. Do not submit a statement that this is complete until that step passes.

Canvas draft to use after automatic import is verified:

> I planned Heval's two-week Sprint 3 for September 30 through October 13. Four GitHub issues have detailed descriptions and completion criteria, are assigned to Matthew Feroz, and belong to the sprint milestone. I imported them into the public Heval project and created a separate Sprint 3 board filtered to that milestone, preserving other views. Automatic repository issue import is enabled. The plan is at https://github.com/MatthewFeroz/heval/wiki/Sprint-3 and the board is at https://github.com/users/MatthewFeroz/projects/2/views/2.

## Canvas location and remaining actions

Course assignment entry supplied by the author: https://sit.instructure.com/courses/188949/assignments/701015. Locate the three week 5 assignments in this course and submit the text above after checking each target title. No Canvas submission has been made by this work.

1. Restore the collaborative browser connection.
2. Save and enable native auto-add for `MatthewFeroz/heval` with filter `is:issue is:open`, and verify its saved state/import behavior.
3. Update the pending auto-add status on this page and Sprint 3.
4. Submit the prototype, architecture, and sprint confirmation messages to their corresponding assignments and verify Canvas receipts.

## Validation of the assignment artifacts

Prototype PNGs were rendered through the collaborative browser and visually inspected. Source links are pinned to public revision `3567263`. GitHub queries confirmed the four issue assignees/milestones, imported Todo items, public project, and saved board layout/filter. Documentation and prototype work does not constitute a new application deployment or live evaluation test. The sprint issues remain planned work.
