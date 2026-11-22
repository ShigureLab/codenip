---
id: TST008
---

# Remove a test case already covered under the same conditions

Report the redundant case when another case invokes the same entry point with equivalent inputs, initial state and execution mode, and makes every assertion the candidate makes. Identify the surviving case and check fixtures, parameters, marks, and expected effects. Shared line coverage or equal outputs on different inputs are insufficient. Keep both cases when a specific regression could make only one fail.

## Report

```python
def seats_free(capacity, reserved):
    return capacity - reserved


def test_one_free_seat():
    assert seats_free(4, 3) == 1


def test_remaining_place():
    capacity, reserved = 4, 3
    assert seats_free(capacity, reserved) == 1
```

Both calls pass the same two integers positionally, with no fixture or other observation to distinguish them.

## Suggested change

```python
def test_one_free_seat():
    assert seats_free(4, 3) == 1
```

## Keep

```python
def test_one_free_seat():
    assert seats_free(4, 3) == 1


def test_empty_single_seat_room():
    assert seats_free(1, 0) == 1
```

Both expect one free seat. A broken zero-reservation fast path returning zero fails only the second test. [Upstream guidance on redundant cases](https://github.com/sgl-project/sglang-omni/blob/777c17fb25fca032a6003b0c85b5a3deb30181eb/.claude/skills/code-review/coding-style.md#L334-L338)
