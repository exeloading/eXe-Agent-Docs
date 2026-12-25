# Known limits and changelog

## Known limits

- Windows 64-bit only, Unreal Engine 5.8 and 5.9 only.
- Tested with Claude Code and Codex. The Connect buttons for Claude Desktop, Cursor, VS Code and Gemini CLI write the configuration, but we have not tested working with them yet.
- eXe Agent uses engine plugins that Epic marks as beta (Python Editor Script Plugin, Editor Scripting Utilities) and, on 5.9, experimental Blueprint tools. A future engine version may need an update of eXe Agent.
- Animation graphs can only be written as text in Unreal Engine 5.9.
- Sound, video, web requests and online services need the game to run in real time. The AI can do that, but time does not stand still then.
- Restore points are no replacement for version control, see [Taking changes back](04_Taking_Changes_Back.md).

## Changelog

### 1.0.0

First release, for Unreal Engine 5.8 and 5.9.
