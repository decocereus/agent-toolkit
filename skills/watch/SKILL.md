---
name: watch
description: >-
  Watch and understand footage with Dex Editor (the local Diffusion Studio
  fork) through its `dex` MCP tools: answer questions about a video or audio
  file, summarize it, find scenes and moments, pull quotes, and describe what
  happens and when. Use whenever the user asks what's in a piece of footage,
  wants a summary or recap, wants to locate a moment ("where does X happen",
  "find the scene where..."), or needs a claim about a video or audio file
  checked.
---

Dex Editor serves its tools over MCP while it is open, as the server `dex`
(`http://127.0.0.1:3275/mcp`). The old `dapi` CLI is gone; don't install or
call it.

1. Read `~/Documents/projects/dex-editor/docs/skills/watch.md` and follow it. It
   links to the tool and JSX references and examples next to it. Read those
   docs, never edit them.
2. Use the `dex` tools it names. Where a page gives a `diffusion` shell command,
   use the matching `dex` tool.

If the `dex` tools are missing, ask the user to open Dex Editor, turn this agent
on under Settings > MCP & CLI, and start a new session. Don't launch the app
yourself. If the docs folder is missing, the fork isn't on this machine: say so.

- `listen` runs on a Diffusion Studio account, which the fork doesn't use. Work
  from `transcribe` and `waveform`, and say what you couldn't hear.
