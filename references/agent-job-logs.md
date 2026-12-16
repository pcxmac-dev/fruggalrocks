# Agent job logs

These are the job-level fields of the ledger in SKILL.md's Agent utilization section. The ledger is the same append-only JSONL file. It is not a second system. The dispatch wrapper or a script writes every field. The model writes none of them. Write `null` for an unknown value, and never guess it.

## Every job, for every job a worker receives

Each stage appends one line with an `event` and an ISO 8601 timestamp with time zone (for example `2026-12-14T21:05:00-05:00`):

| Event | Written by | When |
|---|---|---|
| `dispatched` | dispatch wrapper | the brief is handed to the worker |
| `started` | dispatch wrapper | the worker process begins |
| `finished` | dispatch wrapper | the worker exits; holds the exit code and footer |
| `verified` | verify script | the supervisor records its verdict |
| `landed` / `dropped` | landing script | the commits land, or the job is abandoned |
| `reopened` | verify or landing script | landed work later fails; names the `run_id` it reopens |

These names are canonical. Older records using `start` and `end` are read as `started` and `finished`; never rewrite them, and never count a run twice when both forms appear.

The job record, joined by `task` and `run_id`, holds:

- `task`, `objective`, `agent`, `model`, `run_id`;
- `role`: `code`, `review` or `orchestration`; `effort` (for example low, medium, medium+ultracode);
- `wall_s` (dispatched to finished) and `active_s` (time the worker was actually running or generating, from its session log; `null` if it doesn't report that);
- quota: `quota_before_pct` and `quota_after_pct` from probes taken just before and after the job, with the `window`, and tokens (fresh input, cached input, output) where known;
- `rework_rounds`: how many times the supervisor sent the job back;
- `verdict` (`pass`, `rework` or `fail`), `verdict_ts`, and `verify_s` (supervisor time spent verifying);
- `outcome`: `landed`, `rework` (still open after a verdict) or `dropped`.

## Coding jobs add

These figures come from `git diff --numstat <base>..<landed commits>`, run by the landing script after the `landed` event:

- `lines_added`, `lines_removed`, `lines_net`;
- `files_changed`;
- `test_lines` and `code_lines`, split by the repository's test paths and naming (for example `tests/`, `*_test.*`, `test_*.*`).

**Counting rule.** Only verified, landed lines count toward lines coded. A job that was dropped, or a round that was sent back, adds nothing. Exclude lockfiles (`*.lock`, `package-lock.json`, `Cargo.lock`, `uv.lock` and the like), generated files (files marked generated, build output, snapshots), and vendored or forked third-party trees. Keep the exclusion list in the script, so the number can't be padded.

## Derived figures (computed by the report script only)

The weekly agent report shows these per agent, per day and per week, headline first:

- accepted outcomes, blocked work, and cost per accepted task including failed attempts (runs are joined by objective; an unfinished objective shows spend to date);
- lead time: dispatched to landed (median and worst);
- change failure rate: `reopened` ÷ landed; recovery time: reopened to re-landed;
- landing frequency and jobs per day;
- first-pass acceptance rate: landed jobs with zero rework rounds ÷ landed jobs;
- rework rate: rework rounds ÷ jobs verified (investigate a rising rate before adding workers);
- spend against cap, prepaid and metered apart, with the epoch-end forecast;
- estimate error: days early or late against first targets;
- quota used vs the linear line, and whether the 98% minimum was met for the day, week and allotment window;
- diagnostics: landed lines per hour (of `active_s`, or `wall_s` when unknown) and per quota % used.

The supervisor reads only this summary. Open the raw lines only to trace a figure that looks wrong.
