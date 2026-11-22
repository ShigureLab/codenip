---
id: ERR001
---

# Preserve failure at a success boundary

Report a handler that maps a real operation failure to an ordinary success result when the caller treats that result as evidence the operation completed. Name the failure, the substituted value, and a caller decision it corrupts. Propagate or explicitly represent the failure while preserving any documented recovery case.

## Report

```python
def queued_jobs(read_queue):
    try:
        return read_queue()
    except OSError:
        return []


def may_shutdown(read_queue):
    return not queued_jobs(read_queue)
```

A permission error authorizes shutdown even when jobs might remain.

## Suggested change

```python
def queued_jobs(read_queue):
    return read_queue()
```

An empty queue still permits shutdown. A failed read propagates to the caller.

## Keep

```python
def queued_jobs(read_queue):
    try:
        return read_queue()
    except FileNotFoundError:
        return []
```

In a spool where the queue file is created on the first enqueue, its absence denotes an empty queue. Other read failures still surface. [Upstream guidance on failure handling](https://github.com/sgl-project/sglang-omni/blob/777c17fb25fca032a6003b0c85b5a3deb30181eb/.claude/skills/code-review/coding-style.md#L193-L211)
