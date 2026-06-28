# Delivery Playbook

Use this playbook for feature delivery, bugfixes, and refactors.

## Applies To

- Building a feature.
- Fixing a bug.
- Refactoring without behavior change.
- Reviewing implementation readiness.

## Required Inputs

- User request or issue.
- Relevant prompt from `prompts/`.
- Relevant agent contracts from `agents/`.
- Relevant checklist from `checklists/`.

## Workflow

1. Classify the work as feature, bugfix, or refactor.
2. Read `.ai/PROJECT.md`, `.ai/TASK_WORKFLOW.md`, and relevant standards.
3. Inspect existing modules before designing changes.
4. Choose the smallest responsible solution.
5. Implement in small steps.
6. Add or update tests.
7. Run relevant checks.
8. Review with `checklists/review.md`.
9. Update docs or templates when behavior changes.
10. Summarize changes, verification, and residual risk.

## Feature Path

Use:

- `prompts/feature.md`
- `templates/Feature.md` when the feature needs a durable spec
- `checklists/feature.md`

Key rule: user value must remain visible through implementation.

## Bugfix Path

Use:

- `prompts/bugfix.md`
- `agents/debugger.md`
- `templates/BugReport.md` when the bug needs tracking
- `checklists/testing.md`

Key rule: fix the root cause and add a regression test when practical.

## Refactor Path

Use:

- `prompts/refactor.md`
- `checklists/review.md`
- Existing tests or characterization tests

Key rule: public behavior must not change unless explicitly approved.

## Done Gate

- [ ] `.ai/DONE_DEFINITION.md` is satisfied.
- [ ] Relevant checklist is complete.
- [ ] Tests or verification are documented.
- [ ] Remaining risks are visible.

