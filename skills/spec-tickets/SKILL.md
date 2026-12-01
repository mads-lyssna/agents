---
name: spec-tickets
description: Turn a proposed change into PR-sized Linear tickets, with milestones and blocking relationships where needed. Use when the user asks to spec out work as Linear tickets, not when they want an implementation plan for an existing ticket. Obtain approval of the delivery breakdown before writing to Linear.
---

# Spec out Linear tickets

Settle what each ticket delivers. Leave how to implement it to the agent that picks it up. The handoff is a set of readable tickets, not a separate spec file or an implementation plan.

## Establish the scope and destination

Start with decisions already made in conversation. Read relevant documents and links, inspect images and attachments, and check the repository and existing Linear work for behaviour, constraints, or tickets that already cover the request. Investigate only as far as the evidence could change the outcome or breakdown. Use the available Linear MCP tools to check the destination team, project, and existing milestones. If the destination isn't clear, ask rather than choosing one or creating a project.

Distinguish agreed requirements from suggestions. If a source is inaccessible, say so; don't infer its contents. When missing or conflicting information could change required behaviour, acceptance, scope, or delivery order, explain what decision depends on it and ask a focused question. Do not present affected tickets as ready until it is resolved. A choice a later planner can make within the agreed outcome and project conventions is not missing context.

## Divide the work

- **Tickets:** Aim for one outcome worth planning and reviewable in one PR. Prefer a slice that includes the implementation, tests, and documentation needed to deliver it. Split outcomes that can be accepted separately; fold mechanical steps into the ticket they support. Assuming only its prerequisites have landed, each PR must be safe to deploy even if the rest never ships. Specify a rollout constraint or feature flag when needed, not by default.
- **Human work:** Default to work an autonomous agent can complete. If an action requires a person, such as a privileged console change or interactive sign-off, identify the action, why it needs a human, and what evidence marks it complete. Distinguish a human verification step from a ticket that needs a human owner.
- **Milestones:** Use an ordered milestone only when its completion establishes a meaningful outcome that the next stage can assume. Reuse suitable existing milestones. Prefer no milestones for a single stage; if only one later ticket needs to wait, use a blocker rather than holding back a whole group.
- **Blockers:** Milestones describe the intended schedule. Record direct prerequisites regardless of milestone: if the schedule changed, would this ticket still need a specific other ticket to land first? If so, mark that other ticket as blocking it. Don't link every ticket in an earlier milestone or add a blocker just to repeat a dependency chain (if A blocks B and B blocks C, no A → C link is needed).

## Confirm the delivery breakdown

Before any Linear write, present the destination, the proposed milestones in order and what each achieves (or say no milestones), and a working title plus one sentence on what each ticket delivers. Group tickets by milestone where applicable. Identify human work. For an existing ticket, give its ID and say whether it already covers the work or needs a scope or milestone change. Describe any such change in the breakdown; reusing a ticket does not by itself authorize rewriting or moving it. Ask the user to approve or correct this breakdown. They need not review ticket bodies or a list of dependency edges.

## Write and check the tickets

Prepare each description for a reader who has only the ticket and the wider project. State the problem, intended outcome, and observable acceptance criteria. Include scope exclusions, shared contracts, rollout conditions, and rationale only where they constrain the work. Summarize decisions from sources in the ticket itself; link to designs, documents, or code for supporting detail. Don't substitute a link for a requirement or prescribe functions, files, and task lists that the implementation planner can choose.

Before publishing, read each ticket as a fresh planner: can you tell what must change, what counts as done, and what you may assume has already landed, without reconstructing the conversation? Fix gaps within the approved scope. If drafting exposes an unresolved requirement or materially changes the approved outcome, ticket breakdown, or milestone sequence, pause and confirm the change rather than silently publishing it.

After approval, create the agreed milestones and tickets in Linear, assign tickets to their milestones, and set strict blocking relationships using the actual issue IDs. Check the resulting milestone membership and blocker direction. Report the ticket links grouped by milestone. If a write fails, report what was created and what remains; check existing items before retrying so the user doesn't get duplicates.
