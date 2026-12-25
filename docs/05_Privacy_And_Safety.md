# Privacy and safety

## What is sent

- eXe Agent sends nothing to us or to anybody else. There is no eXe server, no account and no telemetry.
- What your AI reads through eXe Agent, for example a Blueprint or a picture of your game, goes to the provider of your AI, just like the files it reads by itself. The terms of that provider apply.

## What runs

- The plugin listens only on your own computer (127.0.0.1) and only for programs that know a password it makes up anew at every start of the editor.
- The plugin starts no other program. Your AI client starts the small script `exe_bridge.py` of the plugin with the Python that comes with Unreal; it passes the calls of the AI to the open editor.
- You can switch the connection off under **Editor Preferences > Plugins > eXe Agent**. Restore points, play tests and X-ray still work then.

## What your AI may do

Scripts of the AI can do what you can do in Unreal's Python console: change and delete assets and files. That is why every step is a restore point.

- **Claude Code** asks before it uses the tools, unless you allow it for good there.
- **Codex:** Connect allows the tools for this project, because Codex would ask before every single step. To make it ask, write `default_tools_approval_mode = "prompt"` in `.codex/config.toml`.

Use version control for every project you work on with an AI.

## What is written

| Where | What |
|---|---|
| `Saved/ExeAgent` in your project | restore points, pictures, a copy of configuration files from before Connect changed them |
| `ExeTests` in your project | play tests, when you or your AI make some |
| The configuration of your AI in the project folder and the guide in `.claude/skills` or `.agents/skills` | only when you press Connect |
| `%LOCALAPPDATA%\eXeAgent` | small files with which your AI finds the open editor |
| The configuration of Claude Desktop | only when you press Connect there |

Nothing of eXe Agent is in your packaged game.
