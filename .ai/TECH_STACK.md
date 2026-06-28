# Technology Stack Rules

HADF does not force a single stack. It recommends technologies based on project type, team capacity, and growth stage.

## Default Startup Stack

Use this when the user asks for a typical SaaS, internal tool, dashboard, API, or startup MVP without special constraints.

| Layer | Default |
| --- | --- |
| Backend | FastAPI |
| Frontend | React or Next.js |
| Database | PostgreSQL |
| Cache | None at first; Redis when needed |
| Queue | None at first; add when background jobs are needed |
| Deployment | Docker-based deployment |
| Observability | Application logs and basic metrics |

## Avoid by Default

Do not select these for early projects without explicit justification:

- Kubernetes
- Kafka
- Event sourcing
- CQRS
- Service mesh
- Multi-region architecture
- Microservices
- Complex distributed tracing platforms

## Selection Rule

Choose the simplest stack that satisfies current requirements and does not block the next realistic growth stage.

