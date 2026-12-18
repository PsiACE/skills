---
urls:
  - https://go.dev/blog/package-names
  - https://go.dev/doc/effective_go
---

# Module Boundary

## Guidance

- Keep each package to one domain responsibility you can explain in one sentence; split monolithic packages along domain seams, not file size.
- Expose one obvious primary entry point (exported type, interface, or function), keep non-entry helpers and assembly details unexported, and export additional symbols only as stable domain contracts.
- Prefer deep modules with narrow, behavior-focused interfaces; hide concrete infrastructure behind constructors and internal wiring.
- Place wide interfaces at the package entry surface (for example, `api.go`) and document every method's behavior and caller expectations.
- Extract reusable pure helpers into domain-named, stateless `xxxutil` packages (for example, `sliceutil`); avoid generic names like `common`.
- Use option functions for simple optional parameters and a dedicated `Builder` when parameters are complex or require cross-field validation.
- Inline single-consumer adapters; every indirection must earn its cost.

## Single Responsibility Examples

- **Initialization vs. serving**: Wire dependencies and background loops separately from request handling.
- **Protocol translation vs. domain logic**: Keep gRPC/HTTP handlers focused on wire translation and delegate decisions to injected domain services.
- **State lifecycle vs. business operations**: Separate resource-tracking managers (by ID) from operations on those resources.
- **Reusable utility vs. domain package**: Place shared pure helpers in `xxxutil`; keep domain-aware logic in its owning package.

## Deep vs Wide Interfaces

- **Deep interfaces** (core packages): few operations, domain semantics, stable over time.
- **Wide interfaces** (boundaries): many operations, adapter semantics, integration details.
