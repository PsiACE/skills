---
name: modular-go
description: Practical guidance for Go package design with minimal public APIs, single-responsibility boundaries, stateless-first flow, one-way state transitions, and orchestration-to-capability separation. Use when creating, refactoring, or reviewing Go architecture, package boundaries, interfaces, handlers, managers, builders, and execution flows.
---

# modular-go

Concise guidance for designing, refactoring, and reviewing Go packages—deciding boundaries, abstraction levels (local helper, `xxxutil`, manager, or builder), state lifecycles, and execution flows.

## Design Principles

1. **Minimal public surface**: every export is a promise; expose one obvious primary entry point and keep helpers local unless real cross-package reuse justifies a stateless `xxxutil`.
2. **One responsibility per package**: explainable in one sentence; split along responsibility seams, not file size, so every boundary earns its indirection cost.
3. **Depth over breadth**: prefer narrow interfaces hiding rich implementations over wide, shallow surfaces.
4. **Stateless by default**: treat mutable state as a liability; design shutdown paths alongside startup paths.
5. **Orchestration vs. capability**: compose thin executors from focused internal helpers with short stage-intent comments.
6. **Translation at the edges**: keep transport handlers thin, inject domain dependencies, and convert errors, types, and protocols at boundaries rather than in core logic.
7. **Smallest sufficient abstraction**: solve the real problem and resist premature generalization.

## Topics

| Topic | Guidance | Reference |
| --- | --- | --- |
| Module Boundary | Expose minimal API and separate deep vs wide interfaces | [references/module-boundary.md](references/module-boundary.md) |
| State Flow | Use stateless functions and one-shot state objects | [references/state-flow.md](references/state-flow.md) |
| Orchestration | Use a single public executor and internal helpers | [references/orchestration.md](references/orchestration.md) |
| gRPC Practices | Keep handlers as thin translators; isolate transport from domain | [references/grpc-practices.md](references/grpc-practices.md) |
| Review Checklist | Run a fast architecture sanity check before merge | [references/review-checklist.md](references/review-checklist.md) |

Read the matching reference topic when designing or refactoring, and check [references/review-checklist.md](references/review-checklist.md) before merge.
