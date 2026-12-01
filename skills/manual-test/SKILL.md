---
name: manual-test
description: Manually test a branch’s user-visible changes in a local browser. Use when asked to exercise changed flows or perform a local manual E2E check. Inspect relevant E2E and integration tests to avoid duplicate checks; do not run automated tests.
---

# Manual test

## Identify the checks

Use the requested branch, or the current branch if none was named. Compare it with the user-specified base, the PR base, or another clearly established base, using the merge base to isolate branch changes. Check the working tree: if unrelated edits would affect the result, do not discard them or attribute them to the branch. Ask what to test if the comparison or scope is unclear.

Translate the diff into distinct observable outcomes: who starts in what state, what they do, and what they should see. Include affected alternate paths, not every route through unchanged behavior. If there is no user-visible impact, explain why and stop.

Use the user’s requirements, PR or issue, and existing tests as evidence of intent. The implementation tells you what changed, not whether the change was wanted. Ask before testing if the answer determines which flows to exercise. If only the verdict is unclear, observe the behavior and ask about it in the report.

## Check existing automated coverage

Read the setup, actions, and assertions of E2E tests for the affected flows and any relevant integration tests. Match each assertion to the outcome it can verify: an integration test that checks the saved value does not establish that the browser submits the edit or displays the result. Skip a manual check only when an applicable test exercises the relevant state and asserts the outcome in question, unless the user specifically requested a walkthrough of that flow. Cite the file and test name. Do not run the test or assume it passes in CI.

For example, a test that clicks Cancel and checks that the dialog closes does not establish that edits were discarded. Reopen the dialog in the browser and inspect the saved value.

## Exercise the remaining flows

Use the project’s documented local startup instructions and existing test accounts or fixtures. Reuse a server only if it serves the intended checkout; otherwise use Pipkin’s `process_start` to run the documented command in the foreground. Inspect startup output for the local URL rather than waiting for a dev server to exit.

Open the URL with `browser_open_tab`. Use `browser_snapshot` to identify controls, interact using their accessible names or snapshot refs, and inspect the rendered result after each meaningful action. Use a screenshot when appearance or layout is the outcome. Console and network evidence can explain a failure but do not substitute for the user’s observation.

If setup or a prerequisite fails, try the documented remedy or an obvious low-cost fix. Do not patch the app, build a harness, or turn the check into environment repair. Record what is missing, continue independent checks, and close the tab you opened. Use `process_stop` only for services you started.

## Report

Lead with your overall confidence in the changeset’s user-visible behavior. Identify the branch and comparison base, and explain in a sentence or two what supports or limits your confidence. Call out significant failures, blockers, or potentially serious behavior changes here, even if intent is uncertain. If the evidence is insufficient, say so.

Then give each distinct outcome a short entry:

- **Passed manually:** action and observed result.
- **Failed manually:** shortest reproduction, expected result and its basis, and actual result.
- **Covered by an automated test; not run locally:** outcome, test level (E2E or integration), file, and test name.
- **Blocked:** check not completed, missing prerequisite, and what would unblock it.
- **Needs clarification:** observation and a focused question about the intended result. Claim prior behavior only when supported by evidence.

Distinguish what you saw from what a test asserts. Do not give the branch a blanket pass.

### Automated test recommendations

Close with any high-value coverage gaps the investigation revealed, or say none warrant a new test. For each recommendation, name the regression existing assertions would miss, why it matters, and the observable result to assert. Prefer strengthening an existing assertion or adding an integration test if it can catch the regression. Recommend a new E2E test only when a critical user journey needs browser-level coverage; explain why that protection justifies its runtime and maintenance cost. Focus the assertion on a stable user-visible outcome rather than incidental UI details. Recommend tests; do not implement them.
