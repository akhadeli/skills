---
name: systematic-debugging
description: Diagnose software failures through reproducible oracles, fault localization, competing hypotheses, falsifying experiments, and causal proof. Use when bugs, crashes, failing tests, flaky behavior, performance regressions, planning, or verification are blocked by an unknown root cause; implement fixes only when requested.
---

# Systematic Debugging

Turn a symptom into a supported causal explanation before changing production
code. Prefer a few discriminating experiments over repeated repair attempts.

Respect the requested authority boundary. A diagnosis request ends with the
root cause and remediation options; a fix request continues through repair and
regression proof.

## 1. Define the failure oracle

Capture:

- expected and observed behavior;
- the exact environment, revision, inputs, state, and sequence;
- frequency, timing, and first known occurrence;
- the smallest available command or interaction that exposes the symptom; and
- a binary or quantitative signal that distinguishes failure from success.

Reproduce the failure before editing code. An unreproduced failure remains
unconfirmed while evidence is preserved and observability improves. Record
whether the issue is deterministic, intermittent, environment-specific, or
currently unconfirmed.

Complete this step when there is a repeatable oracle, or a precise blocked
statement naming what evidence is missing.

## 2. Minimize and localize

Reduce the reproducer while preserving the failure:

- shrink inputs, state, timing, and dependent services;
- compare a working and failing case;
- identify the first boundary where actual state diverges from expected state;
- trace backward through callers, data producers, state transitions, and
  configuration;
- use logs, traces, breakpoints, history, bisection, or targeted probes where
  they produce discriminating evidence.

Treat the crash site, failing assertion, and last edited file as observations.
Follow the causal chain to the earliest incorrect assumption, transition, or
value that explains the symptom.

Read [debugging-techniques.md](references/debugging-techniques.md) only for the
matching branch: intermittent, performance, concurrency, data, or external
integration failures.

Complete this step when the remaining search area is small and justified by
observed evidence.

## 3. Maintain a hypothesis ledger

Write at least two plausible hypotheses unless the evidence already proves a
single mechanical cause. For each hypothesis record:

```text
Hypothesis:
Supporting evidence:
Contradicting evidence:
Predicted observation:
Falsifying experiment:
Status: live | weakened | eliminated | supported
```

Rank hypotheses by explanatory power, not ease of editing. Include
configuration, state, timing, dependency, and environment causes when the
evidence permits them.

Complete this step when every live hypothesis predicts an observation that
distinguishes it from the alternatives.

## 4. Run falsifying experiments

Test one variable or boundary at a time. Prefer experiments that can eliminate
multiple hypotheses:

- inspect the same value before and after a suspected boundary;
- substitute a known-good input, dependency, revision, or configuration;
- disable or isolate one path without changing unrelated behavior;
- add temporary observability at the earliest unexplained transition;
- use repository tests and real runtime behavior as external oracles.

Record the setup, prediction, result, and effect on the ledger. Revert temporary
instrumentation outside an authorized fix. Remove investigation-owned state and
preserve pre-existing user work.

Validate self-generated expectations against the product contract, an
independent implementation, trusted fixtures, or observed behavior. Additional
attempts strengthen evidence only when they introduce a discriminating
experiment or clearer oracle.

Complete this step when one hypothesis explains all material observations and
alternatives are falsified, or when the investigation is explicitly blocked.

## 5. Establish the causal chain

State the root cause as a mechanism:

```text
Under <preconditions>, <earliest incorrect state or assumption>
causes <intermediate propagation>, which produces <observed failure>.
```

Confirm it with a controlled intervention or a prediction that is then
observed. Distinguish:

- root cause from trigger;
- trigger from exposed symptom;
- contributing conditions from necessary conditions; and
- direct evidence from inference.

If the evidence supports only a likely cause, say so and identify the experiment
needed for confirmation.

Complete this step when the mechanism predicts both the failure and a
corresponding success case.

## 6. Repair only when authorized

When a fix is requested:

1. make the smallest change that breaks the causal chain;
2. keep the patch focused on the demonstrated mechanism;
3. add a regression test at the highest practical contract boundary;
4. demonstrate that the test detects the pre-fix behavior, using the original
   failing baseline or a safe equivalent;
5. verify the original reproduction and relevant broader checks; and
6. remove temporary probes unless they provide intentional ongoing
   observability.

If the minimal repair exposes a broader contract or architecture decision,
surface that decision before expanding the patch.

Complete this step when the original oracle passes, the regression test proves
the defect, and proportionate integrated checks pass.

## 7. Report the evidence

Return:

```text
Status: diagnosed | fixed | blocked
Symptom and reproduction:
Root cause:
Causal evidence:
Experiments and eliminated hypotheses:
Change and regression proof: <if authorized>
Validation:
Remaining uncertainty:
```

Preserve the shortest evidence chain that lets another engineer reproduce the
failure, understand the cause, and verify the conclusion.

Complete this step when every reported conclusion is traceable to the oracle,
experiments, causal mechanism, and stated remaining uncertainty.
