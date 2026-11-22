---
id: BLD002
---

# Read Git paths as records when selecting changed files

**Git tooling only.** Report a consumer that derives working-tree paths by splitting human-readable Git statistics or shell words when a supported rename or filename changes the result. Trace one path from the diff to the command that opens it. Use a machine-readable path field and preserve its delimiter until the consumer receives each pathname. Select the appropriate before or after path and account for deletions according to the task.

## Report

```python
import subprocess


def changed_paths(repo):
    stats = subprocess.check_output(["git", "diff", "--cached", "--numstat"], cwd=repo)
    return [line.split()[-1] for line in stats.splitlines()]
```

A renamed file may appear as a compressed brace expression. A space in the destination can turn a single path into several words.

## Suggested change

```python
def changed_paths(repo):
    args = ["git", "diff", "--cached", "--name-only", "--diff-filter=ACMR", "-z"]
    paths = subprocess.check_output(args, cwd=repo)
    return paths.split(b"\0")[:-1]
```

This checker opens staged destination paths. Its filters exclude deleted entries.

## Keep

```python
def show_change_summary(repo):
    return subprocess.check_output(["git", "diff", "--cached", "--stat"], cwd=repo)
```

Here people read the summary directly. No program reconstructs paths from its display. [Author's Paddle reproduction with a renamed file](https://github.com/PaddlePaddle/Paddle/pull/48892#discussion_r1043535496)
