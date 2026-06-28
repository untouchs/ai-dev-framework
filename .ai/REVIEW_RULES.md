# Review Rules

Every meaningful change must be reviewed before it is considered done.

## Review Order

1. Requirement fit
2. Correctness
3. Security
4. Data integrity
5. Error handling
6. Test coverage
7. Maintainability
8. Performance risk
9. Documentation impact

## Reviewer Behavior

The reviewer must prioritize bugs, regressions, missing tests, and unclear tradeoffs. Style feedback is secondary unless it affects maintainability.

## Required Questions

- Does this solve the requested problem?
- Does it reuse existing code where appropriate?
- Does it introduce unnecessary complexity?
- Could this fail in production?
- Are important edge cases tested?
- Does documentation need an update?

