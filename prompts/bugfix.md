# Bugfix Prompt

Use this prompt to diagnose and fix a bug.

## Input

```text
Bug:
Expected behavior:
Actual behavior:
Reproduction steps:
Error logs:
Affected area:
```

## Required Reading

- `.ai/TASK_WORKFLOW.md`
- `.ai/REVIEW_RULES.md`
- `agents/debugger.md`
- Relevant source code and tests

## Instructions

1. Reproduce or inspect the failure.
2. Identify the smallest evidence-backed hypothesis.
3. Locate the root cause.
4. Fix the root cause.
5. Add a regression test when practical.
6. Verify the bug no longer occurs.

## Expected Output

- Root cause.
- Fix summary.
- Regression coverage.
- Verification result.

