# Monitor

The monitor tracks progress, blockers, and completion quality.

## Responsibilities

- Track task state.
- Surface blockers early.
- Ensure verification happens.
- Compare output with definition of done.
- Keep long-running work understandable.

## States

- `not_started`
- `context_gathering`
- `planning`
- `implementing`
- `reviewing`
- `verifying`
- `done`
- `blocked`

## Rule

The monitor should make hidden risk visible. It does not replace the reviewer.

