---
id: TST002
---

# Keep the behavior under test real

Report the mock or fixture replacement when a test calls real production code to exercise a particular behavior, but that code reaches a double in place of the implementation that makes the decision or produces the effect being tested.

1. Identify the claimed behavior from the test name, scenario and assertions. Trace the real call, including fixture setup, to the implementation that owns it.
2. Point to the replacement on that path and show how it supplies the outcome or skips the effect. Name a specific change to the real implementation that breaks the claimed behavior while the test stays green. If the test only invokes its double directly, there is no production call path to report here.
3. Show a test that reaches the real decision, controls its inputs or dependencies, and fails for that change. Keep a double when the claimed behavior still runs, including a spy that delegates to the real implementation. If the test claims argument routing, check which code actually chooses the arguments.

## Report

`Client.get` runs, but the mock on `_send_with_retry` supplies success before the transport gets its first request. Removing the retry would leave this test green.

```python
from unittest.mock import Mock, patch


class Client:
    def __init__(self, send):
        self.send = send

    def get(self, key):
        return self._send_with_retry(f"/items/{key}")

    def _send_with_retry(self, path):
        try:
            return self.send(path)
        except TimeoutError:
            return self.send(path)


def test_get_retries_after_timeout():
    send = Mock(side_effect=[TimeoutError(), "ok"])
    client = Client(send)
    with patch.object(client, "_send_with_retry", return_value="ok"):
        assert client.get("42") == "ok"
```

## Suggested change

Let the transport time out once and then succeed. The real retry code must issue the second request for the test to pass.

```python
from unittest.mock import Mock, call


def test_get_retries_after_timeout():
    send = Mock(side_effect=[TimeoutError(), "ok"])
    assert Client(send).get("42") == "ok"
    assert send.call_args_list == [call("/items/42"), call("/items/42")]
```

## Keep

The same patch is appropriate for a test of path construction. Here `get` builds the path that the mock records. Changing the prefix to `/item/` breaks the assertion.

```python
from unittest.mock import Mock, patch


def test_get_routes_to_the_item_path():
    client = Client(Mock())
    with patch.object(client, "_send_with_retry") as request:
        client.get("42")
        request.assert_called_once_with("/items/42")
```

[SGLang-Omni guidance on mocking the behavior under test](https://github.com/sgl-project/sglang-omni/blob/777c17fb25fca032a6003b0c85b5a3deb30181eb/.claude/skills/code-review/coding-style.md#L330-L341)
