# Advanced Topics: Creating Custom Nodes

What happens when your game has a truly unique mechanic that doesn't quite fit? Do you have a custom dialogue system, a complex weather controller, or a unique magic crafting mechanic?

This is where Quest Weaver truly shines. It's not just a tool; it's a **framework**. You have the power to create your own **custom nodes**, seamlessly integrating your game's unique features directly into the visual graph editor. This is the ultimate step in making Quest Weaver feel like it was built specifically for your project.

## The Philosophy: Three Parts of a Whole

Every node in Quest Weaver is made of up to three distinct parts, each with a specific job. When you create a custom node, you're creating these three components:

1.  **The Data Resource (`YourNodeResource.gd`):** It's a `Resource` script that defines the data your node needs to save. What properties will it have in the Inspector? An item ID? A dialogue key? A NodePath? You define it here with `@export` variables.

2.  **The Executor (`YourNodeExecutor.gd`):** It's a simple script that contains the runtime logic. What should this node *do* when the quest reaches it during gameplay? This script receives the `ExecutionContext` and the node's data, and it's where you'll call your game's code.

3.  **The Editor Scene (`your_node_editor.tscn`):** It's a UI scene that defines how the node's properties are displayed in the Properties Panel. Do you want a simple text field, a slider, a dropdown, or a complex, custom interface? You build it here. (This part is optional; simple nodes don't need a custom scene).

## Tutorial: Creating a "Play Sound" Node

Let's build a simple but very useful custom node from scratch: a `PlaySoundNode` that can play a sound effect via an `AudioStreamPlayer`.

### Step 1: The Data Resource

First, we define what data our node needs to store.
Create a new script: `res://addons/quest_weaver/graph/nodes/play_sound_node_resource.gd`

```gdscript
# res://addons/quest_weaver/graph/nodes/play_sound_node_resource.gd
@tool
class_name PlaySoundNodeResource
extends GraphNodeResource

# We need a path to the AudioStreamPlayer in our scene.
@export var audio_player_path: NodePath

# We'll allow the user to override the pitch for fun.
@export_range(0.1, 4.0) var pitch_scale: float = 1.0

# Every node needs a basic configuration.
func _init():
	category = "Action" # Put it in the "Action" category.
	input_ports = ["In"]
	output_ports = ["Out"]

# We'll add a little summary to see the path in the graph.
func get_editor_summary() -> String:
	if str(audio_player_path).is_empty():
		return "[WARN]No Path Set"
	return "Play on:\n%s" % audio_player_path.get_concatenated_subnames()
```
*(Remember to implement the `to_dictionary` and `from_dictionary` functions to save your new variables!)*

### Step 2: The Executor

Now, we define what the node *does* at runtime.
Create a new script: `res://addons/quest_weaver/logic/executors/play_sound_node_executor.gd`

```gdscript
# res://addons/quest_weaver/logic/executors/play_sound_node_executor.gd
class_name PlaySoundNodeExecutor
extends NodeExecutor

func execute(context: ExecutionContext, node: GraphNodeResource) -> void:
	# Safely cast our node to the correct type.
	var sound_node = node as PlaySoundNodeResource
	if not is_instance_valid(sound_node):
		context.quest_controller.complete_node(node)
		return

	# Find the AudioStreamPlayer in the scene tree.
	var root = context.quest_controller.get_tree().get_root()
	var audio_player = root.get_node_or_null(sound_node.audio_player_path)

	if is_instance_valid(audio_player) and audio_player is AudioStreamPlayer:
		# Set the pitch and play the sound!
		audio_player.pitch_scale = sound_node.pitch_scale
		audio_player.play()
	else:
		push_warning("PlaySoundNode: Could not find AudioStreamPlayer at path: %s" % sound_node.audio_player_path)

	# IMPORTANT: Complete the node so the quest can continue.
	context.quest_controller.complete_node(sound_node)
```

### Step 3: The Editor Scene (Optional)

For a simple node like this, we don't need a fancy editor scene. The default `@export` variables will show up just fine in the Properties Panel. If we wanted a file browser button or a more complex layout, we would create a `.tscn` file and a script that extends `NodePropertyEditorBase`.

### Step 4: Register Your New Node!

This is the final, magical step that makes your node appear in the "Add Node" menu.

1.  Open your **`NodeTypeRegistry.tres`** file.
2.  In the Inspector, expand the `Node Types` array.
3.  Click "Add Element". A new `NodeTypeInfo` resource will be created.
4.  Configure the new `NodeTypeInfo` resource:
    *   **`Node Name`**: `Play Sound` (This is the name that will appear in the menu).
    *   **`Node Script`**: Drag your `play_sound_node_resource.gd` script here.
    *   **`Editor Scene Path`**: Leave this empty for now.
    *   **`Executor Script Path`**: Drag your `play_sound_node_executor.gd` script here.
    *   **`Role`**: `NORMAL`
    *   **`Default Size`**: `MEDIUM`

**Save the `NodeTypeRegistry.tres` file.** The next time you right-click in the Graph View, your "Play Sound" node will be available under the "Action" category, ready to be used!

You have now successfully extended the Quest Weaver engine with your own custom logic. The possibilities are endless!