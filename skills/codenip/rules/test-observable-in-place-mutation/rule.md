---
id: TST011
---

# Check the original object when testing in-place mutation

Report a test claiming in-place behavior when all observations use the returned value and an implementation that allocates a new object would pass. Read the contract to determine whether the caller is promised mutated contents, shared storage, or object identity. Observe the original input or an existing alias after the call. Assert identity only if the API promises it.

## Report

```python
def test_normalize_in_place(normalize):
    samples = [4, 8]
    assert normalize(samples) == [1, 2]
```

A function returning a fresh list and leaving the original untouched passes.

## Suggested change

```python
def test_normalize_in_place(normalize):
    samples = [4, 8]
    result = normalize(samples)
    assert samples == [1, 2]
    assert result == [1, 2]
```

## Keep

```python
def test_normalized_copy(normalize_copy):
    samples = [4, 8]
    assert normalize_copy(samples) == [1, 2]
    assert samples == [4, 8]
```

A separate copy operation promises the original input stays untouched. [Paddle review of an in-place test observing only returned outputs](https://github.com/PaddlePaddle/Paddle/pull/77294#discussion_r2685620399)
