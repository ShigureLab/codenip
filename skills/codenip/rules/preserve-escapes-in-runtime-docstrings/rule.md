---
id: PY006
---

# Preserve markup escapes in runtime docstrings

**Python only.** Report a docstring literal when Python consumes or changes a backslash sequence before a documentation renderer or example runner receives it. Read the runtime string, identify the command or pattern the consumer expects, and show the first differing characters. A raw literal or an escaped backslash can preserve the intended text. Keep real newline or tab escapes when the downstream consumer needs those characters.

## Report

```python
def fraction():
    """Render the expression \frac{1}{2}."""
```

In the runtime docstring, a form-feed character replaces the backslash and the letter f. The math renderer never receives its fraction command.

## Suggested change

```python
def fraction():
    r"""Render the expression \frac{1}{2}."""
```

## Keep

```python
def help_text():
    """First line.\nSecond line."""
```

The help viewer expects two lines. Making that literal raw would display the escape characters. [Paddle review of how Python parses documentation escapes](https://github.com/PaddlePaddle/Paddle/pull/46752#issuecomment-1275551496)
