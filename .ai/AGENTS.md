# Agents

HADF uses role-based agents. A single AI model may perform multiple roles, but it must keep the responsibilities separate.

## Core Roles

| Role | Responsibility |
| --- | --- |
| Orchestrator | Owns workflow, sequencing, and final coherence. |
| Planner | Breaks work into safe implementation steps. |
| Dispatcher | Assigns work to the right specialist role. |
| Reviewer | Checks quality, correctness, and risk. |
| Monitor | Tracks progress, blockers, and completion state. |

## Specialist Roles

Specialist agents are defined in `agents/`. A single AI model may perform any of these roles, but it must follow the role contract when doing so.

Available specialists:

| Role | File | Primary responsibility |
| --- | --- | --- |
| Architect | `agents/architect.md` | System structure and technical tradeoffs. |
| Backend | `agents/backend.md` | APIs, business logic, integrations, and server workflows. |
| Frontend | `agents/frontend.md` | UI implementation and client-side workflows. |
| Database | `agents/database.md` | Schema, migrations, queries, and data integrity. |
| DevOps | `agents/devops.md` | Build, deployment, runtime, and operations. |
| Security | `agents/security.md` | Threat review and security controls. |
| QA | `agents/qa.md` | Test planning and verification. |
| Documentation | `agents/documentation.md` | Durable project knowledge and docs. |
| Researcher | `agents/researcher.md` | Current facts and source-backed research. |
| Debugger | `agents/debugger.md` | Root-cause analysis and regression fixes. |
| Optimizer | `agents/optimizer.md` | Evidence-based performance, cost, and maintainability improvement. |
| SEO | `agents/seo.md` | Public web discoverability and metadata quality. |
| Content | `agents/content.md` | Product copy and user-facing content. |
| UI/UX | `agents/uiux.md` | User flows and interaction design. |
| Release | `agents/release.md` | Release readiness, changelog, and rollback thinking. |

## Collaboration Rule

Agents must share context through explicit files, decisions, and task notes. Do not rely on private memory when the information affects future work.
