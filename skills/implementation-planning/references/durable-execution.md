# Durable execution planning

Read this reference only when the planned implementation will span multiple
sessions, agents, branches, or pull requests and must survive interruption.
This defines the control-plane information a plan must expose; the executor
decides how to dispatch work.

## Persistent state

Choose one authoritative ledger that records each issue:

```text
id
status: pending | active | blocked | completed
depends_on
attempt
owner
branch_or_workspace
base_revision
head_revision
validation_evidence
review_evidence
blocker
timestamps
```

The ledger can be a tracker, database, or repository file. Assign one control
plane as its writer. Workers return evidence and do not race to update shared
execution state.

## Transition contract

- `pending → active`: dependencies are complete, ownership is isolated, and
  baseline evidence is recorded.
- `active → blocked`: the exact external condition, attempted evidence, owner,
  and unblock condition are recorded.
- `active → completed`: acceptance passes against the exact reviewed revision,
  required validation is recorded, and the integrated join remains green.
- `blocked → active`: the unblock condition is proven and the execution base is
  refreshed.
- `completed → active`: a regression or invalidated dependency starts a new
  attempt without erasing prior evidence.

## Branch and review policy

Record, rather than assume:

- whether each issue requires an isolated branch, workspace, or pull request;
- the integration owner for shared contracts;
- required independent review;
- merge order and head-revision protection;
- branch cleanup and recovery behavior; and
- external actions that still require human approval.

Keep repository-provider commands out of the core plan unless the selected
provider is known. Express the invariant—for example, “merge only the reviewed
revision”—then add the exact provider command in project-specific execution
notes.

## Join audit

At each wave join, require the executor to prove:

- every active issue is accounted for;
- completed dependencies match the revisions consumers used;
- parallel diffs do not conflict in owned state;
- shared contracts are integrated before downstream work advances;
- validation evidence belongs to the exact integrated revision; and
- the newly runnable frontier is derived from ledger state.

## Plan readiness

The durable branch is ready only when interruption after any issue leaves
enough recorded state for a fresh executor to identify the objective, current
frontier, ownership, exact evidence, and next safe action without reconstructing
the run from conversation history.
