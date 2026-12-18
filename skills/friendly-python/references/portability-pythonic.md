---
urls:
  - https://frostming.com/posts/2025/friendly-python-port/
---

# Portability and Pythonic Choices

## Guidance

- Avoid importing foreign patterns (such as chained builders or multi-callback objects) that fight Python idioms.
- Prefer keyword arguments for configuration.
- Replace multi-callback APIs with `try`/`except`/`finally` or generators.
- Prefer context managers for effect-like resource lifecycles.

## Example

Builder-style APIs (common in Rust/Java) translate more naturally to keyword arguments in Python:

```rust
let mut builder = services::S3::default();
builder.bucket("test");
let op = Operator::new(builder)?.layer(LoggingLayer::default()).finish();
```

```python
op = Operator(service="s3", bucket="test")
op.layer(LoggingLayer())
```

Prefer `try`/`except`/`finally` over `onSuccess`/`onError`/`onComplete` callbacks, and context managers for cleanup lifecycles:

```python
try:
    data = await download_file(url)
    handle_success(data)
except DownloadError as err:
    handle_error(err)
finally:
    record_completion(url)
```

```python
from contextlib import contextmanager


@contextmanager
def my_effect():
    setup_effect()
    try:
        yield
    finally:
        cleanup_effect()
```
