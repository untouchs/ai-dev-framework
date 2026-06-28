# Architecture

## Default Architecture

Start with a modular monolith.

A modular monolith keeps deployment simple while preserving clean boundaries between domains. It is the default choice for most startup products.

## Module Rules

Each module should own:

- Its domain logic.
- Its data access boundary.
- Its API surface.
- Its tests.

Modules should not reach into each other's internals. Shared utilities are allowed only when they are genuinely cross-cutting.

## Evolution Path

1. Single app with clear modules.
2. Add cache for repeated reads.
3. Add background jobs for slow work.
4. Add horizontal scaling when traffic requires it.
5. Extract services only when module boundaries and operational needs justify it.

## Architecture Smells

- Creating services before domain boundaries are clear.
- Adding queues for synchronous user flows without a latency reason.
- Adding cache without measuring repeated read pressure.
- Adding abstractions that only have one implementation.
- Duplicating business logic across frontend, backend, and jobs.

