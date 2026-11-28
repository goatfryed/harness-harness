---
topic: Process and cross-cutting knowledge in agents and skills
date: 2026-11-28
summary: |-
  Evidence supports a conditional distinction between independently executable
  procedures and guidance needed in context, but does not establish a strict
  agent-process versus skill-knowledge boundary or a benefit from bundling
  multiple processes in an agent.
---

# Agents, skills, process, and knowledge

**Question:** How should a harness divide non-trivial processes and cross-cutting
knowledge, rules, and requirements between agents and skills?

## Hypothesis and assessment

**Working hypothesis:** A harness performs better and is easier to maintain
when an agent bundles the non-trivial processes for a coherent responsibility,
while skills supply cross-cutting knowledge, rules, and requirements to the
agents that need them.

**Assessment: promising design preference, not a proven performance rule.**
The most directly relevant study favors separate execution for one kind of
procedural package and in-context loading for another kind of knowledge package.
Other evidence shows that procedural skills can improve performance in context.
None of the studies reviewed isolates the proposed division as a whole, measures
its maintainability, or compares agents bundling several processes against
otherwise equivalent alternatives.

The distinction has two independent dimensions: **where guidance is authored**
and **where work executes**. An agent definition can own a process whether it
is selected directly or invoked as a subagent. A skill can be loaded into the
executing agent; a process described in a skill does not by itself imply a
separate execution context. Evidence about subagent execution therefore does
not automatically establish where a process should be authored.

## Evidence

| Evidence | What it supports | Limits |
| --- | --- | --- |
| [Subagents vs Agent Skills, §4](https://arxiv.org/html/2609.09233v1#S4) | On 64 long-horizon tasks, original curated packages generally lacking explicit contracts matched or favored main-context loading. Synthesized procedural packages with input–output contracts favored subagent execution, especially for smaller models. Subagents used more total tokens. | The packages differ in content as well as contracts, so contracts are not isolated as the cause. Synthesized packages came from successful trajectories for the evaluated tasks. This compares execution modes, not process bundles or independently authored shared rules. |
| [SkillsBench v4](https://arxiv.org/abs/2602.12670v4) | On 87 tasks and 18 model–harness configurations, curated skills, described as packages of procedural knowledge, improved average pass rate from 33.9% to 50.5% against no skills. Procedural content can be useful in the executing agent's context. | It compares whole packages with no packages; it does not isolate procedures from other information, or establish that procedural content belongs in skills rather than agent definitions. Its terminal tasks are not a direct test of this harness. |
| [MetaSkill](https://arxiv.org/abs/2611.29274v1) | The authors report gains from reusable problem-solving methods and explicit method-guided orchestration across their tested configurations. This challenges an assumption that cross-cutting guidance cannot be procedural. | A recent preprint evaluating a particular method layer, not an agent-definition versus skill-file comparison. Its method library was constructed using public task descriptions and native skills. |
| [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296v3) | In the tested settings, multi-agent architecture helped some decomposable tasks and hurt sequential planning. Task structure and coordination costs matter. | This is evidence about system architecture, not the contents of an individual agent or skill. The reported extremes are relative changes for particular tasks, not general expected gains. |

The first two papers use related benchmark material; they are not independent
replications of the same agent-versus-skill claim. All four are preprints;
their reported results should not be treated as established harness behavior.

## Implications for the harness

- **Use the hypothesis as a prototype convention if desired, not as a measured
  law.** Coherent responsibility is a reason to group processes in an agent;
  reuse across responsibilities is a reason to consider a skill for knowledge,
  rules, and requirements. Neither criterion proves better performance.
- **Separate delegation from organization.** A process can belong to an agent
  without every execution requiring a handoff. A separate context is a candidate
  when work can be bounded and supplied with what it needs; handoffs also cost
  tokens and can lose necessary context.
- **Do not infer a ban on procedural skills from the evidence.** The developer
  may prefer not to use them as a design convention; the evidence leaves open
  whether shared procedural guidance would be better for particular work.
- **Keep the bundle question open.** The sources do not establish how many
  processes belong together, or whether a larger bundle helps more than it
  burdens the agent. Shared responsibility, context, and boundaries are
  plausible design criteria, not measured thresholds.

## What would change the assessment

Evidence of outcomes under the same tasks, models, tools, substantive guidance,
and comparable budgets could distinguish organization from delegation. The
relevant comparisons would vary process placement and execution context
separately, then assess task outcomes, context and token costs, handoff losses,
and maintenance burden. Evidence that cross-cutting procedural guidance
reliably improves outcomes without introducing drift would challenge a strict
no-process convention; evidence that role-owned process bundles improve
outcomes and maintenance would strengthen it.

These are questions for future evidence, not authorization to run agent-flow
tests or rehearsals. The objective's current verification constraints remain
in force.
