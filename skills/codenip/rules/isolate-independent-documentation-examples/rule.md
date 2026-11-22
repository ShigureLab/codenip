---
id: DOC003
---

# Isolate examples that promise independent starting conditions

Report a documentation example presented as an independent alternative when an earlier example has changed its input or ambient state. Show how running the advertised example alone or moving it first changes its result, raises an error, or uses different input. Restore the stated starting conditions with a fresh input, a separate result variable, or scoped state. Check the documentation runner's real sharing behavior.

## Report

```python
def show_options():
    original = [1, 2, 3, 4]
    # Option A: first two entries of the original.
    original = original[:2]
    first_two = list(original)
    # Option B: last entry of the original.
    last_one = original[-1:]
    return first_two, last_one
```

Option B yields 2 in the combined example and 4 when run on the documented input.

## Suggested change

```python
def show_options():
    original = [1, 2, 3, 4]
    first_two = original[:2]
    last_one = original[-1:]
    return first_two, last_one
```

## Keep

```python
def show_pipeline():
    original = [1, 2, 3, 4]
    first_two = original[:2]
    # From the selected entries, take the last.
    return first_two, first_two[-1:]
```

The second step explicitly consumes the first step's result. [Paddle review of two transforms on one example input](https://github.com/PaddlePaddle/Paddle/pull/40719#discussion_r830139660) · [Paddle review of execution state shared across examples](https://github.com/PaddlePaddle/Paddle/pull/55806#discussion_r1281427056)
