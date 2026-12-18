---
urls:
  - https://frostming.com/posts/2024/friendly-python-reuse/
---

# Reuse and Composition

## Guidance

- Balance reuse with readability; avoid unnecessary wrapper layers.
- Prefer thin wrappers and composition, using existing library extension points before inventing new ones.
- Preserve error context and avoid double serialization.

## Example

Hook into `requests.auth.AuthBase` instead of wrapping the entire HTTP client:

```python
from requests.auth import AuthBase


class VolcAuth(AuthBase):
    def __init__(self, service_info, credentials):
        self.service_info = service_info
        self.credentials = credentials

    def __call__(self, r):
        new_sign(r, self.service_info, self.credentials)
        return r


res = requests.post(url, json=body, auth=VolcAuth(service_info, credentials))
```
