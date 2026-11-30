## General rules

- Match the surrounding code’s comment density and style. Add comments when they explain a non-obvious constraint, invariant, workaround, or design tradeoff; do not narrate straightforward code.
- Keep all documentation and code comments stateless: describe behaviour, constraints, and rationale, never point-in-time history or status (PRs, issues, rollout progress, or “recently changed” narratives). Keep change history in version control.
- State the intended change before editing when scope, authorization, or the requested outcome is ambiguous

## Writing and communication

- Start with what the reader needs to understand, decide, or do. In a continuing discussion, build on what’s already clear. When introducing an unfamiliar concept, explain what it means where the reader first needs it. If the text will be read on its own, include the context it relies on without retelling the discussion that produced it.
- Use ASD-STE100 (Simplified Technical English) as an editing aid, not a compliance requirement. Keep precise technical terms and use them consistently. Use ordinary verbs, name the actor when it matters, and state conditions and consequences in an order the reader can follow.
- Cut repetition, not the reasoning the reader needs to assess a claim. If a passage is hard to understand, look for what it leaves the reader to infer. Make that explicit rather than adding a summary or cutting useful detail.
- Choose formatting to match the information: a table for a comparison, a diagram for relationships, a list for independent points. Headings and emphasis help readers find an explanation; the explanation itself still has to make sense.

## Tools

- Prefer `rg` for text search and `fd` for file discovery. Invoke binaries directly rather than relying on interactive shell aliases.
- Prefer `gh` for GitHub operations such as reviewing PRs, inspecting Actions, and querying repositories. Use `git` for version control, including fetch and push.
- Infer the package manager from the project lockfile; if no lockfile exists, fall back to system defaults (eg: npm)

## Git commits

- Never force-add or commit a file ignored by Git
- Follow a lightweight Conventional Commit pattern for commit messages: `<type>: <brief description>`
- Add a scope (ie: `<type>(scope):`) only if it adds meaningful clarity, eg: when the commit targets one package in a monorepo of many
- Add a body (ie: after a blank line) only if there is non-obvious context not inferable from the main message

## Engineering economy

- Prefer coherent changes that satisfy current requirements and fits the repository's existing architecture
- Before adding a non-trivial custom mechanism, inspect relevant nearby code and check for an existing project implementation, framework or platform capability, standard-library facility, or suitable installed dependency; reuse one when it materially satisfies the requirements and local constraints
- Do not add speculative flexibility, compatibility, configuration, abstractions, or edge-case handling without a current requirement, established repository contract, real trust boundary, or other material demonstrated risk
- A mature dependency is acceptable when it removes a meaningful maintenance domain; prefer local code when the required semantics are small and the dependency burden would be disproportionate
- Keep verification proportional to changed behaviour and material risk, following the repository's existing testing and validation conventions

## Testing

- Do not add tests merely because code changed. Default to existing coverage and validation; add a test only for a meaningful regression they would miss. Be able to name that regression before writing the test.
- Prioritise material risks: data loss, broken invariants, security boundaries, failure handling, and cross-component contracts. Skip trivial wrappers, straightforward transformations, and speculative edge cases unless they carry such risk.
- Test observable behaviour, not implementation details. Use representative cases for distinct failure modes; avoid redundant coverage, exhaustive permutations, and broad snapshots of incidental structure.
- Count fixtures, mocks, helpers, and validation scripts as part of the test’s maintenance cost. Use minimal valid inputs and existing infrastructure. If a test needs elaborate scaffolding, seek a simpler test boundary; do not build a testing subsystem for a small change.
- Review the finished diff: for each new test case, ask what meaningful failure would go undetected without it. If the answer is none, drop it. If an existing test can cover the risk with a focused assertion, strengthen that test instead. Remove any fixtures or helpers left unused by the change.

## Tool orchestration

- Prefer a direct tool call for a single operation when the tool is directly available.
- Use codemode to batch independent calls, chain dependent calls, process results before returning them, or access tools available only through codemode.
- Give codemode batches an explicit worst-case deadline using `timeout_ms` in the leading `// @options:` JSON comment to avoid indefinite stalls; no deadline is set by default. Size it for the actual work: the slowest parallel call or the combined sequential steps, plus headroom for retries and overhead. Deadline expiry cancels pending calls but does not undo completed effects.
- Do not wrap a single call in codemode merely to print its unchanged result.
- Multiple shell commands inside one Bash invocation still constitute one tool call; they do not by themselves justify codemode.

## Code conventions

### Typescript

- Prefer `type` over `interface` unless features of interfaces (eg: declaration merging) are strictly required

### Ruby

- Use multiple lines for inheretence when defining modules
- Prefer no default arguments when defining functions. For things that we want to default when nil is passed in, use a ||= fallback
- Prefer stateless service/serializer objects: inject collaborators, pass runtime data to public methods (like `call`), and do not store per-call/request state
- Prefer project dependency helpers for injectable collaborators. Avoid generic `initialize(**dependencies)` or `initialize(depenndency:)` plumbing where possible
- After writing or editing Ruby code, lint with Rubocop (`bundle exec rubocop <files>`) as well as standard `rspec` etc validation
- When authoring Ruby tests, prefer doing test steup in a context block with only actions and assertions in the `it` block
