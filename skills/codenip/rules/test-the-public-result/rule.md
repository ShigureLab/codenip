---
id: TST005
---

# Assert the promised result across representation changes

Report an assertion on a private encoding when a concrete representation change would fail the test while preserving every supported consumer's result. Identify the observable contract and rewrite the assertion through that public operation. Check for serialization, interoperability, or callers that are promised the layout itself.

## Report

```python
class Roster:
    def __init__(self, names):
        self._slots = {name: True for name in names}

    def contains(self, name):
        return name in self._slots


def test_membership():
    assert Roster(["Ada"])._slots == {"Ada": True}
```

Storing the names in a set preserves membership and fails the snapshot.

## Suggested change

```python
def test_membership():
    roster = Roster(["Ada"])
    assert roster.contains("Ada")
    assert not roster.contains("Bea")
```

## Keep

```python
def export_roster(names):
    return {"version": 1, "members": list(names)}


def test_export_format():
    assert export_roster(["Ada"]) == {"version": 1, "members": ["Ada"]}
```

The version and field names are part of the interchange format read by customers. Renaming a field breaks those readers. [Upstream guidance on observable test contracts](https://github.com/sgl-project/sglang-omni/blob/777c17fb25fca032a6003b0c85b5a3deb30181eb/.claude/skills/code-review/coding-style.md#L343-L348)
