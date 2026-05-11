# Agent Skills

Collection of agent skills for AI coding assistants.

## Installation

Install skills via the `skills` CLI:

```bash
npx skills add https://github.com/barddoo/agent-skills --skill zig-best-practices
# or
bunx skills add https://github.com/barddoo/agent-skills --skill zig-best-practices
```

This installs the skill into your agent's skills directory automatically (OpenCode, Claude Code, and
other compatible agents).

## Available Skills

| Skill                | Description                                                     |
| -------------------- | --------------------------------------------------------------- |
| `zig-best-practices` | Zig 0.16.0+ best practices for safe, performant, idiomatic code |

## Formatting

This project uses [dprint](https://dprint.dev/) for formatting Markdown, JSON, TOML, and TypeScript
files.

Install dprint:

```bash
# MacOS
brew install dprint

# Shell (Mac, Linux, WSL):
curl -fsSL https://dprint.dev/install.sh | sh
```

Format all files:

```bash
dprint fmt
```

Check formatting without modifying:

```bash
dprint check
```

Run `dprint fmt` after editing any `.md` file to keep consistent formatting.
