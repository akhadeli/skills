# Branch-Specific Debugging Techniques

Read only the section matching the observed failure. Use each technique to
produce or falsify a hypothesis, not as a checklist to run blindly.

## Intermittent and flaky failures

- Capture seeds, clocks, locale, timezone, scheduling, order, retries, shared
  state, and environment for failing and passing runs.
- Repeat under controlled conditions and report a failure rate with sample
  count.
- Randomize or fix test order to distinguish pollution from intrinsic
  nondeterminism.
- Replace sleeps with observation of the real readiness or completion
  condition.
- Stress the suspected race or resource boundary, then reduce the timing window.

State confidence from the observed sample size and failure rate; absence in a
few runs is weak evidence.

## Performance regressions

- Define the workload, metric, percentile, baseline revision, and acceptable
  variance before profiling.
- Separate latency, throughput, CPU, memory, allocation, I/O, network, lock
  contention, and downstream wait time.
- Warm up runtimes and caches; repeat measurements and preserve distributions.
- Profile before optimizing, then show that the changed hotspot explains the
  end-to-end regression.
- Check algorithmic scaling across several input sizes.

## Concurrency and distributed failures

- Draw the event order across processes, queues, stores, and retries.
- Identify ownership, source of truth, idempotency boundary, and the intended
  linearization point.
- Add correlation identifiers and capture the first divergent event.
- Exercise duplicate, lost, delayed, and reordered messages plus timeout-after-
  success ambiguity.
- Use controlled barriers, fault injection, or deterministic schedulers where
  available.

## Data and state failures

- Preserve a minimal sanitized failing record or invariant query.
- Compare schema, defaults, encoding, collation, timezone, and application
  versions.
- Trace the record's lifecycle through creation, transformation, storage,
  caching, and read models.
- Check partial migrations, legacy rows, retries, and backfills.
- Diagnose on a safe copy when inspection or repair could alter evidence.

## External integrations

- Capture the exact request, response, status, timing, retry, and provider
  correlation identifier without exposing secrets.
- Compare against the provider contract and a known-good request.
- Separate local construction, transport, remote processing, and response
  interpretation.
- Preserve evidence from the real boundary before reproducing with a stable
  stub.
- Treat transient provider recovery as symptom disappearance and continue
  causal localization.
