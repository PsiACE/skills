---
urls:
  - https://frostming.com/posts/2021/07-23/friendly-python-2/
---

# API and Entry-Point Design

## Guidance

- Hide internal wiring behind a small, clear entry point with sensible defaults so common usage fits in a few lines.
- Make resource lifecycles explicit with context managers.
- Allow limited multi-type convenience parameters (such as a `(user, password)` tuple or an `Auth` object) without overloading meaning.

## Example

Manual wiring forces callers to assemble internal objects:

```python
from awesome_sdk.client import AwesomeClient
from awesome_sdk.core.auth.basic import AwesomeBasicAuth
from awesome_sdk.core.connection.tcp import AwesomeTCPConnection

auth = AwesomeBasicAuth(username=os.getenv("USERNAME"), password=os.getenv("PASSWORD"))
connection = AwesomeTCPConnection(host="127.0.0.1", port=5762, timeout=10, retry_times=3, auth=auth)
client = AwesomeClient(connection=connection, type="test", scope="read")
print(client.get_resources())
connection.close()
```

A simpler entry point and context manager improve usability while still accepting advanced auth objects (`auth=SSHAuth(...)`):

```python
from awesome_sdk import AwesomeClient

client = AwesomeClient(type="test", scope="read", auth=(os.getenv("USERNAME"), os.getenv("PASSWORD")))

with client.connect():
    print(client.get_resources())
```
