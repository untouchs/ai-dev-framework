# Incident Prompt

Use this prompt during or after a production incident.

## Input

```text
Incident summary:
User impact:
Start time:
Current status:
Known signals:
Systems affected:
```

## Required Reading

- `.ai/SECURITY.md`
- `.ai/REVIEW_RULES.md`
- `agents/debugger.md`
- `agents/devops.md`
- Relevant logs, alerts, dashboards, and recent changes

## Instructions

1. Stabilize user impact first.
2. Gather facts and timeline.
3. Identify likely affected systems.
4. Apply the smallest safe mitigation.
5. Verify recovery.
6. Capture follow-up actions.

## Expected Output

- Impact summary.
- Timeline.
- Mitigation.
- Root cause status.
- Follow-up actions.

