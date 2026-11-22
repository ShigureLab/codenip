---
id: PY003
---

# Preserve parameter kinds when forwarding a bound call

**Python only.** Report a forwarding adapter when a supported invocation changes which arguments reach the target because the adapter replays bound values as a flat positional sequence. Trace one concrete signature, including positional-only, variadic, keyword-only, or variadic keyword parameters as applicable. Compare values and bindings at the downstream call. Keep adapters with a checked narrower signature contract, or consumers that intentionally want one value per declared parameter.

## Report

```python
from inspect import signature


def relay(target, *args, **kwargs):
    bound = signature(target).bind(*args, **kwargs)
    return target(*bound.arguments.values())
```

For a target declared as `def collect(*items)`, forwarding two inputs packages the pair as one tuple argument. Keyword-only arguments also lose their binding.

## Suggested change

```python
def relay(target, *args, **kwargs):
    return target(*args, **kwargs)
```

If an adapter needs to edit bound arguments, the edited binding's `args` and `kwargs` can replay the original parameter kinds.

## Keep

```python
def describe_bindings(target, *args, **kwargs):
    return signature(target).bind(*args, **kwargs).arguments
```

The inspector promises one entry per declared parameter. A tuple for `*items` is the desired representation there. [Paddle review tracing a real variadic caller](https://github.com/PaddlePaddle/Paddle/pull/63337#discussion_r1568897006)
