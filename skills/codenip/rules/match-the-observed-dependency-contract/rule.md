---
id: TST010
---

# Make a fake match the dependency contract the caller observes

Report a fake when a real collaborator's supported response and the fake's response differ in a property the caller actually uses. Trace both to the same caller operation. Give a production change that would pass against the fake and fail against the real dependency, or a contract-preserving change that the fake wrongly rejects. Fix the consumed value, shape, error or iteration behavior using the documented contract or an observed real response.

## Report

```python
def read_heading(fetch):
    contents, encoding = fetch()
    return contents.decode(encoding)


def fake_fetch():
    return "hello", "ascii"
```

The real reader returns bytes and an encoding. Text from the fake lacks the method used by a correct client.

## Suggested change

```python
def fake_fetch():
    return b"hello", "ascii"
```

## Keep

```python
def has_content(fetch):
    contents, _ = fetch()
    return bool(contents)


def fake_empty_fetch():
    return b"", None
```

For a test of empty content, the metadata is never read. Reproducing its full implementation adds no evidence to that assertion. [Author's Paddle analysis comparing fake and actual dependency results](https://github.com/PaddlePaddle/Paddle/pull/47334#discussion_r1006976448)
