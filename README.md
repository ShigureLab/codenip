# Codenip

Codenip is a review skill for code, tests, and documentation across languages. Each rule names the evidence for a finding and shows an example worth keeping. The rule index identifies checks specific to a language or file format.

## Use the skill

To use Codenip in this checkout, point your reviewer at the skill entry point. To install it elsewhere, copy the entire `skills/codenip/` directory into your host's skills directory so the rule pages travel with it. [Codenip skill entry point](skills/codenip/SKILL.md)

The coordinator selects the rules, dispatches one dedicated lightweight subagent per rule and scope, and collects findings and coverage gaps. Choose a fast, efficient model such as `gpt-6-luna` or `deepseek-flash-4.1-1017` from those available on the host.

Codex discovers three maintainer skills under `.agents/skills/`. One extracts candidate rules from an upstream guide. Another defines the evidence and counterexamples a new rule needs. The third covers commit messages and agent attribution. [Extract rules](.agents/skills/extract-codenip-rules/SKILL.md) · [Author rules](.agents/skills/author-codenip-rules/SKILL.md) · [Prepare a commit](.agents/skills/git-commit/SKILL.md)

For example, ask your reviewer to check a diff or audit one rule.

- “Use Codenip to review this diff for refactoring opportunities.”
- “Audit the dataset package against REF001. Identify the existing operation that could replace each repeated block.”
