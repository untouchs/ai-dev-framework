# API Prompt

Use this prompt to design or change an API.

## Input

```text
API goal:
Consumers:
Endpoints or operations:
Auth requirements:
Error cases:
Compatibility constraints:
```

## Required Reading

- `.ai/CODING_STANDARD.md`
- `.ai/SECURITY.md`
- `agents/backend.md`
- Existing API routes, schemas, and tests

## Instructions

1. Identify consumers and use cases.
2. Reuse existing route and schema conventions.
3. Validate inputs and enforce authorization.
4. Define success and error responses.
5. Preserve compatibility when needed.
6. Add or update tests.

## Expected Output

- API contract summary.
- Implementation changes.
- Security notes.
- Tests or verification.

