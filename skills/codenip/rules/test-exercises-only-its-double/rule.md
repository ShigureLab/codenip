---
id: TST001
---

# Exercise production behavior in a test using a double

Report a test when all its assertions can be satisfied by its own setup and direct calls to a double. Trace each asserted value or recorded interaction back to the action that produced it, including fixture setup. Identify a specific production edit the test claims to guard but would miss. Suggest an assertion through the production entry point that would fail after that edit. A test of a supported fake's own contract can legitimately target the fake itself.

## Report

```python
def display_title(fetch, key):
    return fetch(key)["title"]


def test_display_title():
    fetch = {"home": {"title": "Welcome"}}.__getitem__
    assert fetch("home")["title"] == "Welcome"
```

## Suggested change

```python
def test_display_title():
    fetch = {"home": {"title": "Welcome"}}.__getitem__
    assert display_title(fetch, "home") == "Welcome"
```

If production requests the wrong key or returns the whole record, this test now fails.

## Keep

```python
from unittest.mock import Mock


def test_requests_the_named_page():
    fetch = Mock(return_value={"title": "Welcome"})
    display_title(fetch, "home")
    fetch.assert_called_once_with("home")
```

Production makes the observed call. Hardcoding a different key in production breaks the assertion even though the double returns the same value for both keys.

Adapted from [SGLang-Omni's guidance on tests and fakes](https://github.com/sgl-project/sglang-omni/blob/2ba53e5fbdb5975bab2e307f44740c61fcda0cfa/.claude/skills/code-review/coding-style.md#L314-L333).
