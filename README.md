# Find EverMind Skills

An agent skill for finding, evaluating, and installing skills from the [EverMind skill hub](https://evermind.ai/).

## Install

Install it in the current project:

```bash
npx skills add OiAnthony/find-evermind-skills -y
```

Or install it globally:

```bash
npx skills add OiAnthony/find-evermind-skills --global -y
```

## Use

Ask your agent to find a skill for a specific task:

```text
Find and compare EverMind skills for React performance optimization.
```

The agent will search the hub, inspect relevant candidates, compare quality and safety metadata, and return a short ranked list with install commands.

It will not install a recommended skill unless you explicitly ask it to.

## Requirements

- Node.js 22.20 or later for `npx skills`
- Network access to GitHub and the EverMind skill hub
- An agent that supports the `SKILL.md` format

## License

[MIT](LICENSE)
