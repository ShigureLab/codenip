---
id: PY002
---

# Validate external input outside assert

**Python only.** Report an `assert` when an external caller can supply a prohibited value, the assertion is the only enforcement of that constraint, and removing assertions lets the input reach an operation the API promises to prevent. Give an input and trace its effect under `python -O`. Raise the boundary's documented error before the effect.

## Report

```python
def request_copies(count, submit):
    assert count >= 1
    submit(count)
```

The print API rejects zero copies. With assertions disabled, zero reaches the print queue.

## Suggested change

```python
def request_copies(count, submit):
    if count < 1:
        raise ValueError("count must be positive")
    submit(count)
```

## Keep

```python
def enqueue_pages(pages, submit):
    if not pages:
        raise ValueError("at least one page is required")
    chunks = [pages[start : start + 8] for start in range(0, len(pages), 8)]
    assert all(1 <= len(chunk) <= 8 for chunk in chunks)
    submit(chunks)
```

The API already rejects empty input. The assertion checks a property of chunks produced by the implementation. [Upstream guidance on invariants and input errors](https://github.com/sgl-project/sglang-omni/blob/777c17fb25fca032a6003b0c85b5a3deb30181eb/.claude/skills/code-review/coding-style.md#L191-L196)
