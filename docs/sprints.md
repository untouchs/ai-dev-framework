# Sprint Notes

This document consolidates HADF sprint notes.

## Sprint 1: Foundation

Sprint 1 created the brain of HADF.

Included:

- AI constitution
- Project mission
- Roadmap
- Technology stack rules
- Architecture rules
- Coding standard
- Security baseline
- Review rules
- Definition of done
- Task workflow
- Model routing
- Thinking process
- Decision rules
- Evolution guide
- Context and memory rules
- Orchestrator roles

Outcome: an AI agent can understand how to approach work before specialist agents, prompts, templates, and examples are added.

## Sprint 2: Specialist Agents

Sprint 2 added specialist agent contracts.

Included:

- Architect
- Backend
- Frontend
- Database
- DevOps
- Security
- QA
- Documentation
- Researcher
- Debugger
- Optimizer
- SEO
- Content
- UI/UX
- Release

Outcome: the orchestrator can route work to clear specialist roles while keeping HADF tool-agnostic.

## Sprint 3: Prompt Library

Sprint 3 added reusable prompts for common AI development tasks.

Included:

- Feature, bugfix, refactor, optimization
- Deployment, migration, testing, documentation
- Review, research, architecture, security
- Database, API, frontend, backend, UI/UX
- Release, incident, debugging, planning, model routing, decision

Outcome: users and agents can start common workflows with structured prompts that activate the right HADF rules.

## Sprint 4: Templates

Sprint 4 added reusable project artifact templates.

Included:

- API specification
- Architecture decision record
- Bug report
- Database change
- Feature specification
- Incident report
- Product requirements document
- Release plan
- Request for comments
- Sprint plan
- User story

Outcome: agents and humans can capture decisions, requirements, release plans, bugs, incidents, and implementation contracts in a consistent format.

## Sprint 5: Checklists

Sprint 5 added operational checklists for delivery quality.

Included:

- API
- Architecture
- Database
- Deployment
- Documentation
- Feature
- Frontend
- Performance
- Release
- Review
- Security
- Testing

Outcome: HADF has practical quality gates for feature work, reviews, releases, architecture decisions, security-sensitive changes, and implementation verification.

## Sprint 6: Playbooks

Sprint 6 added compact workflow playbooks.

Included:

- Delivery: feature, bugfix, refactor, and review.
- Operations: deployment, release, rollback, and production readiness.
- Data: schema changes, migrations, backfills, and data integrity.
- Scaling: cache, queue, horizontal scaling, and service extraction decisions.
- Incident: incident response, root cause, and follow-up.

Outcome: HADF has execution paths that connect prompts, agents, templates, and checklists into practical workflows.

File strategy: playbooks are intentionally consolidated to preserve maturity without adding many shallow files.

## Sprint 6.5: Consolidation Review

Sprint 6.5 reduces documentation sprawl before examples are added.

Actions:

- Consolidated per-sprint documentation into this file.
- Preserved sprint outcomes while removing shallow status-only files.
- Kept prompts, templates, checklists, and playbooks separate because they are active workflow artifacts.

Rule: add new files only when they create a distinct reusable artifact. Prefer consolidation for status notes, summaries, and overlapping guidance.

## Sprint 7: Examples

Sprint 7 adds compact implementation examples.

Included:

- Startup blueprint for a typical SaaS, CRM, internal dashboard, marketplace backend, or API-first product.
- Snippets for FastAPI, React, Next.js, Docker Compose, PostgreSQL, and Redis.

Outcome: HADF now has implementation references without creating full starter projects that would require separate maintenance.

File strategy: examples are consolidated into a small number of reference files. Full example projects should be added only when they become maintained release artifacts.

## Sprint 8: AI Decision Engine

Sprint 8 expands HADF's rule-based decision engine.

Included:

- Decision flow.
- Required signal model.
- Growth stage rules.
- Recommendation matrix.
- Scoring heuristic.
- Over-engineering triggers.
- ADR triggers.
- Decision output format.
- Compact decision engine documentation.

Outcome: agents can make architecture and stack decisions from explicit rules instead of model preference or trend-based guessing.
