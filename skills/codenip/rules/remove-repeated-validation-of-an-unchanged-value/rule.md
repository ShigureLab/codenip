---
id: REF011
---

# Remove repeated validation of an unchanged value

Start at the inner check. Try deleting just that check while leaving every caller unchanged. Trace each supported entry point to it. If even one path can deliver a value the check would reject, keep the check and omit it from findings. Give the witness input when explaining the decision. An edit that also requires adding validation to another caller fails this deletion test.

Report only when all paths already enforce the same predicate on the same value before the inner check. Name where each path establishes it and verify that the value, policy, required effects, and exceptions stay the same. Check aliases, normalization, and live policy reads. If an entry point or effect is unknown, report incomplete coverage for that scope.

## Report

```python
def validate_level(level):
    if type(level) is not int or not 0 <= level <= 3:
        raise ValueError("invalid level")


def _encode(level):
    validate_level(level)
    return bytes([level])


def encode_request(level):
    validate_level(level)
    return _encode(level)
```

The request handler is the only caller of the internal encoder. The accepted value is an immutable integer and the predicate reads no external state.

## Suggested change

```python
def _encode(level):
    return bytes([level])


def encode_request(level):
    validate_level(level)
    return _encode(level)
```

An invalid request still raises at the boundary before encoding begins.

## Keep

```python
def _encode(level):
    validate_level(level)
    return bytes([level])


def encode_request(level):
    validate_level(level)
    return _encode(level)


def import_record(row):
    return _encode(row["level"])
```

The importer accepts external records and reaches the encoder directly. Removing its inner check would silently encode a level of 4. Moving validation to the importer would require covering that boundary too. [Nyanpasu guidance on validation at boundaries](https://github.com/ShigureLab/nyanpasu/blob/61cb8d5140496b76930780eeb3deb997eca56835/AGENTS.md#L4)
