# Database Checklist

Use this for schema, migration, query, and data integrity changes.

## Schema

- [ ] Source-of-truth data is clear.
- [ ] Constraints protect important invariants.
- [ ] Relationships are explicit.
- [ ] Nullable fields are intentional.

## Migration

- [ ] Migration order is safe.
- [ ] Backfill needs are identified.
- [ ] Rollback impact is understood.
- [ ] Data loss risk is addressed.

## Queries

- [ ] Read and write patterns are understood.
- [ ] Indexes match access patterns.
- [ ] Expensive queries are reviewed.
- [ ] Authorization is enforced outside direct database assumptions.

