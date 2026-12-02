---
name: fallback
description: Use the linked workspace’s saved Revell memories during an outage, or restore live delivery after recovery.
---

Use the current agent’s workspace. The saved file is `.rose-quartz/rosestone-ink.md`. If it is empty, stop. Compare the tenant ID on the first line of `.rose-quartz/ink-owner` with `REVELL_TENANT_ID` from this workspace’s `.ruby-rosetta` locally. Stop if either is missing, the IDs differ, or the snapshot or its directory is a symbolic link. Keep credentials and memory text private.

Preserve an independent `AGENTS.md` or `AGENTS.override.md`. If either prevents activation, tell the human. Otherwise link the workspace’s `AGENTS.md` to `.rose-quartz/rosestone-ink.md`. Use a relative symbolic link on Linux or macOS and an NTFS hard link on Windows. If the exact link already exists, keep it. Codex can read it on its next instruction load.

When the human requests live delivery again, remove only the verified link (the exact relative target on Linux or macOS, or the same file identity on Windows). Keep the memory file.
