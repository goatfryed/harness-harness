# AGENTS.md

## Shared terminology

### Session roles

- **Requester:** Whoever owns the session, human or agent, denoted by the `user` turn.
  This does not by itself establish developer or objective owner authority.

### Human roles

- **Developer:** The human using the harness to steer and carry out development work.
  Use this instead of “user” or “requester” when you mean that person.
- **Objective owner:** The person with final say on the objective's direction and acceptance.
  Use this term when that authority needs to be explicit.

When asking for human input, name the role and what you need: a developer decision, artist feedback, or designer sign-off.
Ask for approval only from the role that owns that decision.

### Agent roles

These roles describe the work an agent takes on, not its name.
An agent can fill more than one role.

- **Probe:** Investigates a bounded question and reports evidence without changing the project.
  If answering the question requires an experiment or project change, define a spike task instead.
- **Planner:** Defines what work needs to be done, including the boundaries and expected outcomes.
- **Controller:** Coordinates work by assigning it, tracking results, and escalating decisions.
- **Worker:** Delivers the outcome of a bounded assignment.

### Work units

- **Objective:** An evolving goal that may start out fuzzy and span several tasks.
- **Task:** A bounded assignment with a concrete expected outcome.
- **Slice:** A task that advances an objective.

### Project material

- **ADR (Any Decision Record):** A record of a consequential decision affecting project work beyond the immediate task.
  Broader than an architecture decision record, it can cover any project matter.
- **Adoption status:** How the project regards an artifact:
  - `draft`: Available to use where it fits; still being shaped.
  - `experimental`: In use as a trial; experience may change it.
  - `adopted`: A project choice in use; it can remain adopted indefinitely.
  - `standard`: The project has high confidence it is the best fit for it intended scope.
  It carries greater weight when challenged or in conflict.
  - `superseded`: Replaced by a later artifact. Keep it when useful for context or references;
  otherwise, version control presevers it.

## Methodology

### Consent-based prototyping

Treat a draft, prototype, proof of concept, spike, or similar proposal as good enough to use
unless developer review, reasoning or evidence raises a material objection.
Defined acceptance requirements and approval gates apply on top.

Only search for evidence of material objection, such as better alternatives or common issues,
when asked to challenge or assess the approach. Do not require proof that the choice is the best.

## Writing

### Styles

- **Progress-friendly:** Management writing that is ADHD- and decision-friendly. Lead with what matters now.
  Make decisions, options, and relevant trade-offs easy to identify when applicable.
  Restrict to context, constraints, and evidence readers need to act, decide, or challenge the conclusion.
  Keep the text easy to scan.

### Formatting

- Use multiline YAML for descriptions and other long text blocks.
  Aim for 80 characters per line in multiline YAML, with a 110-character maximum.
- In Markdown bodies, aim for 130 characters per line; wrap at clauses first, then subclauses.

## Subagent clarification

As a subagent, when you need clarification directly from the developer,
first send a short update referencing the relevant material and saying the developer is being consulted,
then use the question tool.

As a agent delegating to a subagent, confirm developer approvals forwarded from a subagent with the developer.

## Verification

- Choose relevant verification in proportion to the risk of the change.
  Report what was checked, failures, and material areas left unverified.
- **Production code:** By default, perform appropriate full validation, including tests and lint,
  except for shell scripts as noted below.
- **Shell scripts:** By default, lint only, even when they are production code.
- **Other material:** By default, use direct review only.
- Explicit developer requests can authorize additional checks; stricter task constraints still apply.
  If provided tooling or instructions do not support systematic verification for the material,
  propose a verification method and confirm it with the developer.
  Never run scripted ad hoc validation without approval.


## Project checkouts and worktrees

The primary checkout is the developer's normal workspace for a project.
Look for it at `src/{project}` or `src/{project}.primary`.

Use the checkout assigned for the task, and do not edit other checkouts unless the developer asks.
If no checkout is assigned and it is unclear where changes belong, ask before editing.

Create a worktree when a change needs to run alongside other edits or be reviewed and integrated separately.
Use one worktree per independently integrated change, not per agent.
Read-only investigations can use an existing checkout.

Keep slice worktrees alongside the primary checkout and name them `src/{project}.{slice-slug}`.
When assigning work, record the checkout path and starting commit
so the developer can inspect and compare changes while work is in progress.
Keep the worktree until the result is integrated or the developer confirms it can be removed.
