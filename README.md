# Hermes AI Development Framework

Hermes AI Development Framework (HADF) is a Markdown-based operating system for AI-assisted software development.

It is designed to help agents plan, implement, review, and evolve software projects with consistent rules instead of ad hoc prompting.

## Purpose

HADF is not a prompt collection. It is a thinking framework.

Its job is to make any capable AI coding agent follow a disciplined workflow:

1. Understand the request.
2. Read the project context.
3. Inspect the existing architecture.
4. Reuse existing modules before creating new ones.
5. Design the smallest useful change.
6. Implement with project standards.
7. Test the behavior.
8. Review the work.
9. Record decisions when needed.

## Core Principle

Simple enough for startup, scalable enough for growth.

HADF starts with practical defaults for early-stage products and adds complexity only when measurable signals justify it.

## Repository Structure

```text
ai-dev-framework/
  .ai/             Core framework rules and project memory
  agents/          Specialist role contracts
  orchestrator/    Multi-agent coordination roles
  prompts/         Reusable task prompts
  templates/       Durable project artifact templates
  checklists/      Quality gates for common workflows
  playbooks/       Compact workflow operating procedures
  examples/        Compact implementation examples
  docs/            Human-facing documentation
  README.md
```

## Navigation

- Start with `.ai/CONSTITUTION.md`, `.ai/PROJECT.md`, and `.ai/TASK_WORKFLOW.md`.
- Use `agents/` to choose the right specialist role.
- Use `prompts/` to start a task.
- Use `templates/` to capture durable artifacts.
- Use `checklists/` as quality gates.
- Use `playbooks/` for multi-phase workflows.
- Use `examples/` for compact implementation references.
- Use `docs/decision-engine.md` to understand rule-based technical decisions.
- Use `docs/sprints.md` for sprint history and consolidation notes.

## Sprint Status

This repository is being built sprint by sprint.

- Sprint 1: Foundation
- Sprint 2: Specialist agents
- Sprint 3: Prompt library
- Sprint 4: Templates
- Sprint 5: Checklists
- Sprint 6: Playbooks
- Sprint 7: Examples
- Sprint 8: AI decision engine
- Sprint 9: Growth guide
- Sprint 10: Documentation

## Tool Compatibility

HADF is intentionally tool-agnostic. It can be used by Hermes, Codex, Claude Code, Cursor, Windsurf, RooCode, OpenHands, Goose, Cline, and other agents that can read Markdown instructions.
