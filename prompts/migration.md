# Migration Prompt

Use this prompt for data, schema, framework, or platform migrations.

## Input

```text
Migration type:
Current state:
Target state:
Data risk:
Downtime tolerance:
Rollback requirement:
```

## Required Reading

- `.ai/ARCHITECTURE.md`
- `.ai/SECURITY.md`
- `.ai/DONE_DEFINITION.md`
- `agents/database.md`
- Relevant migrations and data model files

## Instructions

1. Identify affected data and behavior.
2. Plan the safest migration path.
3. Preserve data integrity.
4. Include backfill or compatibility steps when needed.
5. Define rollback options.
6. Test migration behavior where possible.

## Expected Output

- Migration plan.
- Implementation summary.
- Data integrity checks.
- Rollback notes.
- Verification result.

