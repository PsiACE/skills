---
name: fast-rust
description: Practical guidance for writing, refactoring, and reviewing fast, reliable, and maintainable Rust (.rs) code. Use whenever designing Rust error boundaries, optimizing Cargo compile times or PGO release builds, replacing monolithic enum dispatch with traits and GATs, or authoring and reviewing Rust crates, public APIs, and CLIs.
---

# fast-rust

Balance correctness, clear boundaries, evolvability, and measured performance.

## Decision Order

1. Correctness and clear boundaries
2. Readability and maintainability
3. Extensibility and evolution cost
4. Performance and optimization

## Topics

Read the matching reference below when working on that topic:

| Topic | When to read | Reference |
| --- | --- | --- |
| Error Design | Designing error types, caller-actionable kinds, and boundary mapping before adding `?` | [references/error-design.md](references/error-design.md) |
| Compilation Optimization | Profiling build times (`--timings`), tuning linkers/CI caches, splitting crates, or running PGO | [references/compilation-optimization.md](references/compilation-optimization.md) |
| Type Exercise | Replacing monolithic enum dispatch with associated types, GAT views, and macro-generated mappings | [references/type-exercise.md](references/type-exercise.md) |
