---
name: friendly-python
description: Practical guidance for writing, refactoring, and reviewing Python (.py) code with clear APIs, idiomatic craftsmanship, and maintainable architecture. Use whenever authoring, refactoring, or reviewing Python modules, public APIs, argparse CLIs, error handling, decorators, tests, or layered services, or when removing redundant validation and AI-generated boilerplate.
metadata:
  credits: "Based on Friendly Python by Frost Ming (https://frostming.com) and Kraken Technologies public conventions (https://github.com/octoenergy/public-conventions); incorporates Python craftsmanship guidance merged from the retired piglet skill, adapted from One Python Craftsman by piglei (https://github.com/piglei/one-python-craftsman)."
---

# friendly-python

Prefer one obvious way and favor explicit intent over cleverness.

## Decision Order

1. Correctness and clear boundaries
2. Readability and maintainability
3. Extensibility and evolution cost
4. Performance and optimization

## Workflow

1. Read only the topic reference(s) below that match the task and apply their guidance and examples.
2. Before finalizing changes, review against [references/review-checklist.md](references/review-checklist.md).

## Topics

| Topic | When to read | Reference |
| --- | --- | --- |
| Error Handling | Narrowing `try` blocks, choosing specific exceptions, EAFP vs. LBYL, or batch error isolation | [references/error-handling.md](references/error-handling.md) |
| API Design | Shaping public entry points, sensible defaults, and resource context managers | [references/api-design.md](references/api-design.md) |
| Extension Architecture | Replacing growing `if`/`elif` chains with registries or plugin extension points | [references/extension-architecture.md](references/extension-architecture.md) |
| OOP Design | Designing explicit constructors, factories, or descriptors without `__init__` mode flags | [references/oop-design.md](references/oop-design.md) |
| Reuse & Composition | Wrapping libraries or composing behavior without unnecessary layers | [references/reuse-composition.md](references/reuse-composition.md) |
| Portability & Pythonic | Translating builder or callback patterns from other languages into Python idioms | [references/portability-pythonic.md](references/portability-pythonic.md) |
| Python Conventions | Checking signatures, stable returns, early returns, naming, magic literals, decorators, package APIs, or timeouts | [references/python-conventions.md](references/python-conventions.md) |
| Testing | Choosing unit/integration/functional scope, isolation, test naming, or clock control | [references/testing.md](references/testing.md) |
| Application Architecture | Separating interfaces, application orchestration, domain logic, infrastructure, and operational logging | [references/application-architecture.md](references/application-architecture.md) |
| Kill AI Slop | Removing primitive type-guard forests, leaked internal IDs, or placeholder failure handlers | [references/kill-ai-slop.md](references/kill-ai-slop.md) |
| CLI Argparse | Separating `argparse` command parsing from execution and subcommand registries | [references/cli-argparse.md](references/cli-argparse.md) |
| Review Checklist | Running a final quality pass over a Python diff or PR | [references/review-checklist.md](references/review-checklist.md) |
