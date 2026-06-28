# Implementation Snippets

These snippets are illustrative. Adapt them to the target project conventions.

## FastAPI Health Route

```python
from fastapi import APIRouter

router = APIRouter()


@router.get("/health")
def health_check() -> dict[str, str]:
    return {"status": "ok"}
```

## FastAPI Module Pattern

```python
from fastapi import APIRouter, Depends, HTTPException
from pydantic import BaseModel

router = APIRouter(prefix="/projects", tags=["projects"])


class ProjectCreate(BaseModel):
    name: str


@router.post("")
def create_project(payload: ProjectCreate, current_user=Depends(...)):
    if not payload.name.strip():
        raise HTTPException(status_code=400, detail="Project name is required")

    return {"id": "project_123", "name": payload.name}
```

## React Data State Pattern

```tsx
type LoadState<T> =
  | { status: "loading" }
  | { status: "error"; message: string }
  | { status: "empty" }
  | { status: "ready"; data: T };

export function ProjectList({ state }: { state: LoadState<string[]> }) {
  if (state.status === "loading") return <p>Loading...</p>;
  if (state.status === "error") return <p>{state.message}</p>;
  if (state.status === "empty") return <p>No projects yet.</p>;

  return (
    <ul>
      {state.data.map((project) => (
        <li key={project}>{project}</li>
      ))}
    </ul>
  );
}
```

## Next.js Server Action Shape

```tsx
"use server";

export async function createProject(formData: FormData) {
  const name = String(formData.get("name") ?? "").trim();

  if (!name) {
    return { ok: false, error: "Project name is required" };
  }

  return { ok: true };
}
```

## Docker Compose: PostgreSQL and Redis

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

## Environment Variables

```text
DATABASE_URL=postgresql://app:app@localhost:5432/app
REDIS_URL=redis://localhost:6379/0
APP_ENV=development
```

## PostgreSQL Table Shape

```sql
create table projects (
  id uuid primary key,
  owner_id uuid not null,
  name text not null,
  created_at timestamptz not null default now()
);

create index projects_owner_id_idx on projects(owner_id);
```

## Redis Use Rule

Use Redis when one of these is true:

- Repeated reads create measurable database pressure.
- Rate limiting needs shared state.
- Background jobs need coordination.
- Session or token state must be shared across app instances.

Do not add Redis only because it is common in startup stacks.

