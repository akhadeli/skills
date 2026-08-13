---
name: file-pr
description: Open a concise, review-ready pull request whose diff, title, description, checks, and publication state match the user's goal and the repository's conventions. Use when the user asks to file, open, create, or publish a PR; continue with $babysit-pr only when monitoring is also requested.
---

# File PR

Publish the smallest coherent pull request that explains why the change matters.
Treat opening the PR as an external write: perform it only when the user asked
to create or publish a PR.

## 1. Establish the target

Identify the repository, current branch, remote, and intended base branch.
Inspect repository instructions plus recently merged PRs and relevant Git
history for title, body, label, and draft conventions.

Before publishing:

- fetch the remote state needed for an accurate comparison;
- check whether the branch already has an open or closed PR;
- inspect the complete branch diff against the current remote base;
- confirm every changed file belongs to the user's original goal;
- preserve unrelated working-tree changes and exclude unintended files; and
- run the repository's focused checks, recording failures honestly.

Do not silently rewrite history, rebase, force-push, change the base, or close an
existing PR. If stale history or an existing PR changes the safe next action,
report it and obtain any authority that the original request did not provide.

## 2. Write the title

Follow the repository's established title convention because PR titles often
become merge commits or changelog entries. Prefer a concise, human-readable
outcome over an implementation label.

```text
Weak:   perf(server): negotiate permessage-deflate on the websocket
Strong: perf(server): cut websocket frame size by 70% with compression
```

Use measured numbers only when there is a reproducible receipt. Otherwise state
the concrete behavior or user benefit without inventing precision.

## 3. Write the description

Lead with the problem in the language of the user's request, then explain the
solution briefly. Do not open with a file-by-file implementation inventory.

Use the repository template when one exists. Otherwise keep this shape:

```markdown
## Problem
<What was wrong or missing, and why it mattered.>

## Solution
<How the change resolves the problem at the behavioral level.>

## Verification
- `<exact check>`
- <manual or runtime evidence, if applicable>

## Notes
<Known limitation, migration, screenshot, or follow-up only when material.>
```

Attach screenshots or recordings when they make a visual change easier to
review. State failed or unavailable checks; never imply they passed. If the
repository or user requires agent attribution, add a short truthful footer with
the actual harness and model; never guess or impersonate a person.

## 4. Publish and report

Open a ready-for-review PR rather than a draft so configured review automation
runs, unless the user or repository explicitly requires a draft. Do not merge
the PR as part of filing it.

Return the PR URL, base and head branches, publication state, checks run, and
any material caveat. If the user also asked to monitor, watch, or babysit the
PR, continue with `$babysit-pr`.
