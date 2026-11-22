---
id: TST004
---

# Synchronize the interleaving a test claims to exercise

Report a sleep or repetition count used as evidence that a concurrent operation has reached a particular state. Give a legal execution order in which the assertion runs at the wrong point and either passes for broken code or fails for correct code. Use an observable event at the relevant boundary and hold it until the assertion runs. A deadline that bounds a wait for a real event can stay.

## Report

```python
from concurrent.futures import ThreadPoolExecutor
from time import sleep


def publish(flush, visible):
    flush()
    visible.append("ready")


def test_hidden_during_flush():
    visible = []
    with ThreadPoolExecutor() as pool:
        job = pool.submit(publish, lambda: sleep(0.02), visible)
        sleep(0.01)
        assert visible == []
        job.result()
```

A delayed worker can start after the assertion. Even a publisher that announces readiness before flushing can pass on that schedule.

## Suggested change

```python
from threading import Event


def test_hidden_during_flush():
    entered, release = Event(), Event()
    visible = []

    def flush():
        entered.set()
        release.wait()

    with ThreadPoolExecutor() as pool:
        job = pool.submit(publish, flush, visible)
        try:
            assert entered.wait(timeout=2)
            assert visible == []
        finally:
            release.set()
        job.result()
    assert visible == ["ready"]
```

## Keep

```python
def test_publication_finishes():
    visible = []
    with ThreadPoolExecutor() as pool:
        job = pool.submit(publish, lambda: None, visible)
        job.result(timeout=2)
    assert visible == ["ready"]
```

Here completion of the future establishes when to inspect the result. The timeout limits the wait. [Upstream guidance on deterministic race tests](https://github.com/sgl-project/sglang-omni/blob/777c17fb25fca032a6003b0c85b5a3deb30181eb/.claude/skills/code-review/coding-style.md#L324-L329)
