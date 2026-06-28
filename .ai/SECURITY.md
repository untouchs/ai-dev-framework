# Security

Security is part of done, not a separate phase.

## Baseline Rules

1. Never commit secrets.
2. Do not expose tokens, credentials, or private keys in logs.
3. Validate and sanitize all external input.
4. Use parameterized database queries or safe ORM APIs.
5. Enforce authorization at the backend.
6. Use secure session and token handling.
7. Store passwords only with modern password hashing.
8. Apply least privilege to services and database users.
9. Review dependency additions for maintenance and risk.
10. Fail closed when authorization state is unclear.

## AI Agent Rules

Agents must not invent secret values. Use placeholders and document required environment variables.

## Review Triggers

Run a security review when work touches authentication, authorization, payment flows, user data, file uploads, webhooks, infrastructure, or dependency management.

