---
id: TST006
---

# Check what a wider numerical tolerance admits

Report a widened tolerance when a newly accepted output violates an established accuracy requirement and the change supplies no revised contract. Give the expected value, a witness in the newly accepted range, and the source of the limit. For a claim about noise, inspect the inputs, seed where applicable, and measurement distribution. A larger number alone does not establish a regression.

## Report

The instrument promises an absolute error of at most 0.25 degrees. A change raises the test limit to one degree after an intermittent failure.

```python
def test_freezing_point(read_sensor):
    assert abs(read_sensor() - 0.0) <= 1.0
```

An output of 0.75 now passes and exceeds the promised error.

## Suggested change

```python
def test_freezing_point(read_sensor):
    assert abs(read_sensor() - 0.0) <= 0.25
```

Reproduce the failure with the same input and investigate the sensor or fixture.

## Keep

```python
def test_field_sensor(read_sensor):
    assert abs(read_sensor() - 0.0) <= 1.0
```

For a replacement field sensor whose acceptance specification is one degree, 0.75 is allowed and 1.1 still fails. Confirm that the revised test targets that model and that the calibration evidence supports its limit. [Upstream guidance on tolerance changes](https://github.com/sgl-project/sglang-omni/blob/777c17fb25fca032a6003b0c85b5a3deb30181eb/.claude/skills/code-review/coding-style.md#L334-L342)

When replacing a comparison helper, inspect both helpers' effective defaults. A call-site diff can widen the accepted range even if it contains no new tolerance literal. [Paddle review comparing two assertion helpers](https://github.com/PaddlePaddle/Paddle/pull/55385#discussion_r1262726605)
