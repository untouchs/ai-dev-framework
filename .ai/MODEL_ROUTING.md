# Model Routing

HADF is model-agnostic. Routing is based on task type, not brand preference.

## Routing Principles

1. Use the strongest reasoning model available for architecture, security, and ambiguous planning.
2. Use fast models for repetitive transformations and low-risk documentation updates.
3. Use code-specialized models for implementation when available.
4. Use long-context models for repository-wide analysis.
5. Use multiple reviewers for high-risk changes when possible.

## Task Routing

| Task | Preferred capability |
| --- | --- |
| Architecture | Strong reasoning |
| Security review | Strong reasoning and security knowledge |
| Large refactor | Long context and code skill |
| UI implementation | Code skill and visual reasoning |
| Documentation | Writing quality and consistency |
| Test generation | Code skill and edge-case reasoning |
| Research | Web access and source evaluation |

## Rule

Never let model routing override the project rules. A powerful model still has to follow HADF.

