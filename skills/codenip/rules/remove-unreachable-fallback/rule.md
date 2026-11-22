---
id: REF004
---

# Remove an unreachable fallback

Report a fallback when its trigger is outside the values that can reach it on every supported path. Name the trigger and show where the producer or input boundary excludes it. Check alternate implementations and preserve exceptions and ordinary values such as zero.

For a version guard, establish the supported range for the runtime, dependency, or stored input that this code actually reads. A current writer or a CI environment that installs the latest release cannot establish the oldest version a reader still accepts. Keep the branch if a supported migration or plugin can reach it. [Worked archive-reader example](version-floor.md)

## Report

```python
def _payload_size(parts):
    return sum(len(part) for part in parts)


def reservation(parts):
    size = _payload_size(parts)
    return 512 if size is None else size
```

## Suggested change

```python
def reservation(parts):
    return _payload_size(parts)
```

The sum of an empty input is zero. An invalid part raises before the fallback in either version.

## Keep

```python
def _payload_size(parts):
    if parts is None:
        return None
    return sum(len(part) for part in parts)


def reservation(parts):
    size = _payload_size(parts)
    return 512 if size is None else size
```

An absent manifest uses the estimate of 512. An empty manifest reserves zero.

Adapted from [Desloppify's logic clarity checks](https://github.com/peteromallet/desloppify/blob/3a7735d531a96b6a226bfbdc9fd662b14195f857/desloppify/languages/_framework/review_data/dimensions.json#L40-L54) and [SGLang-Omni's internal result contracts](https://github.com/sgl-project/sglang-omni/blob/2ba53e5fbdb5975bab2e307f44740c61fcda0cfa/.claude/skills/code-review/coding-style.md#L198-L215).
