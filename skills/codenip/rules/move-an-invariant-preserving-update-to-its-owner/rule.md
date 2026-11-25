---
id: REF012
---

# Move an invariant-preserving update to its owner

Report the caller's update when it manipulates another component's live fields to maintain an invariant that component relies on, and the component lacks an operation for that update. Point to the code that establishes the invariant and show what a reader or later operation would observe if the caller omitted one step. A write through a getter counts when the getter returns the live object.

Move the smallest complete update to the owner. Leave caller decisions, such as which records to process, at the call site. Show the replacement call and check its result, mutation order, and behavior on failure. In a diff, point to the changed line that introduces or extends the caller's dependence on the representation.

Trace whose state changes. Reading a public value, editing a detached snapshot, or populating a record whose contract gives the caller control of its fields provides no evidence of this leak.

## Report

```python
class Seating:
    def __init__(self, seats):
        self.available = set(seats)
        self.held = set()

    def release(self, seat):
        self.held.remove(seat)
        self.available.add(seat)


def hold_requested(seating, requests):
    for seat in requests:
        seating.available.remove(seat)
        seating.held.add(seat)
```

Each seat belongs to exactly one set. If the caller only removes a seat from `available`, it disappears from both sets and `release(seat)` raises `KeyError`.

## Suggested change

Add the operation to `Seating`.

```python
    def hold(self, seat):
        self.available.remove(seat)
        self.held.add(seat)
```

```python
def hold_requested(seating, requests):
    for seat in requests:
        seating.hold(seat)
```

Holding the same seat twice still raises on the second removal. The first hold remains in effect and later requests are untouched.

## Keep

```python
def preview_holds(seating, requests):
    available = seating.available.copy()
    held = seating.held.copy()
    for seat in requests:
        available.remove(seat)
        held.add(seat)
    return available, held
```

The preview returns the proposed sets. A live `hold` would reserve seats before the user confirms. [Adapted from deslop-please's field-leak detector](https://github.com/deterministic-machines/deslop-please/blob/f678d10d6e6860e70900ceae919e2d769b0a11ae/src/lint/leaks.rs#L1-L13)
