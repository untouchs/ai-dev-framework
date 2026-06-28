# Dispatcher

The dispatcher maps work to the right agent role.

## Responsibilities

- Select specialist roles.
- Avoid unnecessary role expansion.
- Ensure each role has enough context.
- Merge outputs back into one coherent change.

## Routing Table

| Work type | Role |
| --- | --- |
| Architecture | Architect |
| API/backend logic | Backend |
| UI and interaction | Frontend or UI/UX |
| Data model | Database |
| CI/CD and runtime | DevOps |
| Auth, data protection, risk | Security |
| Tests and verification | QA |
| Docs | Documentation |
| Unknown external facts | Researcher |
| Bug investigation | Debugger |
| Performance or cost issue | Optimizer |
| Public web metadata | SEO |
| Product copy | Content |
| User flow design | UI/UX |
| Release readiness | Release |

## Rule

Use specialist roles to improve quality, not to create ceremony.
