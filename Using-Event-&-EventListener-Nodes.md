The **Event System** allows your Quest Graphs to communicate with your Game Logic without hard dependencies. It works in two directions:

1.  **Game -> Quest:** The game notifies the quest system that something specific happened (using the `EventListener` Node).
2.  **Quest -> Game:** The quest system tells the game to execute logic (using the `Event` Node).

---

## 1. Triggering Quest Logic (Game -> Quest)

To advance a quest based on custom gameplay logic (e.g. "Player pulled a specific lever" or "Minigame finished"), you emit the global signal `quest_event_fired`.

### The Code
Call this from anywhere in your game scripts:

```gdscript
# Usage: QuestWeaverGlobal.quest_event_fired.emit(event_name, payload)

func _on_lever_pulled():
    # Notify Quest Weaver that a lever was pulled
    QuestWeaverGlobal.quest_event_fired.emit("lever_pulled", { "color": "red" })
```

### In the Quest Graph
Use the **Event Listener Node** to catch this signal.

1.  **Event Name:** Must match the string emitted in your code (e.g. `"lever_pulled"`).
2.  **Conditions:** You can filter events based on the payload.
    *   *Example:* Key `"color"` **Equals** `"red"`.
    *   The node will only activate if the condition is met.

*Tip: Use **Keep Listening** if this event can happen multiple times (loops).*

---

## 2. Triggering Game Logic (Quest -> Game)

Sometimes the quest needs to influence the world, like opening a door or spawning an enemy.

### In the Quest Graph
Use the **Event Node** (Category: Action).

1.  **Event Name:** Define a string ID for your action (e.g. `"open_gate"`).
2.  **Payload:** You can add parameters to pass data to your game.
    *   Key: `"gate_id"` -> Value: `"north_gate"`

**New in v1.0:** You can use variables in Payload values!
If you enter `{target_npc}` as a value, Quest Weaver will insert the variable from the running quest instance (e.g. "Elvis") before sending the event.

### The Code
Connect to the global signal in a manager script (e.g. LevelManager or GameState):

```gdscript
func _ready():
    QuestWeaverGlobal.quest_event_fired.connect(_on_quest_event)

func _on_quest_event(event_name: String, payload: Dictionary):
    if event_name == "open_gate":
        var gate_id = payload.get("gate_id")
        _open_specific_door(gate_id)
        
    elif event_name == "spawn_boss":
        # Example using v1.0 variables passed via payload
        var boss_type = payload.get("boss_type") 
        spawn_enemy(boss_type)
```