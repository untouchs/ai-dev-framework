# Startup Blueprint Example

Use this blueprint when a user asks to build a typical SaaS, CRM, internal dashboard, marketplace backend, or API-first startup product.

## Default Decision

```text
Startup product
  -> Modular monolith
  -> FastAPI backend
  -> React or Next.js frontend
  -> PostgreSQL database
  -> Docker deployment
  -> Redis only when cache, sessions, rate limiting, or jobs require it
```

## Recommended Repository Shape

```text
project/
  .ai/
  backend/
    app/
      api/
      core/
      modules/
      db/
      tests/
    pyproject.toml
  frontend/
    src/
      app/
      components/
      features/
      lib/
      tests/
    package.json
  infra/
    docker-compose.yml
  docs/
```

## Backend Module Shape

```text
backend/app/modules/billing/
  router.py
  service.py
  models.py
  schemas.py
  repository.py
  tests/
```

## Frontend Feature Shape

```text
frontend/src/features/billing/
  api.ts
  components/
  hooks.ts
  types.ts
```

## Growth Path

Start simple:

- One backend service.
- One frontend app.
- PostgreSQL as source of truth.
- Docker Compose for local development.

Add later when signals exist:

- Redis for repeated reads, coordination, rate limits, or job state.
- Background worker for slow tasks.
- Horizontal scaling when app server capacity is the bottleneck.
- Service extraction only after module boundaries are stable.

## Agent Instructions

When using this blueprint:

1. Read `.ai/DECISION_RULES.md`.
2. Confirm the project type and current stage.
3. Start with the default decision unless constraints justify another path.
4. Record major deviations in an ADR.

