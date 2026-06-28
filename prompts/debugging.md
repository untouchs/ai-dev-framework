# Debugging Prompt

Use this prompt when a failure is unclear and needs investigation.

## Input

```text
Symptom:
Environment:
Recent changes:
Logs or errors:
Reproduction status:
```

## Required Reading

- `.ai/TASK_WORKFLOW.md`
- `agents/debugger.md`
- Relevant code, tests, logs, and configuration

## Instructions

1. Collect evidence before changing code.
2. Reproduce the failure when possible.
3. Test one hypothesis at a time.
4. Trace from symptom to root cause.
5. Make the smallest fix.
6. Verify and document remaining uncertainty.

## Expected Output

- Investigation summary.
- Root cause or best hypothesis.
- Fix or next diagnostic step.
- Verification result.

