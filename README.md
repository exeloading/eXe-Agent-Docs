# eXe Agent

Your AI writes Blueprints and C++. eXe Agent lets it find out whether they work: it plays your game with real keys and clicks, sees the picture, reads which Blueprint nodes ran, and takes everything back when the result is not what you wanted.

You bring the AI you already use. eXe Agent has no account, no server and no running costs.

| | |
|---|---|
| Version | 1.0.0 |
| Unreal Engine | 5.8 (tested with 5.8.4) and 5.9 (tested with 5.9.0) |
| Platform | Windows 64-bit, editor only |
| AI | Claude Code or Codex, with your own account there |

## Start in three steps

1. **Install** eXe Agent from Fab into your engine, open your project, tick **eXe Agent** under **Edit > Plugins** and restart the editor.
2. **Connect:** open **Tools > eXe Agent** and press **Connect** next to your AI.
3. **Ask:** start your AI in the project folder, the one with the `.uproject` file, and try: `Play the open level for ten seconds and tell me what happens.`

More in [Getting started](docs/01_Getting_Started.md).

## Documentation

1. [Getting started](docs/01_Getting_Started.md): install, connect, first tasks
2. [What your AI can do](docs/02_What_Your_AI_Can_Do.md): the eight tools and good ways to ask
3. [Play tests and X-ray](docs/03_Play_Tests_And_Xray.md): also without an AI
4. [Taking changes back](docs/04_Taking_Changes_Back.md): restore points and their limits
5. [Privacy and safety](docs/05_Privacy_And_Safety.md): what runs, what is sent, what is written
6. [Problems and answers](docs/06_Problems_And_Answers.md): troubleshooting and FAQ
7. [Known limits and changelog](docs/07_Known_Limits_And_Changelog.md)

## Support

- Discord: [discord.gg/ebW7kKCC25](https://discord.gg/ebW7kKCC25)
- Email: [exeagent.support@gmail.com](mailto:exeagent.support@gmail.com)

eXe Agent is sold on Fab under the Fab Standard License. A few source files contain adapted parts of open-source projects; their licenses are in `THIRD_PARTY_NOTICES.md` in the plugin folder.

Copyright (c) 2026-2027 eXe.Loading. All rights reserved.
