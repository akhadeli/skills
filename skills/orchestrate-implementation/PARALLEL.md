# Parallel implementation

Use this branch only when more than one bounded contract can advance
independently. A lane is one contract with one implementation owner.

## Plan the lanes

Write this matrix before delegation:

```text
Lane: <owned contract>
Needs: <settled prerequisites>
Owns: <exclusive files, components, or artifacts>
Avoids: <shared and adjacent scope>
Must remain true: <behavior other lanes cannot change>
Proof: <completion evidence>
Capability: <assigned tier and promotion trigger>
Integrates: <order and owner>
```

Run lanes together only when:

- their prerequisites are settled;
- their ownership does not overlap; and
- each lane's `Must remain true` statements still hold after the others land.

Make shared contracts and integration seams serial prerequisites or integration
lanes. Start with two or three lanes. Add another only when ownership remains
clear and one primary reviewer is available for each frozen lane.

**Complete when:** every lane has a complete matrix row and the integration
order has one owner.

## Run and review

Run the gates in `SKILL.md` separately for each lane. Keep one gate in progress
per lane and one implementation owner through its correction rounds. Reduce
active lanes when frozen reviews begin to queue.

When a lane's base moves, apply the stale-freeze rule in step 5 of `SKILL.md`.

**Complete when:** every lane meets the readiness criteria in step 8 of
`SKILL.md` on its current base.

## Integrate

Integrate ready lanes in dependency order. Treat conflict resolution, new glue,
or changed behavior as a bounded integration delta with one owner, proof,
freeze, and review.

Run cross-lane receipts and one broad repository gate on the combined snapshot.
Repeat that gate per lane only when repository policy requires it.

**Complete when:** every lane remains ready, any integration delta has
converged, and the combined receipts and repository gate are green.
