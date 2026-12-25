# Taking changes back

Every step of the AI that changes something is a restore point. This also works after saving, deleting, a crash or a restart of the editor. What you change and save yourself is recorded, too, unless you switch it off.

## In the window

1. Open **Tools > eXe Agent**, tab **Restore points**. The newest is on top.
2. **What changed** shows the differences.
3. **Take back to here** brings the project back to how it was before this point. It also takes back everything after it, and asks once more before it starts.

Taking back is itself a restore point, so you can undo the undo.

Or tell your AI: "Take back your last change."

## Your own work

Changes you make in other assets in the meantime stay. If your changes are in the same assets, you are told before anything is overwritten.

The same goes for several AI chats that work in one project. "Take back your last change" takes back the last change of the chat you say it to, not what another chat did since. After a restart of your AI client the chat counts as a new one. It then tells you the number of the restore point instead of taking it back by itself.

## Limits

- **It is no replacement for version control.** Use Git or Perforce as before.
- The copies are in `Saved/ExeAgent/rewind` of your project. If you delete this folder, the restore points are gone.
- The oldest points go when they use more than 4 GB together. You can change that under **Editor Preferences > Plugins > eXe Agent**.
- Changes in a level that was never saved under a name cannot be taken back.
- When a part cannot be taken back, the window says which one and why.
