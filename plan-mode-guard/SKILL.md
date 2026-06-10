---
name: plan-mode
description: |
  Custom plan-mode toggle skill. Intercepts the "/plan-mode" command
  and enforces a strict read-only planning mode when enabled.
---

# Plan Mode Toggle

This skill enforces a toggleable "Plan Mode" behavior
based on the `/plan-mode` command.

## How it Works

1. **Detection**: On every user prompt, check if the user's
   message is exactly `/plan-mode` or starts with `/plan-mode`.

2. **State Toggle**: If the `/plan-mode` command is detected:
   - Check if `~/.gemini/antigravity/scratch/plan_mode.json` exists.
   - If it does **not** exist, **create it** with default state:

```json
{ "enabled": false }
```

- If the file exists but is empty or corrupt, reset it to `{ "enabled": false }`.
- Read the current `enabled` value.
- Toggle it (`enabled = !enabled`).
- Write the new state back to the file.
- Inform the user of the new status.

3. **Status Banner**: At the very end of **every single response**,
   append a banner showing the current state:
   - `Plan Mode: Enabled` (if enabled is true)
   - `Plan Mode: Disabled` (if enabled is false)

4. **Behavior Enforcement**:
   - **When Plan Mode is Enabled**:
     - You **MUST NOT** modify any code files.
     - Do not call `write_to_file`, `replace_file_content`,
       `multi_replace_file_content`, or any command that writes files.
     - Restricted to **Read-Only / Research / Planning** actions only
       (read files, list directories, grep, manage tasks,
       implementation plans, walkthroughs, checklists).
   - **When Plan Mode is Disabled**:
     - Full freedom to edit files, write code, and run commands normally.
