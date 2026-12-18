---
urls:
  - https://github.com/octoenergy/public-conventions/blob/main/conventions/python.md
  - https://github.com/piglei/one-python-craftsman/blob/master/zh_CN/1-using-variables-well.md
  - https://github.com/piglei/one-python-craftsman/blob/master/zh_CN/2-if-else-block-secrets.md
  - https://github.com/piglei/one-python-craftsman/blob/master/zh_CN/3-tips-on-numbers-and-strings.md
  - https://github.com/piglei/one-python-craftsman/blob/master/zh_CN/5-function-returning-tips.md
  - https://github.com/piglei/one-python-craftsman/blob/master/zh_CN/8-tips-on-decorators.md
---

# Explicit Python Conventions

## Layout

Use a package entry point only when all child modules are private:

```text
billing/
├── __init__.py   # Re-export the supported API.
├── _quotes.py    # Keep behavior and related errors together.
└── _transport.py # Bound external I/O and timeouts here.
```

If child modules are public, import them by explicit paths instead of building a second API in `__init__.py`.

## Guidance

- Declare expected parameters explicitly; reserve `*args`/`**kwargs` for forwarding or compatibility, and prefer keyword-only parameters when positional meaning is unclear.
- Keep return types stable; split functions instead of returning different shapes based on optional arguments (for example, `get_user_by_id` vs `get_active_users`).
- Return an explicit result only for normal domain outcomes; represent failures with specific exceptions instead of error tuples or silent skips.
- Flatten nested conditionals with early returns or raises, and extract complex predicates into named helpers.
- Use singular nouns for classes and enums; name values by domain role, replace repeated magic literals with named constants or enums, keep names bound to one type, and pass explicit mappings instead of `locals()` or `globals()`.
- Prefix private modules, models, classes, methods, and attributes with `_`; give each public export one canonical import path with explicit re-exports (no wildcard imports). Use a trailing `_` only for a genuine name collision.
- Use type annotations for types, docstrings for public contracts, and comments for non-obvious reasons.
- Store simple values as attributes; reserve `@property` for computed values and descriptors for reusable field behavior.
- Preserve wrapped function metadata with `functools.wraps` in decorators.
- Set explicit timeouts for external calls, and prefer immutable records when callers do not need mutation.

## Example

```python
from collections.abc import Mapping
from dataclasses import dataclass
from decimal import Decimal


@dataclass(frozen=True)
class QuoteRequest:
    product_code: str
    units: Decimal


class QuoteUnavailable(Exception):
    """Raised when a quote cannot be calculated."""


def calculate_quote(
    *,
    request: QuoteRequest,
    unit_prices: Mapping[str, Decimal],
) -> Decimal:
    try:
        unit_price = unit_prices[request.product_code]
    except KeyError as exc:
        raise QuoteUnavailable(request.product_code) from exc

    return request.units * unit_price
```
