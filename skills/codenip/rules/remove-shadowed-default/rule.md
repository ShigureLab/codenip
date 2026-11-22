---
id: REF005
---

# Give a configuration default one owner

Report the default on an internal parameter when an upstream API already owns the same policy and every supported call supplies a value. Trace omission and an explicit override from that API to the consumer. Show that the internal signature can require the argument. Check direct callers, unpacked keyword arguments and framework invocation. Equal literals in two functions do not establish common ownership.

## Report

```python
def _page(rows, start, *, size=20):
    return rows[start : start + size]


def page_at(rows, start, *, page_size=20):
    return _page(rows, start, size=page_size)
```

## Suggested change

```python
def _page(rows, start, *, size):
    return rows[start : start + size]


def page_at(rows, start, *, page_size=20):
    return _page(rows, start, size=page_size)
```

`page_at` supplies both its default and any caller override explicitly. The inner default can never select the page size.

## Keep

```python
def _page(rows, start, *, size=20):
    return rows[start : start + size]


def page_at(rows, start, *, page_size=20):
    return _page(rows, start, size=page_size)


def preview(rows):
    return _page(rows, 0)
```

Here `preview` relies on omission. Removing the inner default would raise before slicing the rows.

Adapted from [SGLang-Omni's configuration ownership guidance](https://github.com/sgl-project/sglang-omni/blob/2ba53e5fbdb5975bab2e307f44740c61fcda0cfa/.claude/skills/code-review/coding-style.md#L269-L277).
