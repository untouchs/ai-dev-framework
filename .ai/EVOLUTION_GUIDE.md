# Evolution Guide

HADF evolves systems in stages.

## Stage 0: Prototype

- Single app
- SQLite or PostgreSQL
- Minimal deployment
- Manual operations are acceptable

## Stage 1: MVP

- Modular monolith
- PostgreSQL
- Docker
- Basic CI
- Basic logs

## Stage 2: Early Growth

- Redis when read pressure or coordination requires it
- Background jobs for slow workflows
- Better monitoring
- Database indexes based on query patterns

## Stage 3: Scaling

- Horizontal app scaling
- Queue-based async processing
- CDN for static assets
- Read replicas only when needed
- Stronger incident response

## Stage 4: Large System

- Service extraction when module boundaries are stable
- Dedicated ownership by domain
- Advanced observability
- Reliability engineering practices

## Rule

Do not skip stages without a concrete reason.

