---
urls:
  - https://frostming.com/posts/2021/11-23/advanced-argparse/
---

# CLI Design with argparse

## Guidance

- Separate structured argument parsing from business logic so subcommands stay extensible and testable.
- Organize subcommands as classes or a registry; instantiate command objects during parsing to bind handlers and inject context.
- Provide defaults and help text for common paths.

## Example

```python
class Command:
    def add_arguments(self, parser):
        pass


class GreetCommand(Command):
    name = "greet"

    def add_arguments(self, parser):
        parser.add_argument("-n", "--name", default="John Doe", help="name of the person to greet")


for command in subcommands.values():
    cmd = command()
    subparser = subparsers.add_parser(cmd.name)
    subparser.set_defaults(handle=cmd.handle)
    cmd.add_arguments(subparser)
```
