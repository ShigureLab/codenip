---
id: REF009
---

# Continue after a complete short iteration case

Review each loop independently. Look for a branch that handles an individual item that will receive no further processing, such as an item that is empty, ineligible, or already handled. Name the work that eligible items receive. Both pieces of evidence are needed. For example, if both arms just send a different label to the same destination, they are peer outcomes and should stay together.

Draft the edit for this loop. Move the short arm first, retain its effects, insert `continue`, and run the main arm at loop-body indentation. Trace one short-case item and one ordinary item before and after. If the short case reached the end of this loop body and the ordinary case does the same work, report the conditional. Reaching the end of the body already advances the loop, even when there is no explicit jump anywhere in the original function.

When each arm calls one helper, inspect their roles. A helper that acknowledges a rejected item may finish the short case while another helper performs the whole operation on an eligible item. Check the statements after the conditional in this specific loop. Keep any shared per-item accounting or cleanup, preserve the condition's evaluation, and identify which loop a new jump would advance in nested code.

For each candidate conditional, settle two questions.

1. Does one arm bypass the main operation on this item? Recording that the item was skipped, empty, or rejected still qualifies. Name the operation the other arm performs. Peer outcomes that perform the same work with different values fail this check.
2. Immediately after the bypass arm's own effects, does control already advance to the next iteration of the same loop? A mandatory common tail fails this check.

Two yes answers require a finding. For a `keep` decision, identify which check failed and cite the statement or behavior that disproves it. Mark a check `incomplete` when the source cannot settle it. Return the two answers and a short reason for each candidate in `checked_loops` so the coordinator can verify the verdict.

## Report

```python
def index_pages(pages, note_blank, tokenize, store):
    for page in pages:
        if page.text:
            tokens = tokenize(page.text)
            store(page.number, tokens)
        else:
            note_blank(page.number)
```

## Suggested change

```python
def index_pages(pages, note_blank, tokenize, store):
    for page in pages:
        if not page.text:
            note_blank(page.number)
            continue
        tokens = tokenize(page.text)
        store(page.number, tokens)
```

A blank page is recorded once. The next page is still processed.

## Keep

```python
def index_pages(pages, note_blank, tokenize, store, checkpoint):
    for page in pages:
        if page.text:
            tokens = tokenize(page.text)
            store(page.number, tokens)
        else:
            note_blank(page.number)
        checkpoint(page.number)
```

A blank page also advances the checkpoint. Continuing immediately after recording it would leave the checkpoint behind.

The short path can also be empty when the loop already advances immediately on that outcome. [Paddle review of a loop guard](https://github.com/PaddlePaddle/Paddle/pull/64323#discussion_r1601233885) · [Paddle review of successive skip conditions](https://github.com/PaddlePaddle/Paddle/pull/78522#discussion_r3036595989)
