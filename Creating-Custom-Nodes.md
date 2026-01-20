Quest Weaver is designed to be extensible. If the built-in nodes don't cover your specific game logic (e.g., "Reputation Check" or "Spawn Enemy"), you can easily create your own.

> **⚠️ Architecture Note (v1.0):**
> Quest Weaver uses a **Blueprint & Instance** architecture.
> *   **The Node Resource** is a static blueprint. **Never** store runtime variables (like `timer_current_value` or `has_triggered`) in the resource script.
> *   **The Executor** runs the logic. If you need to store state, write it to the `QuestInstance` provided in the execute method.

To create a fully functional custom node, you need three parts:
1.  **The Resource:** Defines data, ports, and editor appearance.
2.  **The Editor (Optional):** A UI for the Properties Panel to edit the resource.
3.  **The Executor:** The runtime logic code.

---

## 1. The Resource (Blueprint)
Create a new script extending `GraphNodeResource`. This defines *what* your node is.

```gdscript
# res://game/quests/nodes/heal_player_node_resource.gd
@tool
class_name HealPlayerNodeResource
extends GraphNodeResource

@export var heal_amount: int = 10

func _init() -> void:
    # 1. Define Category (Action, Flow, Logic, or custom)
    category = "Action"
    # 2. Define Ports
    input_ports = ["In"]
    output_ports = ["Out"]

# Summary shown on the node in the graph
func get_editor_summary() -> String:
    return "Heal: %d HP" % heal_amount

# Tooltip description in the creation menu
func get_description() -> String:
    return "Heals the player by a specific amount."

# Default size in the Graph Editor
func determine_default_size() -> QWNodeSizes.Size:
    return QWNodeSizes.Size.SMALL

# --- Serialization (Crucial for Saving/Loading) ---

func to_dictionary() -> Dictionary:
    var data = super.to_dictionary()
    data["heal_amount"] = heal_amount
    return data

func from_dictionary(data: Dictionary):
    super.from_dictionary(data)
    heal_amount = data.get("heal_amount", 10)
```

---

## 2. The Editor (Inspector UI)
Create a scene (usually a `VBoxContainer`) with a script extending `NodePropertyEditorBase`. This allows you to edit the properties of your resource in the Quest Weaver side panel.

**The Scene:**
*   Root: `VBoxContainer` (Script: `heal_player_node_editor.gd`)
*   Child: `SpinBox` (Name: `%AmountSpinBox`)

**The Script:**
```gdscript
# res://game/quests/nodes/heal_player_node_editor.gd
@tool
extends NodePropertyEditorBase

@onready var amount_spinbox: SpinBox = %AmountSpinBox

func _ready() -> void:
    amount_spinbox.value_changed.connect(_on_amount_changed)

# Called when the user clicks the node in the graph
func set_node_data(node_data: GraphNodeResource) -> void:
    super.set_node_data(node_data)
    
    # Cast to your specific type
    if node_data is HealPlayerNodeResource:
        amount_spinbox.set_value_no_signal(node_data.heal_amount)

# Handle UI changes
func _on_amount_changed(new_value: float) -> void:
    # Use 'property_update_requested' to support Undo/Redo automatically
    if is_instance_valid(edited_node_data):
        property_update_requested.emit(edited_node_data.id, "heal_amount", int(new_value))
```

---

## 3. The Executor (Runtime Logic)
Create a script extending `NodeExecutor`. This script contains the code that runs when the quest reaches this node.

```gdscript
# res://game/quests/nodes/heal_player_node_executor.gd
class_name HealPlayerNodeExecutor
extends NodeExecutor

# Signature: (Context, Blueprint, Runtime Instance)
func execute(context: ExecutionContext, node: GraphNodeResource, instance: QuestInstance) -> void:
    var heal_node = node as HealPlayerNodeResource
    if not is_instance_valid(heal_node): return

    # 1. Access your game systems
    # You can access singletons, or use context.services to find managers.
    var player = context.services.get_tree().get_first_node_in_group("Player")
    
    if player and player.has_method("heal"):
        # You can even resolve variables from the quest instance here!
        # Example: If heal_amount was a string "{var}", you could use instance.resolve_parameter()
        player.heal(heal_node.heal_amount)
        
        # Optional: Log to Quest Weaver console
        if context.logger:
            context.logger.log("Action", "Healed player for %d HP" % heal_node.heal_amount)

    # 2. Complete the node to continue the flow
    # This triggers the output port (Port 0 by default)
    context.quest_controller.complete_node(node)
```

---

## 4. Registration
Finally, you need to tell Quest Weaver that this new node exists.

1.  Open `res://addons/quest_weaver/editor/node_type_registry.gd`.
2.  Locate the `const DEFINITIONS` array.
3.  Add your new node entry:

```gdscript
    {
        "resource": preload("res://game/quests/nodes/heal_player_node_resource.gd"),
        "executor": preload("res://game/quests/nodes/heal_player_node_executor.gd"),
        "editor": preload("res://game/quests/nodes/heal_player_node_editor.tscn")
    },
```

4.  **Reload the Plugin:** Go to *Project Settings -> Plugins* and toggle Quest Weaver off and on again. Your new node will appear in the Right-Click menu!

---

## Advanced: Storing State
If your node needs to wait for something or count things (like a Timer), do **not** store variables in the Resource script. Use the `QuestInstance`.

```gdscript
# Inside your Executor
func execute(context, node, instance):
    # Read state
    var ticks = instance.get_node_data(node.id, "current_ticks", 0)
    
    ticks += 1
    
    # Write state
    instance.set_node_data(node.id, "current_ticks", ticks)
    
    if ticks >= 10:
        context.quest_controller.complete_node(node)
```