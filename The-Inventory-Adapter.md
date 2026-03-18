# Integrating with Your Game: The Inventory Adapter

Quests and inventories are best friends. So many classic adventures revolve around finding a rare artifact, collecting crafting materials, or being rewarded with a legendary sword. To make these timeless mechanics possible, Quest Weaver needs a way to communicate with your game's inventory system.

### The Challenge: Every Inventory is Unique

The problem is, every game's inventory is completely unique. One game might use an array of `Item` resources, another might have a complex grid system, and a third might track items via a server database. It's impossible for Quest Weaver to know the specific details of *your* system.

### The Solution: The Adapter Pattern!

Instead of forcing you into a specific inventory structure, Quest Weaver uses a powerful and flexible design pattern called the **Adapter**.

Think of the adapter as a **translator**. It's a single, simple script you create that sits between Quest Weaver and your inventory. Quest Weaver gives it simple, generic commands (like `"Hey, give the player 5 health potions"`), and your adapter translates that into the specific code your own inventory system understands.

This is a one-time setup that gives you complete freedom and control, ensuring Quest Weaver can work with any inventory system you can imagine.

## The Contract: The Language Quest Weaver Speaks

To make this translation possible, Quest Weaver has a "contract"—a predefined set of functions and a signal that your adapter script must provide. This contract is defined in the `QuestInventoryAdapterBase.gd` class.

Your custom adapter **must** extend this base class and implement its methods.

```gdscript
# This is the "contract" your adapter needs to fulfill.
# res://addons/quest_weaver/systems/adapters/quest_inventory_adapter_base.gd

class_name QuestInventoryAdapterBase
extends RefCounted

# Your adapter MUST emit this signal whenever the player's inventory changes.
signal inventory_updated

# Must return the TOTAL quantity of a specific item the player owns.
func count_item(item_id: String) -> int:
	pass

# Must give the specified amount of an item to the player.
func give_item(item_id: String, amount: int) -> void:
	pass

# Must take the specified amount of an item from the player.
# Should return 'true' on success and 'false' if the player doesn't have enough.
func take_item(item_id: String, amount: int) -> bool:
	pass

# This is called once by the QuestController when your adapter is created.
# It's the perfect place to connect to your inventory's signals.
func initialize() -> void:
	pass
```

## Implementation: A Step-by-Step Guide

Let's bring it all together with a practical example. I'll show you how the included `SimpleInventoryAdapter` works.

#### Step 1: Create Your Adapter Script

First, create a new GDScript file for your adapter. The most important line is the one that extends the base class.

```gdscript
# YourProject/scripts/my_inventory_adapter.gd
extends QuestInventoryAdapterBase

# We will implement the functions here.
```

#### Step 2: Implement the Contract Functions

Now, fill in the functions. Your goal is to "forward" the calls from Quest Weaver to your actual inventory system. The `simple_inventory_adapter.gd` that comes with the plugin is the perfect reference. It's designed to work with the `simple_inventory_controller.gd` example scene.

Here's a breakdown of how it works:

```gdscript
# res://addons/quest_weaver/systems/adapters/simple_inventory_adapter.gd
@tool
class_name SimpleInventoryAdapter
extends QuestInventoryAdapterBase

var _inventory_controller = null

# 1. INITIALIZE: Find the inventory system and connect to its signals.
func initialize() -> void:
    # This adapter expects a node in the scene with the group "inventory_controller".
	_inventory_controller = QuestWeaverServices.get_tree().get_first_node_in_group("inventory_controller")
	
	if is_instance_valid(_inventory_controller):
        # We listen for our inventory's "inventory_changed" signal...
		_inventory_controller.inventory_changed.connect(_on_inventory_changed)

# 2. EMIT SIGNAL: When our inventory's signal comes in, we emit Quest Weaver's signal.
func _on_inventory_changed():
	inventory_updated.emit() # This tells Quest Weaver to check "ITEM_COLLECT" objectives.

# 3. FORWARD CALLS: The rest of the functions just pass the request along.
func count_item(item_id: String) -> int:
	return _inventory_controller.count_item(item_id)

func give_item(item_id: String, amount: int) -> void:
	_inventory_controller.give_item(item_id, amount)

func take_item(item_id: String, amount: int) -> bool:
	return _inventory_controller.take_item(item_id, amount)
```

#### Step 3: Register Your Adapter with Quest Weaver

This is the final and crucial step. You need to tell Quest Weaver to actually *use* your new adapter script.

1.  Find and open your `quest_weaver_settings.tres` resource file.
2.  In the Godot Inspector, find the **`[Integration]`** section.
3.  Drag and drop your adapter script (e.g., `my_inventory_adapter.gd`) into the **`Inventory Adapter Script`** field.

![Quest Weaver Settings](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWSettings_InvAdapt.png)

## The Runtime Flow

Once everything is set up, the magic happens automatically. Here's what happens during gameplay:

1.  Your game starts. The `QuestController` reads the path from the settings and creates an instance of your adapter.
2.  The `QuestController` calls `adapter.initialize()`, connecting the signals.
3.  When a `Give/Take Item Node` is activated in a quest, it calls `adapter.give_item(...)` or `adapter.take_item(...)`.
4.  When the player picks up an item through your game's regular mechanics, your inventory updates. You emit your own signal (e.g., `inventory_changed`), which your adapter listens for. The adapter then emits `inventory_updated`, telling Quest Weaver to re-check all active `ITEM_COLLECT` objectives.

You have now successfully built a bridge between Quest Weaver and your game, giving your quests full control over the player's inventory!