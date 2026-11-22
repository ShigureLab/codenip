---
id: API001
---

# Preserve caller-owned inputs in read operations

Report the write when a query promises to leave its input unchanged but the query or a helper writes through a caller-owned reference. Establish the contract from documentation, an interface, or a supported caller that still relies on the original value. Trace the alias to the write and give an input on which the caller can observe the difference. A query-like name alone is insufficient.

Compute the result without writing to the shared object. Preserve the returned data, order, and any promised identity. If a helper writes into nested elements, verify that copying the outer container actually isolates those writes. An in-place command or a function that owns its scratch storage can mutate it.

## Report

```python
def display_titles(entries):
    """Return titles by priority, leaving the input in arrival order."""
    entries.sort(key=lambda entry: entry[0])
    return [title for _, title in entries]
```

A caller can render the priority view and then export the same entries in arrival order. Sorting the shared list silently changes that export.

## Suggested change

```python
def display_titles(entries):
    """Return titles by priority, leaving the input in arrival order."""
    ordered = sorted(entries, key=lambda entry: entry[0])
    return [title for _, title in ordered]
```

The view keeps its original tie ordering and only reads the entries.

## Keep

```python
def prioritize_queue(entries):
    """Reorder this queue in place so its next consumer sees priority order."""
    entries.sort(key=lambda entry: entry[0])
```

A consumer holding another reference to the same queue must see the new order. Sorting a private copy would lose the promised effect. [Nyanpasu guidance on hidden mutation and side-effect boundaries](https://github.com/ShigureLab/nyanpasu/blob/61cb8d5140496b76930780eeb3deb997eca56835/AGENTS.md#L6)
