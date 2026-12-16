# Plan the project across epochs

Use rolling-wave planning. Describe the whole project's intended outcomes and milestones, then detail the work close enough to estimate and assign. The weekly manifest is a FruggalRocks convention for applying this approach. Reuse existing plans, issues, and project boards as the authoritative records. For a project without those records, use `planning/project-plan.md` and a dated manifest per epoch.

## Build the plan from dialogue

Start with what the user has already said about the problem, intended users, desired outcome and constraints. Draft the project brief or update its existing equivalent as soon as there is enough substance to review. Preserve the user's terminology. Distinguish agreed decisions, proposed approaches and open questions. Leave unknown dates, owners and commitments open.

Grow the documents as the conversation develops. A discussion of what a feature must do belongs in scope and acceptance criteria. A discussion of sequencing belongs in the roadmap and milestone schedule. A delivery trade-off belongs in the decision record, with its rationale. Keep these as sections of the main plan until a separate document is useful; link each document to the objectives it supports.

Let a single example do several jobs. If a first release is underspecified, a useful review prompt is “Walk me through one real task someone should be able to finish in the first release.” The answer may identify a user, an objective, a workflow and an observable success criterion. Capture only what the answer establishes; keep one-off examples distinct from general requirements. Reconcile the reply with outstanding questions and retire those it answered before considering another prompt. Leave low-impact unknowns open until a decision depends on them.

At a meaningful change, update the affected document and weekly tasks together. In the asynchronous review outline, link to the draft, summarize what changed and ask the smallest question that would resolve a consequential gap. Apply the user's reply to the authoritative document and carry remaining questions into the next review.

## When guidance runs thin

If a meaningful planning choice still lacks direction, select the question whose answer would change the most near-term decisions. Adapt it to the user's vocabulary and anchor it in what they have already said. Useful starting points include:

- Purpose and people: Who runs into this problem today, and what happens when they do?
- Outcome and evidence: What would someone be able to do that would convince you the project worked?
- First useful scope: If the first version could improve just one part of that experience, which part would you choose?
- Constraints: What does the first version have to work with or preserve?

Ask one at a natural handoff if the answer is needed now, or put it under the relevant objective in the review outline. Use the reply to refine the plan. Resume work as soon as the next step is clear; the prompts are a menu, not an intake sequence.

## Start the plan


At project creation, before any task is dispatched, spec the project's timeline at each interval it will use (day, week, month, quarter as fits): the epoch length and start, what each interval delivers, which version nodes and intersections fall in it, and the schedule of auditor, brief, coordinator and heartbeat. A project without an interval timeline is not started. At the same kickoff, ask the owner and record the answers: goals and success criteria; stakeholders and end users and how they accept work; who reviews (which agents); known risks and who owns each; how changes are approved; what makes a version releasable and who publishes it; budget and agent spend; the daily cycle times. Unanswered items block the start.

Record the purpose, measurable success criteria, scope boundaries, decision owner, delivery constraints, and known assumptions. Mark unknowns explicitly. Break scope into verifiable deliverables. Give each a stable identifier, acceptance criteria, an acceptance owner when known, and a link to its evidence. A milestone marks an event such as acceptance or release.

| Deliverable ID and outcome | Acceptance evidence and owner | Milestone | Predecessors | Approved target | Current forecast or actual |
| --- | --- | --- | --- | --- | --- |
| D1 · Import existing projects | Migration fixtures pass and product owner accepts compatibility | M1 · Compatibility accepted | Representative fixtures available | Pending approval | Forecast after fixture review |

For example, objective O1 is “Users can reopen supported legacy projects with their settings intact.” D1 supports O1. Implementing the importer, checking a legacy fixture, and fixing a settings mismatch are separate tasks under O1. Keep the objective ID stable through revisions and across weeks.

The row is illustrative. Use an agreed baseline when one exists. Keep an original approved date visible when updating the forecast. Record who approved a revised baseline and why.

O1 can itself sit under O3, “Users can migrate a workspace.” In the review outline, indent O1 under O3. Keep the importer tasks and their evidence on O1. Review O3 against the end-to-end migration criteria, including how its parts work together. If the migration scope changes, revisit only the affected children and tasks. Store parentage separately from the stable objective ID so moving a branch preserves outstanding review replies.

## Build a timeline

1. Break each near-term deliverable into activities, including reviews, testing and acceptance. Estimate effort and elapsed duration separately. Record ranges or assumptions where confidence is low.
2. Sequence activities by dependency. Apply working calendars, owner availability and external wait times. Parallelize independent work where capacity allows.
3. Calculate the earliest feasible finish from predecessor finishes and activity durations. For a committed deadline, work backward to identify the latest feasible starts. Flag the chain controlling the finish and activities with little scheduling slack. Recheck after resolving resource conflicts.
4. Compare forecasts with targets. If a milestone is at risk, record the cause, impact and options. Follow the project's existing decision process for changes to approved scope, schedule or cost.

## Versions

