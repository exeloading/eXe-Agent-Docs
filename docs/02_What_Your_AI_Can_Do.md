# What your AI can do

You talk to your AI in its own program, in your own words. You never have to name a tool; the AI picks them.

| Tool | What it is good for |
|---|---|
| `status` | What is going on in the editor, and an overview of the whole project. Also when a window blocks the editor or the editor is closed. |
| `run` | A script that does a whole feature in one step: Blueprints with their graphs, widgets, levels, materials, input, data. It compiles, saves and reports. |
| `play` | Plays the real game: keys, mouse, clicks on buttons, waiting for conditions, measuring, pictures. |
| `look` | Pictures of the level, the running game, an asset or an actor, from several sides at once. |
| `find` | Searches names and contents: assets, Blueprint nodes, levels, and the C++ and Python functions of your engine version. |
| `read` | Any asset as compact text: Blueprints with graphs, widgets, materials, tables, maps. |
| `undo` | Lists what was changed and takes it back. |
| `build` | Compiles C++ with Live Coding when that is enough, and gives the exact commands when a full build is needed. |

## Game time stands still while the AI thinks

When the AI plays, the game only moves inside its commands. Between them it stands still, so the AI can look at one moment as long as it needs. In the game window this looks like short bursts of play.

## Good ways to ask

- **Say what should be true at the end**, not only what to build: "... and prove in the running game that the door opens within one second."
- **Give a bug as you see it:** "The door in the arena does not open. Find out why and fix it."
- **Ask for a test you can repeat:** "Write a play test for the dash." The AI puts it into `ExeTests`, and you can run it later without an AI, see [Play tests](03_Play_Tests_And_Xray.md).
- **Take something back:** "Take back everything you did in the last hour."

A check that passed is a measurement of this one situation. It does not prove that the feature works everywhere, so play important things yourself.

## C++

Your AI edits the source files with its own tools. `build` compiles them while the editor is open when Live Coding is enough. New classes, functions or properties for Blueprints need a full build: the editor saves and closes, and the AI runs the build and opens the project again with the commands it was given.

## Epic's own AI tools

Unreal Engine 5.9 brings many free AI tools. eXe Agent does not replace them; your AI can call them through eXe Agent when they are switched on. On 5.9, Blueprint graphs are written through Epic's experimental plugin **BlueprintToolsets**. If it is switched off, your AI tells you how to switch it on.
