# Database Prompt

Use this prompt for schema, migration, query, or data integrity work.

## Input

```text
Database goal:
Affected data:
Read/write pattern:
Integrity requirements:
Migration risk:
```

## Required Reading

- `.ai/ARCHITECTURE.md`
- `.ai/SECURITY.md`
- `agents/database.md`
- Existing schema, migrations, models, and queries

## Instructions

1. Inspect current schema and access patterns.
2. Preserve source-of-truth data.
3. Add constraints for important invariants.
4. Add indexes only when access patterns justify them.
5. Plan migration and rollback.
6. Verify with tests or migration checks.

## Expected Output

- Schema or query changes.
- Integrity rationale.
- Migration notes.
- Verification result.

