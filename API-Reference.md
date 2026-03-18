The primary interface for interacting with Quest Weaver is the Autoload/Singleton:  
`**QuestWeaverGlobal**`

You can access it from anywhere in your code.

---

### Integration Checklist (For New Projects)

Before quests work correctly in your game, ensure:

1. **GameState** is registered via `QuestWeaverServices.register_game_state(self)` — required for `Set Variable`, `Branch` conditions, and variables. See **[[Setting up the GameState]]**.
2. **Inventory Adapter** is set in Quest Weaver Settings — required for `Give/Take Item` and `ITEM_COLLECT` objectives. See **[[The Inventory Adapter]]**.
3. **QuestController** is present in your main scene (usually via `QuestWeaverServices`). It starts automatically when the plugin is enabled.

### Quick Reference: Common Operations


| What you want to do                    | Code                                                           |
| -------------------------------------- | -------------------------------------------------------------- |
| Start a quest                          | `QuestWeaverGlobal.start_quest_id("my_quest_id")`              |
| Check if quest is done                 | `QuestWeaverGlobal.is_quest_completed("my_quest_id")`          |
| Trigger a kill objective               | `QuestWeaverGlobal.enemy_was_killed.emit("rat")`               |
| Trigger interact objective             | `QuestWeaverGlobal.interacted_with_object.emit(self)`          |
| Trigger location objective             | `QuestWeaverGlobal.entered_location.emit("tavern")`            |
| Fire custom event (for Event Listener) | `QuestWeaverGlobal.quest_event_fired.emit("lever_pulled", {})` |


---

## 1. Triggers (Input)

These signals notify the quest system about events in your game world.

### `enemy_was_killed`

Triggers the "Kill" objective in active tasks.

```gdscript
# Signal: enemy_was_killed(enemy_id: String)
QuestWeaverGlobal.enemy_was_killed.emit("giant_rat")
```

### `interacted_with_object`

Triggers the "Interact" objective. Pass the node reference (usually `self`).

```gdscript
# Signal: interacted_with_object(node: Node)
func _on_chest_opened():
    QuestWeaverGlobal.interacted_with_object.emit(self)
```

### `entered_location`

Triggers the "Location" objective.

```gdscript
# Signal: entered_location(location_id: String)
func _on_area_3d_body_entered(body):
    if body.name == "Player":
        QuestWeaverGlobal.entered_location.emit("forbidden_forest")
```

### `quest_event_fired`

The generic event trigger for custom logic via **Event Listener Nodes**.

```gdscript
# Signal: quest_event_fired(event_name: String, payload: Dictionary)
QuestWeaverGlobal.quest_event_fired.emit("lever_pulled", { "color": "blue" })
```

---

## 2. Managing Quests (Control)

### `start_quest_id`

Starts a quest by its **Logical ID** (Quest ID from the Quest Context Node). Auto-loads from the Quest Registry if registered.

```gdscript
QuestWeaverGlobal.start_quest_id("main_quest_chapter_1")
```

### `start_quest_file`

Starts a quest by its **file name** (without `.quest` extension). Use when the quest is not in the registry or you reference it by filename.

```gdscript
QuestWeaverGlobal.start_quest_file("main_quest_chapter_1")
```

### `start_quest_with_parameters` (v1.0+)

Starts a quest and injects local variables immediately. This is required for **Quest Templates** (e.g. FetchQuests).

```gdscript
var params = {
    "target_npc": "Blacksmith",
    "required_amount": 5
}
QuestWeaverGlobal.start_quest_with_parameters("generic_delivery_quest", params)
```

### `restart_quest_id` / `restart_quest_file`

Resets all progress of a quest instance and restarts it from the beginning. Cleans up active nodes (Timers, Listeners) and resets objective progress, but keeps injected parameters (variables).

```gdscript
QuestWeaverGlobal.restart_quest_id(quest_id)   # By logical ID
QuestWeaverGlobal.restart_quest_file(file_id) # By filename
```

### `complete_quest_id` / `complete_quest_file`

Marks a quest as **COMPLETED** or **FAILED**.

```gdscript
QuestWeaverGlobal.complete_quest_id(quest_id, true)   # Success → COMPLETED
QuestWeaverGlobal.complete_quest_id(quest_id, false) # Failure → FAILED
QuestWeaverGlobal.complete_quest_file(file_id, success)
```

### `jump_to_node` (v1.0+)

Forces the execution flow to jump directly to a specific node.
This function automatically stops all currently active nodes in the associated quest instance before activating the target node. Useful for skipping intro sequences or testing specific quest phases.

```gdscript
QuestWeaverGlobal.jump_to_node(node_id: String)
```

- **node_id**: The unique internal ID of the target node (e.g. `task_node_12345`). You can find this ID in the Quest Weaver Editor or by right-clicking a node.

### `complete_objective`

Manually marks a specific objective as completed, regardless of logic.

```gdscript
QuestWeaverGlobal.complete_objective("obj_find_secret_door")
```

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

### `get_quest_state`

Returns the raw status enum integer (`0`=Inactive, `1`=Active, `2`=Completed, `3`=Failed).

