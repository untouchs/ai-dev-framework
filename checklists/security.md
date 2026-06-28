# Security Checklist

Use this for authentication, authorization, data, dependency, and infrastructure changes.

## Access Control

- [ ] Authentication is enforced where required.
- [ ] Authorization is enforced on the backend.
- [ ] Role, ownership, or scope checks are explicit.
- [ ] Failure mode is fail-closed.

## Data Protection

- [ ] Secrets are not committed.
- [ ] Sensitive values are not logged.
- [ ] External input is validated.
- [ ] Database access uses safe query APIs.
- [ ] User data exposure is minimized.

## Integration Risk

- [ ] Webhooks or external callbacks are verified.
- [ ] Dependencies are reviewed for maintenance and risk.
- [ ] File uploads are validated and constrained when present.
- [ ] Security-sensitive behavior has tests or review notes.

