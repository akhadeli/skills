---
name: babysit-pr
description: Monitor a pull request through review and CI, verify findings, address authorized in-scope failures, and report when the current head is ready. Use when the user asks to monitor, watch, follow, or babysit a PR; do not use merely to summarize or review a PR once.
---

# Babysit PR

Own the monitoring loop until the latest commit is ready, the requested stop
condition is reached, or a decision needs the user. Review bots are useful
signals, not authorities.

## 1. Establish the monitoring contract

Resolve the PR, repository, base branch, current head SHA, latest push time,
required checks, review sources, and requested disposition. Distinguish:

- **monitor only:** report new actionable state without changing code;
- **fix and update:** address verified, in-scope findings on the PR branch; and
- **merge when green:** merge only when the user explicitly included this
  disposition and all repository requirements are satisfied.

Do not infer permission to merge, close, rewrite history, or expand scope from
the word “babysit.”

## 2. Watch current state

Prefer a harness or provider wait mechanism that wakes on meaningful PR state.
Otherwise poll checks, reviews, and comments at a reasonable cadence. Anchor
each cycle to the latest head SHA and push time.

Act only on checks and feedback that apply to the latest push. Ignore
superseded runs and stale line references. Re-read unresolved feedback after a
new push only when the provider marks it current or the concern still applies
to the new source.

Keep an eye on base-branch movement. Rebase or update the branch only when it is
needed, repository practice supports it, and the user authorized the required
history change.

## 3. Verify before acting

For every failure or review comment:

1. inspect the exact check log, source location, and current code;
2. reproduce or trace the concern when practical;
3. classify it as a real PR defect, repository failure, infrastructure flake,
   stale result, or false positive;
4. fix only real, in-scope shortcomings when code changes are authorized;
5. run focused verification before updating the PR; and
6. reply with a concise written reason when dismissing a false positive.

Do not let review feedback turn the PR into a broader cleanup. Route adjacent
improvements to follow-up work unless the original goal cannot be met without
them.

When posting on the user's behalf, identify the agent truthfully. Use a neutral
format such as:

```markdown
[MODEL-SLUG] AGENT RESPONSE

<Evidence-backed response>
```

Never claim to be the user. Resolve a thread only after the concern is fixed or
the written disposition is posted. Attach screenshots or recordings when they
materially improve review evidence.

## 4. Handle exceptional state

- Distinguish product failures from known infrastructure flakes; do not change
  code to appease an unrelated transient failure.
- If another PR makes this one obsolete, stop and report it. Ask before closing
  unless closure was explicitly authorized.
- If a required check cannot run, state the blocker and the exact external
  condition needed to continue.
- If the latest push introduces new failures, continue from the new head rather
  than relying on earlier green results.

## 5. Stop cleanly

Stay quiet when nothing has changed; do not post filler comments. Stop when the
latest head has all required checks green, no current actionable review
feedback remains, and any required approvals are present.

If merging was explicitly requested, verify the head SHA and repository merge
requirements immediately before merging. Otherwise report that the PR is ready
and leave it open. Return the PR URL, final head SHA, checks and reviews
observed, changes made, unresolved risks, and final disposition.
