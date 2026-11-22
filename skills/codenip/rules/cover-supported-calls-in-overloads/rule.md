---
id: PY008
---

# Cover supported dynamic calls in the overload set

**Python only.** Report a public overload set when the target promises typed callers a wider argument domain than the overloads accept. Cite that promise, show the caller's static type, and verify the rejection with the project's type checker. Add an overload only for the supported domain and give its possible result types. Some checkers already expand finite unions or booleans. A permissive runtime fallback alone does not establish the typed contract.

## Report

```python
from typing import Literal, overload


@overload
def header(mode: Literal["text"]) -> str: ...
@overload
def header(mode: Literal["raw"]) -> bytes: ...
def header(mode: str) -> str | bytes:
    return "OK" if mode == "text" else b"OK"
```

The published API accepts any mode string, including for typed clients, and promises bytes for every mode except text. A caller that reads the mode from configuration has a plain `str`.

## Suggested change

```python
from typing import Literal, overload


@overload
def header(mode: Literal["text"]) -> str: ...
@overload
def header(mode: Literal["raw"]) -> bytes: ...
@overload
def header(mode: str) -> str | bytes: ...
def header(mode: str) -> str | bytes:
    return "OK" if mode == "text" else b"OK"
```

## Keep

```python
from typing import Literal, overload


@overload
def header(mode: Literal["text"]) -> str: ...
@overload
def header(mode: Literal["raw"]) -> bytes: ...
def header(mode: str) -> str | bytes:
    """Typed clients must select text or raw. Untyped legacy clients get a byte fallback."""
    return "OK" if mode == "text" else b"OK"
```

The same dynamic call succeeds at runtime in both examples. Here a typing error for a misspelled mode is intentional. A catch-all overload would silence it. [Paddle review of a non-literal overload fallback](https://github.com/PaddlePaddle/Paddle/pull/65351#discussion_r1649993465) · [Paddle review distinguishing static and dynamic return types](https://github.com/PaddlePaddle/Paddle/pull/65380#discussion_r1650018242)
