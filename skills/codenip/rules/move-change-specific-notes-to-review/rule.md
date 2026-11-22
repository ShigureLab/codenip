---
id: DOC005
---

# Move change-specific notes to the review

Report a sentence in a source comment, docstring, or user guide when it answers a question about accepting this patch and removing it loses no instruction for using or maintaining the current software. Quote the sentence. Name the review question it answers and what a later reader still needs to know at that location. A note can contain information absent from the adjacent expression and still belong in the review.

Suggest a line-specific author review comment for a justification tied to one hunk. Put a change-wide rationale or a one-off acceptance result in the PR description. If a paragraph mixes review evidence with a lasting constraint, move only the review evidence. Keep an active workaround, an otherwise unexplained ordering requirement, or a reference that identifies when a workaround can be removed. A date, issue link, or mention of a previous version alone cannot decide the finding.

## Report

```python
def print_bin(number):
    # The three sample labels in this patch matched the old printer output.
    # The warehouse scanner rejects bin IDs without leading zeroes.
    return f"{number:04d}"
```

The first sentence tells the reviewer how the author checked this formatting change. The second explains why a later maintainer must preserve the padding.

## Suggested change

```python
def print_bin(number):
    # The warehouse scanner rejects bin IDs without leading zeroes.
    return f"{number:04d}"
```

Put the sample comparison on this diff line in the author's self-review. If that comparison verified several printer changes together, summarize it once in the PR description.

## Keep

```python
def print_bin(number):
    # The old warehouse scanners still in service read a four-character field.
    return f"{number:04d}"
```

The note identifies a current consumer whose input would break if someone removed the padding. [Relax review distinguishing a line-specific self-review from a source note](https://github.com/redai-studio/Relax/pull/676#discussion_r4599214237) · [Relax review of a change-specific argument audit](https://github.com/redai-studio/Relax/pull/638#discussion_r4598624937) · [Relax review distinguishing acceptance results from user guidance](https://github.com/redai-studio/Relax/pull/556#discussion_r4539807657)
