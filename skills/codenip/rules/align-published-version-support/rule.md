---
id: BLD001
---

# Align version claims for the same distributed artifact

**Release metadata only.** Report contradictory version declarations when two release or installation paths for the same artifact promise different support for a specific runtime. Trace each declaration to the built metadata or public compatibility list it supplies. Give a runtime accepted or advertised by one and rejected by the other. Keep narrower CI lanes, developer tool requirements, and intentionally distinct artifacts when they have different contracts.

## Report

```python
def publish_metadata():
    return {"minimum_runtime": 4, "supported_majors": [3, 4, 5]}
```

For this release the installer enforces a minimum of 4, while the catalog uses the same artifact's supported list to offer it to runtime 3 users.

## Suggested change

```python
def publish_metadata():
    return {"minimum_runtime": 4, "supported_majors": [4, 5]}
```

## Keep

```python
def release_plan():
    return {"supported_majors": [3, 4, 5], "docs_builder_runtime": 5}
```

The second field controls the documentation builder. It makes no installation promise to runtime 3 users. [Paddle review of two release metadata paths](https://github.com/PaddlePaddle/Paddle/pull/49516#discussion_r1060570875)
