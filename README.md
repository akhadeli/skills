# Skills

Skills I use to give coding agents better ways to plan, delegate, verify, and
finish real work.

## Available skills

| Skill | ID | Purpose |
| --- | --- | --- |
| [Implementation Planning](skills/implementation-planning/SKILL.md) | `implementation-planning` | Turns substantial repository changes into code-grounded plans with bounded issues, dependency edges, validation gates, and an execution handoff. |
| [Dynamic Workflows](skills/dynamic-workflows/SKILL.md) | `dynamic-workflows` | Coordinates complex work with right-sized delegation, bounded convergence, proportional verification, and explicit joins. |
| [Change Verification](skills/change-verification/SKILL.md) | `change-verification` | Independently checks a change against its contract, exact diff, repository checks, and concrete engineering risks. |
| [Systematic Debugging](skills/systematic-debugging/SKILL.md) | `systematic-debugging` | Diagnoses failures through reproducible oracles, fault localization, competing hypotheses, and falsifying experiments. |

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

### Implementation Planning

Use `$implementation-planning` when a substantial change needs to be grounded
in the current repository and decomposed into an execution-ready plan.

```text
Use $implementation-planning to plan this migration. Ground the target in the
current code, define bounded issues and dependencies, and finish with an
execution handoff.
```

When implementation is authorized, the resulting handoff can be passed to
`$dynamic-workflows` for adaptive execution.

### Change Verification

Use `$change-verification` for a read-only acceptance review of a completed
change, diff, or pull request.

```text
Use $change-verification to review this change against the issue and repository
checks. Report only evidence-backed findings and issue a clear verdict.
```

### Systematic Debugging

Use `$systematic-debugging` when the cause of a failure is unknown and repeated
fix attempts would be guesswork.

```text
Use $systematic-debugging to reproduce and localize this failure, test competing
hypotheses, and establish the root cause. Diagnose only; do not implement a fix.
```

### Dynamic Workflows

Use `$dynamic-workflows` when a task is large enough to benefit from multiple
agents working with clear ownership and an explicit integration step. It is
particularly useful for dependency-aware implementation plans, parallel
research or code changes, competing approaches, and independent verification.

For example:

```text
Use $dynamic-workflows to execute this implementation plan. Separate
independent work, define ownership, join the results, and verify the integrated
outcome.
```

_Inspired by Claude Code's
[`ultracode` and Dynamic Workflows](https://claude.com/blog/introducing-dynamic-workflows-in-claude-code),
but not a reimplementation of them. This skill provides portable orchestration
guidance for agent runtimes with delegation support; it does not reproduce
Claude Code's workflow runtime or generated workflow scripts._

## Contributing

Issues and pull requests are welcome. Keep proposed skills focused, portable,
and explicit about when they should be used.

## License

[MIT](LICENSE)
