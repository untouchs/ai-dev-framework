# Model Routing Prompt

Use this prompt to choose which model or agent capability should handle a task.

## Input

```text
Task:
Risk level:
Context size:
Need for current information:
Need for code execution:
```

## Required Reading

- `.ai/MODEL_ROUTING.md`
- `.ai/DECISION_RULES.md`
- `orchestrator/dispatcher.md`

## Instructions

1. Classify the task type.
2. Identify required capabilities.
3. Route to specialist roles when useful.
4. Prefer stronger reasoning for high-risk work.
5. Prefer faster models for low-risk repetitive work.
6. Keep HADF rules above model preference.

## Expected Output

- Recommended role or model capability.
- Reasoning.
- Risks.
- Fallback option.

