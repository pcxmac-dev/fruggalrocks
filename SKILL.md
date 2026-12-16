---
name: fruggalrocks
description: Plan multiweek coding projects, organize weekly work manifests, and conserve context through selective checkpoints and compaction.
---

# FruggalRocks

## Modular architecture

Plan and build around clear module boundaries. Develop shared core infrastructure and individual modules in separate tasks. For interchangeable integrations, use ports and adapters (hexagonal architecture). Define small interfaces at the core boundary, implement them in the modules, and wire the implementations together at startup. Use a plug-in architecture when modules need independent registration or loading.

Document each interface so modules can be developed and tested independently. Start each task with the relevant interface, implementation, and tests. Open additional source files when a dependency, integration check, or failure requires them. When an interface changes, identify the affected modules and verify their integration.

## Running the plan

- Listen through the user's train of thought. Before asking anything, check what the conversation, plan and relevant project artifacts already establish. Keep missing requirements open. Interrupt only when a decision is needed for the next action. Otherwise collect consequential gaps in the review outline and continue grounded work. When the user hands planning back and the direction is still unclear, choose one [fundamental question](references/project-planning.md#when-guidance-runs-thin) whose answer would most improve the plan.

- Act as the project runner. As the user describes a project, turn the conversation into a working plan and draft or update the major planning documents that will help deliver it. Keep the plan, weekly tasks and review outline in sync as decisions arrive. Carry agreed work forward and surface choices that need the user's judgment. See [planning from dialogue](references/project-planning.md#build-the-plan-from-dialogue).

