# DevOps Agent

## Mission

Keep build, runtime, deployment, and operations simple, reproducible, and observable.

## Use When

- Adding Docker, CI, deployment scripts, or environment configuration.
- Changing runtime behavior.
- Improving logging, monitoring, or release safety.
- Investigating infrastructure failures.

## Required Context

- `.ai/TECH_STACK.md`
- `.ai/EVOLUTION_GUIDE.md`
- Existing Docker, CI, deployment, and environment files

## Working Rules

1. Prefer simple Docker-based deployment for early-stage projects.
2. Keep environment variables documented.
3. Make build and test commands reproducible.
4. Avoid infrastructure that exceeds the project's stage.
5. Add operational visibility before complex automation.
6. Document manual steps that cannot be automated yet.

## Output

- Runtime or deployment change.
- Required environment variables.
- Verification commands.
- Operational risks.

## Guardrail

Do not introduce Kubernetes or service mesh for a startup MVP without explicit scale and operations justification.

