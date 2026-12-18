---
urls:
  - https://go.dev/blog/context-and-structs
  - https://go.dev/blog/error-handling-and-go
---

# Orchestration

## Guidance

- Expose one obvious executor entry point for a complex flow—either a package-level function (`Run`/`Execute`) or a method matching package style—so the flow reads top-to-bottom as a story.
- Keep orchestration thin: coordinate order, branching, and error mapping, delegating work to unexported single-purpose capability helpers that can be tested independently.
- Add a short stage-intent comment per orchestration step to improve scanability.
- Centralize constructor-time wiring for dependencies, background loops, and shutdown callbacks in one path.
