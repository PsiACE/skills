---
urls:
  - https://github.com/octoenergy/public-conventions/blob/main/conventions/testing.md
---

# Testing Structure and Isolation

## Layout

Mirror source paths for unit and integration tests; name functional tests after the journey:

```text
src/billing/_quotes.py
tests/unit/billing/test_quotes.py
tests/integration/billing/test_price_repository.py
tests/functional/test_create_quote.py
```

## Guidance

- Match scope to risk: unit tests for one behavior with controlled direct collaborators, integration tests for adapter or wiring behavior, and a small set of functional tests for critical journeys.
- Arrange state, perform one visible action, and assert observable outcomes; add a separate test per failure contract rather than combining branches in one method.
- Group tests by callable or object when it aids navigation; name values by role or state instead of numbered names.
- Keep tests parallel-safe and deterministic: avoid global database counts, inject clocks into units, and freeze time around setup and invocation in broader tests when injection is impractical.

## Example

```python
from decimal import Decimal

from billing import QuoteRequest, calculate_quote


class TestCalculateQuote:
    def test_returns_total_for_known_product(self) -> None:
        request = QuoteRequest(product_code="standard", units=Decimal("3"))
        unit_prices = {"standard": Decimal("1.50")}

        total = calculate_quote(
            request=request,
            unit_prices=unit_prices,
        )

        assert total == Decimal("4.50")
```
