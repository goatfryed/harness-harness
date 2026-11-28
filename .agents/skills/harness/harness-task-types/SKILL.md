---
name: harness-task-types
description: |-
  Choose a task type and template by the purpose of a bounded assignment.
---

# Task types

Choose the most specific type that fits the assignment's purpose.

| Type | Purpose | Template |
| --- | --- | --- |
| `task` | Deliver a bounded outcome that does not fit a more specific type, such as an interview or documentation update. | `docs/templates/issue/task/task.md` |
| `change` | Deliver a code change. | `docs/templates/issue/task/change.task.md` |
| `investigation` | Answer a bounded question from existing evidence, such as inspecting project source, without changing the project. | `docs/templates/issue/task/task.md` |
| `spike` | Resolve a bounded uncertainty through an experiment or project change, with a specific question or outcome and expected evidence. | `docs/templates/issue/task/task.md` |
| `research` | Answer a research question by gathering and synthesizing relevant sources, assessing their credibility and reporting uncertainty. | `docs/templates/issue/task/task.md` |

Set `task-type` to the chosen type when using the shared template.
Choose investigation when existing evidence can answer the question without an experiment or project change; choose a spike when either is needed.
Choose research when the assignment calls for synthesis and assessment of sources rather than a focused inspection of existing evidence.
Use `task` only when no more specific purpose applies.
