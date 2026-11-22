---
id: NAM001
---

# Name the unit at a conversion

Report an owned numeric name at a call or assignment where two units of the same quantity are in use and the name leaves either interpretation possible. Trace its unit to a conversion, producer or consumer contract. Give the name and a concrete input that shows the scale difference. Rename internal uses together. Preserve public keyword names, serialized keys and other externally fixed spellings.

## Report

```python
def make_alarm(config, schedule):
    delay = config["delay_ms"] / 1000
    return schedule(seconds=delay)
```

For a configured delay of 1500 milliseconds, the local holds 1.5 seconds. Both units appear within this call path.

## Suggested change

```python
def make_alarm(config, schedule):
    delay_seconds = config["delay_ms"] / 1000
    return schedule(seconds=delay_seconds)
```

## Keep

```python
def make_legacy_alarm(config, schedule):
    # The v1 file format defines "delay" in milliseconds.
    delay_seconds = config["delay"] / 1000
    return schedule(seconds=delay_seconds)
```

Renaming the input key would break existing files. The local already states the converted unit. [Upstream guidance on units and external names](https://github.com/sgl-project/sglang-omni/blob/777c17fb25fca032a6003b0c85b5a3deb30181eb/.claude/skills/code-review/coding-style.md#L83-L115)
