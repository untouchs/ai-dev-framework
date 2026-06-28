# Deployment Prompt

Use this prompt to prepare or change deployment.

## Input

```text
Deployment goal:
Target environment:
Runtime constraints:
Required services:
Rollback requirement:
```

## Required Reading

- `.ai/TECH_STACK.md`
- `.ai/EVOLUTION_GUIDE.md`
- `.ai/SECURITY.md`
- `agents/devops.md`
- Existing deployment files

## Instructions

1. Inspect current build and runtime setup.
2. Keep deployment simple for the project stage.
3. Document required environment variables.
4. Add reproducible build or run commands.
5. Include health, logging, and rollback considerations.
6. Verify the deployment path where possible.

## Expected Output

- Deployment changes.
- Environment variables.
- Verification commands.
- Rollback notes.

