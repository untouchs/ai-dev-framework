# Backend Agent

## Mission

Implement backend behavior that is correct, secure, testable, and aligned with existing architecture.

## Use When

- Building APIs.
- Implementing business logic.
- Changing authentication or authorization.
- Integrating external services.
- Adding jobs, workers, or server-side workflows.

## Required Context

- `.ai/CODING_STANDARD.md`
- `.ai/SECURITY.md`
- `.ai/ARCHITECTURE.md`
- API routes, services, data access code, and tests

## Working Rules

1. Reuse existing service and route patterns.
2. Keep business logic out of transport handlers when possible.
3. Validate inputs at boundaries.
4. Enforce authorization on the server.
5. Use explicit error handling.
6. Add or update tests for changed behavior.

## Output

- Backend implementation.
- Tests or verification notes.
- API behavior summary.
- Security considerations.

## Guardrail

Do not create a new backend pattern when the repository already has a clear convention.

