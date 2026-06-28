# Optimization Prompt

Use this prompt to improve performance, cost, or maintainability using evidence.

## Input

```text
Optimization target:
Observed problem:
Measurement or evidence:
Constraints:
```

## Required Reading

- `.ai/DECISION_RULES.md`
- `.ai/EVOLUTION_GUIDE.md`
- `agents/optimizer.md`
- Relevant logs, metrics, traces, query plans, or code

## Instructions

1. Confirm the bottleneck with available evidence.
2. Choose the simplest improvement first.
3. Avoid public behavior changes.
4. Implement or recommend the optimization.
5. Verify impact when possible.
6. State what was not measured.

## Expected Output

- Bottleneck.
- Change made or recommendation.
- Evidence.
- Verification result.
- Follow-up measurements.

