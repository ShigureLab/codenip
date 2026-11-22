---
id: DOC002
---

# Remove a comment that merely repeats the operation

Report a prose comment when every claim it makes can be read directly from the adjacent operation and deleting it loses no constraint, rationale, or externally consumed directive. Quote the redundant claim and point to the expression that already states it. Keep licensing, tool directives, units, non-obvious ordering requirements, and compatibility notes that supply information absent from the code.

## Report

```python
def prepare(records):
    # Reverse the records.
    records.reverse()
    return records
```

## Suggested change

```python
def prepare(records):
    records.reverse()
    return records
```

## Keep

```python
def prepare(records):
    # The v1 importer consumes the newest entry first.
    records.reverse()
    return records
```

The operation shows the reversal. Only the comment tells the maintainer which reader relies on it. [Upstream guidance on comments and constraints](https://github.com/sgl-project/sglang-omni/blob/777c17fb25fca032a6003b0c85b5a3deb30181eb/.claude/skills/code-review/coding-style.md#L44-L65)
