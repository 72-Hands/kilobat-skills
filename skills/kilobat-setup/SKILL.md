---
name: kilobat-setup
description: Install or update the Kilobat CLI on macOS, connect MCP or verify first use.
---

# Set up Kilobat

Check macOS 14 or newer and run `command -v kilobat` and `kilobat --version` on the intended Mac. Ask before installing or updating. Use `brew install seifip/kilobat/kilobat` for the CLI.

MCP is optional. Check existing entries before adding one with `codex mcp add kilobat -- kilobat mcp` or `claude mcp add kilobat -- kilobat mcp` when requested.

Run `kilobat conditions --json` and `kilobat diagnose --json`. History stays on the Mac unless shared. Agent results go to the AI client. History needs the running app. Filtering also needs Pro and macOS approval. Leave settings unchanged during setup.
