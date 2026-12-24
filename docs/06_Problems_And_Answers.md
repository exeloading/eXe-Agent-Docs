# Problems and answers

## When something does not work

| What you see | What helps |
|---|---|
| **Tools > eXe Agent** is missing | Tick **eXe Agent** under **Edit > Plugins** and restart the editor. |
| The AI does not know eXe Agent | Start it in the project folder, the one with the `.uproject` file, and allow the server `exe` when it asks. In Claude Code, `/mcp` shows the connection. |
| "The editor is not running" | Open the project in Unreal. The connection comes back by itself; you do not have to restart the AI. |
| "A window blocks the editor" | A window in Unreal waits for an answer. The AI sees its buttons and can press one, or you do it. |
| **out of date** next to your AI | The plugin was moved or the engine changed. Press **Update**. |
| **its configuration file has an error** | The configuration of your AI is not valid, so eXe Agent did not touch it. The window names the file and the reason. Correct it and try again. |
| "No port could be opened" | Another program uses the ports. Set another **First Port** under **Editor Preferences > Plugins > eXe Agent** and restart the editor. |
| A full build is needed | New C++ classes, functions or properties for Blueprints cannot be added while the editor runs. The answer has the exact commands. |

For help on [Discord](https://discord.gg/ebW7kKCC25), tell us your engine version, your AI client and the full answer from the tab **Activity**. **Copy** copies it. Check that nothing private is in it before you post it.

## FAQ

**Does eXe Agent cost anything after the purchase?**
Not from us. Your AI is billed by its provider under your own plan.

**Unreal Engine 5.9 has free AI tools of its own. Why eXe Agent?**
Epic's tools let an AI change many things in the editor, and eXe Agent uses them too. eXe Agent adds what comes after: playing the real game and measuring the result, seeing which Blueprint nodes ran, and taking changes back even after saving, deleting, a crash or a restart.

**Is there a chat window in Unreal?**
No. You talk to the AI in its own program. The window in Unreal shows what the AI does and lets you stop it and take changes back.

**Does it work with Blueprint-only projects?**
Yes.

**Can I use it without an AI?**
Yes: restore points, play tests, X-ray, project overview and unused assets.

**Can I work in the editor while the AI works?**
Yes. The AI works in the editor you have open, and you see every change at once. Avoid editing the same asset at the same moment.

**Can I open several projects at once?**
Yes. Start your AI in the folder of the project it should work on.

**Does it work on macOS or Linux?**
No, only on Windows 64-bit.

**Can the AI finish every task?**
No. The result depends on the AI model and the task. eXe Agent shows what was measured, so you can see what works and what does not.

**Which license do I need, Personal or Professional?**
That follows Fab's rules for the Standard License and depends on your revenue. Both contain the same plugin.
