# Skills

Skills I use to give coding agents better ways to plan, delegate, verify, and
finish real work.

## Available skills

| Skill | Purpose |
| --- | --- |
| [Dynamic Workflows](skills/dynamic-workflows/SKILL.md) | Coordinates complex work with bounded delegation, adaptive execution waves, explicit joins, and independent verification. |

## Install

Install all skills from this repository:

```sh
npx skills add akhadeli/skills
```

Install only Dynamic Workflows:

```sh
npx skills add akhadeli/skills --skill dynamic-workflows
```

Preview the skills exposed by the repository:

```sh
npx skills add akhadeli/skills --list
```

## Usage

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
