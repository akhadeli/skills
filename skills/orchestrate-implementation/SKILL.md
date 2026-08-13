---
name: orchestrate-implementation
description: Run a bounded implementation from contract through focused proof, frozen review, and a final gate.
disable-model-invocation: true
---

# Orchestrate Implementation

Run one scoped code change to convergence. Keep planning, implementation,
diagnosis, review, and stopping inside one loop so each stage answers to the
same contract.

## Working terms

- **Contract:** the outcome, boundaries, receipts, risks, and authority for the
  current change.
- **Receipt:** evidence that supports a completion or correctness claim.
- **Red:** a required receipt fails, is unstable, or did not actually execute.
- **Freeze:** a fixed base and exact change snapshot used for review.
- **Finding:** a change-caused, reproducible defect or binding-rule violation.

## 1. Establish the contract

Read the request, repository instructions, task artifact, relevant code, and
validation entry points. Let the repository supply language, architecture, and
command details rather than copying them into the plan.

Write the working contract:

```text
Outcome: <observable behavior that must change>
Boundaries: <included and excluded scope>
Receipts: <evidence required for each material claim>
Risks: <the few failure areas that deserve attention>
Authority: <editing, delegation, external-write, and escalation limits>
```

Turn an informal request into acceptance criteria without inventing adjacent
requirements. Preserve unrelated work. Treat public contracts, persisted data,
security boundaries, and intentional reference divergence as escalation points
when repository instructions or the user require that.

**Complete when:** the outcome is observable, exclusions and authority are
explicit, and every required behavior has a proposed receipt.

## 2. Plan the gates

Use this plan unless the repository defines a stricter one:

```text
1. Contract
2. Bounded implementation
3. Focused proof
4. Frozen review
5. Accepted revisions
6. Final gate
7. Ready
```

Keep at most one gate in progress. Detail the current gate and its next handoff;
leave speculative branches undecided until evidence reaches them. Select
reviewers after the diff exposes its real risks, not before implementation.

When delegation is authorized, give one implementer ownership of the bounded
delta. Keep immediate blockers with the orchestrator. Later reviewers are
read-only and have disjoint lenses. Without delegation authority, perform the
same gates locally.

**Complete when:** the current gate, its owner, its completion criterion, and
the next required receipt are known.

## 3. Implement the bounded delta

Build the smallest complete behavior that satisfies the contract. Reuse the
repository's concepts and boundaries. Add an abstraction when it makes a
current invariant explicit or serves multiple concrete uses already in scope.

Keep one implementation owner through correction rounds. Give that owner the
contract, relevant context, required receipts, exclusions, and return condition.
Route newly discovered adjacent work to a follow-up unless the contract cannot
be satisfied without it.

**Complete when:** the in-scope behavior is implemented, the delta is coherent,
and it is ready for its focused receipts.

## 4. Prove with receipts

Run the smallest checks that can catch realistic regressions in the changed
behavior. Confirm that each intended test actually executes and proves the
claim its name makes. Prefer deterministic state, barriers, clocks, and fixtures
over timing luck.

When practical and safely isolated, kill-test a new regression receipt by
restoring the defect in a disposable copy or controlled mutation. Confirm the
receipt goes red with the original symptom, then confirm the exact working
snapshot is restored before continuing.

When a receipt is red:

1. Name the failed claim.
2. Classify the cause as implementation, receipt, or environment.
3. Make one bounded correction through the implementation owner.
4. Re-run that receipt before advancing.

Keep review and broad gates off a known-red snapshot.

**Complete when:** every contract receipt is green, stable enough for its risk,
and recorded with its exact command or evidence.

## 5. Freeze the review target

Record the base, changed files, and exact commit or diff identity. Pause writes
while reviewers inspect it. Give every reviewer the same contract and frozen
snapshot.

**Complete when:** the review boundary is reproducible and all review work
targets that boundary.

## 6. Review by risk

Use the smallest review set justified by the delta, normally one to four
independent lenses. Assign each reviewer a concrete risk such as lifecycle,
concurrency, recovery, public contracts, security, or whole-delta simplicity.
Ask for findings first and permit zero findings.

A finding qualifies only when the reviewer establishes:

1. the changed line or hunk;
2. the triggering input, state, or sequence;
3. the observable impact or violated binding rule;
4. the surrounding code and tests that confirm rather than disprove it; and
5. a task-scale correction direction.

The orchestrator adjudicates every candidate against the contract and evidence.
Accept proven in-scope defects. Record disputed items as decisions or residual
risks. Route preferences, hypothetical concerns, and adjacent improvements
outside the current correction list.

**Complete when:** every candidate has an evidence-backed disposition and the
accepted correction list is finite and explicit.

## 7. Converge

Send one consolidated correction request to the implementation owner. Name each
accepted finding, required behavior, receipt, and boundary. After correction,
run affected receipts, freeze a new snapshot, and re-review only behavior the
revision could have changed.

Default each coherent stage to one broad review wave and one consolidated
correction round. Classify each review result immediately:

- **Blocker:** violates the current contract; correct it in this stage.
- **Evidence gap:** strengthen only the receipt needed to prove the claim.
- **Follow-up:** record the out-of-contract improvement and keep converging.

Start another broad review wave only when the correction changes the design or
crosses a public API, persisted-state, wire-format, or security boundary.
Otherwise keep unchanged areas settled and re-review only the changed risks.

Every additional cycle requires a red receipt or accepted finding. If a cycle
does not reduce uncertainty or accepted blockers, pause and surface the missing
decision before adding architecture, scope, or agents.

**Complete when:** the latest frozen snapshot has no accepted blocking findings.

## 8. Run the final gate and stop

Run the repository-required final checks on the frozen result. Inspect the final
diff and working state for unexplained or unrelated changes. Keep commits,
pushes, pull requests, merges, releases, and other external writes behind their
explicit authorization boundaries.

The implementation is ready when:

- the contract's observable behavior is present;
- every required receipt is green;
- no accepted blocking finding remains on the final snapshot;
- required repository gates pass or their exact blocker is reported; and
- scope, escalation, and authorization conditions are satisfied.

Report the outcome, changed scope, receipts, and residual risks. Stop the loop;
further improvement becomes a separately authorized follow-up.
