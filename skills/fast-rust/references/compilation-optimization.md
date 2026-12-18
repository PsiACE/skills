---
urls:
  - https://www.databend.com/blog/category-product/2023-04-20-optimizing-compilation-for-databend/
  - https://www.databend.com/blog/category-engineering/profile-guided-optimization/
---

# Compilation Optimization

Reduce edit-build-test latency and improve release performance with measured build changes.

## Measure First

- Run `cargo build --timings` and inspect the HTML Gantt chart before splitting crates or tuning `codegen-units`.

## Dependency Hygiene

- Remove unused dependencies (`cargo-udeps` is accurate but slow; `cargo-machete` is fast and heuristic).
- Sparse index is the crates.io default in modern Cargo; configure it explicitly only for older toolchains or forced `git` access.

## Build Configuration

- Keep toolchains current and prefer reliable CI caches (such as `sccache`); incremental builds often hurt clean CI due to extra I/O and dependency tracking.
- Use a fast linker (such as `mold`) for large dependency graphs:

```toml
[target.x86_64-unknown-linux-gnu]
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=/path/to/mold"]
```

- On macOS, set `split-debuginfo = "unpacked"` to skip `dsymutil`.
- For release builds, `codegen-units = 1` improves optimization; override slow crates individually:

```toml
[profile.release.package]
arrow2 = { codegen-units = 4 }
```

## Workspace Structure and Tests

- Split oversized crates to improve parallelism and reduce cross-dependencies.
- Group integration tests under `tests/it/` to avoid many small test binaries; consider disabling doc tests only if they dominate compile time and API visibility loss is acceptable.
- Prefer golden-file or logic-test frameworks for large query/result suites.

## Minimal PGO Workflow

1. Install LLVM tools: `rustup component add llvm-tools-preview` (ensure `llvm-profdata` is on `PATH`).
2. Clean old data (`rm -rf /tmp/pgo-data`) and build an instrumented **release** binary:

```bash
RUSTFLAGS="-Cprofile-generate=/tmp/pgo-data" cargo build --release --target=x86_64-unknown-linux-gnu
```

3. Run a representative workload to produce `.profraw` files, merge profiles, and rebuild in release mode:

```bash
llvm-profdata merge -o /tmp/pgo-data/merged.profdata /tmp/pgo-data
RUSTFLAGS="-Cprofile-use=/tmp/pgo-data/merged.profdata -Cllvm-args=-pgo-warn-missing-function" \
  cargo build --release --target=x86_64-unknown-linux-gnu
```
