---
id: ERR004
---

# Narrow a try block that handles the wrong operation's failure

Report the try block when its handler is appropriate for one operation but also intercepts a failure from another operation that needs different handling. Name both operations. For the second, give a reachable input or state, identify the exception that reaches this handler, and trace what the caller observes instead of the required outcome. The second operation may be inside a helper or in the same expression as the first.

Move only the operation that needs different handling outside this handler's reach. Preserve evaluation order, cleanup, and recovery for the intended failure. Check handler filters and rethrows. Keep the block when the same recovery is correct for both origins or the handler already distinguishes them. Block length and the name of the caught exception alone cannot establish a finding.

## Report

A missing theme selector requests the built-in theme. Once the user selects a template, a missing template must surface as a broken configuration.

```python
def load_theme(root):
    try:
        name = (root / "theme.txt").read_text().strip()
        return (root / name).read_text()
    except FileNotFoundError:
        return "plain"
```

If `theme.txt` contains `ocean.tpl` and that file is missing, the second read raises the same `FileNotFoundError` as a missing selector. The caller gets `"plain"` and cannot tell that its selected template is broken.

## Suggested change

```python
def load_theme(root):
    try:
        name = (root / "theme.txt").read_text().strip()
    except FileNotFoundError:
        return "plain"
    return (root / name).read_text()
```

The missing selector still selects the default. A missing selected template now reaches the caller with its filename.

## Keep

```python
def preview_theme(root):
    """Show a plain preview when either the selector or its template is absent."""
    try:
        name = (root / "theme.txt").read_text().strip()
        return (root / name).read_text()
    except FileNotFoundError:
        return "plain"
```

The two reads have the same failure mode as before. Here both missing files legitimately select the plain preview. Moving the second read outside the handler would make the preview fail on a supported input.
