---
name: git-commit
description: Use when drafting a commit message or creating a commit in this repository, including the final message for a squash or merge.
---

# Git commits

Inspect the index and working tree with `git status --short`. When creating a commit, stage the requested changes. Read `git diff --cached` to confirm the scope and write a title that describes the staged change.

Write the title as `<gitmoji> <type>: <subject>`. Use the literal gitmoji shortcode, including both colons. Start the English subject with a verb and name the change a maintainer would look for in the history. Apply the same format to the final squash or merge title when preparing one. [Commit conventions](https://github.com/ShigureLab/nyanpasu/blob/55f61948d3ca5617a23216c3c3c69d164e2e94e8/AGENTS.md#L11-L28)

| Change         | Title prefix                |
| -------------- | --------------------------- |
| New capability | `:sparkles: feat:`          |
| Bug fix        | `:bug: fix:`                |
| Documentation  | `:pencil: docs:`            |
| Refactoring    | `:recycle: refactor:`       |
| Performance    | `:zap: perf:`               |
| Tests          | `:white_check_mark: test:`  |
| CI             | `:construction_worker: ci:` |
| Dependencies   | `:arrow_up: deps:`          |

Choose the type by the effect of the staged change. Adding a review rule can be `:sparkles: feat: Detect tests that mock the behavior under test`. Clarifying its example can be `:pencil: docs: Explain when a mock hides the behavior under test`. Both changes can touch the same Markdown file. [Additional type mappings](https://github.com/yutto-dev/yutto/blob/6af552580188c25001f1caebd7061644e69d36da/.github/PULL_REQUEST_TEMPLATE.md#类型)

For an agent-assisted commit, place the assisting agent's `Co-authored-by` trailer in the final paragraph, separated from the subject or body by a blank line. For Codex, use the exact trailer shown below. After creating the commit, check the recorded title and trailer with `git log -1 --format=%B`.

```text
:sparkles: feat: Detect tests that mock the behavior under test

Co-authored-by: Codex <noreply@openai.com>
```
