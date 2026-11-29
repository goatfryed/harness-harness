---
name: adr
description: |-
  Create, maintain, or challenge an ADR (Any Decision Record).
  Use when recording a consequential project decision or addressing material
  friction or evidence that challenges one.
---

# Decision records

An **Any Decision Record** (ADR) captures a consequential decision and enough of its reasoning
for someone to understand and work with it later.
It can cover architecture, development practices, processes, operations, tooling,
or other matters affecting project work.

ADRs are progress-friendly records of consent-based decisions.
A draft or adopted decision is good enough to work with unless developer review, reasoning, or evidence raises a material objection.
It need not be shown to be the best choice.

## Create and maintain

Consider an ADR for a consequential decision that affects project work beyond the immediate task.
An objective, task, or notes may be sufficient for a decision local to that work.
Discuss uncertain cases with the developer.

Create and maintain ADRs following the template below.
Find the applicable ADR locations and their scope in the project README, `AGENTS.md`, or a skill defining project
layout. Use the location appropriate to the decision, including any distinct location for objective-specific
decisions. Respect project conventions; if the location is unclear, agree on one with the developer.
Keep records current as decisions or their context change.

## Challenge a decision

When material friction, evidence, or a conflict challenges a decision, consider its rationale
and discuss the issue and a way forward with the developer.
Give a standard greater weight without treating it as immune to challenge.
Do not seek objections solely to prove that a decision is the best.

## Template

```markdown
---
adoption-status: <draft|experimental|adopted|standard|superseded>
---
<!--
Record a consequential decision that affects work beyond its immediate context.
Keep the record progress-friendly and concise; include what future readers need
to understand, apply, and revisit the decision.
Remove instructional comments and replace placeholders in the completed record.
Keep all sections. State `None` where there is no material content; distinguish
unknown information from known absence. Add sections when useful.
When superseded, keep the record if useful for context or references and link
its replacement; otherwise, version control can preserve its history.
-->

# {Decision title}

## Issue
<!-- Describe the problem or question this decision addresses. -->

## Decision
<!-- State the choice and where it applies. Identify open questions rather than inventing an answer. -->

## Consequences
<!-- Describe effects on future work, including known costs, risks, and follow-up implications. -->

## Context
### Constraints
<!-- State limits that materially shape the decision. -->

### Assumptions
<!-- State unverified assumptions the decision relies on. -->

### Other context
<!-- Give relevant background not covered elsewhere. -->

## Rationale
<!--
Explain the reasoning that informed the choice, including alternatives and
trade-offs when relevant. Help future readers understand and challenge the
decision. Do not invent or investigate rationale solely to fill this section.
For a spontaneous choice made for now without further rationale, state
`Ad hoc` instead of `None`.
-->

## References
<!-- Link related decisions, supporting material, and any superseding record when relevant. -->
```
