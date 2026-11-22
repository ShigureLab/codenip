---
id: TST013
---

# Limit a test skip to the unsupported combination

Report a skip condition when a known failure applies to a particular combination of modes but the condition suppresses at least one supported variant that runs in CI. Name both variants and the actual collected case lost. Narrow the predicate to the demonstrated failure, preserving skips for missing prerequisites. A variant that cannot be built or scheduled needs separate evidence before proposing to enable it.

## Report

Both engines run in both modes; only the legacy engine lacks streaming support for this operation.

```python
def skip_variant(engine, mode):
    return mode == "stream"
```

The current engine's streaming case is lost as well.

## Suggested change

```python
def skip_variant(engine, mode):
    return (engine, mode) == ("legacy", "stream")
```

## Keep

```python
def skip_when_unavailable(engine, mode, capabilities):
    return (engine, mode) not in capabilities
```

This runner's capability set represents combinations actually available to the job. [Paddle review identifying the precise pair of modes to disable](https://github.com/PaddlePaddle/Paddle/pull/59633#discussion_r1413414212)
