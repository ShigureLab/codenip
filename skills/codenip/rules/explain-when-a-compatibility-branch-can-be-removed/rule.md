---
id: DOC006
---

# Explain when a compatibility branch can be removed

Report a missing source note at a live compatibility branch when the code shows how it switches paths but leaves out a verified fact needed to decide when the old path can be removed. Name the supported consumer that still needs the branch, the external change that makes it unnecessary, and the evidence for that boundary. Check the immediate code, tests, and linked documentation first. Propose the shortest local note or reference that supplies the missing fact.

Trace the project's actual support policy, including supported plugins and backports. Treat a version suggested in a review as a lead until verified. Keep a self-explanatory boundary. If the capability remains optional for supported implementations of the same version, a version-only removal instruction would be wrong.

## Report

This project supports the vendor's Writer SDK 3 and 4. Its release notes establish that every SDK 4 writer implements batch writes and SDK 3 writers lack them. There are no other writer implementations in scope.

```python
def deliver(writer, labels):
    if hasattr(writer, "write_many"):
        writer.write_many(labels)
    else:
        for label in labels:
            writer.write(label)
```

The probe explains which method runs today. It gives a maintainer raising the minimum SDK version no indication which release made the loop obsolete.

## Suggested change

```python
def deliver(writer, labels):
    # SDK 4 added write_many. Keep the loop while SDK 3 is supported.
    if hasattr(writer, "write_many"):
        writer.write_many(labels)
    else:
        for label in labels:
            writer.write(label)
```

## Keep

```python
def deliver(writer, labels):
    if writer.sdk_major < 4:
        for label in labels:
            writer.write(label)
    else:
        writer.write_many(labels)
```

Here the same SDK boundary is already visible in the branch itself. Another comment repeating the release number would add nothing. [Relax review requesting the retirement boundary at a capability probe](https://github.com/redai-studio/Relax/pull/474#discussion_r4371507772) · [Author's follow-up correcting the estimated version after checking the upstream release](https://github.com/redai-studio/Relax/pull/474#discussion_r4374393606)
