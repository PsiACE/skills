---
urls:
  - https://grpc.io/docs/languages/go/basics/
  - https://go.dev/blog/context
---

# gRPC Practices

## Guidance

- Keep gRPC service implementations as thin translators (`unmarshal -> delegate -> marshal`) free of business decisions and gRPC types in domain logic.
- Delegate all business decisions to injected `XXXManager` or domain `XXXHandler` dependencies via the service constructor; avoid globals and `init()`-time registration.
- Centralize domain-error to gRPC-status conversion at the handler boundary rather than scattering it across methods.
- Propagate the incoming RPC `context.Context` for cancellation and deadlines; do not create detached contexts.
- Separate server initialization from gRPC service implementations into distinct packages when handlers grow: the server package owns DI and lifecycle, and the service package owns wire translation.

## Package Layout

- `server.go`: Server constructor, listener setup, graceful shutdown.
- `service.go`: Handler methods implementing the generated interface.
- Keep proto-generated code in its own module or `proto/` subdirectory; do not mix generated and hand-written code.
