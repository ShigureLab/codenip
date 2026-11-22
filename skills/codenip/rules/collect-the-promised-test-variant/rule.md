---
id: TST009
---

# Verify the runner collects a promised test variant

Report a variant advertised as testing a new mode when the configured runner collects no case that executes that mode. Trace the variant from its definition through discovery, inheritance or registration to an actual test ID. Show which regression in that mode leaves the suite green and the smallest change that makes the runner exercise it. Count collected cases for that variant, including generated tests and custom loaders.

## Report

```python
import unittest


def format_word(value, upper):
    return value.upper() if upper else value


class WordCases(unittest.TestCase):
    upper = False
    expected = "ok"

    def test_output(self):
        self.assertEqual(format_word("ok", self.upper), self.expected)


class UpperCases(unittest.TestCase):
    upper = True
    expected = "OK"
```

The standard unittest loader finds no tests on the last class. An implementation that always returns lowercase passes the baseline.

## Suggested change

```python
class UpperCases(WordCases):
    upper = True
    expected = "OK"
```

## Keep

```python
class UpperCases(unittest.TestCase):
    def test_upper(self):
        self.assertEqual(format_word("ok", True), "OK")
```

A direct test method already exercises the variant without inheriting the shared suite. Also check whether a later declaration shadows a case before discovery. [Paddle review of a variant that lost its inherited tests](https://github.com/PaddlePaddle/Paddle/pull/45266#discussion_r957362616) · [Author's diagnosis of a shadowed test](https://github.com/PaddlePaddle/Paddle/pull/48538#discussion_r1036882858)
