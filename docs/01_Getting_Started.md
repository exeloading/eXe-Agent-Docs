# Getting started

## What you need

- Windows 64-bit
- Unreal Engine 5.8 or 5.9. Each engine version has its own package; Fab gives you the right one.
- An AI client on the same computer: **Claude Code** or **Codex**, signed in with your own account. The provider of your AI bills its use, not we.
- For C++ work: the Visual Studio tools that your Unreal Engine version requires.

You do not need to install Python or Node.js. eXe Agent uses the Python that comes with Unreal.

## 1. Install

1. Add eXe Agent to your engine from the Fab library.
2. Open your project. Under **Edit > Plugins**, search for **eXe Agent**, tick it and restart the editor.

Unreal switches on three of its own plugins with it: Python Editor Script Plugin, Editor Scripting Utilities and Enhanced Input. Epic marks the first two as beta.

## 2. Connect your AI

The window **eXe Agent** opens by itself the first time. Later you find it under **Tools > eXe Agent**.

1. In the tab **Connect**, press **Connect** next to your AI.
2. The line under its name tells you what to do next. Usually: start your AI in the project folder, the one with the `.uproject` file.
3. The AI asks once whether it may use eXe Agent or whether you trust the folder. Allow it.

**What Connect does:** it writes one entry into the configuration of your AI for this project and puts a short guide for the AI into the project folder. Everything else in the file stays as it is. **Remove** takes both out again.

| AI | Configuration | Guide |
|---|---|---|
| Claude Code | `.mcp.json` in the project folder | `.claude/skills/unreal-editor` |
| Codex | `.codex/config.toml` in the project folder | `.agents/skills/unreal-editor` |

The window also has a Connect button for Claude Desktop, Cursor, VS Code and Gemini CLI. It writes their configuration, but we have not tested working with them yet. If you use one of them, tell us on Discord how it went.

For any other client that can start a local MCP server, use **Copy entry** under **Another AI client**.

## 3. First tasks

Leave the editor open, start your AI in the project folder and try:

> Give me an overview of this project.

> Play the open level for ten seconds and tell me what happens.

> Give the player a dash on Q with a cooldown of two seconds, show the cooldown on the screen, and prove in the running game that both work.

You can watch in the editor. The tab **Activity** shows each step with the script and the full answer, and **Stop** ends what is running.

## Update and remove

- **After an update of the plugin or a change of the engine version** the window may say **out of date** next to your AI. Press **Update**.
- **Before you uninstall**, press **Remove** next to every connected AI. Then untick the plugin. You can delete `Saved/ExeAgent` in your project; the restore points are in there.
