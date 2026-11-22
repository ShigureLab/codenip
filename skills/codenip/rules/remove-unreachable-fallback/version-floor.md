# Worked example of an unreachable fallback in an archive reader

Version 2 introduced the `name` field. Check how each caller obtains the archive before deleting the version 1 path.

## Report

The reader rejects version 1 before dispatch.

```python
def _name_from_header(header):
    if header["version"] < 2:
        return header["legacy_name"]
    return header["name"]


def read_name(header):
    if header["version"] < 2:
        raise ValueError("unsupported archive")
    return _name_from_header(header)
```

## Suggested change

```python
def _name_from_header(header):
    return header["name"]
```

All supported callers pass validated headers.

## Keep

```python
def migrate_name(header):
    if header["version"] < 2:
        return header["legacy_name"]
    return header["name"]
```

The migration tool explicitly accepts version 1 as input. A newer default writer does not retire old stored archives. A target's declared Python minimum can establish that an old runtime path is unreachable. [Paddle review citing the supported Python minimum](https://github.com/PaddlePaddle/Paddle/pull/74676#discussion_r2281423807)
