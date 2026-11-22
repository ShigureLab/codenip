---
id: REF008
---

# Return early for a complete short case

Report the conditional when one arm already determines the function's result, and handling that arm first lets the main sequence run one level less deeply nested. Identify the short case by its role (for example, nothing to process), show its return value, and name the work that becomes the flat path. The edit may reverse the condition. Evaluate it once at the same point and preserve the target language's truth and comparison semantics.

Both arms can be single calls. Follow them when necessary to establish which handles a complete short case and which carries the main workflow. Trace the remainder of the function for both outcomes, including effects, exceptions, and cleanup. Keep a shared tail that the short case must still execute. Two equally simple alternatives with no identifiable main path give no reason to reverse the branch order.

## Report

```python
def ship(order, reserve, dispatch):
    if order.items:
        parcel = reserve(order.items)
        return dispatch(parcel)
    else:
        return "empty"
```

## Suggested change

```python
def ship(order, reserve, dispatch):
    if not order.items:
        return "empty"
    parcel = reserve(order.items)
    return dispatch(parcel)
```

An empty order calls neither operation. A nonempty order reserves once, then returns the dispatch result.

## Keep

```python
def ship(order, reserve, dispatch, record):
    if order.items:
        parcel = reserve(order.items)
        result = dispatch(parcel)
    else:
        result = "empty"
    record(result)
    return result
```

An early return from the empty arm would skip its mandatory audit record. Duplicating the audit in each arm would give the same operation two owners.

An omitted short arm can also qualify when falling off the end already returns the same value. [Paddle review of a guard without an else](https://github.com/PaddlePaddle/Paddle/pull/64323#discussion_r1601233885) · [Paddle review showing both branch orders](https://github.com/PaddlePaddle/Paddle/pull/71144#discussion_r1958970211)
