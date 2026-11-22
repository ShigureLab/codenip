---
name: author-codenip-rules
description: Use when writing, tightening, or reviewing a Codenip lint rule in this repository, including defining its evidence, exceptions, examples, and replay criteria.
---

# Write a decidable Codenip rule

Give a lightweight reviewer one decision it can make from source. Before assigning an ID, complete the sentence “Report this location when X and Y hold, unless Z.” Each condition should name a fact a second reviewer can check. If “unnecessary”, “cleaner”, or “too complicated” carries the decision, find the missing fact.

- **Specify the unit.** Name the line or slice to report and the smallest proposed edit. For a signature change, include the affected callers. For a test change, name the production regression the revised assertion would catch.
- **Specify the proof.** Identify the definitions, callers, or contracts that settle the decision. Name the observable result or effect the edit must preserve. If a missing implementation or unknown caller could reverse the verdict, tell the worker what evidence is missing. Let the worker choose search terms and structural queries from the target.
- **Try to disprove it.** Construct a nearby example with the same apparent smell. Change one meaningful fact that makes the edit wrong and show the concrete consequence. For example, a private forwarding function may have only ordinary callers. Registering it as a callback can make its identity part of the contract.
- **Check scope.** The same criterion applies in a full scan and a diff. A diff finding needs a target line and the change that introduced or worsened it. Unchanged definitions may supply the proof.
- **State language and format limits.** If a rule depends on a particular language or document format, name it on the rule page and beside its index entry. Choose example languages independently of that decision.
- **Make the page self-contained.** State its trigger and closest exception using evidence from the target code. Put comparisons with other rules in the coordinator's index so a worker needs only its assigned page.

Use an English page under `skills/codenip/rules/<slug>/rule.md` with a unique frontmatter `id`. Number active rules consecutively from `001` within each prefix. Link it from `skills/codenip/SKILL.md`. Keep the decision near the top. Use the existing `Report`, `Suggested change`, and `Keep` sections for runnable examples. When adapting external guidance, link to the pinned source passage.

Exercise the example through its caller, including the fact that distinguishes the counterexample. Run `uv run pytest` and verify that the rule ID in the skill index links to the matching page.

## Evaluate changes to a rule

Before adding another instruction, identify the decision the current wording gets wrong. Try removing a conflicting instruction or merging repetitions. For a new rule, calibrate with a fresh worker on separate code and withhold the expected answer. Formatting, links, and presentation-only edits can use the corresponding mechanical checks.

To claim that a change improves review behavior, compare the old and proposed instructions on the same frozen inputs. Define the target behavior, a plausible regression, a confirmed clean control, the number of repeats, and the budget before running either version. Pin the full rule text and referenced files for each version. Keep the model, effort, permissions, and scope identical. Use fresh sessions, pair and interleave runs, and reserve untouched cases for claims about generalization.

Score the returned locations and proposed edits against the source. Keep valid findings, misses, false positives, harmful edits, and incomplete runs distinct. Record a coordinator correction separately from the worker's original verdict. A single successful replay establishes what happened on that input. [Nyanpasu prompt evaluation guidance](https://github.com/ShigureLab/nyanpasu/blob/61cb8d5140496b76930780eeb3deb997eca56835/.agents/skills/evaluate-prompts/SKILL.md#L8-L30)
