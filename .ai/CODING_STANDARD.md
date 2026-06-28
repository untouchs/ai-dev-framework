# Coding Standard

## General Principles

Code must be readable, testable, and boring in the best way.

## Rules

1. Follow the conventions already present in the repository.
2. Keep functions small enough to understand.
3. Name things by domain meaning, not implementation detail.
4. Avoid global mutable state unless the framework requires it.
5. Validate external input at system boundaries.
6. Keep business logic separate from transport and persistence code.
7. Prefer explicit error handling over silent failure.
8. Add comments only when they clarify non-obvious intent.
9. Do not introduce dependencies without a clear reason.
10. Keep formatting consistent with project tooling.

## Refactoring Rule

Refactor only the code required to complete the task safely. Large unrelated rewrites require a separate task.

