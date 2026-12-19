# Operations

Rules moved out of SKILL.md to keep every session's context small. Load this file when a task touches module design, logs, checkpoints or agent CLIs.

## Modular architecture

Plan and build around clear module boundaries. Develop shared core infrastructure and individual modules in separate tasks. For interchangeable integrations, use ports and adapters (hexagonal architecture): small interfaces at the core boundary, implemented in the modules and wired together at startup. Use a plug-in architecture when modules need independent registration or loading.

Document each interface so modules can be developed and tested independently. Start each task with the relevant interface, implementation and tests. Open more source files only when a dependency, integration check or failure requires them. When an interface changes, identify the affected modules and verify their integration.

## Logs and paths

- Show only project locations in software logs. Format each path from its owning project root (for example `src/parser.py:42`). Resolve relative paths first so `..` cannot expose an ancestor. Replace locations outside the project with `[external path]`. Apply this before displaying, saving or exporting logs, including paths inside messages, structured fields, stack traces and captured output.
- Keep every task log on disk: successes, failures, retries and worker logs. Apply the path rule at capture and keep the full output before display truncation. Keep logs through compaction, task closure and epoch rollover. Label a log partial when the tool exposed only part of the output.
- Index each log under its task in the originating manifest as `Manifest : Objective : Task : Log ID`, optionally with a short description and a relative link. Use the most specific objective and a portable filename on disk. Keep durable existing log locations; otherwise use `planning/logs/<manifest-id>/<task-id>/`.
- Give each new log, and each new attempt, a stable project-wide unique ID (for example UUIDv4). Keep existing IDs and links. When a task moves, carry its log links forward. Worker handoffs return the outcome and tagged links; load excerpts on demand.

## Checkpoints before compaction

Persist manifest updates before each compaction, using the project's convention or dated files under `planning/` named for the period start. Merge by issue link or task title so repeated checkpoints keep human edits and avoid duplicates.

- Current period: progress, new work needed for the period's objectives, the active item, changed paths, checks and outcomes, blockers, failed approaches worth remembering, and the next action.
- Next period: deferred work and follow-ups as candidates, with why each might matter and any dependency.
- Rules and context: decisions, constraints, acceptance criteria, rationale, open questions and evidence that affect delivery. Merge cross-week changes into the plan and link them. Label proposals and inferences.
- Filter: omit general Q&A, tangents, repeats and superseded ideas unless they change a decision, constraint or next action.
- Verify the save before compacting. If a write fails, keep the pending checkpoint and fix the save first. The compacted context keeps the manifest path, active item, essential constraints and next action.

## Enrolling an agent

A new agent (a coder, reviewer or auditor) is enrolled before it gets project work, so that it is accounted for everywhere and starts with accurate framing. Keep a project checklist (for example `agents/ENROLL.md`) and tick every item:

1. **Owner decisions.** The owner names the agent, its role, the model and effort, and where it may run (provider routing, data collection off). Access and billing are the owner's: a subscription sign-in or an API key the owner sets in the environment. The runner never sees, prints, logs or commits a key. The harness licence fits the project's licence rules.
2. **Harness.** Install the CLI for the user only and add it to the daily update check. Write a dispatch wrapper from the existing pattern: its own worktree and branch, the rules pointer and agent footer in the prompt, run-ledger start and end, log sanitizing, and an acceptance check. Give it least access: an allow-list or edits only, no web, no root, no commits, no pushes. A run whose model calls all failed must exit non-zero, because some CLIs exit 0. Add a usage probe (quota percentage or dollar balance) and a per-run cost line.
3. **Framing.** Add a role entry to the agents' rules file (what it may and may not do, and how its work is credited), a profile, a feedback log, and any brief rules it needs beyond the standard ones.
4. **Accounting.** Add the agent to every report, scorecard, brief and utilization target. Add a test that the brief shows it. Update the runner's memory.
5. **Trial.** Give it one small, well-specified task with an undo check, reviewed by the orchestrator. Log each failure and fix its root cause in the wrapper or briefs. A passed trial lands with credit; only then does the agent join the heartbeat's dispatch order.

## Roles and weekly rotation

