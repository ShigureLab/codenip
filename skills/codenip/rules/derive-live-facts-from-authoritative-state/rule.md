---
id: REF010
---

# Derive a live fact from its authoritative state

Report a separately maintained field when its contract is to describe the current state of another value, that value already answers the same question, and a supported write must keep them synchronized. Name the authoritative value, the reader, and a write that can make them disagree or that has to update both. Show an equivalent read at the required consistency and cost. Preserve supported accessors and the meaning of persisted data.

Check what instant the reader describes. A historical count, snapshot, independently editable override, or externally recorded observation can differ by design. A cached aggregate can be necessary when recomputing it at the read site would violate a latency or atomicity requirement.

## Report

```python
class LabelIndex:
    def __init__(self):
        self._labels = set()
        self._size = 0

    def mark(self, label):
        self._labels.add(label)
        self._size += 1

    def distinct_count(self):
        return self._size
```

Marking the same label twice leaves one distinct label but returns a count of two. Guarding the increment against duplicates would leave two representations to maintain.

## Suggested change

```python
class LabelIndex:
    def __init__(self):
        self._labels = set()

    def mark(self, label):
        self._labels.add(label)

    def distinct_count(self):
        return len(self._labels)
```

The set already maintains its cardinality, and the reader keeps its public signature.

## Keep

```python
class LabelIndex:
    def __init__(self):
        self._labels = set()
        self._submissions = 0

    def mark(self, label):
        self._labels.add(label)
        self._submissions += 1

    def submission_count(self):
        return self._submissions
```

Two submissions of the same label are two events. The set only retains their latest membership. [Nyanpasu guidance on authoritative state](https://github.com/ShigureLab/nyanpasu/blob/61cb8d5140496b76930780eeb3deb997eca56835/AGENTS.md#L8)
