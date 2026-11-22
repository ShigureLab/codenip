---
id: PY002
---

# Move process-wide setup out of library imports

**Python only.** Report a library import that changes process-wide state before a caller requests the feature. Identify a supported importer, the state before and after import, and a subsequent operation outside the library that observes the change. Move setup to the entry point that owns it or pass the setting directly. Check for documented import-time registration contracts before moving it.

## Report

A reporting library exports `decode`, but importing it also changes the environment used by later child processes.

```python
import os

os.environ["REPORT_ENCODING"] = "utf-8"


def decode(data):
    return data.decode("utf-8")
```

## Suggested change

```python
def decode(data):
    return data.decode("utf-8")
```

Decoding already supplies its encoding explicitly. Consumers can import it without overwriting their chosen environment value.

## Keep

```python
import os


def worker_env():
    return {**os.environ, "REPORT_ENCODING": "utf-8"}
```

A launcher calls this function to construct the environment for its own worker. Importing it leaves the parent environment alone. [Upstream guidance on library import side effects](https://github.com/sgl-project/sglang-omni/blob/777c17fb25fca032a6003b0c85b5a3deb30181eb/.claude/skills/code-review/coding-style.md#L181-L189)
