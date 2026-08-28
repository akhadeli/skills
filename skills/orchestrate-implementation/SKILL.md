---
name: orchestrate-implementation
description: Run implementation from a consumer outcome through vertical integration, risk-based proof, convergent review, and a final gate.
disable-model-invocation: true
---

# Orchestrate Implementation

Run one bounded change, or several independent changes, to convergence. Keep
the work tied to an observable consumer outcome and a complete delivery path.

## Working terms

- **Contract:** the outcome, boundaries, receipts, risks, and authority for the
  current change.
- **Consumer path:** the supported entry point through production behavior to
  an observable result.
- **Receipt:** evidence that supports a completion or correctness claim.
- **Red:** a required receipt fails, is unstable, or did not actually execute.
- **Freeze:** a fixed base and exact change snapshot used for review.
- **Finding:** a change-caused, reproducible defect or binding-rule violation.
- **Authority envelope:** the standing actions, external side effects, limits,
  and escalation triggers granted for the work.

## 1. Establish the contract

Read the request, repository instructions, task artifact, relevant code, and
validation entry points. Let the repository supply language, architecture, and
command details rather than copying them into the plan.

Write the working contract:

```text
Outcome: <observable behavior that must change>
Consumer path: <supported entry point through the behavior to its result>
Boundaries: <included and excluded scope>
Receipts: <evidence required for each material claim>
Risks: <the few failure areas that deserve attention>
Authority: <standing actions, external side effects, limits, and escalation triggers>
```

Build the authority envelope from the broadest standing authority supported by
the user, repository, and established project environment. Decide and act
inside it without confirmation. A new vendor or service, spending path, data
recipient, persistent account or organization setting, infrastructure
resource, or publication surface expands authority; obtain approval before its
first side effect. Escalate only a concrete next action, and consolidate
foreseeable expansions into one request. Delegation inherits the envelope and
cannot widen it.

Turn an informal request into acceptance criteria without inventing adjacent
requirements. An internal prerequisite names the consumer-facing change it
unblocks. Preserve unrelated work. Treat public contracts, persisted data,
security boundaries, and intentional reference divergence as escalation points
when repository instructions or the user require that.

**Complete when:** the outcome and consumer path are observable, exclusions and
authority are explicit, and every material risk has a proposed receipt.

## 2. Plan the gates

Use this plan unless the repository defines a stricter one:

```text
1. Contract
2. Vertical implementation
3. Integration checkpoint
4. Focused proof
5. Frozen review
6. Accepted revisions
7. Final gate
8. Ready
```

Keep at most one gate in progress. Detail its next handoff; leave speculative
branches undecided until evidence reaches them. Select reviewers after the diff
exposes its real risks, not before implementation.

When delegation is authorized, give one implementer ownership of each bounded
delta. Keep immediate blockers with the orchestrator. Later reviewers are
read-only and have disjoint lenses. Without delegation authority, perform the
same gates locally. Keep every lane inside the authority envelope.

When more than one independent contract could advance at once, read
[`PARALLEL.md`](PARALLEL.md) before delegation. Otherwise stay on this
single-change path.

### Route capability

Follow repository or user model policy. Otherwise use a strong reasoning tier
for orchestration, architecture, security-sensitive work, and review. Use the
normal tier for bounded code, tests, and documentation. Promote implementation
that crosses subsystems or owns concurrency, lifecycle, recovery, or protocol
behavior. Use the highest tier only for a persistent blocker with a red receipt
or a missing design decision; return to the normal tier after it is resolved.

**Complete when:** the current gate, owner, completion criterion, and next
receipt are known.

## 3. Implement the vertical delta

Build the smallest complete behavior that satisfies the contract through the
supported consumer path. Reuse the repository's concepts and boundaries. Pair
an injected capability with a shipped default when consumers need one to use
the path. Add an abstraction when it makes a current invariant explicit or
serves multiple concrete uses already in scope.

Keep one implementation owner through correction rounds. Give the owner the
contract, context, receipts, exclusions, and return condition. Send new shared
work to the orchestrator. Send adjacent work to a follow-up unless the contract
depends on it.

**Complete when:** the in-scope behavior is implemented, integrated through the
claimed path, and ready for its focused receipts.

## 4. Prove with receipts

Run the smallest checks that can catch realistic regressions in the changed
behavior. Confirm that each intended test actually executes and proves the
claim its name makes. Increase proof for persistence, concurrency,
authentication, secrets, recovery, wire formats, and public API changes. Keep
routine proof routine; mutation tables, frozen hashes, and duplicated prose do
not improve a claim by themselves. Prefer deterministic state, barriers,
clocks, and fixtures over timing luck.

Kill-test a regression receipt only when the task fixes a reproduced defect,
the mutation is local and reversible, and existing evidence would not otherwise
show that the receipt catches the defect. Make the receipt go red with the
original symptom, then restore the exact working snapshot before continuing.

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

When the base moves, compare the delta and contract with the frozen target. If
either changed or a receipt may no longer hold, rerun the affected proof, freeze
again, and review the changed risks. Otherwise record the new identity and run
the final gate without another broad review.

**Complete when:** the review boundary is reproducible and all review work
targets that boundary.

## 6. Review by risk

Review from the consumer path inward: supported entry point, integration, then
internals. Use one primary reviewer for the frozen delta. Add a reviewer only for a
distinct risk the primary review does not cover, such as lifecycle, concurrency,
recovery, public contracts, or security. Give each reviewer one concrete risk,
ask for findings first, and permit zero findings.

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

Use completion language precisely: **implemented** exists behind its owning
boundary; **integrated** is reached by the complete path; **consumer-ready** is
usable through the supported entry point without missing infrastructure; and
**verified** has passed release-level proof and review.

For a multi-package phase, reach feature freeze before broad architecture,
public API, security, compatibility, documentation, and usability audits. Run
those final audits sequentially, consolidate their corrections, and recheck
only changed risks.

Run the repository-required final checks on the frozen result. Inspect the final
diff and working state for unexplained or unrelated changes. Keep commits,
pushes, pull requests, merges, releases, and other external writes inside the
authority envelope; escalate only a concrete expansion.

The implementation is ready when:

- the contract's observable behavior is present;
- every required receipt is green;
- no accepted blocking finding remains on the final snapshot;
- required repository gates pass or their exact blocker is reported; and
- scope, escalation, and authorization conditions are satisfied.

For a parallel run, complete the integration steps in `PARALLEL.md` before
claiming the delivery is ready.

Report the outcome, changed scope, receipts, and residual risks. Stop the loop;
further improvement becomes a separately authorized follow-up.
