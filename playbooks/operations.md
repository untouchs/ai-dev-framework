# Operations Playbook

Use this playbook for deployment, release, rollback, and production readiness.

## Applies To

- Preparing a release.
- Deploying application or infrastructure changes.
- Rolling back a release.
- Checking production readiness.

## Required Inputs

- Release scope.
- Deployment target.
- Migration and feature flag status.
- Relevant prompts, templates, and checklists.

## Deployment Workflow

1. Read `.ai/TECH_STACK.md`, `.ai/SECURITY.md`, and `agents/devops.md`.
2. Identify build, runtime, environment, and service requirements.
3. Confirm secrets are runtime configuration, not repository content.
4. Confirm migrations and deployment order.
5. Define post-deploy verification.
6. Define rollback path.
7. Deploy only when the deployment checklist passes.

Use:

- `prompts/deployment.md`
- `checklists/deployment.md`

## Release Workflow

1. Confirm included and excluded changes.
2. Confirm tests, reviews, and documentation status.
3. Confirm migration and rollback risk.
4. Draft release notes.
5. Make a go or no-go decision.

Use:

- `prompts/release.md`
- `templates/Release.md`
- `checklists/release.md`
- `agents/release.md`

## Rollback Workflow

1. Identify whether rollback is code, config, data, or infrastructure.
2. Stop additional rollout.
3. Restore the last known good state.
4. Verify user impact is reduced.
5. Record cause, timeline, and follow-up.

## Done Gate

- [ ] Deployment or release scope is clear.
- [ ] Rollback path is known.
- [ ] Verification is complete.
- [ ] Operational notes are recorded.

