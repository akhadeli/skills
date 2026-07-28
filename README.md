# Agent Skills

A public collection of reusable skills for AI coding agents. Skills follow the
open [Agent Skills specification](https://agentskills.io/specification) and are
installable with the [skills CLI](https://skills.sh/docs).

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

Install it globally for Codex:

```sh
npx skills add akhadeli/skills --skill dynamic-workflows --agent codex --global
```

Preview the skills exposed by the repository:

```sh
npx skills add akhadeli/skills --list
```

Replace `akhadeli/skills` in these commands if the repository is published
under a different GitHub owner or name.

## Use

After installation, ask your agent to use `$dynamic-workflows` for a substantial
task that benefits from delegation, dependency-aware execution, or independent
verification.

## Repository layout

```text
skills/
  dynamic-workflows/
    SKILL.md
    agents/
      openai.yaml
```

Each skill is self-contained under `skills/<skill-name>/`. `SKILL.md` is the
portable definition; provider-specific metadata is optional and kept in
subdirectories such as `agents/`.

## Trust and safety

Read a skill's `SKILL.md` and inspect any bundled scripts before installing it.
Dynamic Workflows currently contains instructions and metadata only; it does
not bundle executable scripts.

## Contributing

Keep skills focused, portable, and explicit about when they should trigger.
Every new skill must include a valid `SKILL.md` whose `name` matches its
directory.

## License

[MIT](LICENSE)
