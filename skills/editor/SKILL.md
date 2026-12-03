---
name: editor
description: >-
  Understand, generate, and edit footage with Dex Editor (the local Diffusion
  Studio fork) through its `dex` MCP tools: analyze video/audio/images,
  generate them with AI, and compose video compositions. Use for any media
  analysis, media generation, or video editing task.
---

Dex Editor serves its tools over MCP while it is open, as the server `dex`
(`http://127.0.0.1:3275/mcp`). The old `dapi` CLI is gone; don't install or
call it.

1. Read `~/Documents/projects/dex-editor/docs/skills/editor.md` and follow it. It
   links to the tool and JSX references and examples next to it. Read those
   docs, never edit them.
2. Use the `dex` tools it names. Where a page gives a `diffusion` shell command,
   use the matching `dex` tool.

If the `dex` tools are missing, ask the user to open Dex Editor, turn this agent
on under Settings > MCP & CLI, and start a new session. Don't launch the app
yourself. If the docs folder is missing, the fork isn't on this machine: say so.

- `listen` runs on a Diffusion Studio account, which the fork doesn't use. Work
  from `transcribe` and `waveform`, and say what you couldn't hear.
- Some `generate` models cost money and the app asks the user first. Prefer the
  free ones (`codex-image`, the `mac-*` tools) unless the user asks otherwise.
