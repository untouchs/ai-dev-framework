# Decision Engine

HADF's decision engine turns project signals into technical recommendations.

It is not a prediction system. It is a rule-based reasoning workflow that keeps agents from choosing technology by habit or hype.

## Inputs

An agent should gather these inputs before making a durable technical decision:

- Product type
- Current growth stage
- User and traffic expectations
- Data shape and sensitivity
- Team size and operational capacity
- Compliance or audit needs
- Reversibility
- Existing architecture

## Core Rule

Choose the simplest option that satisfies current requirements and does not block the next realistic growth stage.

## Example: SaaS MVP

```text
Signal: SaaS MVP
Stage: MVP
Users: Unknown or early
Traffic: Low
Team: Small

Decision:
Modular monolith + PostgreSQL + Docker

Reject:
Kubernetes, Kafka, microservices, CQRS, service mesh
```

## Example: Realtime Collaboration

```text
Signal: Realtime user updates
Stage: MVP or early growth
Need: Push updates to connected clients

Decision:
WebSocket or server-sent events

Add Redis only when:
Multiple app instances must coordinate messages.
```

## Example: Slow AI Job

```text
Signal: User request waits on long AI processing
Stage: MVP or early growth
Need: Return quickly and track progress

Decision:
Background job with status tracking

Add queue when:
In-process jobs become unreliable or need worker separation.
```

## Escalation

Escalate to the user when:

- A business constraint is missing.
- Compliance requirements are unclear.
- The user asks for complexity that conflicts with HADF rules.
- The decision is expensive to reverse.

## Related Files

- `.ai/DECISION_RULES.md`
- `.ai/EVOLUTION_GUIDE.md`
- `.ai/TECH_STACK.md`
- `prompts/decision.md`
- `templates/ADR.md`
- `playbooks/scaling.md`

