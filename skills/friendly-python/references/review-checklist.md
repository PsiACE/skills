---
urls:
  - https://frostming.com/posts/2021/07-07/friendly-python-1/
  - https://frostming.com/posts/2021/07-23/friendly-python-2/
  - https://frostming.com/posts/2022/friendly-python-oop/
  - https://frostming.com/posts/2024/friendly-python-reuse/
  - https://frostming.com/posts/2025/friendly-python-port/
  - https://frostming.com/posts/2021/11-23/advanced-argparse/
---

# Review Checklist

- Does naming reflect domain intent and keep public vs `_`-private surfaces clear?
- Do functions keep stable return types, explicit signatures, and narrow `try` scopes?
- Does error handling catch specific exceptions and preserve context without silent `pass`?
- Are untrusted payloads validated once at the boundary without primitive type-guard boilerplate?
- Are there unnecessary cross-layer dependencies, leaked internal IDs, or over-abstractions?
- Is there a clearer data structure or composition choice?
- Do new features require edits in too many places (such as growing `if`/`elif` chains)?
- Is the entry point obvious, with bounded external I/O and localized, reversible changes?
