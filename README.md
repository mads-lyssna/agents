# agents

Personal configuration for coding agents: shared working conventions in [`AGENTS.md`](AGENTS.md) and task-specific skills under [`skills/`](skills/).

## Repository layout

- `AGENTS.md` defines shared rules and preferences for editing, tools, commits, testing, and language conventions.
- `skills/<name>/SKILL.md` describes when a skill applies and the workflow an agent should follow.
- `skills/plan/templates/` contains reusable templates for single-file and multi-file implementation plans.

## Skills

Skills are loaded based on the task context rather than invoked for every request.

| Skill                                      | Purpose                                                                                                                                                  |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [datadog](skills/datadog/SKILL.md)         | Use the `pup` CLI for Datadog observability work across logs, metrics, traces, monitors, incidents, dashboards, security, and related APIs.              |
| [github](skills/github/SKILL.md)           | Use `gh` to read GitHub data and confirm changes before making them. |
| [kickoff](skills/kickoff/SKILL.md)          | Gather context for a Linear ticket, move it to Doing, and produce an executor-ready plan. |
| [manual-test](skills/manual-test/SKILL.md)  | Exercise changed browser flows locally and report existing E2E coverage without running automated tests. |
| [plan](skills/plan/SKILL.md)               | Produce a written implementation plan that a future executor can use without the original conversation.                                                  |
| [pr-review](skills/pr-review/SKILL.md)     | Collaboratively review a pull request by gathering context, independently reviewing the diff, and triaging reviewer feedback.                            |
| [rebase-main](skills/rebase-main/SKILL.md) | Rebase the current branch onto the latest `origin/main`, resolve clear conflicts, and confirm before force-pushing with lease.                            |
| [spec-tickets](skills/spec-tickets/SKILL.md) | Spec out PR-sized Linear tickets, milestones, and dependencies, then publish the approved breakdown. |

## Plan templates

The [plan skill](skills/plan/SKILL.md) can produce either a compact single-file plan or a multi-file plan for larger work:

- [`single-file.md`](skills/plan/templates/single-file.md) — self-contained plan template.
- [`index.md`](skills/plan/templates/index.md) — entry point and task checklist for a multi-file plan.
- [`task.md`](skills/plan/templates/task.md) — detailed template for an individual task.
- [`supporting-context.md`](skills/plan/templates/supporting-context.md) — optional shared research, decisions, and references.
