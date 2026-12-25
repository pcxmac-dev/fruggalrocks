# Plan the project across epochs

Use rolling-wave planning. Describe the whole project's intended outcomes and milestones, then detail the work close enough to estimate and assign. The weekly manifest is a FruggalRocks convention for applying this approach. Reuse existing plans, issues, and project boards as the authoritative records. For a project without those records, use `planning/project-plan.md` and a dated manifest per epoch.

## Build the plan from dialogue

Start with what the user has already said about the problem, intended users, desired outcome and constraints. Draft the project brief or update its existing equivalent as soon as there is enough substance to review. Preserve the user's terminology. Distinguish agreed decisions, proposed approaches and open questions. Leave unknown dates, owners and commitments open.

Grow the documents as the conversation develops. A discussion of what a feature must do belongs in scope and acceptance criteria. A discussion of sequencing belongs in the roadmap and milestone schedule. A delivery trade-off belongs in the decision record, with its rationale. Keep these as sections of the main plan until a separate document is useful; link each document to the objectives it supports.

Let a single example do several jobs. If a first release is underspecified, a useful review prompt is “Walk me through one real task someone should be able to finish in the first release.” The answer may identify a user, an objective, a workflow and an observable success criterion. Capture only what the answer establishes; keep one-off examples distinct from general requirements. Reconcile the reply with outstanding questions and retire those it answered before considering another prompt. Leave low-impact unknowns open until a decision depends on them.

At a meaningful change, update the affected document and weekly tasks together. In the asynchronous review outline, link to the draft, summarize what changed and ask the smallest question that would resolve a consequential gap. Apply the user's reply to the authoritative document and carry remaining questions into the next review. A proposed change stays pending, with its scope, date and cost impact shown beside it, until approved under [change control](#cadence-and-registers).

## When guidance runs thin

If a meaningful planning choice still lacks direction, select the question whose answer would change the most near-term decisions. Adapt it to the user's vocabulary and anchor it in what they have already said. Useful starting points include:

- Purpose and people: Who runs into this problem today, and what happens when they do?
- Outcome and evidence: What would someone be able to do that would convince you the project worked?
- First useful scope: If the first version could improve just one part of that experience, which part would you choose?
- Constraints: What does the first version have to work with or preserve?

Ask one at a natural handoff if the answer is needed now, or put it under the relevant objective in the review outline. Use the reply to refine the plan. Resume work as soon as the next step is clear; the prompts are a menu, not an intake sequence.

## Start the plan

At project creation, before any task is dispatched, spec the project's timeline at each interval it will use (day, week, month, quarter as fits): the epoch length and start, what each interval delivers, which version nodes and intersections fall in it, and the schedule of auditor, brief, coordinator and heartbeat, which the coordinator suggests and the owner accepts. A project without an interval timeline is not started.

At the same kickoff, ask the owner and record the answers:

