---
name: extract-codenip-rules
description: Use when mining an upstream style guide, review skill, or review rubric for new Codenip rules. Select transferable checks, trace them to primary sources, and map them into this repository's rule catalog.
---

# Extract rules from an upstream guide

Read the actual guide or detector rubric at a pinned revision. Read its exceptions along with the positive signal. Compare each candidate with the current Codenip index. Extend an existing page when it already asks for the same evidence and edit.

Select a rule where inspecting code changes the answer. For example, “one source of truth” becomes “remove an internal default when the configuration owner sets the same policy and every supported caller supplies it.” A direct caller that relies on omission changes the verdict. Equal literals alone establish nothing.

Carry over local conventions only when the user requests that project's policy. A file length limit, a preferred logging syntax, or a ban on a particular spelling needs its original scope. Attribute a narrowed interpretation to the upstream passage and write fresh examples in another domain.

Before promoting a review comment, remove the originating PR and try to reach the verdict using evidence another repository can supply. Test the closest project where the same code is correct because the supported inputs, compatibility promise, or test purpose differs. Renaming the objects in the original example leaves those assumptions intact. A single source can establish a transferable bug when language semantics and a witness settle the result.

When a decision depends on a project guarantee, describe on the rule page how the assigned worker can verify it in the target. If removing the PR's assumptions leaves only “follow the project's policy,” or if the original reviewer's unstated intent still decides the edit, leave the observation in its source review. Add it to an existing page when the proof and edit are already covered there.

For example, Paddle's model loader needed positive evidence before selecting its legacy reader. Git assigns SHA-1 when its object-format setting is absent. Both implement their own compatibility promises. The Paddle change justifies a regression fixture for that loader. It supplies no general preference for either reader. [Paddle loader review](https://github.com/PaddlePaddle/Paddle/pull/75420#discussion_r2391546199) · [Git format specification](https://github.com/git/git/blob/16bd9f20a403117f2e0d9bcda6c6e621d3763e77/Documentation/config/extensions.adoc#L29-L31)

Apply the repository's authoring criteria to each selected item. Add distinct decisions to the same rule index. Each selected rule costs one worker per scan scope. [Rule authoring criteria](../author-codenip-rules/SKILL.md)
