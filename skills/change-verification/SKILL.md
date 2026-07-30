---
name: change-verification
description: Verify a code change independently against its originating contract, exact diff, and repository evidence. Use for diff or pull-request acceptance, completed implementations, pre-merge gates, or dynamic-workflows joins; review read-only unless fixes are authorized.
---

# Change Verification

Decide whether a change is ready to accept. Build a traceable case from the
requested behavior, exact diff, and reproducible evidence.

Verification is read-only by default. Inspect and run non-mutating checks; route
fixes, rewrites, published reviews, and remote-state changes through separate
user authorization.

## 1. Freeze the review target

Identify:

- the exact repository, base, target, and diff under review, including whether
  the target is a commit, branch, index, or working tree;
- the request, issue, plan, specification, or acceptance criteria that
  authorize the change;
- repository guidance and relevant architectural or operational constraints;
- generated, vendored, unrelated, or pre-existing changes that are outside the
  review target; and
- checks already reported by the implementer.

Treat reported checks as unverified evidence until their output is reproducible
or supported by trusted CI. Keep the review target limited to its declared diff.
Checks may create expected ephemeral outputs while preserving tracked source
and pre-existing state.

Complete this step when another reviewer could reconstruct the same diff and
name the authority against which it will be judged.

## 2. Build the contract matrix

Translate the authority into testable obligations. Include:

- required behavior and explicit acceptance criteria;
- invariants such as authorization, privacy, compatibility, and data safety;
- requested exclusions and scope limits;
- failure, recovery, and rollback behavior where material; and
- documentation, migration, or operational obligations.

Map every obligation to its intended implementation and strongest available
evidence. Mark missing, contradictory, or unverifiable obligations and name
the evidence or decision needed to resolve them.

Complete this step when every requirement is mapped to code and evidence, or is
explicitly marked missing, conflicting, or blocked.

## 3. Run deterministic evidence first

Discover the repository's own validation path before inventing commands. Run
the narrowest relevant checks, then the highest practical integrated check:

- reproduction or acceptance tests for changed behavior;
- existing unit, integration, contract, and end-to-end tests;
- type checking, compilation, linting, formatting, or schema validation;
- static security or dependency checks already used by the repository;
- migration, rollback, compatibility, or data-integrity checks when applicable;
- build, packaging, startup, or smoke checks at the changed boundary.

Record exact commands, exit results, and material output. Distinguish:

- **passed:** executed successfully against the review target;
- **failed:** executed and produced a relevant failure;
- **not run:** available but not executed, with the reason;
- **unavailable:** no credible check or environment exists.

A newly written test counts as evidence when it exercises the requirement, can
fail for the relevant defect, and derives its expectation independently of the
implementation.

Complete this step when every relevant repository check is run or its absence
is accounted for.

## 4. Review through two independent lenses

Perform separate passes so contract coverage and implementation plausibility
each receive an independent judgment.

### Contract pass

Check that the change:

- implements every required behavior;
- keeps product behavior and refactors within the authorized scope;
- preserves explicit exclusions and authority boundaries;
- handles named failure and recovery paths; and
- updates affected contracts, tests, documentation, and operations together.

### Engineering pass

Trace changed control and data flow. Look for:

- incorrect conditions, edge cases, error handling, and cleanup;
- authorization bypasses, unsafe trust boundaries, or information disclosure;
- invalid state transitions, partial writes, stale reads, and retry behavior;
- concurrency, ordering, idempotency, and compatibility failures;
- misleading tests, unreachable validation, or assertions that prove too little;
- maintainability problems that create a concrete correctness or support risk.

Read [risk-lenses.md](references/risk-lenses.md) only when the diff touches one
of its specialized boundaries.

When delegation is available and independent review is proportionate, use a
fresh verifier who did not implement the change. Whether verification is
performed by one or more agents, deterministic evidence remains the primary
oracle.

Complete this step when both passes cover every changed boundary and every
contract obligation.

## 5. Prove each finding

Report a finding only when it has:

1. a precise changed location;
2. a triggering input, state, sequence, or deployment condition;
3. an observable consequence;
4. evidence that the reviewed change causes or fails to prevent it; and
5. a minimal remediation direction.

Rank severity by realistic impact and likelihood, not by stylistic preference.
Separate blocking defects from non-blocking observations. If a concern cannot
be demonstrated from code, execution, or a named invariant, label it as an
open question.

Complete this step when every finding is reproducible or logically traceable
and speculative findings have been removed or downgraded.

## 6. Issue the verdict

Use one verdict:

- **Pass:** the contract is covered and relevant checks pass.
- **Pass with observations:** no material defect remains, but useful
  non-blocking notes exist.
- **Changes required:** one or more demonstrated defects or unmet obligations
  block acceptance.
- **Blocked:** the target, contract, environment, or evidence is insufficient
  to decide.

Return:

```text
Verdict: <pass | pass with observations | changes required | blocked>
Scope: <base, target, diff, and authority reviewed>
Findings: <ordered by severity, or none>
Contract coverage: <met, missing, conflicting, or unverifiable obligations>
Evidence: <commands and material results>
Residual risk: <not-run checks and remaining uncertainty>
```

State exactly what was verified, with which evidence, and what remains outside
that evidence.

Complete this step when the verdict follows from the contract matrix, findings,
recorded checks, and residual risk without relying on unstated assumptions.
