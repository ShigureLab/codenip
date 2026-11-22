---
id: REF006
---

# Remove a discarded internal parameter

Report a parameter when its value never influences the callee and all supported callers can adopt the shorter signature. Cite the parameter and a caller that can omit the argument. Inspect callbacks, overrides, decorators and keyword callers for an arity or name contract. Also check evaluation at the call site. Dropping an argument such as `stream.read()` can consume fewer bytes or suppress an exception. Only propose an edit that preserves those effects.

## Report

```python
def _label(name, column):
    return name.upper()


def heading(name, column):
    return column, _label(name, column)
```

## Suggested change

```python
def _label(name):
    return name.upper()


def heading(name, column):
    return column, _label(name)
```

The heading still includes the column. The local value passed to the label was never read there.

## Keep

```python
def _label(name, column):
    return name.upper()


def format_cells(cells, formatter):
    return [formatter(name, column) for name, column in cells]


def headings(cells):
    return format_cells(cells, _label)
```

The formatter contract supplies two arguments for every cell. Deleting the second parameter would make every nonempty call to `headings` fail.

Adapted from [SGLang-Omni's discarded parameter guidance](https://github.com/sgl-project/sglang-omni/blob/2ba53e5fbdb5975bab2e307f44740c61fcda0cfa/.claude/skills/code-review/coding-style.md#L162-L166).
