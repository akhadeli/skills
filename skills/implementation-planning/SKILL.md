---
name: implementation-planning
description: Plan substantial repository changes into an implementation-ready contract grounded in current code, with explicit decisions, bounded issues, dependency edges, acceptance criteria, validation gates, and an execution handoff. Use when a user asks for a technical implementation plan, phased migration, or dependency-aware execution backlog, or when dynamic-workflows needs ambiguous work made safe to delegate.
---

# Implementation Planning

Turn an intended change into an execution-ready contract. Treat planning as
read-only exploration: inspect the repository and external evidence, but leave
product code, infrastructure, trackers, and remote state unchanged unless the
user separately authorizes those mutations.

Use the disclosed references only when their branch applies:

- Read [plan-template.md](references/plan-template.md) when producing a durable
  plan document rather than a conversational outline.
- Read [issue-template.md](references/issue-template.md) when the plan needs an
  implementation backlog or tracker-ready issues.
- Read [durable-execution.md](references/durable-execution.md) when execution
  will span multiple sessions, agents, branches, or pull requests and needs
  resumable state.

## 1. Frame the contract

State:

- the problem in user or operator terms;
- the observable outcome;
- affected users, systems, and workflows;
- scope and explicit exclusions;
- known constraints and authority boundaries; and
- decisions or evidence still missing.

Resolve ambiguity through repository evidence first. Ask the user only for a
choice that materially changes the target or cannot be derived safely.

Complete this step when success and scope are testable, and every unresolved
decision is named with its consequence.

## 2. Ground the plan

Inspect the current implementation before proposing the target:

- repository guidance, architecture records, and domain vocabulary;
- relevant entry points, contracts, schemas, migrations, routes, and state
  transitions;
- tests, fixtures, scripts, and operational workflows;
- current behavior and known failures; and
- working-tree state that implementation must preserve.

Separate observed facts from inference. Use exact paths and symbols as
near-term execution anchors. Use line numbers only when useful and reverify
them before publishing because they drift. Keep durable product decisions
independent of brittle code locations.

Complete this step when every material current-state claim is traceable to
code, tests, documentation, runtime evidence, or an explicitly labeled
assumption.

## 3. Design the target

Describe the smallest coherent target that achieves the outcome:

- user journey or operational flow;
- system boundaries and ownership;
- data, API, event, and state-machine contracts;
- authorization, privacy, migration, and compatibility invariants;
- failure, recovery, and rollback behavior; and
- alternatives considered when the choice is consequential.

Prefer one visible lifecycle and one source of truth for each concept. Record
the decision and tradeoff instead of preserving multiple incompatible
approaches in the backlog.

Complete this step when every affected boundary has a defined target behavior
and every invariant has an enforcement or validation point.

## 4. Cut the issue graph

Decompose the target into bounded, reviewable issues. Prefer a vertical slice
that delivers one observable behavior. Use an independently testable
foundation issue only when later slices genuinely require it. Model broad
migrations as expand, migrate, verify, and contract issues so the system stays
usable between changes.

Each issue must declare:

- one outcome and completion condition;
- dependencies and blockers;
- owned and excluded scope;
- relevant code anchors and contract changes;
- acceptance criteria;
- focused and integrated validation; and
- rollback or forward-recovery strategy where failure is material.

Assign a single writer to shared mutable contracts. Put issues in parallel only
when their writes are disjoint or isolated behind an explicit integration
owner.

Complete this step when every requirement maps to at least one issue, every
issue maps to the target outcome, the dependency graph is acyclic, and no
parallel lane has ambiguous ownership.

## 5. Build waves and gates

Identify:

- the sequential spine;
- the initial runnable frontier;
- safe parallel lanes;
- join points for shared contracts;
- deterministic issue checks; and
- integrated wave gates that prove the product remains coherent.

Gates should test observable contracts at the highest practical seam. Include
specialized security, migration, accessibility, performance, localization, or
operational checks when the target changes those properties.

Complete this step when an executor can determine what may start now, what
unblocks next, and what evidence is required before each join advances.

## 6. Produce the execution handoff

End every implementation-ready plan with:

```text
Plan status
Objective
Authority and exclusions
Issue graph
Runnable frontier
Mutable ownership
Wave gates
Open decisions and blockers
Authoritative evidence
```

Run a final coverage review: account for every requirement, dependency,
invariant, affected interface, migration boundary, and validation obligation.
Surface contradictions rather than silently choosing between them.

If the user requested planning only, stop with the plan. If execution is also
authorized and the plan has no blocking decision, pass the execution handoff to
`$dynamic-workflows` when available. Dynamic Workflows owns dispatch, adaptive
waves, joins, and independent verification; this skill owns the plan it
consumes.

Complete the skill only when the plan is actionable without rediscovering its
architecture, while remaining explicit about facts that implementation must
reverify.
