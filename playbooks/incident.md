# Incident Playbook

Use this playbook during or after a production incident.

## Applies To

- Active production incidents.
- Security-sensitive incidents.
- Post-incident review.
- Reliability follow-up.

## Required Inputs

- Incident summary.
- User impact.
- Current status.
- Logs, alerts, metrics, or reports.
- Recent changes.

## Response Workflow

1. Stabilize user impact first.
2. Assign an incident owner.
3. Gather facts and build a timeline.
4. Identify affected systems.
5. Apply the smallest safe mitigation.
6. Verify recovery.
7. Communicate status with clear timestamps.
8. Preserve evidence for root-cause analysis.

## Analysis Workflow

1. Reconstruct the timeline.
2. Identify root cause or best current hypothesis.
3. Separate trigger from systemic cause.
4. Define corrective actions.
5. Assign owners and deadlines.
6. Update docs, tests, alerts, or runbooks.

## Use

- `prompts/incident.md`
- `agents/debugger.md`
- `agents/devops.md`
- `templates/IncidentReport.md`
- `checklists/deployment.md`
- `checklists/security.md` when security may be involved

## Done Gate

- [ ] User impact is resolved or explicitly tracked.
- [ ] Timeline is recorded.
- [ ] Root cause status is clear.
- [ ] Follow-up actions are assigned.