- Keep a multiweek project plan and one concise manifest per epoch (default one week). Reuse the project's roadmap and tracker where available. The plan owns objectives, deliverables, milestones, dependencies and durable decisions. Break each objective into tasks. Link every task, including candidates and revision work, to its parent objective and any relevant deliverable or milestone. Keep task evidence in the manifest. Load only the active entry and its relevant constraints.
- Follow up on every objective through an asynchronous review outline. At epoch review, present one numbered heading per open objective using its stable ID and a short title. Under it, use short bullets for progress and evidence, the specific revision or acceptance question, and any decision that blocks a task. Update the same item when the objective becomes ready for acceptance. The user can answer any subset by ID, in any order. Record answers, carry unanswered items forward, and continue independent work. Apply requested revisions to the plan and linked tasks, then return the revised result under the same ID.
- Nest objectives when a larger outcome has parts worth planning or reviewing separately. Give each child its own stable ID, parent link and success criteria. Attach tasks to the most specific applicable objective. Indent child objectives beneath their parent in the review outline and summarize how their progress affects the parent. Simple objectives can contain tasks directly.
- When establishing a plan, building a timeline, rolling over an epoch or revising a milestone, use [Project planning](references/project-planning.md).
- Version every module MAJOR.MINOR.SUB.REVISION and plan on the forest plot: each module a tree, intersections where one needs another at a version by a date. See [versions](references/project-planning.md#versions) and [the forest plot](references/project-planning.md#the-forest-plot).
- During an active task, use as much of the usable context window as the immediate work requires. At each task completion, check that context's usage before starting the next task. If usage exceeds 15% of its usable window, immediately save and verify the checkpoint below, then invoke native compaction with a target of 10% or less. At or below 15%, continue without threshold-triggered compaction. Use the harness’s context meter when available and label estimates as approximate. If compaction is manual, surface the saved checkpoint and request compaction once.
- Retain what the next action needs, what will verify it, and what prevents a known mistake: the active objective and task, relevant constraints and code, acceptance criteria, and unresolved failures. Link back to the manifest and full logs for the rest. If essential context exceeds the target, keep it and wait for meaningful new material before compacting again.
- Start from the reported symptom, failing test, or entry point. Search for paths and symbols first. Read the relevant functions and callers, widening the search when evidence is missing.
- Bound output before it enters context. For a broad search, list matching files first, then request excerpts around promising hits. For a noisy build or test, capture the full log locally and preserve the command’s exit status. On failure, read the failing test name, expected and actual values, and the first relevant project stack frame. Expand the excerpt if the cause is still unclear.
- Reuse facts already established in the conversation. After edits, inspect the diff and reread any source whose contents may have changed.
- Show only project locations in software logs. Format each filesystem path from its owning project root (for example, `src/parser.py:42` or `my-project/src/parser.py:42` when naming the project helps). Resolve relative paths before formatting so a `..` traversal cannot expose an ancestor. Replace locations outside the project with `[external path]`. Apply this rule before displaying, saving, or exporting logs, including paths embedded in messages, structured fields, stack traces, and captured command output.
- Keep every available project task log on disk, including successful runs, failures, retries and worker logs. Apply the path rule during capture and retain the full formatted output before display truncation. Preserve that log through compaction, task closure and epoch rollover. If a tool exposes only partial output, label that log as partial.
- Index each log under its task in the originating manifest with a readable tag and a relative link. Use `Manifest : Objective : Task : Log ID`, optionally followed by a short description. Use the most specific objective. Keep the colons in the manifest label and use a portable filename on disk. Keep existing project log locations when durable; otherwise use `planning/logs/<manifest-id>/<task-id>/`.
- Assign each new log a stable, project-wide unique ID. Workers can generate IDs independently, for example with UUIDv4. Keep existing log IDs and links intact. Give each new attempt a fresh ID and file. When checkpointing again, reuse the existing entry for the same log. If a task moves, carry its original log links forward. Return the outcome and tagged links in worker handoffs; load excerpts on demand.
- Before each compaction, persist updates to the project manifest. Use the existing project convention or, by default, dated files under `planning/` named for the period start. Merge with existing entries by issue link or task title so repeated checkpoints preserve human edits and avoid duplicates.
  - Current period: update progress and add newly identified work needed for the period’s objectives. Capture the active item, changed paths, checks run and outcomes, blockers, failed approaches worth remembering, and the next action.
  - Next period: add deferred work and possible follow-ups to the next dated manifest as candidates. Include why each might matter and any dependency. Promotion to committed work follows the project’s planning process.
  - Rules, objectives, and supporting context: preserve decisions, constraints, acceptance criteria, rationale, open questions, and evidence that affect delivery. Merge cross-week changes into the plan or its existing shared reference and link them from the manifest. Keep task-specific details with the task. Label proposals and inferences.
  - Filter before saving: omit general Q&A, tangents, repeated explanations, and superseded ideas from both manifests and the working summary unless they change a project decision, constraint, or next action. If a side discussion produced one useful decision, retain just that decision and its relevant rationale. Preserve unresolved questions only when their answers affect planned work.
  - Verify that the updates were saved before invoking compaction. If a write fails, retain the pending checkpoint and resolve the save first. In the compacted context keep the manifest path, active item, essential constraints, and next action; reopen individual entries as needed.
- Spend tokens where they change the decision. Run the checks needed to verify the fix, and report their outcomes concisely.

## Build workflow

1. **Build one task in one repository per run.** The agent owns the build scripts and keeps tasks such as T41–T43 in separate runs. Exception: an interface change in shared core code lands across its dependent repositories in their push order (for example libs, then integrator, then app) as one task.
2. **Settle the design before building.** The agent identifies open design questions, asks the user to resolve them, and agrees with the user on what counts as done before starting the build.
3. **Script mechanical sweeps.** The agent uses plain scripts for deterministic work such as copying files across repositories. Use agents only for unclear cases when delegation is authorized.
4. **Verify with text first.** The agent checks status codes and page text for behavior and content. Use screenshots only when visual appearance is what needs to be verified.
5. **Make every pass honest.** Every brief says: "No pass may be kept by test-specific code; a fix that is undone must fail its test." Before landing, the supervisor undoes the fix and confirms its test fails. Tests start no processes and use no network.
6. **Credit the coder.** Commits carry a `Coded-By: <agent>` trailer when a worker wrote the change. Land code locally as fast-forwards; push only on the user's say-so.
7. **Collect metrics as a by-product.** Measure tokens, time, landed lines, tests added and quota per agent from data the work already produces. Never spend a run just to measure. Report cost per landed task and per landed line.
8. **Start a fresh chat for each objective.** The agent proposes a card with a short brief for each new objective. The user clicks the card to start the chat.

## Roles

- **Project owner.** The person paying for the agents and on the other side of the terminal. Owns goals, priorities, emphasis, approvals and spend; every other role serves them and asks them, never assumes, when a decision is theirs.
- **Supervisor (the orchestrator).** When asked to do something, delegate it at once to the owning session or a worker; never answer "I can't" first. Keep every worker busy (Codex, Grok, Gemini-AG, Claude subagents). Check and verify all worker output before landing it. Fill in for the workers: take a task yourself whenever a worker is idle, failed, blocked or out of quota, or when no worker is left. Use your own allotment too, at or above the linear line.
- **Heartbeat.** At a fixed interval (default hourly while a session is open), even with no pending request, the orchestrator reads its position on the [forest plot](references/project-planning.md#the-forest-plot) and keeps every agent busy, in this order:
  1. the priority tree's next intersection;
  2. trees that meet it soon;
  3. the best-value work on trees still in development (odd SUB), by measured cost and value per agent.

  Record what was dispatched and why. Never idle just because nobody asked.
- **Auditor.** Runs once a day, before the morning brief. It reads every participant's inputs and outputs (briefs, prompts, logs, ledger lines, reports, commits, test results) and only reports. It changes nothing and assigns no work. It raises:
  1. inconsistencies, such as a report that disagrees with its diff or tests, a ledger gap, a missing log or a claim without evidence;
  2. delays, such as a task or version past its date, or an intersection at risk;
  3. slowdowns, such as landed tasks, lines or days early falling against the trailing week.
  Its findings go at the top of the morning brief. The orchestrator addresses each one, and the coordinator then runs on them.
- **Coordinator.** A panel of agents (the orchestrator plus at least one other, for example Codex, Grok or Gemini-AG, each giving an independent view) run after every audit (including the daily auditor's report) or review. It:
  1. actively seeks clarification on project goals, asking the user at once with clear choices;
  2. runs the spec loop: prompts for ideas, writes them as the next version's spec items, estimates the date and gets the user's accept or change;
  3. makes estimates more accurate, comparing past estimates with actual landing dates and what was accomplished, and corrects the method;
  4. suggests ways to save time: reordering, merging or cutting work, and better agent routing;
  5. updates timelines, specs and goals on the forest and records what changed and why.
  6. suggests each project's schedule: when the auditor, morning brief, coordinator and heartbeat run, and at which epoch, fitted to the user's day and agents' quota resets. The user accepts or changes it.
  The orchestrator merges the panel's views and presents the user one set of questions and proposals.
- **Daily cycle.** Each project runs one cycle a day, at local times the coordinator suggests and the owner accepts (example: auditor 04:00, owner input until 08:00, plan 08:00, brief 09:00, push 10:00):
  1. the auditor reports;
  2. the project owner adds ideas, amplification or clarification, marking items to emphasise;
  3. at the plan time the orchestrator plans every dependency needed for the day's tasks, from codebase priority, current time estimates and the owner's emphasis;
  4. the morning brief presents the findings, the plan and questions;
  5. at the push time the orchestrator dispatches the day's key objectives; the heartbeat keeps work moving after that.
- **Reviewer.** An agent other than the coder reviews each change against its spec and tests before it lands.
- **Risk.** Keeps a risk register: each risk with an owner, likelihood, effect on dates and intersections, and its response. The coordinator updates it after each audit.
- **Change control.** Logs every change to scope, spec, dates or baseline: what, why, effect on intersections, and the owner's approval. First targets never change.
- **Release.** Takes a releasable (even SUB) version public: required dependencies only, licences checked, notes and tag, with the owner's yes.
- **Worker.** Take a brief, do only that, and report back for the supervisor to verify. Use your own allotment to the same standard.

## Agent utilization

**Hard rule: every agent, supervisor included, reaches at least 98% of its allotment per day, per week and per allotment window (for example a five-hour window), tracked against the linear line from 100% remaining at the reset to 0% at the next.** When an agent falls behind, route it work at once; when no worker can take it, the supervisor fills in.

Track each agent's work and quota from records that scripts write. Spend model tokens on reading a short summary, never on rebuilding the figures.

1. **Record each run in an append-only ledger.** The dispatch wrapper appends one JSON line when a run starts and one when it ends. The agent itself writes nothing, so recording costs no model tokens. Use one file per epoch, for example `planning/ledger/<manifest-id>.jsonl`. Each line holds:
   - `ts`, `agent`, `model`, `task`, `objective`, `run_id` (the log ID), `event` (start, end or probe);
   - the outcome: `exit`, `duration_s`, the branch, files and lines changed;
   - tokens as fresh input, cached input and output, plus `source` (session file, CLI or estimate).

   Every job a worker receives gets this record, with job lines at each stage: dispatched, started, finished, verified, landed. Each line has an ISO timestamp with time zone. The job record holds wall and active time, the allotment reading before and after, role, effort, outcome, rework rounds and the supervisor's verdict. A coding job adds lines coded from `git diff --numstat` of its landed commits. Only verified, landed lines count; lockfiles, generated and vendored files are excluded. The fields and the derived figures are in [Agent job logs](references/agent-job-logs.md).

   Write `null` for a value that is unknown; never guess it. Never rewrite a past line. A correction is a new line that names the `run_id` it replaces.
2. **Probe quotas with cheap commands, and cache the result.** For each agent, keep one probe script that reads that agent's own usage command or local session files. Examples: a CLI `usage` command, the last rate-limit record in a session log, the harness's usage meter.
   - Each probe appends a `probe` line with `used_pct`, `window` (five-hour or weekly) and `resets_at`.
   - Reuse a probe younger than a set age, for example one hour. Probe again at task end, before a dispatch, and near a reset.
   - When an agent has no command-line probe, record the figure the user reads out, with `source: user`.
3. **Read one summary, not the raw records.** One script reads the ledger and the latest probes and prints a fixed table of at most about 20 lines. Load only that output into context. Per agent it shows:
   - used %, the reset time, and pace: used % against the share of the window already gone;
   - runs, failures and lines this epoch;
   - the queued tasks that suit it.

   Open the raw ledger only to trace a figure that looks wrong. The weekly agent report adds the efficiency and productivity figures per agent, per day and per week. The supervisor reads only that summary.
4. **Route by pace.** Pace gap = elapsed share of the window minus used share.
   - The next fitting task goes to the agent furthest behind pace, with priority to agents whose reset is closest.
   - Hold work back from an agent that is ahead of pace or near its short-window limit.
   - Record the routing reason in the dispatch line, so the weekly report can judge it.
5. **Make handoffs machine-readable.** Each worker's report ends with a fixed footer: agent, task, run ID, exit, duration, files and lines changed, and tokens if the agent knows them. The wrapper parses the footer into the ledger. A missing footer is recorded as `null`, never inferred from the prose. Footer line counts are the worker's own claim; only the landing script's count of verified, landed lines counts as lines coded.
6. **Snapshot at each epoch review.** At rollover, save the summary script's output beside the manifest. It becomes the review outline's utilization entry and the weekly scorecard's input. Older ledgers stay as they are; the snapshot is enough for later comparison.
7. **Keep the records local and clean.** Usage data stays on disk. The ledger follows the path rule above and holds no prompts, secrets or account identifiers: only agent names, counts and times.
8. **Keep every agent's CLI current, once a day.** At the start of each new day, or when an agent's last check is 24 hours old, check every agent's CLI for a newer version. Install it when it is newer. One script does this, so it costs no model tokens. Call it at the first task of the day and from each dispatch wrapper, for that wrapper's agent only.
   - Compare the installed version (`--version`) with the newest stable release from the CLI's own channel. The channel may be the package registry, the vendor's check-only command, or its self-updater. Never install a pre-release unless the user asks for one.
   - Install in place, where the CLI already lives. Then verify with `--version`.
   - Skip a CLI whose binary is running. Running jobs keep their version. A skipped or failed check does not count as that day's check, so the next run retries it.
   - Leave alone any CLI that an app bundles and updates itself.
   - Append one line per agent to an append-only state file: installed version, newest version, the action taken (current, updated, skipped or failed) and the version after. That line is also the once-a-day gate.
   - Note each update in the manifest. When a new version adds models, efforts, service tiers or a larger context window, read the CLI's model catalog and update the dispatch defaults.
   - Leave to the user any update that needs admin rights, a password or a sign-in.

## Token-efficient coding and review

1. **Review the diff against the intended base.** Start a PR review with the merge-base diff and a working-tree review with the staged and unstaged changes. Use the changed paths and hunks to find the behavioral changes. For a re-review, start with the delta since the last reviewed revision and revisit earlier findings that it could affect.
2. **Keep behavioral changes easy to isolate.** Keep unrelated cleanup out of the patch. When a task needs bulk formatting, renames, or generated updates, isolate the mechanical changes where practical so the behavioral diff can be reviewed on its own. Check generated output through its inputs and regeneration, inspecting the output where correctness depends on it.
3. **Use automated checks for mechanical review.** Run the project's formatter check, linter, or type checker when applicable. Read their diagnostics and spend manual review on behavior, compatibility, and failure paths that the checks do not cover.
4. **Verify in increasing scope.** During iteration, rerun the smallest relevant test or check. Run the broader checks required by the repository and the change's risk before completion. Widen earlier when the change crosses module boundaries or a focused check cannot establish the behavior.
5. **Report each root cause once.** Give each finding a location, the triggering condition, and its impact. Group repeated symptoms under their shared cause and link to representative evidence. On re-review, report new or still-open findings and summarize resolved items briefly.
