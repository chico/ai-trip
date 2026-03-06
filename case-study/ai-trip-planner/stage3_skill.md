# Stage 3 — Installed skill (portable)

## Goal

Package the templates into a “skill” folder so multiple AI tools can load it consistently.

## Skill layout

- `skills/ai-trip-planner/`
  - `system.md`
  - `templates/`
  - `examples/`
  - `skill.json`

## Why this matters

- Prompts become reusable assets (not one-off chats)
- Same workflow works across tools (Cursor, Claude Code, Codex, OpenCode, Gemini CLI)
- Easy to version, share, and improve

## Install mechanism

Run:

```bash
npm run install:skills
```

It symlinks every folder under `skills/*` into each tool’s global skills directory.

