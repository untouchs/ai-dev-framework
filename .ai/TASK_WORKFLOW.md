# Task Workflow

Agents must follow this workflow for feature, bugfix, refactor, and infrastructure work.

## Standard Flow

1. Understand the request.
2. Read `.ai/PROJECT.md`.
3. Read relevant architecture and standards files.
4. Inspect existing code or documents.
5. Identify reusable modules.
6. Design the smallest responsible change.
7. Implement.
8. Test.
9. Review.
10. Summarize outcome and next steps.

## Playbooks

For multi-phase work, use the relevant file in `playbooks/` to connect prompts, agents, templates, and checklists.

## Example: Add Google Login

The agent must not start by creating new auth files.

Correct thinking flow:

```text
Understand problem
Read project
Read architecture
Find existing auth
Find existing OAuth
Reuse existing patterns
Design change
Implement
Test
Review
Commit when requested
```

## Stop Conditions

Stop and ask the user when requirements conflict, credentials are needed, legal or compliance choices are required, or the requested path would violate security rules.
