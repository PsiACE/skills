---
urls:
  - https://frostming.com/posts/2021/07-07/friendly-python-1/
---

# Extension Architecture

## Guidance

- Keep extension changes predictable and localized so new features do not break stable paths.
- Use a registry or mapping instead of growing `if`/`elif` chains.
- Expose extension points as explicit interfaces; keep the default path simple and extensions optional.
- If you use plugin loading, define when and how it loads.

## Example

A growing `if`/`elif` chain spreads change across the core path:

```python
import itertools
from sources import HNSource, V2Source, RedditSource


class NewsGrabber:
    def get_news(self, source: Optional[str] = None) -> Iterable[News]:
        if source is None:
            return itertools.chain(HNSource().iter_news(), V2Source().iter_news(), RedditSource().iter_news())
        if source == "HN":
            return HNSource().iter_news()
        if source == "V2":
            return V2Source().iter_news()
        if source == "Reddit":
            return RedditSource().iter_news()
        raise ValueError(f"Not supported source: {source}")
```

A registry centralizes extension points:

```python
# sources/base.py
source_map: dict[str, BaseSource] = {}


def register(source_cls):
    source_map[source_cls.name] = source_cls()
    return source_cls
```

```python
# sources/hn.py
from sources.base import BaseSource, register


@register
class HNSource(BaseSource):
    name = "HN"
```
