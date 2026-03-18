# Tutorial 3: The Ancient Lever (World Interaction)

Welcome to the final quick-start tutorial! You've learned how to create tasks and build repeatable content. Now it's time to unlock the full potential of Quest Weaver by making your quests truly **interact with your game world**.

In this guide, we will build a quest where the player must find and use an object in the world to progress. This will teach you the powerful event-driven workflow that separates your story logic from your game logic. You will learn:
*   How to make a quest **wait** for a specific game event using the `EventListenerNode`.
*   How to make a quest **trigger** a custom game event using the `EventNode`.
*   The complete, decoupled workflow for creating dynamic, interactive world events.

## The Concept

We will create a simple "puzzle" quest: an ancient, locked gate blocks the player's path. Somewhere nearby, hidden in the level, is a rusty lever. The quest will guide the player to find the lever, and when they pull it, the quest will command the gate to open.

The communication happens in two steps:
1.  **Game -> Quest:** The lever script in your game will fire a global event, "ancient_lever_pulled". The quest will be listening for this.
2.  **Quest -> Game:** Once the quest hears the event, it will fire a new global event back, "open_ancient_gate". Your gate script in the game will be listening for that one.

## Step 1: Basic Quest Setup

Let's begin by laying out the quest's structure.
1.  Create a new quest file named `ancient_lever.quest`.
2.  Add a **`Start Node`** and an **`End Node`**.
3.  Add a **`Quest Context Node`** and configure it:
    *   **`Quest ID`**: `ancient_lever_puzzle`
    *   **`Quest Title`**: `The Way is Sealed`
    *   **`Quest Description`**: `An ancient gate blocks the path forward. There must be a mechanism nearby to open it.`
4.  Add a **`Task Node`** to give the player a clear objective.
    *   Objective Description: `Find the mechanism to open the gate.`
    *   Trigger Type: `MANUAL` (since the "finding" part is driven by the event).

## Step 2: Listening for the World Event

This is the core of the first half of our interaction. We will use an `EventListenerNode` to make the quest pause and wait.

1.  Add an **`EventListenerNode`** to your graph.
2.  In the Properties Panel, set the **`Event Name`** to `ancient_lever_pulled`. This is the exact message our lever in the game world will send.

Now, the quest will halt at this node until it hears that specific event from `QuestWeaverGlobal`.

## Step 3: Triggering a World Event

Once the lever has been pulled, we want the quest to command the gate to open. For this, we use the `EventNode`.

1.  Add an **`EventNode`** to your graph.
2.  In the Properties Panel, set the **`Event Name`** to `open_ancient_gate`. This is the message our gate will be listening for.
3.  Finally, add a **`Quest Manipulator Node`** to formally complete the quest.
    *   **`Target Quest ID`**: `ancient_lever_puzzle`
    *   **`Action`**: `COMPLETE`

## Step 4: Connecting the Graph

Let's wire up the logic. This will be a simple, linear flow.

1.  `Start Node` (`Out`) -> `Quest Context Node` (`In`)
2.  `Quest Context Node` (`Out`) -> `Task Node` (`In`)
3.  `Task Node` (`Out`) -> `EventListenerNode` (`In`)
4.  `EventListenerNode` (**`On Event`**) -> `EventNode` (`In`)
5.  `EventNode` (`Out`) -> `Quest Manipulator Node` (`In`)
6.  `Quest Manipulator Node` (`Out`) -> `End Node` (`In`)

Save your quest file. The quest logic is now complete!

![The completed Ancient Lever quest graph](URL_TO_ANCIENT_LEVER_GRAPH_IMAGE.png)

## Step 5: The Game-Side Code (Lever and Gate)

Now, let's create the simple scripts for the objects in our game world.

#### The Lever Script (`lever.gd`)
Imagine you have a `lever` object in your scene. Attach a script to it like this:

```gdscript
# in lever.gd
extends StaticBody3D # Or whatever node you use

# This function is called when the player interacts with the lever.
func interact():
    print("GAME WORLD: The ancient lever was pulled!")
    
    # We fire the global event that the EventListenerNode is waiting for.
    QuestWeaverGlobal.quest_event_fired.emit("ancient_lever_pulled")
    
    # You might want to disable the lever after one use.
    set_process_unhandled_input(false) 
```

#### The Gate Script (`ancient_gate.gd`)
Imagine you have a large `gate` object in your scene. Attach a script to it like this:

```gdscript
# in ancient_gate.gd
extends AnimatableBody3D # Or whatever node you use

func _ready():
    # When the gate loads, it starts listening for any events from Quest Weaver.
    QuestWeaverGlobal.quest_event_fired.connect(_on_quest_event_received)

func _on_quest_event_received(event_name: String, _payload: Dictionary):
    # We only care about the specific event fired by our EventNode.
    if event_name == "open_ancient_gate":
        print("GAME WORLD: The ancient gate received the command to open!")
        # Call your function to play the opening animation.
        play_opening_animation()

func play_opening_animation():
    # ... your code to play a cool animation ...
    pass
```

## Step 6: Celebrate Your Interactive World!

You have now mastered the art of two-way communication!

-   Your game world can now **directly influence** the progress of your quests.
-   Your quests can now **directly trigger** events and changes in your game world.

This decoupled, event-driven approach is the key to building complex, dynamic, and robust interactive narratives. You can use this pattern for almost anything, from solving puzzles to triggering cutscenes to changing the behavior of NPCs based on story progression. Congratulations!
