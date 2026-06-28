# Security Prompt

Use this prompt for security-sensitive changes or reviews.

## Input

```text
Security area:
Assets involved:
Actors:
Trust boundaries:
Known risks:
```

## Required Reading

- `.ai/SECURITY.md`
- `.ai/REVIEW_RULES.md`
- `agents/security.md`
- Relevant auth, data, dependency, and infrastructure files

## Instructions

1. Identify assets and trust boundaries.
2. Review authentication and authorization separately.
3. Check input validation and output exposure.
4. Check secret handling and logs.
5. Identify abuse cases.
6. Recommend fixes ordered by severity.

## Expected Output

- Threat summary.
- Findings by severity.
- Required fixes.
- Residual risk.
- Verification notes.

