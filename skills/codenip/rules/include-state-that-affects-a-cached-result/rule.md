---
id: ERR003
---

# Distinguish cache entries whose results depend on different state

Report a cache lookup when two supported calls can reach it with equal keys but require different results because an input, mode, or prior state is omitted. Give the shortest sequence that fills and then incorrectly hits the entry. Check cache lifetime and invalidation before proposing a larger key. Sometimes the cached value can hold an input-independent operation that the caller applies to its current state.

## Report

```python
def badges(cache, event, attendees):
    if event not in cache:
        cache[event] = attendees | {"host"}
    return cache[event]
```

A second group at the same event gets the first group's badges.

## Suggested change

```python
def badges(cache, event, attendees):
    key = event, frozenset(attendees)
    if key not in cache:
        cache[key] = attendees | {"host"}
    return cache[key]
```

## Keep

```python
def badges(cache, event, attendees):
    if event not in cache:
        cache[event] = frozenset({"host"})
    return attendees | cache[event]
```

Only the fixed event-wide addition is cached. Each group's input still contributes to its result. [Paddle review tracing a two-branch cache collision](https://github.com/PaddlePaddle/Paddle/pull/62257#discussion_r1508469342) · [Paddle review tracing mutable execution modes](https://github.com/PaddlePaddle/Paddle/pull/74133#discussion_r2217874681)
