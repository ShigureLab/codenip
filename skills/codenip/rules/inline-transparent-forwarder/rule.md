---
id: REF003
---

# Inline a private forwarding function

Report the forwarding definition when its only job is to call the same operation with the same arguments, its result and exceptions pass straight through, and every reference is an internal call that can use that operation directly. Show one rewritten caller. Check decorators, dispatch, and uses of the function as a value before recommending deletion. A short body or a single caller alone proves little.

## Report

```python
def _lookup(catalog, key):
    return catalog.lookup(key)


def cover(catalog):
    return _lookup(catalog, "cover")
```

## Suggested change

```python
def cover(catalog):
    return catalog.lookup("cover")
```

Both calls reach the same catalog instance with the same key and return its result.

## Keep

```python
from functools import cache


@cache
def _lookup(catalog, key):
    return catalog.lookup(key)


def cover(catalog):
    return _lookup(catalog, "cover")
```

Two requests for the same cover call the catalog once. Bypassing the wrapper would issue a second lookup.

Adapted from [Desloppify's Python abstraction checks](https://github.com/peteromallet/desloppify/blob/3a7735d531a96b6a226bfbdc9fd662b14195f857/desloppify/languages/python/review_data/dimensions.override.json#L3-L17) and [SGLang-Omni's helper guidance](https://github.com/sgl-project/sglang-omni/blob/2ba53e5fbdb5975bab2e307f44740c61fcda0cfa/.claude/skills/code-review/coding-style.md#L26-L40).
