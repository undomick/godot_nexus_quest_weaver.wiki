# Integrating with Your Game: Using Global Events

The event system might be one of the most powerful features of Quest Weaver! This is where your quests truly come alive and start a dynamic, two-way conversation with your game world.

Think of events as a messaging service. They let your game logic and your quest logic talk to each other without needing to know the messy details of how the other works. This keeps your project clean, flexible, and incredibly fun to work with!

There are two sides to this conversation:
1.  **Game -> Quest:** Your game tells Quest Weaver that something important happened.
2.  **Quest -> Game:** Your quest tells the rest of your game that a key narrative moment has been reached.

Let's dive in!

## Case 1: Your Game Fires an Event (and a Quest Listens)

This is the perfect tool for when you want a quest to **pause and wait** for a specific player action or world event to occur. Did the player pull a secret lever? Did the final boss just get defeated? Did the clock strike midnight? An event can signal all of this!

#### How It Works:

**Step 1: In the Quest Editor - The `EventListenerNode`**

This is your quest's "ear." You place it in your graph at the point where you want the quest to pause.
1.  Add an **`EventListenerNode`** to your graph.
2.  In the Properties Panel, give it a clear and unique **`Event Name`**, for example, `throne_room_lever_pulled`.

**Step 2: In Your Game Code - Firing the Event**

Now, from anywhere in your game's code, you can "shout" that the event has happened. You do this by emitting the `quest_event_fired` signal on the `QuestWeaverGlobal` singleton.

```gdscript
# In your lever.gd script, after the player interacts with it:

func _on_player_interacted():
    # ... your animation code for the lever ...

    print("Game: The throne room lever was pulled!")
    
    # This is the magic line that Quest Weaver is listening for.
    QuestWeaverGlobal.quest_event_fired.emit("throne_room_lever_pulled")
```

When this line is executed, any active `EventListenerNode` waiting for `throne_room_lever_pulled` will wake up and continue the quest from its `On Event` output!

#### Pro-Tip: Adding Context with Payloads

You can make your events even smarter by sending a `Dictionary` of extra data, called a **payload**. This lets you check for more specific conditions.

```gdscript
# In your enemy.gd script, after it's defeated:
func die():
    var payload = {
        "enemy_id": "goblin_chieftain",
        "level": 15,
        "killed_with_fire": true
    }
    QuestWeaverGlobal.quest_event_fired.emit("boss_defeated", payload)
```

In the `EventListenerNode`, you can then add **Simple Conditions** to check this data. The node will only proceed if the `Event Name` matches **AND** all your conditions on the payload are met (e.g., `enemy_id EQUALS goblin_chieftain`). This is incredibly powerful!

## Case 2: Your Quest Fires an Event (and Your Game Listens)

This is the reverse scenario and is just as useful! It's for when you want a quest to **trigger an action in your game world** that isn't a standard operation like giving an item. Want to change the weather, move an NPC, or have a bridge collapse at a key story moment? This is the tool for the job.

#### How It Works:

**Step 1: In the Quest Editor - The `EventNode`**

This is your quest's "mouth." You place it in the graph where you want to send a message out to your game.
1.  Add an **`EventNode`** to your graph.
2.  In the Properties Panel, give it a clear **`Event Name`** (e.g., `start_earthquake`) and an optional **`Payload`** with any data your game might need.

**Step 2: In Your Game Code - Listening for the Event**

Now, any script in your game can listen for this event. A common place for this is a "world manager" or "level script."

```gdscript
# In your level_manager.gd script:

func _ready():
    # Connect to the global signal when the level loads.
    QuestWeaverGlobal.quest_event_fired.connect(_on_quest_event_received)

func _on_quest_event_received(event_name: String, payload: Dictionary):
    print("LevelManager: Received event '", event_name, "'")
    
    if event_name == "start_earthquake":
        # Let's shake the camera!
        $Camera2D.start_shaking()
    
    elif event_name == "unlock_secret_passage":
        # Get the door ID from the payload.
        var door_id = payload.get("door_id")
        if get_node(door_id):
            get_node(door_id).unlock()
```

## Golden Rules of Events

Events are the key to a clean and decoupled architecture. Keep these tips in mind:

*   **Choose clear and consistent event names.** This will make your logic much easier to debug.
*   Use an **`EventListenerNode`** whenever a quest needs to **WAIT** for your game.
*   Use an **`EventNode`** whenever a quest needs to **TRIGGER** a custom action in your game.
*   Embrace this system! It's the best way to keep your story logic and your game logic happily separated.
