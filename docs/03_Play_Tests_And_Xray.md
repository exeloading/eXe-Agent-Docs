# Play tests and X-ray

Both are in the window **eXe Agent**, tab **Tools**, and work without an AI.

## Play tests

A play test is a short script that plays your game and checks what happens. All scripts in the folder `ExeTests` of your project appear in the list.

1. Open the level you want to test.
2. Press **Create an example** if you have no test yet. It writes `ExeTests/player_walks.py`.
3. Press **Run**. The game starts, the script plays, the game ends, and the result shows each check with the expected and the measured value.

```python
game.hold("W", 1.0)
exe.expect("the character walks", game.pawn.speed, ">= 300")
game.press("SpaceBar")
exe.expect("the character jumps", game.pawn.velocity.z, "> 100")
game.look("in the air")
```

| Command | What it does |
|---|---|
| `game.press("E")` | presses a key |
| `game.hold("W", 1.0)` | holds a key for one second of game time |
| `game.click("Start")` | clicks a widget, by its name or its text |
| `game.walk_to("Door_A")` | walks to an actor |
| `game.until(lambda: condition, timeout=3)` | lets the game run until the condition is true, at most three seconds |
| `game.actor("Door_A").get("OpenAngle")` | reads a value |
| `game.look("caption")` | takes a picture |
| `exe.expect(what, measured, expected)` | a check: a value, `">= 89"` or `"85..95"` |

You do not have to write tests yourself. Ask your AI for one.

## X-ray

After the game was played, **X-ray of the last play session** shows for each Blueprint of your project which of its events and functions ran, how often, and which never did. That is often the fastest way to see why something does not happen: an event that never ran was never called.

Your AI can go deeper and see for one Blueprint every node that ran and where the flow stopped.

## Project overview and unused assets

- **Project overview** shows maps, game modes, Blueprints, C++, plugins and settings on one page.
- **Unused assets** lists assets that nothing else in the project uses, the biggest first. Nothing is deleted. Assets that are only loaded by name in code can be in the list, so check before you delete.
