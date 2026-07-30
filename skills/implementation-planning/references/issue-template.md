# Issue contract template

Use one contract per reviewable issue. Write outcomes and acceptance criteria
in observable terms; keep implementation notes detailed enough to prevent
architectural rediscovery.

## <ID> — <Outcome-oriented title>

**Status:** Pending | Ready | Blocked  
**Depends on:** <issue IDs or none>  
**Size:** S | M | Split  
**Owner:** <role or unassigned>

### Problem

State the current behavior and why it blocks the parent outcome. Cite the
evidence that establishes the problem.

### Outcome

Describe the single observable behavior or contract this issue delivers.

### Scope and ownership

**Owns**

- `<paths, modules, schemas, interfaces, or workflows>`

**Excludes**

- `<nearby behavior owned by another issue>`

Name the single writer when this issue changes a shared contract. List expected
consumers without assigning their changes here.

### Implementation contract

- Current code anchors and symbols
- Contract, schema, route, or state-transition changes
- Compatibility or migration order
- Authorization and failure behavior
- Integration expectations for downstream issues

Code anchors guide near-term execution; the behavioral contract remains
authoritative if paths drift.

### Acceptance criteria

- [ ] One externally observable or mechanically verifiable result
- [ ] Relevant invariants remain enforced
- [ ] Failure and compatibility behavior is covered
- [ ] Documentation or operational evidence is updated when the truth changes

Replace these prompts with criteria specific enough to judge pass or fail.
Split the issue when independently meaningful acceptance outcomes can land
separately.

### Validation

**Baseline**

```text
<focused checks to run before editing>
```

**Focused**

```text
<tests for this issue>
```

**Integrated**

```text
<package, build, migration, or wave checks>
```

### Recovery

State rollback, forward repair, or why ordinary revert is sufficient.

### Parent

Link the initiative, specification, or parent plan.

## Slicing rules

- Prefer a tracer-bullet slice that crosses the necessary layers and can be
  demonstrated or verified independently.
- Create a foundation issue only when it produces a testable contract required
  by multiple slices.
- Use expand–migrate–verify–contract for wide schema, route, protocol, or
  runtime replacements.
- Keep mechanical migrations in reviewable batches while preserving a working
  system at each merge.
- Represent true blockers as dependency edges and keep independent work
  parallel even when it appears in the same document.
- Split an issue before execution when its owned state, acceptance boundary, or
  rollback strategy cannot be stated singularly.
