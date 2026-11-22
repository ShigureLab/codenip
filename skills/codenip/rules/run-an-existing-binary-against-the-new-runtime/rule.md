---
id: BLD003
---

# Test a binary compatibility promise with an existing binary

**Native binaries only.** Report an upgrade check that claims existing extensions keep working but recompiles its only consumer against the candidate runtime. Identify the promised upgrade direction, a supported prebuilt consumer, and an ABI change the rebuild masks. Run the unchanged old artifact against the candidate runtime and exercise the affected symbol or calling convention. Loading alone can miss a lazily resolved symbol.

## Report

```python
def verify_upgrade(build_extension, candidate):
    extension = build_extension(candidate)
    return candidate.call(extension, "sample")
```

The new headers can direct this extension to a renamed symbol. The released extension still references the old symbol.

## Suggested change

```python
def verify_upgrade(old_release, candidate):
    extension = old_release.published_extension
    return candidate.call(extension, "sample")
```

The fixture must be a previously compiled artifact for the same supported platform. A second build against the candidate can separately verify source compatibility.

## Keep

```python
def verify_new_sdk(build_extension, candidate):
    extension = build_extension(candidate)
    return candidate.call(extension, "new_feature")
```

This check exercises a newly introduced SDK feature. Its stated contract requires a fresh build. Check the supported version interval and API tier as well. For example, a CPython extension using the regular C API may require a separate build for each minor release, while an extension using the Limited API can target several. [CPython C API stability](https://github.com/python/cpython/blob/60403a5409ff2c3f3b07dd2ca91a7a3e096839c7/Doc/c-api/stable.rst#L15-L27) · [Paddle review identifying a consumer of removed runtime symbols](https://github.com/PaddlePaddle/Paddle/pull/78707#issuecomment-4318569879) · [Paddle review confirming a prebuilt extension was actually exercised](https://github.com/PaddlePaddle/Paddle/pull/79121#issuecomment-4528966445)
