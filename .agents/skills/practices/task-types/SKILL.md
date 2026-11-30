---
name: task-types
description: |-
  General task creation guidance. Documents task types and contracts.
  Use when you create a new task to deliver a bounded outcome.
  Includes sub-types change, investigation, spike, research, acceptance, and adr.
---

# Task types
Tasks  re loosly structured, non-trivial described, substantial work assignments presented by a task material that describes the requirements and context.

Choose the most specific type that fits the assignment's purpose.

| Type | Purpose | Template |
| --- | --- | --- |
| `task` | Deliver a bounded outcome that does not fit a more specific type. | [default template](/docs/templates/issue/task/task.md) |
| `change` | Deliver a bounded change of version controlled, governed project material. | [change template](/docs/templates/issue/task/change.task.md) |
| `investigation` | Answer a bounded question from existing evidence, such as inspecting project source, without changing the project. | default template |
| `spike` | Resolve a bounded uncertainty through an experiment or project change, with a specific question or outcome and expected evidence. | default template |
| `research` | Answer a research question by gathering and synthesizing relevant sources, assessing their credibility and reporting uncertainty. | default template |
| `acceptance` | Assess whether an outcome already delivered by prerequisite tasks meets its acceptance criteria. | [acceptance template](/docs/templates/issue/task/acceptance.task.md) |
| `adr` | Propose a consequential decision affecting project work beyond the immediate task. The ADR is the task material; use adoption status instead of normal task status. | see `adr` skill  |

Choose investigation when existing evidence can answer the question without an experiment or project change; choose a spike when either is needed.
Choose research when the assignment calls for synthesis and assessment of sources rather than a focused inspection of existing evidence.
Choose `acceptance` when assessing the combined outcome is the assignment itself, rather than the usual acceptance of a task's result.
Name the outcome, the prerequisite results, and the automated checks, agent review, or developer checks needed to assess it.
Bound any small corrections in the approved scope and recheck after making them. Shape substantial missing work as separate tasks.
Use the normal task status and approval and acceptance process.
Use `task` only when no more specific purpose applies.

## Metadata
Add the following meta data to all tasks' frontmatter blocks that mention common metadata
```yaml
task-type: <task type>
status: <unshaped|refined|approved|running|done|accepted|escalated>
# if any dependencies
dependencies:
    - <slice-slug>: <brief relation>
```
