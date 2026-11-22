---
id: REF002
---

# Return the result from each branch

## What to look for

Start with the values the caller consumes after the branches rejoin. Sometimes one path has already computed a value, while another leaves it to the caller. The caller then needs a flag or sentinel to tell whether it should finish the work.

Look at the point where the paths rejoin, before the fallback runs. Fix the feature settings and trace one item.

1. Which paths arrive with the value already computed? Keep that calculation where it is, especially if a later operation changes its input.
2. Which paths arrive with the work outstanding? Move the fallback calculation to the end of each such path, after its existing operations.
3. Can the caller now consume the result once and delete the bookkeeping check? If so, report that check. The original code may already produce the correct result on every path.

The paths can compute the same result at different times. If one path must read an input before a destructive operation, preserve that early read. Another path can still compute the value after its own operation and hand it to the same caller. Point to the bookkeeping this removes.

Inside a loop, a helper can return the result for one item while the outer loop continues to publish or accumulate results. A feature switch can still turn off an optional output. If a producer on the same path can legitimately return either a value or nothing with the switch held fixed, the fallback serves a separate purpose and can stay.

## Report

Export consumes a single-use record, so its signature must be computed first. An ordinary record is copied before signing. The only purpose of `signed` is to remember which path has already produced the signature.

```python
def export_batch(records, publish):
    for record in records:
        signed = False
        if record.single_use:
            signature = sign(record)
            payload = consume(record)
            signed = True
        else:
            payload = copy_payload(record)
        if not signed:
            signature = sign(record)
        publish(payload, signature)
```

## Suggested change

Return both values from `export_one`. Each path signs the record at the same point as before. The outer loop still publishes exactly once per record.

```python
def export_one(record):
    if record.single_use:
        signature = sign(record)
        return consume(record), signature
    payload = copy_payload(record)
    return payload, sign(record)


def export_batch(records, publish):
    for record in records:
        payload, signature = export_one(record)
        publish(payload, signature)
```

## Keep

Either decoder can return a record with a missing signature. Knowing which decoder ran does not determine whether the record needs signing. The shared fallback fills a genuine gap in the data.

```python
def import_batch(records, publish):
    for record in records:
        if record.packed:
            payload, signature = unpack(record)
        else:
            payload, signature = read_plain(record)
        if signature is None:
            signature = sign_payload(payload)
        publish(payload, signature)
```
