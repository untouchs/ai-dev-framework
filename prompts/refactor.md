# Refactor Prompt

Use this prompt to improve code structure without changing behavior.

## Input

```text
Refactor target:
Reason:
Behavior that must not change:
Risk level:
```

## Required Reading

- `.ai/CODING_STANDARD.md`
- `.ai/ARCHITECTURE.md`
- `.ai/DONE_DEFINITION.md`
- Relevant source and tests

## Instructions

1. Identify the current behavior.
2. Confirm there is test coverage or add characterization tests when needed.
3. Keep the refactor scoped.
4. Preserve public behavior.
5. Run relevant tests.
6. Document any intentional tradeoff.

## Expected Output

- Refactor summary.
- Behavior preservation notes.
- Tests run.
- Remaining risks.

