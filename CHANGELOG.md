# Changelog

## 1.0.3.8a (2026-12-29)

- Persistent tasks have the prefix P and are kept by a server, not by a chat session; the Socials Runner is one, keeps
  events in a database and reads at most ten messages of a thread (the owner's directives).

## 1.0.3.7a (2026-12-29)

- A new role, the Socials Runner (the owner's directive): it reads the providers' official accounts and their threads for
  quota resets, new models and announcements, and hands on what changes the work (`references/socials.md`).

## 1.0.3.6a (2026-12-28)

- Every application has a `THEORY.md` (the owner's rule): title page with the last update, revision history, table of
  contents, and for each subsystem its theory and its math, which is tested (`references/theory.md`).

## 1.0.3.5a (2026-12-27)

- Not finished until every function is defined (the owner's rule): limits, scope, arguments, behavior and outputs of each
  function, then the requirements; every incomplete function is asked about until nothing is open.

## 1.0.3.4a (2026-12-27)

- Full use, best quality, by the target (the owner's rule): the orchestrator uses the hardware and the AI resources
  fully for the best quality of code; each provider's target is the latest time. The choice of model and effort comes
  from a database of measured value, so every available model is benchmarked.

## 1.0.3.3a (2026-12-26)

- Heavier models (the owner's directive): when a heavier-weight model is available it is scheduled for the more
  difficult tasks and used for code review and security auditing, or for fundamental theory and formulation.

## 1.0.3.2a (2026-12-26)

- Workspaces (the owner's directive): the master working copy of each repository lives in source control (GitLab or
  another git server); new work fetches and resets a free copy from a fixed set per repository; a copy is checked for
  proper configuration before it is handed to an agent.

## 1.0.3.1a (2026-12-25)

- Versions: the letter follows MINOR (x.0 alpha, x.1 beta, x.2 and above feature releases without a letter), SUB carries
  fixes and minor features, REVISION fixes alone. Installers are made for release candidates only.

## 1.0.1.33 (2026-12-25)

- The third rule of troubleshooting: efficiency is paramount and consistency is the truth. What is consistent is left
  alone; what is false or inconsistent is tested with everything related to it, and validated.
- All testing has a hypothesis, a scope and a limit, written down before it starts. A unit test says its reason.

## 1.0.1.32 (2026-12-25)

- The second rule of troubleshooting: a problem is reduced to its simplest provable form, with as many variables as
  possible removed. Then the scope and the limits of the solution are tested.

## 1.0.1.31 (2026-12-25)

- A troubleshooting guide. Every error is reproduced at least twice before it is explained, a theory comes after two or
  more observations, and a procedure proves it. With a form for the record, a table of usual causes, and what to do
  after a crash.

## 1.0.1.30 (2026-12-25)

- The version rules are strict. A released number is never carried by changed code, every landing raises REVISION, the
  number stands in one place and is shown in full, and a landing, publication or installation that breaks this is
  refused. A script checks it.
- This skill follows them too: the work after 1.0.0.29 is 1.0.1.30, a development build.

## 1.0.0.29 (2026-12-19)

- Models are graded for each role, so that each gets the work it fits best. Prompt type and size are tuned for accuracy
  and reliability, and the causes of failures are ranked.

## 1.0.0.28 (2026-12-17)

- The auditor looks for the root causes behind failed runs and keeps a register of remedies.

## 1.0.0.27 (2026-12-17)

- Each agent has a queue, and the end of one run starts the next. The same event starts the review.

## 1.0.0.26 (2026-12-16)

- An agent can take any role except orchestrator. Roles rotate every epoch and are recorded for each run.

## 1.0.0.25 (2026-12-16)

- Agents whose cost can't be tracked through an API are to be used fully in every term.

## 1.0.0.24 (2026-12-16)

- How to enroll a new agent: what the owner decides, its harness, how work is put to it, accounting and a trial.

## 1.0.0.23 (2026-12-16)

- A version lists what it needs from other projects as its prerequisites, and a late one flags the version that waits for
  it. The coordinator runs after every audit. Utilization is judged at the end of each period.

## 1.0.0.22 (2026-12-16)

- The findings of two reviews against the PMBOK are worked in.

## 1.0.0.21 (2026-12-15)

- A reviewer role, risk, change control and release steps, and questions for a project's kickoff.

## 1.0.0.20 (2026-12-15)

- A project owner role.

## 1.0.0.19 (2026-12-15)

- A daily cycle: audit, owner input, plan, brief, push.

## 1.0.0.18 (2026-12-15)

- The skill runs projects only; a codebase that stands alone is left to its authors.

## 1.0.0.17 (2026-12-15)

- A codebase that stands alone is planned as a plane with one tree.

## 1.0.0.16 (2026-12-15)

- A new project needs a timeline with intervals.

## 1.0.0.15 (2026-12-15)

- The coordinator suggests a schedule for each project.

## 1.0.0.14 (2026-12-15)

- Timelines work at any epoch length.

## 1.0.0.13 (2026-12-15)

- An auditor role: a daily check before the morning brief that reports and changes nothing.

## 1.0.0.12 (2026-12-15)

- A coordinator role, for specifications, estimates and clarifying questions after audits.

## 1.0.0.11 (2026-12-15)

- Scopes: several projects can run at once, each with its own plan, and a codebase they share shows in each of them.

## 1.0.0.10 (2026-12-15)

- Forest planning: each version is backed by a specification, the points where projects meet are dated requirements, and
  estimates are scored.

## 1.0.0.9 (2026-12-15)

The first numbered release.

- Conventions for versions and forest plots, a heartbeat, honest test passes, a `Coded-By` line in commits, and metrics
  collected as a by-product of the work.
- Licensed under 0BSD.

## Before 1.0.0.9 (2026-12-06 to 2026-12-12)

- 2026-12-12: every agent's command-line program is checked for a new release once a day.
- 2026-12-11: tracking of how much each agent is used, and work routed by pace.
- 2026-12-06: the original skill, with better build workflows, modular architecture as a project-wide rule, practices for
  coding and review with fewer tokens, and log paths kept to the project's folders.
