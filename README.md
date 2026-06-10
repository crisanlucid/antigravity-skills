# 🚀 antigravity-skills

A growing collection of custom Google Antigravity Skills —
built by a developer, for developers who ship with AI agents.

## Why This Exists

Google Antigravity is powerful. But out of the box,
agents can be a little too eager — writing code before
you've reviewed the plan, or executing on an accidental
chat message.

These Skills add guardrails, human-in-the-loop controls,
and workflow improvements on top of Antigravity's
native capabilities.

## Skills

| Skill                                | Description                                                                         | Status   |
| ------------------------------------ | ----------------------------------------------------------------------------------- | -------- |
| [plan-mode-guard](./plan-mode-guard) | Forces plan-first execution. Agent never writes code without explicit confirmation. | ✅ Ready |

> More skills coming. Watch the repo to stay updated.

## How to Install a Skill

1. Copy the skill folder into your Antigravity skills directory:

```bash
cp -r plan-mode-guard ~/.gemini/antigravity/skills/
```

2. Restart Antigravity or reload your workspace.

3. The skill activates automatically when relevant —
   no manual trigger needed.

## Author

**Lucian Crisan** — Fullstack Developer transitioning into AI Engineering.

[![GitHub](https://img.shields.io/badge/GitHub-crisanlucid-black?logo=github)](https://github.com/crisanlucid)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Lucian%20Crisan-blue?logo=linkedin)](https://linkedin.com/in/crisanlucid)

## License

MIT
