# Kill AI Slop

Remove boilerplate that imitates safety while hiding contracts.

## Validation

- Do not build forests of primitive type guards (`_string`, `_optional_string`, `_integer`) for untrusted serialized data; validate once at the boundary with a Pydantic model and pass trusted values inward.
- Keep handwritten checks for behavioral domain invariants that a schema cannot express, not for recreating a runtime type system.

Avoid recreating a schema with primitive guards:

```python
value = _optional_string(payload["value"], "value")
sequence = _integer(payload["sequence"], "sequence")
```

When coercion would hide invalid persisted data, prefer one strict model at the serialization boundary:

```python
from pydantic import BaseModel, ConfigDict


class StoredMemory(BaseModel):
    model_config = ConfigDict(strict=True)

    value: str | None
    sequence: int


memory = StoredMemory.model_validate(payload)
```

## Contracts

- In public in-process APIs, accept the domain object callers already hold instead of forcing them to extract an internal ID. Keep raw identifiers at serialization, storage, or process boundaries, or when identity is the explicit contract.

Avoid making callers extract an implementation detail:

```python
invoice = issue_invoice(account_id=account.id, amount=amount)
```

Prefer passing the object already held by the caller:

```python
invoice = issue_invoice(account=account, amount=amount)
```

## Failure Paths

- Do not emit placeholder `except Exception: pass` or broad catches that hide failures or discard context (see [error-handling.md](error-handling.md)).
