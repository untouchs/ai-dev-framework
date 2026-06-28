# Scaling Playbook

Use this playbook when growth signals require architecture or infrastructure evolution.

## Applies To

- Cache decisions.
- Queue decisions.
- Horizontal scaling.
- Service extraction.
- Performance and cost optimization.

## Required Inputs

- Current bottleneck or growth signal.
- User impact.
- Traffic, latency, cost, or reliability evidence.
- Current architecture.

## Workflow

1. Read `.ai/DECISION_RULES.md`, `.ai/EVOLUTION_GUIDE.md`, and `agents/optimizer.md`.
2. Confirm the bottleneck with evidence when possible.
3. Apply the simplest improvement first.
4. Avoid distributed systems until complexity gates are met.
5. Verify improvement.
6. Record tradeoffs when the decision affects architecture.

## Evolution Ladder

1. Improve code and queries.
2. Add database indexes based on access patterns.
3. Add cache for repeated read pressure.
4. Add background jobs for slow work.
5. Add horizontal scaling for app servers.
6. Extract services only when module boundaries and operations justify it.

## Use

- `prompts/optimization.md`
- `prompts/architecture.md`
- `templates/ADR.md`
- `checklists/performance.md`
- `checklists/architecture.md`

## Done Gate

- [ ] Evidence supports the scaling change.
- [ ] Simpler alternatives were considered.
- [ ] Operational cost is acceptable.
- [ ] Verification or measurement is documented.

