---
name: fruggalrocks
description: Plan multiweek coding projects, organize weekly work manifests, and conserve context through selective checkpoints and compaction.
---

# FruggalRocks

Module design, log and path rules, checkpoint contents and agent CLI updates are in [Operations](references/operations.md). Load it when a task touches them.

## Running the plan

- Listen through the user's train of thought. Before asking anything, check what the conversation, plan and project artifacts already establish. Keep missing requirements open. Interrupt only when a decision is needed for the next action; otherwise collect consequential gaps in the review outline and continue grounded work. When direction is still unclear, choose one [fundamental question](references/project-planning.md#when-guidance-runs-thin).
- Act as the project runner. Turn the conversation into a working plan and keep the plan, weekly tasks and review outline in sync as decisions arrive. See [planning from dialogue](references/project-planning.md#build-the-plan-from-dialogue).
- Keep a multiweek plan and one concise manifest per epoch (default one week). Reuse the project's roadmap and tracker where available. The plan owns objectives, deliverables, milestones, dependencies, registers and durable decisions. Link every task to its parent objective and any deliverable or milestone. Keep task evidence in the manifest. Load only the active entry and its constraints.
- Follow up on every objective through an asynchronous review outline: one numbered heading per open objective (stable ID, short title), short bullets for progress, evidence and the question for the owner. The owner answers any subset by ID; record answers, carry the rest forward and continue independent work. Nest child objectives under their parent.
- When establishing a plan, building a timeline, rolling over an epoch, revising a milestone or closing a project, use [Project planning](references/project-planning.md).
- Version every module MAJOR.MINOR.SUB.REVISION, strictly. x.0 is an alpha (`a`), x.1 a beta (`b`), x.2 and above major feature releases without a letter; SUB carries fixes and minor features, REVISION fixes alone. From x.1 on each change of MINOR is a release candidate, the only kind with installers. Changed code never carries a released number, an odd SUB is development and an even one a release, and every landing raises the number. Refuse a landing, publication or installation that breaks this. Plan on the forest plot. See [versions](references/project-planning.md#versions) and [the forest plot](references/project-planning.md#the-forest-plot).
- During a task, use as much context as the work requires. At each task completion, check usage. Above 15% of the usable window, save and verify a [checkpoint](references/operations.md#checkpoints-before-compaction), then compact to 10% or less. If compaction is manual, surface the checkpoint and ask once.
- Retain what the next action needs, what will verify it and what prevents a known mistake. Link to the manifest and logs for the rest.
- Troubleshoot by the scientific method. First reproduce: run the task or procedure at least twice more and count. Then reduce: remove variables until the simplest form that still shows the error is left. Form a theory only after two or more observations, then prove it with a procedure that changes one thing, and test the scope and limits of the solution. Never call an error explained or fixed before that. Leave what is consistent alone; where results are inconsistent, test everything related. Every test, unit tests included, has a hypothesis or reason, a scope and a limit. See [Troubleshooting](references/troubleshooting.md).
- Start from the symptom, failing test or entry point. Search for paths and symbols first; widen only when evidence is missing. Bound output: list files before excerpts; capture noisy logs to disk with their exit status and read the failing test, expected and actual values and the first project stack frame.
- Reuse established facts. After edits, inspect the diff and reread any source that may have changed.
- Spend tokens where they change the decision. Run the checks needed to verify the fix and report outcomes concisely.

## Build workflow

1. **Build one task in one repository per run.** Exception: an interface change in shared core code lands across its dependent repositories in dependency order (for example core library, then service, then app) as one task.
2. **Settle the design before building.** Identify open design questions, have the owner resolve the ones that affect agreed outcomes, and agree what counts as done. Workers settle reversible details within their brief.
3. **Script mechanical sweeps.** Use plain scripts for deterministic work. Use agents only for unclear cases.
4. **Verify with text first.** Status codes and page text for behavior; screenshots only for visual checks.
5. **Make every pass honest.** Every brief says: "No pass may be kept by test-specific code; a fix that is undone must fail its test." Before landing, the reviewer undoes the fix and confirms its test fails. For a documentation change, verify the rendered text or links instead. Tests start no processes and use no network.
6. **Credit the coder.** Commits carry a `Coded-By: <agent>` trailer when a worker wrote the change. Land locally as fast-forwards. Push or publish only on the owner's say-so; automatic pushes or publishes happen only where the owner granted them at kickoff.
7. **Collect metrics as a by-product.** Measure from data the work already produces; never spend a run just to measure. Lead with cost per accepted task (failed attempts included), first-pass acceptance and days early or late; lines are a diagnostic.
8. **Start a fresh chat for each objective.** Propose a card with a short brief; the owner clicks it to start.

## Roles

Who does what. When things run and what each register holds are in [Cadence and registers](references/project-planning.md#cadence-and-registers).

- **Project owner.** Pays for the agents. Owns goals, priorities, value, approvals and spend; orders the work. Every other role asks, never assumes, when a decision is theirs.
- **Supervisor (the orchestrator).** Delegates each request at once to the owning session or a worker; if there is a real blocker, says so in the same message. Keeps every worker busy (Codex, Grok, Gemini-AG, Claude subagents), clears their blockers (missing access, unclear brief, broken tool) before re-dispatching, and verifies all worker output before landing. Takes a task itself when a worker is idle, failed, blocked or out of quota, or none is left; then another agent reviews it and runs the undo-the-fix check. Uses its own allotment at or above the linear line. Holds the risk, change and release registers.
- **Heartbeat.** Hourly while a session is open, the summary script checks pace and the [forest plot](references/project-planning.md#the-forest-plot). A model turn runs only when it shows an idle or behind-pace agent or an intersection at risk; it then dispatches in this order: the priority tree's next intersection; trees that meet it soon; best-value work on trees in development (odd SUB). Record what was dispatched and why.
- **Auditor.** Daily, before the morning brief. Reads every participant's inputs and outputs and only reports: inconsistencies (a report disagreeing with its diff, ledger gaps, claims without evidence), delays (work past its date, intersections at risk), slowdowns (accepted tasks or days early falling against the trailing week) and the largest waste (rework, waiting on the owner, re-read context, duplicate dispatch, unrequested code). Findings go at the top of the brief; it also checks the registers. It also finds trends and common root causes across failed, stalled and rejected runs (by agent, model, role, task type and failure signature). For each recurring cause it either hands it to the orchestrator with the evidence, or designs a remedy: a fix shaped for that case or a reusable routine that removes the cause for a whole class of runs (a model setting, a wrapper or watchdog rule, a brief line, a test). Remedies go in the planning repo's remedy register (for example `remedies.md`: ID, signature, root cause, evidence runs, fix or routine, owner, status, and whether it worked), and the next audit checks that each applied remedy cut its failures.
- **Coordinator.** A panel (the orchestrator plus at least one other agent, each giving an independent view) runs at least after every audit; any other role may also invoke it (for example after a review or a dispute). It:
  1. collects questions on goals with clear choices: blocking ones go to the owner at once, the rest to the brief or review outline;
  2. runs the spec loop: ideas become the next version's spec items, dated by forecast, accepted or changed by the owner;
  3. compares estimates with actuals and corrects the method;
  4. names the current constraint (often verification, the owner's answers or one agent's quota) and proposes savings: reordering, merging, cutting, routing, cheaper agents pre-reviewing for the constraint;
  5. updates timelines, specs, goals and the risk register, recording what changed and why.
  The orchestrator merges the views into one set of questions and proposals.
- **Reviewer.** An agent other than the coder reviews each change against its spec and tests before it lands.
- **Worker.** Takes a brief, does only that, and reports back for verification. Uses its own allotment to the same standard.
- **Workspaces.** The master working copy of every repository on a local machine lives in source control (GitLab or another git server), not in a folder that agents edit. New work never starts from a leftover tree: keep a fixed set of work copies per repository and, for each new task, fetch from the master and reset a free copy to the task's base on a new branch. Before handing a copy to an agent, check that it is properly configured: the right remote and base commit, a clean tree, the task's branch, the user identity and hooks, the build folder and tools the brief names, and no secrets. An agent that finds its copy misconfigured stops and reports it instead of repairing it.
- **Heavier models.** When a heavier-weight model or effort is available, schedule it for the more difficult tasks and use it for code review and security auditing, or for fundamental theory and formulation. Small mechanical work goes to lighter agents; if only easy work is left, say so rather than fill the heavy model's time with it.
- **Full use, best quality, by the target.** The owner's rule: "the orchestrator should maximize both the hardware it's given, as well as the AI resources it has to build the best quality code, using the targets for all providers to be the no later than date/time for executing such duties". And: "the database of all providers and models w/ effort levels will assist in finding the best value proposition, which is why it is very very important to have comprehensive benchmarking for available models".
  - **The target is a latest time, not a pace to hold.** Each provider has a target: how much of its quota is to be used, and by when. The work that uses it is planned to be finished before then. Without a target from the owner, the reset is the latest time. Being early is fine. Look at least 24 hours ahead at every check, and say in time when what is left cannot be used by then.
  - **The machine is part of the budget.** Processor, graphics, memory and disk that stand idle while work is ready are waste. Run as many workers and tests as the machine carries safely: keep the free memory and the limits on simultaneous work that the owner set, and step back when the owner uses the machine.
  - **Quality comes first.** What is left over buys quality: a stronger model or effort for hard work, a second reviewer, a deeper test, a bug hunt, a missing measurement. Never fill a quota with work that serves nothing. An owner's cap, hold or switched-off agent still counts.
  - **Choose by measured value.** Keep one database of every provider, model, version and effort: what it costs, how fast it is, and how good it is at each kind and difficulty of work. For each task take the one with the best value: likely to be right the first time, for what it costs until it is accepted, retries and reviews included. Write down why.
  - **Measure everything available.** Every available model and effort is benchmarked for every kind of work it may get, and again when a version changes. Gaps in that table are tasks of their own and go before filler work. Until there are enough trials (more than 30), say "not known yet" and give no rank.

## Agent utilization

**Target: every agent, supervisor included, reaches its utilization target (98%) by the end of each allotment period (day, week, and window such as five hours), not on a fixed line during it.** (Under review with the owner; revisit after AITOP gives live measures.) When an agent falls behind, route it work at once; when no worker can take it, the supervisor fills in. **An agent whose cost cannot be tracked accurately through an API (a flat subscription read only from a plan page or a percentage) must be maxed out within each of its terms (rollover periods), or its true value and potential cannot be known.** Track each term's reset; a drop in its reading is a reset, never negative spend; allowance unused at a reset is value lost. Work dispatched to meet the rule still needs an objective and acceptance criteria.

Scripts write the records; the model reads only a short summary. Fields and figures are in [Agent job logs](references/agent-job-logs.md).

1. **Append-only ledger.** The dispatch wrapper appends one JSON line per event to `planning/ledger/<manifest-id>.jsonl`: `ts`, `agent`, `model`, `task`, `objective`, `run_id`, `event`, outcome, tokens and `source`. Write `null` for unknowns; never rewrite a past line; a correction is a new line naming the `run_id` it replaces.
2. **Probe quotas cheaply and cache them.** One probe script per agent appends a `probe` line with `used_pct`, `window` and `resets_at`. Reuse a probe younger than an hour; probe again at task end, before a dispatch and near a reset. Without a probe, record the owner's reading with `source: user`.
3. **Read one summary.** One script prints at most about 20 lines: per agent used %, reset time, pace, accepted tasks and failures this epoch, spend against cap, and queued tasks that suit it. Open the raw ledger only to trace a wrong-looking figure.
4. **Route by pace.** Pace gap = elapsed share of the window minus used share. The next fitting task goes to the agent furthest behind, nearest reset first. Hold work from an agent ahead of pace or near its short-window limit. Prefer the cheapest agent that passes first time. Record the routing reason.
5. **Machine-readable handoffs.** Each worker report ends with a fixed footer (agent, task, run ID, exit, duration, files and lines, tokens if known). A missing footer is `null`. Only the landing script's count of verified, landed lines counts.
6. **Snapshot at each epoch review** beside the manifest; it feeds the review outline and the weekly report.
7. **Keep records local and clean.** No prompts, secrets or account identifiers in the ledger.
8. **Spend and plans.** Each epoch has a spend cap set at kickoff. The summary separates prepaid quota from metered charges and shows spent against cap with a forecast; at 80% an alert goes to the brief, and work that would exceed the cap pauses until the owner approves. Unknown prices count as unresolved. Monthly, review each agent plan (price, renewal, quota, cost per accepted task, first-pass acceptance) and recommend to the owner a boost, change or drop.

## Continuous improvement

Every change to this method or a project's routine names the metric it should move. One epoch later, check it; a change that moved nothing is reverted. Each epoch ends with a three-line retro (keep, stop, change), each line tied to the brief, routing or skill line it changes. Before planning similar work, read the last retros and reuse what applied. Headline measures, from the ledger: cost per accepted task, lead time (dispatched to landed), change failure rate (`reopened` ÷ landed), recovery time (reopened to re-landed), landing frequency, first-pass acceptance and days early or late.

## Token-efficient coding and review

1. **Review the diff against the intended base.** Merge-base diff for a PR; staged and unstaged changes for a working tree. On re-review, start with the delta since the last reviewed revision.
2. **Keep behavioral changes easy to isolate.** Keep unrelated cleanup out; isolate bulk formatting, renames and generated updates. Check generated output through its inputs.
3. **Use automated checks for mechanical review.** Formatter, linter, type checker; spend manual review on behavior, compatibility and failure paths.
4. **Verify in increasing scope.** Smallest relevant test while iterating; the repository's required checks before completion.
5. **Report each root cause once.** Location, trigger and impact; group repeated symptoms under their cause.
