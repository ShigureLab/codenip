---
id: DOC004
---

# Check a guaranteed property of variable example output

Report an exact output expectation that a supported run can violate. First establish that a runner compares the transcript or that the documentation promises to reproduce it. Name two allowed outcomes, show which one fails the expectation, and display a stable property relevant to the example. A seed establishes exact output only within the reproducibility contract of the implementation and backend. Keep an illustrative sample labeled as one possible run when no runner compares it and the text promises no exact value.

## Report

```python
def draw_example(draw):
    print(draw(["blue", "green"]))
    # Expected output: blue
```

The draw can equally return green. The example demonstrates selecting a color from the palette.

## Suggested change

```python
def draw_example(draw):
    palette = ["blue", "green"]
    print(draw(palette) in palette)
    # Expected output: True
```

## Keep

```python
def default_example():
    palette = ["blue", "green"]
    print(palette[0])
    # Expected output: blue
```

Here the documented default is the first color. An exact output check catches changes to that default. [Paddle review of backend-dependent samples despite a seed](https://github.com/PaddlePaddle/Paddle/pull/55813#issuecomment-1663947231) · [Paddle review preserving execution of the example](https://github.com/PaddlePaddle/Paddle/pull/56906#discussion_r1314379248)
