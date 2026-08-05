# Find EverMind Skills

An agent skill for discovering, evaluating, installing, and managing skills
from the EverMind skill hub.

## Repository Layout

```text
.
├── skills/
│   └── find-evermind-skills/
│       ├── SKILL.md
│       └── agents/
│           └── openai.yaml
├── README.md
├── LICENSE
└── ...
```

## Installation

Install `find-evermind-skills` into the current project:

```bash
npx @everme/cli skill install OiAnthony/find-evermind-skills -y
```

To install it globally:

```bash
npx @everme/cli skill install OiAnthony/find-evermind-skills --global -y
```

## Requirements

- Node.js with `npx`
- Network access to the EverMind skill hub
- An agent that supports the `SKILL.md` format

## Usage

Invoke the installed skill explicitly:

```text
Use $find-evermind-skills to find and evaluate a suitable skill for React performance.
```

The skill uses non-interactive, machine-readable CLI commands such as:

```bash
npx @everme/cli skill browse "react performance" --json --no-prompt
npx @everme/cli skill info "<id-or-name>" --format json --no-prompt
```

Installing a recommended skill remains an explicit user decision.

## Scope

The skill contains instructions for an agent. It does not bundle, mirror, or
endorse skills returned by the EverMind skill hub.

For background on the hub's curation and evaluation model, see
[Skill Hub: a measured foundation for community-powered agents](https://evermind.ai/blogs/skill-hub-a-measured-foundation-for-community-powered-agents).

## License

[MIT](LICENSE)