- Every module uses MAJOR.MINOR.SUB.REVISION.
- 1.0 means fully functional. A new major may be completely different code.
- A minor marks an intersection: a state another module depends on.
- An even SUB is correct, stable and releasable. An odd SUB is development (alpha or beta).
- REVISION is the build number. Example: 1.0.0.<build> is the first public release.
- Publish only releasable code: 1.0 or later, with an even SUB. Keep everything below that private, even code that is a priority.
- Put a release's required dependencies alongside it. Optional plug-ins stay private until each reaches its own 1.0.

## The forest plot

- The roadmap is a forest or intersection plot. Time runs on one axis; modules (apps, plugins, frameworks, libraries) sit on the other.
- Each module is a tree, born at a date, with a size.
- An intersection links two trees: one must reach a version by a date for the other.
- Place each new idea where it meets existing trees.
- Map plans, objectives and milestones onto trees and intersections.
- Draw each tree as a labelled box with its timeline running right. Versions are nodes on it: solid before the latest landed node, dashed after.
- Every version node is a snapshot of the tree's evolving spec (one spec file per tree, each item tagged with the version that delivers it) and needs a target date. Flag a missing date; never guess one.
- Every intersection starts from an exact provider version, ends at the consumer's feature, names the spec item it relies on and has its own date. Intersections define requirements: a provider version's requirements are its incoming links. Flag unmet requirements and links due before their provider.
- Clicking a version shows what it adds since the last one, its date, its requirements (met or unmet) and its dependencies.
- Prompt the user for ideas per tree, write them as the next version's spec items, and estimate the date from agent availability (quota left, open tasks, measured cost per landed task). Let the user accept or move it; keep the first target.
- Score delivery by days early or late against each version's first target. Estimate honestly; never pad dates.
- A timeline is drawn over any epoch: day, week, month, quarter or year. The forest can be viewed at each scale (time ticks, grouping of nodes and the epoch's manifest change with it); the default is the project's epoch.
- When the user names a priority tree, focus on it reaching its intersections on time. Start the trees that meet it early enough to be ready.

### Scopes

- A project is one plane: its own forest of codebases (apps, plugins, shared libraries) converging on its intersections, with its own plan, manifests and priority tree.
- Several projects can run at once, each on its own plane. Keep their plans, dates and scores apart.
- A codebase shared by several projects (often a library) is one tree with one spec and one version line. It appears in each plane that uses it; a version made for one project is visible to all.
- Planes intersect where one project needs a shared tree, or another project's tree, at a version by a date. Treat it as an ordinary intersection, labelled with both projects. A date change on a shared tree is flagged in every plane it touches.
- FruggalRocks runs projects only. Singleton or non-project code is out of scope: its author follows up on and orchestrates it. Show such a codebase only as an outside tree where a project depends on it.
- Rank work across planes by the user's priority project first, then by the earliest intersection at risk.

## Open, update and close an epoch

At opening, select ready work that fits available capacity and advances the next milestone. Include the epoch dates and objective. A compact manifest row can read:

| Task | Parent objective | Deliverable or milestone | Status and owner | Done when | Evidence, blocker or next action |
| --- | --- | --- | --- | --- | --- |
| T3 · Exercise legacy import | O1 | D1 / M1 | Active · owner pending | Supported fixtures pass | Obtain the missing v1 fixture |

During work, update the row when evidence or next actions change. When a finding changes a cross-week forecast, dependency, risk or objective, update its plan entry at the same checkpoint. A passing task check establishes task progress. Record deliverable acceptance when its criteria and acceptance process are satisfied.

At close, record actual finishes and evidence, refresh affected milestone forecasts, and link unfinished tasks into the next manifest with their status intact. Keep speculative follow-ups in a candidate section until selected. Preserve one authoritative issue or entry per task across rollover.

## Present the review outline

1. **O1 · Reopen legacy projects — ready for review**
   - Result: All supported fixtures reopened with their saved settings. Evidence: linked fixture report.
   - Your review: Does this meet the compatibility objective, or which case needs a revision?
2. **O2 · Export project settings — decision pending**
   - Your review: Which fields belong in the exported file?
   - Impact: Field selection is pending. File-writing work can continue.

For each objective, record the latest review outcome and next follow-up. When the user requests a change, capture what changed, revise affected acceptance criteria and tasks, and review the updated evidence with them. An unanswered review stays pending across weeks. Close the objective when the user or designated acceptance owner accepts it, or record their decision to retire it.

## Tailor supporting records

- For risks, capture uncertain events, likely impact, response and owner. Track an existing blocker as an issue with an action and next review.
- Record consequential decisions and changes with rationale, affected deliverables, date and approval status. Link stakeholder updates to decisions needed, forecast changes and blockers.
- Add a cost or resource forecast when budget or shared capacity constrains delivery. Record quality checks, release or handover evidence, and outstanding ownership at closure.
- Keep small projects in one plan with short sections. Split out registers or schedules when their size or ownership warrants it. At resume, open the current manifest row and follow links only as needed.

This workflow adapts PMI guidance to coding projects. [PMBOK Guide](https://www.pmi.org/standards/pmbok) · [Practice Standard for Scheduling](https://www.pmi.org/-/media/pmi/documents/public/pdf/certifications/practice-standard-scheduling.pdf)
