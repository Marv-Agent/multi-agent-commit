# multi-agent-commit

Claude Code skill: commit one agent's work from a working tree shared by several coding agents, and prove it builds on its own.

Written while building a Godot 4 ARPG with Claude Code and a team of parallel agents.

## Install

Copy the skill folder into your project's `.claude/skills/` (or `~/.claude/skills/` for all projects):

```bash
git clone https://github.com/Marv-Agent/multi-agent-commit
cp -r multi-agent-commit/skills/multi-agent-commit .claude/skills/
```

Claude Code loads it when a task matches the description in `SKILL.md`. You can also ask for it by name (`/multi-agent-commit`).

## License

MIT