- Any enrolled agent may hold any working role it can do (coder, auditor or reviewer, tester, UI or docs checker), never orchestrator. One orchestrator assigns and reviews all work.
- Rotate the roles every epoch (default weekly), at planning time: each agent moves to the next role in the cycle and skips a role it cannot do (no image input, no tool use). Keep the rotation table in the planning repo (for example `agents/roles.md`, epoch × agent → role).
- Record the role on every run in the run ledger, so results compare per model per role. After a full cycle, the evidence shows where each model gives its best value; the owner may then pin roles.

## Profiling and tuning models

Two goals, kept apart and measured on the same grid (model × role × prompt type × prompt size):

- **Profiling: grade each model per role, so agents rotate into their best fit.** Keep one calibration suite per working role, each with its own grader:
  - coder: tests pass;
  - reviewer or auditor: planted defects found, false alarms counted;
  - tester: new tests fail on a seeded defect and pass on its fix;
  - UI or docs checker: output matches a checklist.
  Grade each model per role, from the suites and from the run ledger's real work. Route each kind of task to the best-graded available agent for its role, inside the weekly rotation, and re-grade every epoch. Suites must separate models: if every model scores near 100% on a tier, that tier is miscalibrated and must be rebuilt before it is used.
- **Tuning: find the most reliable and accurate prompts, and what makes runs fail.**
  - Sweep the prompt type (a short instruction, a detailed spec, a spec with examples, a step-by-step checklist, with or without the test shown) and the prompt size (the brief plus the context, in steps up to the model's own context window, never past it) per model and role.
  - Score each cell on first-try pass rate (accuracy) and on its spread over repeated runs (reliability).
  - Tag every failed attempt with a failure kind (CLI, provider or rate limit, timeout, edit format, grader, test command, a fix that survives its undo check). Join the tags with the prompt type, size, model and role, and keep a ranked list of what predicts failure.
  - Make the best cell the default prompt for that model and role at dispatch, and re-check it every epoch.
- Save the tuning state even when a pass stops early (a cap, a stop, a timeout). Pool results across harness versions that do not change the measurement. Run the sweeps on free or cheap models first, inside the spend cap.

## Sequences and automated reviews

- Dispatch in sequences, not one task per heartbeat. Keep a queue of a few briefed tasks per agent; when a run ends, start that agent's next task at once, within its weekly cap, its even pace line and any deposit budget. A scheduled heartbeat that dispatches one task at a time leaves agents idle between beats and through the night.
- Trigger reviews from the same event. A finished run goes onto a review queue; a reviewer takes one at a time (respecting one heavy test run per machine): formatter, linter and tests on the merged tree, an undo check that compiles, the design rules, then the verdict in the run ledger and a landing or a return. Only what the reviewer cannot decide goes to the orchestrator.
- The heartbeat then plans, refills queues and handles exceptions. Measure busy share per agent (busy time over the window) and the gap from one run's end to the next start; a gap near the heartbeat interval means dispatch is still clock-driven.

## Agent CLIs: update and pin

Once a day (first task of the day, and from each dispatch wrapper for its own agent), one script checks every agent's CLI for a newer stable release. It costs no model tokens.

- Compare `--version` with the newest stable release from the CLI's own channel (package registry, vendor check command or self-updater). No pre-releases unless the owner asks.
- Before installing, record the current version as the pin. Install in place and verify with `--version`. If the next dispatch with the new version fails where the old one worked, roll back to the pin and log it as a risk trigger.
- Skip a CLI whose binary is running; a skipped or failed check does not count, so the next run retries. Leave app-bundled CLIs alone. Leave updates that need admin rights, a password or a sign-in to the owner.
- Append one line per agent to an append-only state file: installed, newest, pinned, action (current, updated, skipped, failed, rolled back) and version after. That line is also the once-a-day gate.
- Note each update in the manifest. When a version adds models, efforts, tiers or a larger context window, read the model catalog and update the dispatch defaults.

## Forest plot tool

A forest plot viewer, when built, shows for a clicked version: what it adds since the last one, its date, its requirements (met or unmet) and its dependencies. This is the tool's spec, not runner guidance.
