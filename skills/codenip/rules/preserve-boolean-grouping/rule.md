---
id: ERR002
---

# Preserve grouping when combining conditions

Report a rewritten condition when the target language's operator precedence or short-circuiting changes which branch runs or which operand is evaluated. Recover the original grouping from the base revision or a documented contract. Supply one reachable input and the first observable difference. Retain grouping explicitly when combining or inverting guards.

## Report

Members and guests can enter only while the hall is open. A rewritten guard reads:

```python
def admit(member, guest, is_open):
    return member or guest and is_open()
```

A member arriving after closing is admitted without calling the opening-hours check.

## Suggested change

```python
def admit(member, guest, is_open):
    return (member or guest) and is_open()
```

## Keep

```python
def admit(staff_with_keys, guest, is_open):
    return staff_with_keys or (guest and is_open())
```

Staff with keys have unrestricted access under this contract. Consulting opening hours on their path would change it. [Paddle review identifying an and/or regrouping](https://github.com/PaddlePaddle/Paddle/pull/52150#discussion_r1148410777)
