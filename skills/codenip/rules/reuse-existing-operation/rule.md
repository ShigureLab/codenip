---
id: REF001
---

# Reuse an existing operation

## What to look for

Which lines could you delete by calling code that already exists? Draft that refactoring first. The unit of review is the deleted slice. Two source locations implementing the same decision or side effect are enough.

**Find both locations.** Pick a distinctive call or state change in the target. Search for it and read the enclosing implementations. In a diff, also inspect any call the change expanded inline. The replacement must exist in the target revision.

**Write the edit.** Put the surrounding caller on paper with the inline copy crossed out and the proposed call in its place. Bind the call's result to the value the next caller statement needs. Every other line of the caller still runs, including the next iteration of a loop. A normal return from the callee resumes at the call site.

**Check the edit.** For each branch compare the original and edited caller's next action, result, mutations and exceptions. Two equivalent executions plus fewer copies in source is a REF001 finding. To rule out a plausible edit, give an input and the first observable difference. If a required implementation is unavailable, name it.

## Report

`close_shift` takes the next visit from a queue, determines its charge, and records a receipt. The middle step duplicates `assess_fee`.

```python
def assess_fee(ledger, visit):
    if visit.prepaid:
        return 0
    ledger.charge(visit.account, visit.fee)
    return visit.fee


def close_shift(ledger, arrivals, limit):
    receipts = []
    while arrivals and len(receipts) < limit:
        visit = arrivals.popleft()
        amount = 0
        if not visit.prepaid:
            ledger.charge(visit.account, visit.fee)
            amount = visit.fee
        receipts.append((visit.number, amount))
    return receipts
```

## Suggested change

```python
def close_shift(ledger, arrivals, limit):
    receipts = []
    while arrivals and len(receipts) < limit:
        visit = arrivals.popleft()
        amount = assess_fee(ledger, visit)
        receipts.append((visit.number, amount))
    return receipts
```

For a prepaid visit, both versions append a zero receipt and then check the loop condition. For an unpaid visit, both charge the same account once before recording the fee. If the charge raises, both leave that visit consumed and propagate the exception before appending its receipt.

## Keep

```python
def quote_fee(visit):
    if visit.prepaid:
        return 0
    return visit.fee
```

For an unpaid visit, a quote returns the same amount as an assessment. Calling `assess_fee` would also debit the account. That first observable difference rules out reuse.

## Example finding

> REF001 — In `close_shift`, replace the inline charge calculation with `amount = assess_fee(ledger, visit)`. A prepaid visit returns zero to the receipt append. An unpaid visit is charged once before that same append. The queue pop and receipt append stay in the caller.

In your finding, name the corresponding two locations and give the edit for the code you reviewed.
