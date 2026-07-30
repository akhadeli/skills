---
name: dynamic-workflows
description: Orchestrate adaptive, bounded multi-agent work. Use when substantial work benefits from parallel execution, dependency-aware waves, independent perspectives, or integrated verification.
---

# Dynamic Workflows

Treat orchestration as an investment. Choose a right-sized harness and preserve
the full objective while optimizing how the work reaches it.

Scale confidently to many workers or waves when the workload is large,
separable, and supported by clear ownership and acceptance evidence. Efficiency
means useful progress per unit of coordination, not fewer agents.

This skill requires delegation primitives. When they are unavailable, apply the
same decomposition, joins, and verification guidance sequentially.

Start from an execution-ready objective, scope, dependency graph, ownership
boundary, and acceptance evidence. When those are missing, use
`$implementation-planning` if available to produce an execution handoff.

## 1. Size the harness

Choose topology from task separability, risk, context needs, and the critical
path. Add a worker when:

- separable units can progress concurrently;
- isolation materially reduces interference or context load;
- independent judgment matters to the decision; or
- a bounded specialist investigation will unblock the critical path.

Keep tightly coupled or coordination-heavy work with the primary agent. Expand
the harness while each new lane shortens the critical path or reduces a material
risk.

Choose only the patterns the task needs:

- **Sectioning:** Split independent units with complete collective coverage.
- **Pipeline:** Pass a defined artifact through dependent stages.
- **Fan-out and synthesis:** Explore broadly, then reconcile through one owner.
- **Independent perspectives:** Cross-check evidence or judgment.
- **Generate and filter:** Test several inexpensive candidates against a rubric.
- **Tournament:** Compare solutions when relative judgment is more reliable.
- **Adversarial verification:** Try to break a consequential or uncertain result.
- **Evaluator-optimizer:** Alternate production and independent critique while
  each round produces measurable improvement.
- **Convergence loop:** Guide bounded repair with a deterministic oracle.

Set proportional bounds for concurrency, total workers, active work in progress,
verification rounds, and elapsed or milestone horizon. Bound token, tool, or
external-service use when material. Reassess topology and bounds at milestones.

**Complete this step when:** the critical path, selected patterns, worker
capacity, work-in-progress limit, and reassessment milestone are explicit.

## 2. Contract the work

Give every worker:

1. **Objective:** One outcome and an exhaustive completion criterion.
2. **Scope:** Owned files, systems, questions, or decisions.
3. **Dependencies:** Inputs required before starting.
4. **Exclusions:** Adjacent work owned elsewhere.
5. **Authority:** Sources and artifacts to trust.
6. **Mutations:** State the worker may change.
7. **Return:** Required artifact and concise evidence.
8. **Validation:** Checks required before return.
9. **Bounds:** Work horizon, iteration limit, and no-progress condition.
10. **Uncertainty:** Assumptions, risks, blockers, and contradictions.

Assign one writer to overlapping mutable state. Permit concurrent writes across
disjoint scopes or isolated workspaces. Let workers subdivide when another
separable problem exists inside their scope and the parent budget permits it.

Require concise returns:

```text
Status: complete | blocked | partial
Outcome: <artifact, change, or conclusion>
Evidence: <checks, sources, or paths>
Risks: <remaining uncertainty>
Next: <required follow-up, or none>
```

Store verbose logs durably and return paths with relevant excerpts.

**Complete this step when:** contracts collectively cover the requested outcome,
every mutable surface has one writer, and each contract has a checkable return,
validation oracle, and bound.

## 3. Execute and join

Dispatch ready work that advances the next milestone. Sequence dependent work
behind joins and keep capacity available for integration and findings.

At each join:

1. Account for every dispatched contract.
2. Reconcile contradictions and overlaps.
3. Validate changed interfaces and shared state.
4. Integrate through one owner.
5. Retire completed lanes.
6. Reshape the next wave from current evidence.

Choose an existing worker when its context saves time. Choose a fresh worker
when independence, contamination control, or a different specialty justifies
the reset.

Use event-driven updates. Workers report candidates, blockers, findings, and
meaningful checkpoints.

Keep objective, constraints, decisions, and integration state in the primary
context. Load the active slice needed for the next decision. Use a durable
ledger for interruptions, multiple writers, external state, or dependent waves;
record state transitions and evidence references, and batch bookkeeping when
recoverability is unaffected.

After interruption or compaction, recover from the durable checkpoint and
current artifacts. Inspect history when resolving a contradiction requires it.

**Complete this step when:** every dispatched contract has a terminal
disposition, integrated artifacts have one owner, and the next runnable frontier
is derived from current evidence.

## 4. Verify proportionally

Match verification depth to consequence, uncertainty, and change surface:

- validate each unit against its local acceptance oracle;
- validate affected interfaces when independent artifacts join;
- run broad end-to-end or system-wide gates at meaningful milestones;
- add independent review for high-impact, ambiguous, security-sensitive,
  irreversible, or explicitly cross-checked work;
- use lightweight review or milestone sampling for isolated, reversible,
  deterministic work.

Evidence bound to an immutable artifact remains valid until its validated
inputs, dependencies, or interfaces change. Run the most targeted oracle during
production and widen at the integration boundary. Repeat a broad gate when a
change invalidates its evidence or independent reproduction is the requirement.

Use `$change-verification` when available for a final contract-based acceptance
gate. Independent refutation remains a core capability: apply it broadly when
findings must be trustworthy and selectively when deterministic work already
has a strong oracle.

**Complete this step when:** every invalidated acceptance gate has a recorded
result, affected boundaries have evidence, and required independent judgments
have a verdict.

## 5. Converge and complete

Give every repair or evaluator loop a success oracle, per-round hypothesis,
ordinary round limit, no-progress condition, and escalation path.

After two unsuccessful producer-review rounds by default, reassess the contract,
architecture, evidence, and review criterion before authorizing another round.
Each additional round must introduce a new hypothesis or materially stronger
evidence.

Resolve correctness, safety, and required-quality findings. Route adjacent
improvements to follow-up work unless acceptance depends on them. When progress
stalls, return the best validated state, exact remaining gap, and decision
needed.

Delegation preserves the existing permission boundary. Route destructive
actions, external publishing, credentials, approvals, and consequential
decisions through the authorized agent or user.

Finish when:

- every requirement maps to completed, explicitly deferred, or blocked evidence;
- every dispatched contract has a terminal disposition;
- produced artifacts are integrated through their affected boundaries;
- every invalidated acceptance gate has a recorded result;
- unresolved contradictions, uncertainty, and decisions are explicit.

Report the outcome and evidence, not the size of the harness.
