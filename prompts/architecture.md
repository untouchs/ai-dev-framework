# Architecture Prompt

Use this prompt for architecture decisions and system design.

## Input

```text
Design problem:
Current system:
Expected scale:
Constraints:
Decision needed:
```

## Required Reading

- `.ai/CONSTITUTION.md`
- `.ai/ARCHITECTURE.md`
- `.ai/DECISION_RULES.md`
- `.ai/EVOLUTION_GUIDE.md`
- `agents/architect.md`

## Instructions

1. Start from the current project stage.
2. Prefer modular monolith unless complexity gates are met.
3. Identify domain boundaries.
4. Compare simple and advanced options.
5. Recommend one direction with tradeoffs.
6. Suggest an ADR when the decision is durable.

## Expected Output

- Recommended architecture.
- Alternatives considered.
- Tradeoffs.
- Complexity gate assessment.
- ADR recommendation.

