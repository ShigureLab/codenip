---
id: REF007
---

# Read a required attribute directly

**Python only.** This rule relies on Python's attribute lookup and argument evaluation semantics.

Find a read that substitutes a default, skips work, or selects another field when an attribute is missing. Follow that receiver to the read. A constructor assigning the field on every path, a parser installing it even when the option is omitted, or a validated interface can establish that the field is required. Construction visible at the call site is sufficient when it accounts for every receiver there. A type hint alone describes an expectation.

**Report** the probe when the field is guaranteed and direct access preserves the trace. A plain initialized field and a literal fallback satisfy the effect check. Give the direct edit and cite where the field becomes available. Preserve present values such as `None` and zero.

**Keep** a fallback that a supported receiver actually uses. An effectful default also disqualifies the probe from this direct-read rule, even when the field is required. Python evaluates the default before looking up the attribute. A `hasattr` followed by a read looks up the member twice. With a descriptor or a custom attribute handler, trace those lookups and any caught `AttributeError`.

## Report

```python
from dataclasses import dataclass


@dataclass(frozen=True, slots=True)
class Ticket:
    copies: int
    note: str | None


def _summary(ticket):
    copies = getattr(ticket, "copies", 1)
    note = ticket.note if hasattr(ticket, "note") else ""
    return copies, note


def summarize(copies, note):
    return _summary(Ticket(copies, note))
```

The only caller constructs a ticket with both slots populated. A note of `None` is present and already passes through unchanged.

## Suggested change

```python
def _summary(ticket):
    return ticket.copies, ticket.note
```

## Keep

```python
@dataclass(frozen=True, slots=True)
class LegacyTicket:
    copies: int


def summarize_received(ticket: Ticket | LegacyTicket):
    return ticket.copies, getattr(ticket, "note", "")
```

The legacy format has no note field and yields an empty string. A current ticket with a null note yields `None`. Direct access would raise for a supported input. The same distinction applies when an adapter probes an optional plugin method. For a runtime-selected attribute name, keep the dynamic lookup whenever a fixed member access cannot express the request. If the set of supported receivers is unknown and no contract establishes the field, identify the missing evidence.

## Keep a stateful read

```python
class Deck:
    def __init__(self, cards):
        self.cards = iter(cards)

    @property
    def card(self):
        return next(self.cards)


def draw(deck):
    return deck.card if hasattr(deck, "card") else None
```

The property exists. With cards `["ace", "king"]`, the probe consumes the ace and the read returns the king. Direct access would return the ace. Count each getter invocation before deciding. That changed result rules out this refactoring.

## Keep an evaluated default

```python
def reserved_copies(ticket: Ticket, estimates):
    return getattr(ticket, "copies", next(estimates))
```

Even a ticket with two copies consumes an estimate. An empty iterator raises before Python reads the ticket. Direct access would leave the iterator untouched and return two in both cases.

Adapted from [SGLang-Omni's guidance on required attributes](https://github.com/sgl-project/sglang-omni/blob/2ba53e5fbdb5975bab2e307f44740c61fcda0cfa/.claude/skills/code-review/coding-style.md#L208-L215).
