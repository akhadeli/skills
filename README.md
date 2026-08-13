# Skills

Skills I use to give coding agents better ways to plan, delegate, verify, and
finish real work.

## Available skills

| Skill | ID | Purpose |
| --- | --- | --- |
| [Orchestrate Implementation](skills/orchestrate-implementation/SKILL.md) | `orchestrate-implementation` | Runs a bounded implementation from contract through focused proof, frozen review, and a final gate. |
| [File PR](skills/file-pr/SKILL.md) | `file-pr` | Opens a focused, review-ready pull request with a repository-native title, concise rationale, and honest verification. |
| [Babysit PR](skills/babysit-pr/SKILL.md) | `babysit-pr` | Monitors a pull request's current head through reviews and CI, acts only on verified findings, and stops at the requested disposition. |

## Install

Open the interactive installer and choose the skills and agents you want:

```sh
npx skills add akhadeli/skills
```

To preselect a skill, use its ID from the table above:

```sh
npx skills add akhadeli/skills --skill <skill-id>
```

Repeat `--skill` to select more than one.

Preview the skills exposed by the repository:

```sh
npx skills add akhadeli/skills --list
```

## Usage

### Orchestrate Implementation

Use `$orchestrate-implementation` to run a scoped code change through one
convergent loop: contract, implementation, focused proof, frozen review,
accepted corrections, and final gate.

```text
Use $orchestrate-implementation to deliver this change through focused
implementation, frozen review, and a final gate.
```

### File PR

Use `$file-pr` when the current branch is ready to become a concise,
review-ready pull request.

```text
Use $file-pr to inspect this branch against the current base, run the focused
checks, and open a ready-for-review PR that explains the problem and solution.
```

### Babysit PR

Use `$babysit-pr` when an existing pull request should be monitored through
review and CI. State whether it is monitor-only, may fix and update the branch,
or may merge when green.

```text
Use $babysit-pr to fix verified in-scope findings on this PR and monitor its
latest head until required checks and reviews are green. Do not merge it.
```

## Contributing

Issues and pull requests are welcome. Keep proposed skills focused, portable,
and explicit about when they should be used.

## License

[MIT](LICENSE)
