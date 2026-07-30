# Specialized Verification Lenses

Read only the sections matching boundaries changed by the review target. These
questions supplement the repository's own contracts, checks, and
domain-specific expertise.

## Authorization and trust boundaries

- Identify every caller, identity, role, tenant, and resource boundary.
- Verify authorization at the server-side action or data boundary as well as
  relevant navigation and presentation boundaries.
- Test ownership and cross-tenant cases, including identifiers supplied by the
  caller.
- Trace secrets, personal data, and sensitive errors through logs, events,
  caches, analytics, and responses.
- Check deny, expiry, revocation, and partial-authentication paths.

Strong evidence includes negative authorization tests, policy tests, request
traces, and repository security checks.

## Data, schema, and migrations

- Check old application/new schema and new application/old schema
  compatibility when deployment can overlap.
- Prove constraints, defaults, nullability, backfills, and conversions against
  representative existing data.
- Verify retry safety, partial failure, uniqueness, ordering, and transaction
  boundaries.
- Define rollback or forward recovery explicitly for destructive migrations.
- Reconcile reads and writes during expand, migrate, verify, and contract
  phases.

Strong evidence includes migration tests, dry runs, invariant queries, dual
version tests, and recovery rehearsal.

## Concurrency and distributed state

- Identify the linearization point or source of truth for each transition.
- Test duplicate, concurrent, reordered, delayed, and retried operations.
- Check idempotency key scope, timeout ambiguity, lease expiry, and stale
  workers.
- Trace partial success across queues, databases, caches, and external calls.
- Verify reconciliation and observability for states that cannot be made
  atomic.

Strong evidence includes controlled interleavings, retry tests, invariant
checks, and failure injection.

## Public contracts and compatibility

- Compare request, response, event, schema, CLI, and configuration contracts
  before and after the change.
- Check omitted, unknown, old, and future fields and consumers on different
  release versions.
- Verify deprecation behavior and generated clients or artifacts.
- Distinguish source, binary, wire, and behavioral compatibility.

Strong evidence includes contract tests, consumer tests, schema compatibility
checks, and mixed-version smoke tests.

## Performance and resource behavior

- Name the workload and service-level threshold that matter.
- Compare like-for-like baselines with warmup and repeated measurements.
- Inspect tail latency, throughput, allocation, query count, payload size, and
  resource saturation as applicable.
- Check whether the change moves cost to another service or asynchronous path.
- Use microbenchmarks as local evidence and end-to-end measurements for
  system-level impact.

Strong evidence includes reproducible benchmarks, profiles, query plans, load
tests, and production-like traces.

## User interface and accessibility

- Verify the complete task with keyboard, focus, loading, empty, error, and
  permission states.
- Check semantic labels, announcements, contrast, target size, and focus
  restoration for changed interactions.
- Test responsive behavior, content growth, and the happy-path presentation.
- Ensure destructive, delayed, and irreversible actions communicate state and
  recovery.

Strong evidence includes interaction tests, accessibility tooling, keyboard
walkthroughs, and viewport checks.
