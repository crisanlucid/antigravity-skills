# plan-mode-guard

A Google Antigravity Skill that adds a toggleable read-only
planning mode — so your agent never touches your codebase
before you're ready.

## The Problem

Antigravity has a native `/planning` command that handles
plan-first workflows well. But it relies on the agent's
judgment to not write files during planning.

This skill adds one thing: a hard write-lock at the tool
level. The agent physically cannot modify files until
you toggle it off. No judgment calls. No accidents.

## The Fix

This skill intercepts the `/plan-mode` command and enforces
a strict read-only mode at the tool level, blocking
`write_to_file`, `replace_file_content`, and
`multi_replace_file_content` until you explicitly disable it.

The agent also appends a status banner to every response
so you always know which mode is active.

## Install

Copy the skill folder into your Antigravity skills directory:

```bash
cp -r plan-mode-guard ~/.gemini/antigravity/skills/
```

Restart Antigravity or reload your workspace.

## Usage

| Command      | Effect                                     |
| ------------ | ------------------------------------------ |
| `/plan-mode` | Toggles Plan Mode on/off                   |
| Any message  | Agent shows current mode in every response |

## State

Mode is persisted in:
