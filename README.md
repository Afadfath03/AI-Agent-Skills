# AI Agent Skills

A collection of reusable `SKILL.md` packages for AI coding agents (Claude Code, Cursor, GitHub Copilot, Codex CLI, Gemini CLI, and other agents supporting the open `SKILL.md` format).

## Skills

| Skill | Description |
| --- | --- |
| [media-renamer](skills/media-renamer/SKILL.md) | Renames media files, subtitles, and folders using placeholder templates with metadata tokens. Supports dry-run previews, conflict abort & rollback, multi-unit trees, franchise grouping, `ffprobe` quality detection, and ISO 639-2 subtitle naming. |

## Structure

```text
skills/
└── <skill-name>/
    └── SKILL.md
```

## Usage

Copy any folder under `skills/` into your agent's skills directory (for example, `~/.claude/skills/`, `~/.agents/skills/`, or your project's `.claude/skills/`).
