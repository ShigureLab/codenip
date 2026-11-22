---
id: TST011
---

# Preserve mismatch details in a test assertion

Report an assertion that collapses a structured comparison to a boolean and leaves a failure with no way to locate the differing element or values. Inspect the failure produced by the actual test runner. Show what a mismatch currently prints and which assertion exposes the evidence. Preserve the comparison's contract, including shape, tolerance, ordering and missing-value semantics. Some runners already show a useful structural diff for an ordinary equality expression.

## Report

```python
def verify_codes(case, actual, expected):
    case.assertTrue(actual == expected)
```

For two different lists, the exception contains neither the position nor the codes.

## Suggested change

```python
def verify_codes(case, actual, expected):
    case.assertListEqual(actual, expected)
```

Here both inputs are ordinary lists of integers. On a mismatch the assertion supplies the differing values.

## Keep

```python
def verify_closed(is_closed):
    if not is_closed():
        raise AssertionError("latch remained open after close")
```

The observable contract is a single bit, and the diagnostic already identifies the failed action and state. [Paddle review of a disabled comparison with no useful failure output](https://github.com/PaddlePaddle/Paddle/pull/55385#issuecomment-1633423259)
