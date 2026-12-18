---
name: modular-go
description: Practical guidance for Go (.go) package design with minimal public APIs, single-responsibility boundaries, stateless-first flow, one-way state transitions, and orchestration-to-capability separation. Use whenever creating, refactoring, or reviewing Go architecture, package boundaries, interfaces, gRPC or HTTP handlers, managers, builders, and execution flows.
---

# modular-go

Keep Go packages small, focused, and easy to evolve by choosing the right abstraction level (local helper, `xxxutil`, manager, or builder).

## Design Principles

1. **Minimal public surface**: every export is a promise; expose one obvious primary entry point and keep helpers local unless real cross-package reuse justifies a stateless `xxxutil`.
2. **One responsibility per package**: explainable in one sentence; split along responsibility seams, not file size, so every boundary earns its indirection cost.
3. **Depth over breadth**: prefer narrow interfaces hiding rich implementations over wide, shallow surfaces.
4. **Stateless by default**: treat mutable state as a liability; design shutdown paths alongside startup paths.
5. **Orchestration vs. capability**: compose thin executors from focused internal helpers with short stage-intent comments.
6. **Translation at the edges**: keep transport handlers thin, inject domain dependencies, and convert errors, types, and protocols at boundaries rather than in core logic.
7. **Smallest sufficient abstraction**: solve the real problem and resist premature generalization.

## Topics

Read the matching reference below when designing or refactoring, and check [references/review-checklist.md](references/review-checklist.md) before merge:

| Topic | When to read | Reference |
| --- | --- | --- |
| Module Boundary | Narrowing package exports, choosing deep vs. wide interfaces, or deciding `xxxutil` and builders | [references/module-boundary.md](references/module-boundary.md) |
| State Flow | Modeling stateless flows, one-way state transitions, `XXXManager` locking, or `context.Context` shutdown | [references/state-flow.md](references/state-flow.md) |
| Orchestration | Structuring a single `Run`/`Execute` entry point, constructor wiring, and capability helpers | [references/orchestration.md](references/orchestration.md) |
| gRPC Practices | Keeping gRPC handlers as thin translators, centralizing status mapping, and propagating RPC context | [references/grpc-practices.md](references/grpc-practices.md) |
| Review Checklist | Running a fast architecture sanity check before merge | [references/review-checklist.md](references/review-checklist.md) |
