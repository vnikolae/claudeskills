# claudeskills

Personal collection of [Claude Code](https://claude.com/claude-code) skills.

## Skills

| Skill | Purpose |
|---|---|
| [`youtube-notes-to-repo/`](youtube-notes-to-repo/) | Take a YouTube URL, transcribe it, turn it into a structured markdown note, and push it to [`mynotes`](https://github.com/vnikolae/mynotes). |

## Installation

Each subdirectory is a self-contained skill in Claude Code's standard format (a `SKILL.md` with YAML frontmatter). To install one locally:

```bash
mkdir -p ~/.claude/skills/<skill-name>
cp <skill-name>/SKILL.md ~/.claude/skills/<skill-name>/SKILL.md
```

Start a new Claude Code session and the skill becomes available — invoke it by slash command (`/<skill-name>`) or let it trigger automatically on matching prompts.
