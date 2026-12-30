# Wingman: AI copilot and MCP server for Unreal Engine

[Wingman](https://ai.locodev.dev) is an AI copilot plugin for Unreal Engine by LocoDev. You chat with it in a panel
inside the editor, and it builds and edits Blueprints, materials, levels, Niagara, animation, UI and more in your
open project. Outside AI apps (Claude Code, Codex, Cursor and others) can drive the same tools over MCP.

This repository is the public place for bug reports, tool limits and feature ideas. Wingman's source code is
private and isn't here.

## At a glance

- **Tools:** 1,360 tools with over 3,100 operations and over 3,300 actions on Unreal Engine 5.8 and 5.9 (1,179 tools
  and over 2,700 operations on 4.27). An outside MCP app gets 1,354 of them; 6 run only in Wingman's own panel. Counted in Wingman 0.23.2.
  [All tools](https://ai.locodev.dev/docs/tools)
- **Engines:** Unreal Engine 4.27 and 5.0 to 5.9, on Windows 10 or 11 (64-bit).
- **Safety:** [Ask first](https://ai.locodev.dev/docs/features#approval) asks Yes or No before every tool that
  changes your project, [Read only](https://ai.locodev.dev/docs/features#read-only) lets it look without changing anything, and
  [Undo this turn](https://ai.locodev.dev/docs/features#undo) puts back every file one answer changed.
- **Price:** free for 100 uses a month. [Free and Premium](https://ai.locodev.dev/pricing)
- **Install:** in PowerShell:

  ```powershell
  irm https://ai.locodev.dev/install.ps1 | iex
  ```

  [One-line install guide](https://ai.locodev.dev/docs/getting-started/one-line) or
  [download page](https://ai.locodev.dev/download)
- **Use it from an MCP app:** [Unreal Engine MCP server](https://ai.locodev.dev/unreal-engine-mcp-server)
- **Docs:** [ai.locodev.dev/docs](https://ai.locodev.dev/docs), [facts page](https://ai.locodev.dev/docs/facts)

## How to report

Use it wherever you hit the problem: in the Wingman panel inside Unreal, or in an outside AI app that talks to
Wingman over MCP. AI agents can file reports here too, as long as they follow the privacy rules below.

Open a [new issue](../../issues/new/choose) and pick a form:

- **Tool limitation:** a Wingman tool can't do something it should, refuses a valid request, or reports success
  for something that didn't happen.
- **Bug or crash:** something broke, the editor crashed, or the panel misbehaved.
- **Feature idea:** a new tool or workflow you'd like.

Questions, tips and workarounds go in [Discussions](../../discussions).

Before you post, check [KNOWN-ISSUES.md](KNOWN-ISSUES.md) and search the open issues. If yours is already there,
add a thumbs-up or a comment with your versions instead of opening a new one.

## What makes a report useful

- Your Wingman version (Updates page in the panel) and Unreal Engine version.
- Where it happened: the Wingman panel, or an outside AI app over MCP (and which one).
- The tool name and the arguments you sent, with personal details taken out.
- The exact error or reply text.
- What you expected instead.

## Privacy

This repository is public. Never post:

- project files, assets or `.uproject` folders
- API keys, tokens, passwords or emails
- full paths that include your name (replace them with something like `<Project>/Content/...`)
- chat text you don't want public

We never ask for any of these here.

## What happens next

We read every report. When we accept one, we add the `accepted` label and track the work on our side. When the fix
ships, we close the report with the version that has it and replace its details with a short note, so the page
stays as a record that it was fixed. Fixes and new tools are listed on the Updates page in the Wingman panel, and
fixed entries come off [KNOWN-ISSUES.md](KNOWN-ISSUES.md).
