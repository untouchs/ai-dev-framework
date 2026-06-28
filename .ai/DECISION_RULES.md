# Decision Rules

Decision rules convert product signals into technical choices.

## Decision Flow

Use this flow before making architecture, stack, infrastructure, or scaling decisions.

```text
Collect signals
  -> Classify project type
  -> Identify current growth stage
  -> Check constraints
  -> Apply complexity gates
  -> Choose simplest viable option
  -> Record decision when durable
```

## Required Signals

| Signal | Questions |
| --- | --- |
| Product type | Is this CRUD, realtime, marketplace, AI workflow, dashboard, API, or platform? |
| Stage | Prototype, MVP, early growth, scaling, or large system? |
| Users | How many active users or expected users? |
| Traffic | Is traffic low, bursty, read-heavy, write-heavy, or realtime? |
| Data | Is data relational, document-like, analytical, sensitive, or high-volume? |
| Team | Solo builder, small team, or dedicated engineering team? |
| Operations | Who will maintain deployments, incidents, and monitoring? |
| Compliance | Are there legal, privacy, audit, or retention requirements? |
| Reversibility | Can the decision be changed later without high cost? |

## Project Type

| Signal | Recommended direction |
| --- | --- |
| Small CRUD app | Modular monolith, PostgreSQL, simple deployment |
| SaaS MVP | Modular monolith, PostgreSQL, Docker |
| Internal dashboard | Simple backend, role-based access, audit-friendly data |
| Realtime feature | WebSocket or server-sent events; Redis only when coordination is needed |
| Background work | Add a queue when user requests should not wait |
| High read traffic | Add cache after measuring repeated read pressure |
| Complex domain | Add clearer module boundaries before adding services |
| AI workflow | Start with modular backend, job tracking, clear prompt and data boundaries |
| Marketplace | Modular monolith with strong account, listing, payment, and audit boundaries |
| Public content site | Next.js or similar, strong metadata, caching, and content workflow |

## Growth Stage Rules

| Stage | Default decision |
| --- | --- |
| Prototype | Single app, minimal infrastructure, manual operations allowed |
| MVP | Modular monolith, PostgreSQL, Docker, basic CI |
| Early growth | Add Redis or jobs only when the workflow requires them |
| Scaling | Add horizontal scaling, queues, CDN, and read optimization based on evidence |
| Large system | Extract services only after ownership, boundaries, and operations justify it |

## Recommendation Matrix

| Need | First choice | Add later when |
| --- | --- | --- |
| CRUD product | FastAPI or similar backend, PostgreSQL | Domain complexity requires clearer modules |
| Web app | React or Next.js | SEO or server rendering needs justify Next.js |
| Realtime updates | WebSocket or server-sent events | Redis pub/sub is needed across instances |
| Slow tasks | Synchronous implementation | User request latency becomes unacceptable |
| Repeated reads | Direct database reads | Measured read pressure justifies cache |
| Search | Database search | Product needs ranking, typo tolerance, or large indexes |
| File handling | Object storage abstraction | Volume, permissions, or CDN needs grow |
| Analytics | Application tables and simple reports | Analytical queries affect product workload |

## Complexity Gates

Add infrastructure only when one of these is true:

- There is a measured bottleneck.
- There is a clear reliability requirement.
- There is a team workflow requirement.
- There is a compliance requirement.
- There is a product feature that cannot be delivered simply.

## Scoring Heuristic

Score each option from 1 to 5.

| Criterion | Meaning |
| --- | --- |
| User value | How directly does this help the user goal? |
| Simplicity | How easy is it to build and understand? |
| Maintainability | How easy is it to change later? |
| Operational cost | How easy is it to deploy, monitor, and recover? |
| Scalability fit | How well does it match the realistic next stage? |
| Reversibility | How easy is it to undo or replace? |

Prefer the option with the best balance, not the highest scalability score.

## Over-Engineering Triggers

Reject or challenge a decision when it introduces:

- More than one deployable service for an unclear domain.
- A queue without slow or asynchronous work.
- A cache without repeated read pressure.
- Kubernetes without a team and operational reason.
- Event sourcing without audit, reconstruction, or temporal requirements.
- CQRS without demonstrated read/write model pressure.
- Microservices without stable boundaries and ownership.

## ADR Triggers

Create an ADR when a decision:

- Changes architecture direction.
- Adds infrastructure.
- Introduces a major dependency.
- Changes data ownership.
- Creates a hard-to-reverse path.
- Affects security, compliance, or operations.

## Default Answer

When uncertain, choose the simpler design and document the reason.

## Output Format

When asked to make a decision, return:

```text
Decision:
Recommended option:
Why:
Alternatives considered:
Complexity gates:
Risks:
Verification:
ADR needed:
```
