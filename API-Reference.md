The primary interface for interacting with Quest Weaver is the Autoload/Singleton:  
**`QuestWeaverGlobal`**

You can access it from anywhere in your code.

---

## 1. Triggers (Input)
These signals notify the quest system about events in your game world.

### `enemy_was_killed`
Triggers the "Kill" objective in active tasks.
```gdscript
# Signal: enemy_was_killed(enemy_id: String)
QuestWeaverGlobal.enemy_was_killed.emit("giant_rat")
```

<br>

### `interacted_with_object`
Triggers the "Interact" objective. Pass the node reference (usually `self`).
```gdscript
# Signal: interacted_with_object(node: Node)
func _on_chest_opened():
    QuestWeaverGlobal.interacted_with_object.emit(self)
```

<br>

### `entered_location`
Triggers the "Location" objective.
```gdscript
# Signal: entered_location(location_id: String)
func _on_area_3d_body_entered(body):
    if body.name == "Player":
        QuestWeaverGlobal.entered_location.emit("forbidden_forest")
```

<br>

### `quest_event_fired`
The generic event trigger for custom logic via **Event Listener Nodes**.
```gdscript
# Signal: quest_event_fired(event_name: String, payload: Dictionary)
QuestWeaverGlobal.quest_event_fired.emit("lever_pulled", { "color": "blue" })
```

---

## 2. Managing Quests (Control)

### `start_quest`
Manually starts a quest by its ID (filename without '.quest' extension).
```gdscript
QuestWeaverGlobal.start_quest("main_quest_chapter_1")
```

<br>

### `start_quest_with_parameters`
**(New in v1.0)**  
Starts a quest and injects local variables immediately. This is required for **Quest Templates** (e.g. FetchQuests).
```gdscript
var params = {
    "target_npc": "Blacksmith",
    "required_amount": 5
}
QuestWeaverGlobal.start_quest_with_parameters("generic_delivery_quest", params)
```

<br>

### `restart_quest`
**(New in v1.0)**  
Resets all progress of a specific quest instance and restarts it from the beginning.
This cleans up all active nodes (Timers, Listeners) and resets objective progress, but keeps injected parameters (variables).

```gdscript
QuestWeaverGlobal.restart_quest(quest_id: String)
```
*   **quest_id**: The logical ID of the quest (or file name) to restart.

<br>

### `finish_quest`
**(New in v1.0)**  
A convenience method to immediately mark a quest as **COMPLETED**.
This stops all active logic within the quest and triggers the `quest_completed` signal.

```gdscript
QuestWeaverGlobal.finish_quest(quest_id: String)
```
*   **quest_id**: The ID of the quest to complete.

<br>

### `fail_quest`
**(New in v1.0)**  
A convenience method to immediately mark a quest as **FAILED**.
This stops all active logic within the quest and triggers the `quest_failed` signal.

```gdscript
QuestWeaverGlobal.fail_quest(quest_id: String)
```
*   **quest_id**: The ID of the quest to fail.

<br>

### `jump_to_node`
**(New in v1.0)**  

Forces the execution flow to jump directly to a specific node.
This function automatically stops all currently active nodes in the associated quest instance before activating the target node. Useful for skipping intro sequences or testing specific quest phases.

```gdscript
QuestWeaverGlobal.jump_to_node(node_id: String)
```
*   **node_id**: The unique internal ID of the target node (e.g. `task_node_12345`). You can find this ID in the Quest Weaver Editor or by right-clicking a node.

<br>

### `complete_objective`
Manually marks a specific objective as completed, regardless of logic.
```gdscript
QuestWeaverGlobal.complete_objective("obj_find_secret_door")
```

<br>

### `skip_action`
Forces the currently blocking node (e.g., a Cutscene or UI Message with "Wait" enabled) to finish immediately. Useful for "Skip Cutscene" buttons.
```gdscript
func _unhandled_input(event):
    if event.is_action_pressed("ui_cancel"):
        QuestWeaverGlobal.skip_action()
```

---

## 3. Reading Data (Queries)

### `is_quest_active` / `is_quest_completed` / `is_quest_failed`
Convenience helpers to check the state of a quest.
```gdscript
if QuestWeaverGlobal.is_quest_completed("tutorial"):
    print("Welcome to the real game!")
```

<br>

### `get_quest_state`
Returns the raw status enum integer (`0`=Inactive, `1`=Active, `2`=Completed, `3`=Failed).
```gdscript
var status = QuestWeaverGlobal.get_quest_state("my_quest")
```

<br>

### `get_quest_variable`
**(New in v1.0)**  
Retrieves a value from a running quest instance. Useful to read data set via `start_quest_with_parameters` or **Set Variable Nodes**.
```gdscript
# func get_quest_variable(quest_id: String, key: String, default: Variant)
var npc_name = QuestWeaverGlobal.get_quest_variable("delivery_quest", "target_npc", "Unknown")
```

<br>

### `get_objective_progress`
**(New in v1.0)**  
Returns the current numeric progress of an objective (e.g., items collected or enemies killed).
```gdscript
var count = QuestWeaverGlobal.get_objective_progress("obj_kill_rats")
print("Rats killed: %d" % count)
```

<br>

### `is_objective_completed`
Returns `true` if the specific objective logic is fulfilled.
```gdscript
if QuestWeaverGlobal.is_objective_completed("obj_unlock_door"):
    door.unlock()
```

---

## 4. Global Variables (Game State)
Access the global, persistent variable store (shared across all quests).

### `set_variable` / `get_variable`
```gdscript
# Write
QuestWeaverGlobal.set_variable("player_reputation", 50)

# Read
var rep = QuestWeaverGlobal.get_variable("player_reputation", 0)
```

---

## 5. System Properties

### `is_locked`
Returns `true` if Quest Weaver is currently processing a blocking node (like a Cutscene or a Dialog box that halts gameplay). Use this to pause your Player Controller.
```gdscript
func _physics_process(delta):
    if QuestWeaverGlobal.is_locked:
        return # Stop movement
    move_and_slide()
```

<br>

### `are_notifications_suppressed`
Set this to `true` to prevent **Show UI Message** nodes from appearing on screen (they will complete instantly). Useful during loading screens or bulk-initialization.
```gdscript
QuestWeaverGlobal.are_notifications_suppressed = true
# ... load logic ...
QuestWeaverGlobal.are_notifications_suppressed = false
```