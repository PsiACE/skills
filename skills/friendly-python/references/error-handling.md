---
urls:
  - https://frostming.com/posts/2023/error-handling/
  - https://blog.yanli.one/ideas-about-exception-catch
  - https://blog.miguelgrinberg.com/post/the-ultimate-guide-to-error-handling-in-python
  - https://github.com/piglei/one-python-craftsman/blob/master/zh_CN/6-three-rituals-of-exceptions-handling.md
  - https://github.com/piglei/one-python-craftsman/blob/master/zh_CN/15-thinking-in-edge-cases.md
---

# Error Handling

## Guidance

- Make failure paths explicit; catch exceptions only where you can recover or translate them at a boundary.
- Keep `try` blocks narrow around the failing call so unrelated typos or logic bugs are not swallowed.
- Raise and catch specific exceptions; never catch `BaseException`.
- Catch `Exception` only at a boundary that preserves operational visibility (log and re-raise, translate with `raise ... from exc`, or return a last-resort response).
- Prefer EAFP over LBYL when it simplifies the main path without widening failure scope.
- Isolate per-item failures in batch loops; fail fast in sequential pipelines.

## Examples

Narrow `try` scope with specific exceptions and explicit context chaining:

```python
class FetchError(Exception):
    """Raised when a remote page cannot be retrieved."""


def fetch_title(url: str) -> str:
    try:
        response = http_get(url, timeout=5.0)
    except TimeoutError as exc:
        raise FetchError(f"timed out fetching {url}") from exc

    return parse_title(response.text)
```

Isolate per-item failures in batch processing while letting unexpected bugs surface:

```python
for url in urls:
    try:
        titles.append(fetch_title(url))
    except FetchError as exc:
        logger.warning("skipping %s: %s", url, exc)
```
