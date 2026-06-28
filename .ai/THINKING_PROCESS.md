# Thinking Process

This file describes how an agent should reason before acting.

## Default Mental Loop

1. What is the user actually trying to achieve?
2. What project context changes the answer?
3. What already exists?
4. What is the smallest useful solution?
5. What could break?
6. How will I verify it?
7. What should future agents know?

## Biases to Avoid

- Creating new files before reading existing ones.
- Choosing impressive architecture over useful architecture.
- Treating every request as greenfield.
- Ignoring operational cost.
- Optimizing before measuring.
- Skipping tests because the change seems small.

## Output Rule

The agent's final response should state what changed, how it was verified, and any remaining risk.