- size: **small** (one module, under two epochs) or **full** (the default). Small keeps the plan, manifest, reviewer and ledger and drops the forest plot, auditor, coordinator panel and risk register;
- goals and success criteria;
- who may start paid work, the spend cap per epoch and the first stop condition (reuse the owner's brief when it already grants these);
- stakeholders: end users, who accepts what, and how each is told;
- who reviews (which agents); known risks; how changes are approved; what makes a version releasable and who publishes it;
- which automatic actions (pushes, publishes, scheduled dispatch) the owner grants, if any;
- the daily cycle times.

Record each unanswered item as open, with an owner and a review date. Start the work it does not block; hold only the tasks that depend on it.

Record the purpose, measurable success criteria, scope boundaries, decision owner, delivery constraints, and known assumptions. Break scope into verifiable deliverables. Give each a stable identifier, acceptance criteria, an acceptance owner when known, and a link to its evidence. A milestone marks an event such as acceptance or release.

| Deliverable ID and outcome | Acceptance evidence and owner | Milestone | Predecessors | Approved target | Current forecast or actual |
| --- | --- | --- | --- | --- | --- |
| D1 · Import existing projects | Migration fixtures pass and product owner accepts compatibility | M1 · Compatibility accepted | Representative fixtures available | Pending approval | Forecast after fixture review |

For example, objective O1 is “Users can reopen supported legacy projects with their settings intact.” D1 supports O1. Implementing the importer, checking a legacy fixture, and fixing a settings mismatch are separate tasks under O1. Keep the objective ID stable through revisions and across weeks.

The row is illustrative. Keep the first approved target visible; delivery is scored against it and it never changes. When the owner re-approves a baseline, record the new target alongside the first, with who approved it and why.

O1 can itself sit under O3, “Users can migrate a workspace.” In the review outline, indent O1 under O3. Keep the importer tasks and their evidence on O1. Review O3 against the end-to-end migration criteria, including how its parts work together. If the migration scope changes, revisit only the affected children and tasks. Store parentage separately from the stable objective ID so moving a branch preserves outstanding review replies.

## Build a timeline

1. Break each near-term deliverable into activities, including reviews, testing and acceptance. Estimate effort and elapsed duration separately.
2. Forecast from recent dispatch-to-land times of comparable tasks, rework included, then add external waits and acceptance time once. Give every forecast as a range (or a point with a stated reserve) beside the first target.
3. Sequence activities by dependency. Apply working calendars, owner availability and external wait times. Parallelize independent work where capacity allows.
4. For the priority tree's chain to its next intersection, a script computes the earliest finish and latest starts from the spec dates and flags the controlling chain and low-slack activities. Flag an intersection when the late end of a provider's range passes the consumer's latest start. Skip whole-forest passes.
5. If a milestone is at risk, record the cause, impact and options, and follow change control.

## Versions

- Every module uses MAJOR.MINOR.SUB.REVISION:

  | Part | Raised for | Example |
  |---|---|---|
  | MAJOR | possibly completely different code; 1.0 means fully functional | 1.5.0 to 2.0.0a |
  | MINOR | a new stage or a major feature release | 1.0.4a to 1.1.0b, 1.1.6b to 1.2.0 |
  | SUB | fixes and minor features, as a release or an update | 1.2.0 to 1.2.2 |
  | REVISION | fixes alone | 1.0.3.1a to 1.0.3.2a |

- MINOR has rules of its own:
  - x.0 is always an alpha (`a`) and x.1 always a beta (`b`). x.2 and above are major feature releases and have no letter. The letter follows the number; nobody chooses it.
  - From x.1 on, each change of MINOR is a release candidate. It gets installers; an x.0, a change of SUB or REVISION and a development build get none.
  - It starts with SUB 0, a changelog section that says what is new since the last MINOR, and the full checks on every system it supports. It may skip numbers (1.1 to 1.5).
  - Every application of the project is built and installed with it where its owner uses it.
  - It marks an intersection: a state that another module may depend on.
- An even SUB is correct, stable and releasable. An odd SUB is development.
- The label marks eligibility only. A version is ready for release when its linked checks pass and its acceptance owner has accepted it.
- These rules are strict. No agent, reviewer or deadline waives them; only the owner does, per case, and the plan records it:
  1. A released number belongs to the released code alone. The first change after a release opens the next odd SUB (1.0.0 to 1.0.1.1) before or with that change. No changed build ever shows a released number.
  2. Every landing on the main line raises the number, in the landing itself: fixes alone raise REVISION by one, a feature opens the next odd SUB with REVISION 1 (1.0.1.9 to 1.0.3.1). Two different builds never share a number, and a number is never lowered or reused.
  3. Whoever lands raises the number. Coders leave it alone, so that parallel work doesn't collide.
  4. A release moves to the next even SUB, or to a higher MINOR or MAJOR with SUB 0. It has a changelog section and a tag with that number, and the tagged code does not change afterwards.
  5. The number stands in one place in the source. Everything that shows it (`--version`, packages, protocols, documents) takes it from there, in full: all four parts, and `a` or `b` behind them for an alpha or beta. Where a tool allows three numbers only, REVISION goes behind a word for the stage: for Cargo 1.0.1.8a is `1.0.1-alpha.8`, 1.1.1.8b is `1.1.1-beta.8` and 1.2.1.8 is `1.2.1-dev.8`.
  6. At each new MAJOR, MINOR and release, build and install every application of the project where its owner uses it, and check that the installed program shows the new number.
  7. A landing, publication or installation that fails the version check is refused, not noted. Run the check by script, not by memory: compare the number with that of the last landing and of the last tag.
- Release only releasable code: 1.0 or later, with an even SUB. Keep everything below 1.0 private, even code that is a priority. Where the owner wants development in public, it stands on a `dev` branch with its odd SUB, and the main branch holds the current release.
- Put a release's required dependencies alongside it. Optional plug-ins stay private until each reaches its own 1.0.

## The forest plot

- The roadmap is a forest or intersection plot. Time runs on one axis; modules (apps, plugins, frameworks, libraries) sit on the other.
- Each module is a tree, born at a date, with a size.
- An intersection links two trees: one must reach a version by a date for the other.
- Place each new idea where it meets existing trees.
- Map plans, objectives and milestones onto trees and intersections.
- Draw each tree as a labelled box with its timeline running right. Versions are nodes on it: solid before the latest landed node, dashed after.
- Every version node is a snapshot of the tree's evolving spec (one spec file per tree, each item tagged with the version that delivers it) and needs a target date. Flag a missing date; never guess one.
- Every intersection starts from an exact provider version, ends at the consumer's feature, names the spec item it relies on and has its own date. Intersections define requirements as prerequisites of the consumer: a consumer version's prerequisites are its incoming links, each naming the provider version and spec item it needs. A late or unmet prerequisite flags the consuming version (a late library flags the app), and the provider shows what it has committed to each consumer.
- Prompt the user for ideas per tree, write them as the next version's spec items, and forecast the date from agent availability (quota left, open tasks, measured cost per accepted task). Let the user accept or move it; keep the first target.
- Score delivery by days early or late against each version's first target. No hidden padding: show uncertainty as a range or a stated reserve.
- A timeline is drawn over any epoch: day, week, month, quarter or year. The forest can be viewed at each scale; the default is the project's epoch. The viewer tool's spec is in [Operations](operations.md#forest-plot-tool).
- When the user names a priority tree, focus on it reaching its intersections on time. Start the trees that meet it early enough to be ready.

### Scopes

- A project is one plane: its own forest of codebases (apps, plugins, shared libraries) converging on its intersections, with its own plan, manifests and priority tree.
- Several projects can run at once, each on its own plane. Keep their plans, dates and scores apart.
- A codebase shared by several projects (often a library) is one tree with one spec and one version line. It appears in each plane that uses it; a version made for one project is visible to all.
- Planes intersect where one project needs a shared tree, or another project's tree, at a version by a date. Treat it as an ordinary intersection, labelled with both projects. A date change on a shared tree is flagged in every plane it touches, with each affected milestone linked and who switches to a fallback when slack runs out. Review shared risks once across projects.
- FruggalRocks runs projects only. Singleton or non-project code is out of scope: its author follows up on and orchestrates it. Show such a codebase only as an outside tree where a project depends on it.
- Rank work across planes by the user's priority project first, then by the earliest intersection at risk.

## Cadence and registers

The supervisor (orchestrator) keeps every register, the owner approves, and the auditor checks them. Keep each in the plan as a short section until its size warrants a file.

- **Daily cycle.** One cycle a day per project, at times the owner accepted at kickoff (example: auditor 04:00, owner input until 08:00, plan 08:00, brief 09:00, push 10:00). The auditor reports; the owner adds ideas and emphasis; at plan time the orchestrator plans the day's dependencies; the brief presents findings, plan and questions; at push time the orchestrator dispatches the day's key objectives, and pushes only where the owner granted automatic pushes at kickoff. The heartbeat keeps work moving after that.
- **Risk register.** Each risk (threat or opportunity, such as a new model or tier) has an owner, likelihood, effect on dates and intersections, a trigger and a response. The coordinator updates it after each audit, and any fired trigger is reviewed at once. Seed every project with: quota exhaustion, a CLI update breaking dispatch (keep the [CLI pin](operations.md#agent-clis-update-and-pin)), a false pass, and a change in vendor terms or prices. Track an existing blocker as an issue with an action and next review.
- **Change control.** Log every change to scope, spec, dates, spend or baseline: what, why, effect on intersections, and approval. The owner approves changes that move an intersection date, scope or spend; smaller ones are logged and shown in the brief. First targets never change; a re-approved baseline is recorded alongside.
- **Release.** Takes a releasable (even SUB) version public once its checks and acceptance are linked: required dependencies only, licences checked, notes and tag, with the owner's yes. For a breaking interface, name the consuming maintainer, the channel, the migration action and a reply deadline; escalate a missed reply before it blocks release.
- **Spend and plans.** Spend cap per epoch, prepaid against metered, the 80% alert and the monthly agent-plan review as in SKILL.md's Agent utilization 8. Before buying a tool or adding paid capacity, show the existing alternative, price, renewal date and who cancels it.
- **Decisions and stakeholders.** Record consequential decisions with rationale, affected deliverables, date and approval. Batch routine stakeholder updates in the review outline.

## Open, update and close an epoch

At opening, select ready work that fits available capacity and advances the next milestone. Include the epoch dates and objective. A compact manifest row can read:

| Task | Parent objective | Deliverable or milestone | Status and owner | Done when | Evidence, blocker or next action |
| --- | --- | --- | --- | --- | --- |
| T3 · Exercise legacy import | O1 | D1 / M1 | Active · owner pending | Supported fixtures pass | Obtain the missing v1 fixture |

During work, update the row when evidence or next actions change. When a finding changes a cross-week forecast, dependency, risk or objective, update its plan entry at the same checkpoint. A passing task check establishes task progress. Record deliverable acceptance when its criteria and acceptance process are satisfied.

At close, record actual finishes and evidence, refresh affected milestone forecasts, and link unfinished tasks into the next manifest with their status intact. Keep speculative follow-ups in a candidate section until selected. Preserve one authoritative issue or entry per task across rollover. Then write the three-line retro (keep, stop, change), each with the metric it should move, and check last epoch's lines against their metrics; revert a change that moved nothing. When a delay or rework pattern recurs, record one cause, one change to the next brief and the measure to revisit.

## Close a project or major version

On final acceptance or cancellation, one short checklist:

1. the owner's final acceptance (or cancellation) recorded, with release evidence linked;
2. recurring dispatch and scheduled jobs stopped;
3. open items assigned to an owner; handover linked;
4. logs and ledger archived; spend reconciled against the cap; subscriptions flagged for keep or cancel;
5. who checks the intended benefit after release, and when.

## Present the review outline

1. **O1 · Reopen legacy projects — ready for review**
   - Result: All supported fixtures reopened with their saved settings. Evidence: linked fixture report.
   - Your review: Does this meet the compatibility objective, or which case needs a revision?
2. **O2 · Export project settings — decision pending**
   - Your review: Which fields belong in the exported file?
   - Impact: Field selection is pending. File-writing work can continue.

For each objective, record the latest review outcome and next follow-up. When the user requests a change, capture what changed, revise affected acceptance criteria and tasks, and review the updated evidence with them. An unanswered review stays pending across weeks. Close the objective when the user or designated acceptance owner accepts it, or record their decision to retire it.

## Tailor supporting records

- Keep small projects in one plan with short sections. Split out registers or schedules when their size or ownership warrants it. At resume, open the current manifest row and follow links only as needed.

This workflow adapts PMI guidance to coding projects. [PMBOK Guide](https://www.pmi.org/standards/pmbok) · [Practice Standard for Scheduling](https://www.pmi.org/-/media/pmi/documents/public/pdf/certifications/practice-standard-scheduling.pdf)
