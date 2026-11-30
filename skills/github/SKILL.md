---
name: github
description: Use the GitHub CLI (gh) when the task needs GitHub data or actions, such as reading a linked file, reviewing a PR, inspecting Actions, or updating an issue. Get explicit per-action approval before making changes on GitHub.
---

# GitHub

Use `gh` for GitHub work. Prefer a dedicated subcommand when it fits; otherwise use `gh api`. Consult `gh <command> --help` for the installed version’s syntax and options.

When reading a link, use the repository, path, and version it identifies. A link to a branch, tag, or commit is not a request for the default branch. Read individual files through the API; clone into a temporary directory only when the task needs a local checkout.

## Mutations

Reads do not need confirmation. Before an action that changes GitHub, state the exact action, target, and payload or effect, then wait for explicit approval. For a comment, issue, or review, show what you will publish. A general request does not authorize a write, and approval for one action does not carry over. Use the narrowest command that performs the approved action. If its effect is unclear, check `--help` and treat it as a write until verified.

An explicitly enumerated batch can receive one approval. List the action, target, and payload or effect for every item. Additions or changes need new approval.

Check the author before replying to a comment. Bot replies can be approved as a batch. A reply to a human must be approved individually, with the author identified as human. If unsure, treat the author as human.

Destructive or high-impact actions, such as merging, closing, deleting, publishing releases, approving or requesting changes on a PR, or changing secrets, visibility, or auth configuration, need separate, unmistakable confirmation of the target and effect.
