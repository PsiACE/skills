---
urls:
  - https://frostming.com/posts/2022/friendly-python-oop/
---

# OOP Design

## Guidance

- Keep construction paths explicit and unambiguous; avoid piling mutually exclusive flags into `__init__`.
- Use `@classmethod` or standalone factories for alternate construction.
- Prefer explicit fields; use descriptors when you need DRY field behavior with IDE hints.
- Avoid exposing metaclasses or internal registries to callers.

## Example

Multiple mode switches in `__init__` obscure construction:

```python
class Settings:
    def __init__(self, from_env=False, from_file=None, **kwargs):
        if from_env:
            self._load_from_env()
        elif from_file:
            self._load_from_file(from_file)
        else:
            for k, v in kwargs.items():
                setattr(self, k, v)
```

Descriptors make configuration fields explicit without hiding behavior:

```python
class ConfigItem:
    def __set_name__(self, owner, name):
        self.name = name
        self.env_name = "CONFIG_" + name.upper()

    def __get__(self, instance, owner):
        if instance is None:
            return self
        return instance._data[self.name] or os.getenv(self.env_name)


class Settings:
    db_url = ConfigItem()
    db_password = ConfigItem()
```
