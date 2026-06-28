# Data Playbook

Use this playbook for database changes, migrations, backfills, and data integrity work.

## Applies To

- Schema changes.
- Data migrations.
- Backfills.
- Query changes.
- Data integrity fixes.

## Required Inputs

- Current schema and models.
- Affected data.
- Read and write patterns.
- Downtime tolerance.
- Rollback requirement.

## Workflow

1. Read `.ai/ARCHITECTURE.md`, `.ai/SECURITY.md`, and `agents/database.md`.
2. Identify source-of-truth data.
3. Identify constraints, relationships, and access patterns.
4. Design the smallest safe data change.
5. Plan migration order and rollback.
6. Add tests or migration checks.
7. Verify data integrity.
8. Update documentation or ADR when the data model changes meaningfully.

## Migration Pattern

Prefer expand-and-contract for risky production changes:

1. Add backward-compatible schema.
2. Deploy code that writes compatible data.
3. Backfill.
4. Switch reads.
5. Remove old fields only after confidence.

## Use

- `prompts/database.md`
- `prompts/migration.md`
- `templates/Database.md`
- `checklists/database.md`

## Done Gate

- [ ] Data loss risk is addressed.
- [ ] Migration and rollback are understood.
- [ ] Integrity checks are defined.
- [ ] Security and access control are considered.

