# Implementation plan template

Use this template for a durable plan document. Keep sections proportional to
the change and include optional sections when they add decision or execution
value.

# <Initiative name>

**Status:** Proposed | Approved | Superseded  
**Date:** <date>  
**Scope:** Planning only | Planning and authorized follow-on execution  
**Audience:** <owners and implementers>

## Executive decision

State the problem, the chosen direction, and the value delivered in language a
new reader can repeat.

## Outcome and success measures

- Observable user or operator outcome
- Quantitative or binary success measures
- Completion boundary

## Scope

### Included

- <included behavior>

### Excluded

- <explicit non-goal>

## Current-state evidence

| Evidence | Observation | Consequence |
| --- | --- | --- |
| `<path or runtime source>` | <verified fact> | <planning implication> |

Label assumptions and external dependencies separately from observed facts.

## Target contract

Describe the intended journey and the contracts that support it:

- lifecycle or state transitions;
- component and service ownership;
- data and API boundaries;
- authorization and privacy;
- failure and recovery;
- compatibility and migration; and
- operational behavior.

Use diagrams only when they make dependencies, state, or ownership clearer
than prose.

## Invariants

| Invariant | Enforcement point | Qualification evidence |
| --- | --- | --- |
| <property that must remain true> | <boundary> | <test or check> |

## Change register

| Area | Current behavior | Target behavior | Code anchors |
| --- | --- | --- | --- |
| <domain or interface> | <today> | <afterward> | `<paths and symbols>` |

Keep product decisions stable even if the listed code anchors later move.

## Issue register

Summarize each issue, its outcome, size, blockers, and owned scope. Use
[issue-template.md](issue-template.md) for the full issue contracts.

## Dependency graph and waves

Show the sequential spine, safe parallel lanes, joins, and initial runnable
frontier. A Mermaid graph is useful when the plan has more than a short linear
sequence.

## Validation strategy

| Gate | Required evidence |
| --- | --- |
| Baseline | <checks before editing> |
| <wave or milestone> | <integrated qualification> |
| Final | <end-to-end acceptance> |

## Migration and rollback

Explain sequencing, compatibility windows, data repair, rollback, and
forward-recovery where the change can leave persistent or external state.

## Risks and open decisions

| Item | Impact | Owner | Resolution or unblock condition |
| --- | --- | --- | --- |
| <risk or decision> | <consequence> | <owner> | <next evidence or choice> |

## Execution handoff

**Plan status:** <ready | blocked>  
**Objective:** <single outcome>  
**Authority and exclusions:** <allowed work and boundaries>  
**Issue graph:** <IDs and dependency edges>  
**Runnable frontier:** <unblocked issue IDs>  
**Mutable ownership:** <shared contracts and their single writers>  
**Wave gates:** <gate IDs and evidence>  
**Open decisions and blockers:** <none or exact items>  
**Authoritative evidence:** <plan, ADRs, code anchors, and external sources>
