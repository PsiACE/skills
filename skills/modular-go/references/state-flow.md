---
urls:
  - https://go.dev/blog/context
  - https://go.dev/doc/effective_go#concurrency
---

# State Flow

## Guidance

- Prefer stateless functions for transformation, validation, and composition.
- Pass dependencies and data explicitly; avoid global mutable state.
- When state is unavoidable, model explicit one-way transitions (`init -> advance -> finalize`) and prevent backward transitions.
- Use `XXXManager` only for lifecycle-managed collections, exposing operations by stable ID rather than direct member references.
- Guard manager-owned mutable registries with explicit synchronization and narrow lock scope.
- Pair every shared resource acquisition with a deterministic release path.
- Drive shutdown through `context.Context`; expose `Close()` only when external contracts require it.
