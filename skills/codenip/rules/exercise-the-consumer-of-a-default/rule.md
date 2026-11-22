---
id: TST007
---

# Exercise the consumer of a default

Report a test of default behavior that only reads the configured value back. Trace the consumer that should act on omission and name a change that bypasses the default while the assertion stays green. Exercise that consumer with the argument omitted. Keep a direct assertion when the exported value itself is a published compatibility contract.

## Report

```python
DEFAULT_INK = "black"


def print_label(text, ink=DEFAULT_INK):
    return text, ink


def test_default_label_ink():
    assert DEFAULT_INK == "black"
```

Changing the function's default to blue leaves the constant untouched.

## Suggested change

```python
def test_default_label_ink():
    assert print_label("FRAGILE") == ("FRAGILE", "black")
```

## Keep

```python
LABEL_MESSAGE_TYPE = 17


def test_message_type_matches_wire_assignment():
    assert LABEL_MESSAGE_TYPE == 17
```

The public protocol assigns tag 17 to this exported message type. Changing that number is itself the compatibility break. [Upstream guidance on constants and consumers](https://github.com/sgl-project/sglang-omni/blob/777c17fb25fca032a6003b0c85b5a3deb30181eb/.claude/skills/code-review/coding-style.md#L316-L327)
