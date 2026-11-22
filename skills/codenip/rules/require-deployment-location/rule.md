---
id: CFG001
---

# Require a deployment-specific location

Report a machine-specific location selected when a required deployment setting is missing. Trace the omission to the actual file access or connection and cite evidence that the value belongs to one installation. Show where the configuration owner can reject omission before the operation. A hostname or an absolute path alone is insufficient.

## Report

The service requires an operator-provided output directory. The fallback points to one contributor's checkout.

```python
def write_report(settings, write):
    directory = settings.get("output_dir", "/home/river/builds")
    write(directory, "report.csv")
```

## Suggested change

```python
def write_report(settings, write):
    directory = settings["output_dir"]
    write(directory, "report.csv")
```

An omitted key now fails before the write. An explicit directory still reaches the writer.

## Keep

```python
def write_container_report(settings, write):
    # The supported image provisions and mounts this directory.
    directory = settings.get("output_dir", "/reports")
    write(directory, "report.csv")
```

The image's deployment contract supplies a working location on every supported installation. Verify that contract in the image or manifest. [Upstream guidance on deployment configuration](https://github.com/sgl-project/sglang-omni/blob/777c17fb25fca032a6003b0c85b5a3deb30181eb/.claude/skills/code-review/coding-style.md#L257-L260)
