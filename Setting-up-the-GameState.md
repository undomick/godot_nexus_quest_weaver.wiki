# Integrating with Your Game: Setting up the GameState

## What is a "GameState"? (And Why You Need One)

Conceptually, a **GameState** is the central memory of your game. It's a single, global place that keeps track of all the important information that needs to persist as the player journeys through your world. Nearly every game, from the simplest to the most complex, has a form of GameState. It's the "single source of truth" that answers critical questions like:

*   How much gold does the player have?
*   Has the player met the king yet?
*   Is the ancient bridge repaired?
*   Which faction does the player have the highest reputation with?

Without a central place to store and manage this data, your game world cannot be dynamic or reactive. Quests couldn't have lasting consequences, and the world would feel static and lifeless. Quest Weaver is designed to read from and write to this central memory, allowing your quests to create meaningful and persistent change.

## A Flexible Approach for Unique Games

By its very nature, every game's GameState is different. A sci-fi RPG will track spaceship upgrades, while a fantasy adventure will track magical artifacts. Because of this, Quest Weaver cannot provide a one-size-fits-all GameState that works for everyone.

Instead, Quest Weaver ships with a very basic, stripped-down example of a GameState. I fully expect and encourage you to **modify, extend, or completely replace it** with your own system. The goal of this plugin is to adapt to *your* game, not the other way around.

## The Contract: How Quest Weaver Communicates

To ensure this flexibility, Quest Weaver communicates with your GameState through a simple and clear "contract." It doesn't care what your script is called or how it stores its data internally, as long as it provides two things:

1.  A way to **register itself** with the plugin.
2.  A small set of specific **functions** for reading and writing data.

#### 1. The Registration Call (The Handshake)

This is the most critical step. Quest Weaver needs to be told which script is acting as the GameState for the current game session. This is done with a single line of code placed inside the `_ready()` function of your GameState script.

```gdscript
# In your GameState Autoload script:

func _ready():
    # This line tells Quest Weaver: "Hello, I am the GameState for this game!"
    QuestWeaverServices.register_game_state(self)
```

This act of "dependency injection" makes the connection explicit and robust, eliminating any guesswork or naming conflicts.

#### 2. The Required Functions (The API)

Quest Weaver's nodes (like `Set Variable` and `Branch`) will call the following functions on the GameState instance you registered. You must implement these in your script.

*   `get_variable(key: String, default: Variant = null) -> Variant`
    *   This function should look up a value by its `key` and return it. If the key doesn't exist, it should return the `default` value.

*   `set_variable(key: String, value: Variant) -> void`
    *   This function should set a variable identified by `key` to the new `value`.

*   `has_variable(key: String) -> bool` (Optional, but highly recommended)
    *   This function should return `true` if a variable with the given `key` exists, and `false` otherwise.

### A Complete Example

Here is the minimal example `GameState.gd` that fulfills the entire contract. You can use this as a starting point for your own system.

```gdscript
# YourProject/scripts/game_state.gd
# Remember to add this script as an Autoload singleton in your Project Settings!
extends Node

# A simple dictionary to hold all our game variables.
var variables: Dictionary = {
	"player_name": "Hero",
	"player_gold": 50,
	"met_the_king": false
}

# This is the "handshake" with the plugin.
func _ready() -> void:
	QuestWeaverServices.register_game_state(self)
	print("[GameState] GameState registered with QuestWeaverServices.")

# --- The function "API" that Quest Weaver will call ---

func get_variable(key: String, default: Variant = null) -> Variant:
	return variables.get(key, default)

func set_variable(key: String, value: Variant) -> void:
	print("GameState: Setting '", key, "' to '", value, "'")
	variables[key] = value

func has_variable(key: String) -> bool:
	return variables.has(key)
```
