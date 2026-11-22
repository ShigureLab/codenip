---
id: PR001
---

# Substantiate a behavior-preservation claim in a PR description

**PR description and matching diff only.** Report a claim such as “behavior is unchanged” when the diff changes how a result is obtained and equivalence depends on a fact the reviewer would have to reconstruct from outside the hunk. The description must leave that fact unexplained and give no reference that establishes it. Quote the claim, identify the hunk, and give an input for which the two operations would diverge without the fact. Check the producer, contract, or test that settles whether that input is supported.

A batch can state the right invariant yet leave its coverage unclear. If the diff shows a second producer or a caller that bypasses the usual construction path, trace one site from each. Check whether the description lets a reviewer tell which guarantee covers which site. A shared mechanism's name or a glossary of affected fields cannot resolve that distinction. Keep a single explanation or precise link when it covers every relevant path.

Suggest the smallest accurate edit to the description. Name the source of each distinct guarantee and any exception that takes a different path. If the diff changes behavior, describe the difference. If the proof is unavailable, identify the unresolved assumption. File counts and a green CI run do not establish a specific invariant.

## Report

The PR replaces `min(times, default=None)` with the final line of `next_pickup`. Times are integer pickup slots. The unchanged producer `queued_times` is shown here for reference.

```python
def queued_times(slots):
    return sorted(slots)


def next_pickup(slots):
    times = queued_times(slots)
    return times[0] if times else None
```

**PR description**

```text
Simplifies pickup selection. No behavior change. All tests passed.
```

For an unsorted input such as `[9, 2]`, the first value would differ from the minimum. The reason this change is sound is that the caller indexes the output of `queued_times`, which sorts it first. Empty input still returns `None`.

## Suggested change

```text
Read the first pickup slot directly. queued_times returns slots in ascending order, so the first slot is the previous minimum. An empty queue still returns None.
```

## Keep

```text
Use the head of the sorted live queue as its minimum, keeping None for an empty queue. Imported schedules retain the minimum search because their rows preserve upload order.
```

When the matching diff and producers confirm those two paths, the description already explains the decision. A table or an inventory of every call site would add no new evidence. [Relax review asking what the reviewer needs to decide](https://github.com/redai-studio/Relax/pull/754#issuecomment-7062632325) · [Follow-up distinguishing a parameter glossary from evidence of equivalence](https://github.com/redai-studio/Relax/pull/754#issuecomment-7063123621)
