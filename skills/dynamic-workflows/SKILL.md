---
name: dynamic-workflows
description: Orchestrate complex, separable work through task-specific multi-agent harnesses with bounded ownership, explicit joins, adaptive waves, and independent verification. Use when a user asks to delegate or parallelize substantial work, execute a dependency-aware backlog, coordinate multiple agents, compare independent approaches, or verify an integrated result.
---

# Dynamic Workflows

Turn a complex task into a small, observable workflow of agents. Adapt the
topology to the work instead of applying one fixed delegation pattern.

This skill requires an agent runtime with delegation primitives. If delegation
is unavailable, apply the same decomposition, joins, and verification steps
sequentially.

Start from an execution-ready objective, scope, dependency graph, ownership
boundary, and acceptance evidence. When those are missing, use
`$implementation-planning` if available to produce an execution handoff before
dispatching work.

## Choose the workflow

Use the simplest topology that exposes useful parallelism:

- **Sectioning:** Split independent files, modules, documents, or workstreams.
- **Independent perspectives:** Ask multiple workers to analyze the same
  decision, then synthesize their evidence and disagreements.
- **Pipeline:** Pass a typed artifact through ordered stages such as research,
  implementation, review, and verification.
- **Fan-out and synthesis:** Gather evidence concurrently, then assign one owner
  to reconcile it into a single result.
- **Generate and filter:** Produce alternatives, score them against explicit
  criteria, and advance only the strongest.
- **Adversarial verification:** Assign a fresh worker to challenge assumptions,
  test edge cases, or attempt to falsify the result.
- **Evaluator-optimizer loop:** Alternate creation and critique until the
  acceptance criteria pass or the iteration limit is reached.
- **Convergence loop:** Repeat diagnosis, action, and measurement when work must
  move an external state toward a target.

Do not delegate work that is tiny, tightly coupled, or cheaper to complete
directly.

## Define the contract

Give every worker a bounded contract:

1. **Objective:** One concrete outcome and its completion condition.
2. **Scope:** Files, systems, questions, or decisions the worker owns.
3. **Dependencies:** Inputs that must exist before the worker starts.
4. **Exclusions:** Nearby work that belongs elsewhere.
5. **Authority:** Sources and artifacts the worker should trust.
6. **Mutations:** State the worker may change, if any.
7. **Return:** Required artifact, evidence, and concise status.
8. **Validation:** Checks the worker must run before returning.
9. **Bounds:** Time, iteration, or no-progress limit.
10. **Uncertainty:** Assumptions, risks, and unresolved questions to surface.

Collectively, the contracts must cover the requested outcome. Assign one writer
for overlapping mutable state. Permit concurrent writes only when scopes are
disjoint or isolated.

Use this return shape where the runtime does not impose one:

```text
Status: complete | blocked | partial
Outcome: <what changed or was learned>
Evidence: <checks, sources, or artifacts>
Risks: <remaining uncertainty>
Next: <required follow-up, or none>
```

## Execute in waves

1. Map the task into dependencies and identify the next runnable work.
2. Dispatch only independent tasks in parallel.
3. Keep integration ownership with the primary agent or one named integrator.
4. Join after each wave. Account for every worker before advancing.
5. Separate verified evidence from inference.
6. Reconcile contradictions and validate interfaces between artifacts.
7. Reshape the next wave using what was learned.

Prefer a few focused workers over maximum concurrency. Bound concurrency,
rounds, and evaluator loops. Stop a loop when its success condition passes or
when another round produces no material progress.

## Preserve independent verification

Use deterministic checks first: tests, validators, schemas, linters, builds, and
reproducible queries. Then use a fresh verifier when judgment or adversarial
review matters.

Do not ask the original implementer to provide the only verification of its own
work. Verify both the individual outputs and the integrated result.

## Respect authority boundaries

Delegation does not expand permission. Keep destructive actions, external
publishing, credentials, approvals, and other consequential decisions with the
authorized agent or user.

## Completion bar

Finish only when:

- Every requirement is completed, explicitly deferred, or reported blocked.
- Worker artifacts are reconciled into one coherent result.
- Validation has passed, or the exact limitation is stated.
- Contradictions and important uncertainty are resolved or surfaced.
- The final response reports the outcome, not the orchestration transcript.
