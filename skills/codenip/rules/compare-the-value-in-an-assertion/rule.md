---
id: PY007
---

# Compare a required value in the assertion condition

**Python only.** Report an assertion intended to check an expected value when the expected value appears only in the assertion message or a nonempty tuple used as the condition. Trace the caller's required comparison and give a wrong but truthy actual value that still passes. Keep a truthiness assertion when presence is the entire contract and the message supplies failure context.

## Report

```python
def verify_unit(actual):
    assert actual, "seconds"
```

The validator promises seconds. The string `"minutes"` passes because the second operand only supplies an error message.

## Suggested change

```python
def verify_unit(actual):
    assert actual == "seconds", f"unexpected unit {actual!r}"
```

## Keep

```python
def verify_unit_present(actual):
    assert actual, "missing measurement unit"
```

Any nonempty unit satisfies this check. [Paddle review distinguishing the assertion condition from the message](https://github.com/PaddlePaddle/Paddle/pull/46714#discussion_r986453022)
