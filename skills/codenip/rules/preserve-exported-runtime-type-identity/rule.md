---
id: PY005
---

# Preserve the runtime identity of a type exposed for typing

**Python only.** Report a second class defined in an importable runtime module as a typing representation of an existing public class when callers are promised the same type. Trace both imports to their definitions. Show an instance check, registry lookup, or construction that changes for the supported caller. Export the real type, or describe it in a stub that corresponds to its defining module.

## Report

```python
class NativeReceipt:
    pass


class Receipt:
    """Public spelling of the native receipt type."""


def is_receipt(value):
    return isinstance(value, Receipt)
```

Factory callers receive a `NativeReceipt`. That object fails the advertised check because the public spelling creates a new class.

## Suggested change

```python
Receipt = NativeReceipt
```

## Keep

```python
class ReceiptView:
    def __init__(self, native):
        self.native = native
```

An independently documented view wraps a native receipt. The two objects have distinct public roles and can legitimately have different identities. [Paddle review distinguishing a runtime class from its stub](https://github.com/PaddlePaddle/Paddle/pull/63604#pullrequestreview-2005275535)
