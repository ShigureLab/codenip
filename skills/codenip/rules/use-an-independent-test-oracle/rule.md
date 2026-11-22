---
id: TST003
---

# Derive expected results independently

Report an assertion whose expected value calls the implementation under test or reproduces the same mistaken calculation. Trace both sides and give an input for which the test accepts an incorrect result. For example, if the implementation and expectation both use floor division to pack seven units into cartons of six, both yield one while two cartons are required. Supply a hand-worked boundary, an independent reference implementation, or a property that distinguishes the wrong behavior. Similar arithmetic alone is insufficient.

## Report

```python
def cartons(units):
    return (units + 5) // 6


def shipment(units):
    return {"cartons": cartons(units)}


def test_partial_carton():
    assert shipment(7)["cartons"] == cartons(7)
```

Rounding down in the counting function changes both sides from two cartons to one.

## Suggested change

```python
def test_partial_carton():
    assert shipment(7)["cartons"] == 2
```

Six units fill one carton and the seventh needs another.

## Keep

```python
def test_carton_capacity():
    for units in range(1, 20):
        count = shipment(units)["cartons"]
        assert (count - 1) * 6 < units <= count * 6
```

The capacity and minimality bounds reject rounding down without calling the counting function to generate an expectation. [Upstream guidance on test expectations](https://github.com/sgl-project/sglang-omni/blob/777c17fb25fca032a6003b0c85b5a3deb30181eb/.claude/skills/code-review/coding-style.md#L316-L329)
