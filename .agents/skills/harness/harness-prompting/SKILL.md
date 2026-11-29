---
name: harness-prompting
description: |-
  Choose and review where harness instructions belong when creating or reviewing
  prompting material: commands, skills, agent definitions, or AGENTS.md.
---

# Harness prompting

## Instruction location selection

Choose placement by the instruction's audience, purpose, and required availability,
not by its length or which artifact mentions it first.

Check for ADRs that apply to the instructions being written.
Direct readers to use these applicable ADRs and reference them.
Briefly explain their relevance or summarize the key outcome when it is short.

### Options

**Command** is an explicit, repeatable entry point for a request, optionally with arguments.  
Use when the developer needs to invoke the same kind of request regulary.

**Skill** contains on-demand knowledge, rules, requirements, or simple processes.
Use when the knowledge is a cross-concern that should be loaded when relevant.

**Agent profile** describes a role's purpose, responsibilities, boundaries, and behavior.
Use for substantial processes, shared processes with material context cost,
or when other explicit, fundamental behavior traits are desired.

**AGENTS.md** defines guidance that always applies throughout a project or area across tasks and roles.
Use when instructions applies to all work or tasks.
  
Choose a home based on who needs the guidance and when.
Process-specific knowledge used by one agent can stay in its definition; extract a skill later
if it becomes useful across roles or tasks.
Avoid duplicating rules, and check that the chosen home is available wherever the guidance is needed.

## Context toll
Keep short on-demand guidance in `AGENTS.md` when its scope permits; extract a skill when the guidance grows.
A skill's description also takes context for discovery, so a separate skill is not necessarily more efficient
for a small amount of guidance.

Every instruction adds context toll, and too many can distract agents.
Weigh the cost of always-present guidance against the cost of a skill description and loading the skill when relevant.