```gdscript
var status = QuestWeaverGlobal.get_quest_state("my_quest")
```

### `get_quest_variable` (v1.0+)

Retrieves a value from a running quest instance. Useful to read data set via `start_quest_with_parameters` or **Set Variable Nodes**.

```gdscript
# func get_quest_variable(quest_id: String, key: String, default: Variant)
var npc_name = QuestWeaverGlobal.get_quest_variable("delivery_quest", "target_npc", "Unknown")
```

### `get_objective_progress`

Returns the current numeric progress of an objective (e.g., items collected or enemies killed).

```gdscript
var count = QuestWeaverGlobal.get_objective_progress("obj_kill_rats")
print("Rats killed: %d" % count)
```

### `get_objective_progress_by_key`

*(QuestController only)* Returns progress for a specific target key within an objective (e.g., kills per enemy type, items per item ID). Access via `QuestWeaverServices.quest_controller` when needed for custom UI or conditions.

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

## 5. Pool API (v1.5+)

Quest states (AVAILABLE, ACTIVE, COMPLETED, FAILED) are managed via pools. Use these to query quest lists:

### `get_active_quests` / `get_completed_quests` / `get_failed_quests` / `get_available_quests`

```gdscript
var active: Array[StringName] = QuestWeaverGlobal.get_active_quests()
var completed: Array[StringName] = QuestWeaverGlobal.get_completed_quests()
var available: Array[StringName] = QuestWeaverGlobal.get_available_quests()
```

### Custom Pools (v1.5+)

Register custom pools in Quest Weaver Settings (`additional_pool_scripts`), then:

```gdscript
QuestWeaverGlobal.move_quest_to_custom_pool("daily_delivery", "daily_pool")
var ids: Array[StringName] = QuestWeaverGlobal.get_quests_in_pool("daily_pool")
var all_pools: Array[StringName] = QuestWeaverGlobal.get_all_custom_pool_ids()
```

---

## 6. Waypoint / Marker API (v1.4+)

For map, minimap, or objective-marker integration:

### `get_active_objective_markers`

Returns active `LOCATION_ENTER` and `INTERACT` objectives. Each marker: `{ type, target, quest_id, objective_id, description, file_id }`.

```gdscript
var markers = QuestWeaverGlobal.get_active_objective_markers()
for m in markers:
    place_map_marker(m.target, m.description)
```

### `quest_markers_changed` (Signal)

Connect to refresh your map when markers change:

```gdscript
QuestWeaverGlobal.quest_markers_changed.connect(_refresh_map_markers)
```

---

## 7. Quest Board & Accept/Reject (v1.3+)

### `set_quest_available`

Marks a quest as AVAILABLE without starting it (e.g. for Quest Boards).

```gdscript
QuestWeaverGlobal.set_quest_available("side_quest_blacksmith")
```

### `quest_became_available` (Signal)

Emitted when a quest enters the AVAILABLE state. Use for updating Quest Board UI.

### Accept/Reject (via QuestController)

Access `QuestController` via `QuestWeaverServices.quest_controller` for:

- `can_accept_quest(quest_id)` – Returns true if the quest can be accepted (AVAILABLE, not rejected, conditions pass)
- `reject_quest_id(quest_id)` – Marks quest as rejected by the player; emits `quest_rejected`
- `add_acceptance_condition(quest_id, Callable)` – Add a condition that must pass for acceptance
- `was_quest_rejected(quest_id)` – True if the player previously rejected this quest

### `quest_accepted` / `quest_rejected` (Signals on QuestController)

Emitted when the player accepts or rejects a quest from a Quest Board.

---

## 8. Quest Proxy (Fluent API)

### `quest_id` / `quest_file`

Returns a `QuestProxy` for fluent calls:

```gdscript
QuestWeaverGlobal.quest_id("main_quest").start()
QuestWeaverGlobal.quest_file("act1_intro").restart()
```

---

## 9. Debug Helper (Debug Builds Only)

When the game runs from the Godot editor (F5), `**QuestWeaverGlobal.debug**` (a `QuestDebugProxy`) provides runtime inspection and testing:

- `list_quests()` — List all registered quests
- `list_active_instances()` — List currently running quest instances
- `dump_state(quest_id)` — Print full state of a quest
- `complete_active_tasks(quest_id)` — Force-complete active tasks (for testing)
- `set_var(quest_id, key, value)` — Set a quest variable
- `jump_to_node(node_id)` — Jump execution to a specific node

Use these when developing and testing quest flows.

---

## 10. System Properties

### `is_locked`

Returns `true` if Quest Weaver is currently processing a blocking node (like a Cutscene or a Dialog box that halts gameplay). Use this to pause your Player Controller.

```gdscript
func _physics_process(delta):
    if QuestWeaverGlobal.is_locked:
        return # Stop movement
    move_and_slide()
```

### `are_notifications_suppressed`

Set this to `true` to prevent **Show UI Message** nodes from appearing on screen (they will complete instantly). Useful during loading screens or bulk-initialization.

```gdscript
QuestWeaverGlobal.are_notifications_suppressed = true
# ... load logic ...
QuestWeaverGlobal.are_notifications_suppressed = false
```

