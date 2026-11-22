---
id: PY001
---

# Isolate mutable defaults across calls

**Python only.** Report a default object when the function or a recipient mutates it, two supported calls can omit the argument, and the second call observes state owned by the first. Show that pair of calls. Allocate a new object on omission and preserve the identity of an explicitly supplied object. Check whether explicit `None` already has a distinct meaning before choosing a sentinel.

## Report

```python
def label_sample(name, labels=[]):
    labels.append(name)
    return labels
```

Labeling two independent samples with omitted lists puts both names in the second result. The first result changes too.

## Suggested change

```python
def label_sample(name, labels=None):
    if labels is None:
        labels = []
    labels.append(name)
    return labels
```

Here the supported inputs are omission or a list. A caller's empty list still receives the label.

## Keep

```python
def label_sample(name, labels=()):
    return [*labels, name]
```

Each call constructs a fresh list and leaves its inputs untouched. [Upstream guidance on mutable defaults](https://github.com/sgl-project/sglang-omni/blob/777c17fb25fca032a6003b0c85b5a3deb30181eb/.claude/skills/code-review/coding-style.md#L130-L132)
