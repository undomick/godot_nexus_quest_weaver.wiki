# Node Reference: World Interaction Nodes

The action nodes create tasks for the player, react to their actions, and give them tangible rewards. While Flow Control nodes build the structure and Logic nodes manage the data, World Interaction nodes create the gameplay.

---

### Task Node

![Task Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_task_docs.png?raw=true)

The **Task Node** is the heart of player objectives. It represents a single, self-contained task that the player must complete. It can contain one or more individual objectives, all of which must be fulfilled before the quest can proceed from this node. This is your primary tool for creating "To-Do" lists for the player.

**Core Concept:** This node pauses the quest flow until the player has successfully completed all of the objectives defined within it.

**How to Use:**
1.  Add a `Task Node` to your graph.
2.  In the Properties Panel, click **"Add Objective"** to create a new goal for the player.
3.  For each objective, configure its properties:
    *   **`Description`**: The text that will be displayed to the player in the quest log (e.g., "Collect 10 Wolf Pelts").
    *   **`Trigger Type`**: The most important setting. This defines *how* the objective is completed:
        *   `MANUAL`: Completed only by a `Complete Objective Node`.
        *   `ITEM_COLLECT`: Automatically tracks items in the player's inventory via the Inventory Adapter.
        *   `KILL`: Tracks when the player defeats specific enemies.
        *   `INTERACT`: Completed when the player interacts with a specific object in the world.
        *   `LOCATION_ENTER`: Completed when the player enters a defined area.
    *   **`Trigger Params`**: Depending on the trigger type, you will need to provide more information, such as the `Item ID` to collect, the `Enemy ID` to kill, or the `Amount` required.

---

### Give/Take Item Node

![Give/Take Item Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_giveTake_docs.png?raw=true)

The **Give/Take Item Node** directly manipulates the player's inventory. It's your go-to node for rewarding the player, requiring a quest item, or simply managing resources as part of the narrative. This node requires a functional **Inventory Adapter** to be configured in your settings.

**Core Concept:** This node calls the `give_item` or `take_item` function on your game's registered Inventory Adapter.

**How to Use:**
1.  Place the node in your graph, for example, after a `Task Node` is completed.
2.  In the Properties Panel:
    *   **`Action`**: Choose between `GIVE` (add item to inventory) or `TAKE` (remove item from inventory).
    *   **`Item ID`**: The unique ID of the item to be affected. This field will have autocompletion if your item registry is set up.
    *   **`Amount`**: The quantity of the item to give or take.
3.  The node has two outputs:
    *   `Success`: This branch is taken if the operation succeeds. For `GIVE`, this is always the case. For `TAKE`, it's only taken if the player has enough of the item.
    *   `Failure`: This branch is only taken if a `TAKE` operation fails because the player doesn't have the required items.

---

### Show UI Message Node

![Show UI Message Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_showUI_docs.png?raw=true)

The **Show UI Message Node** is designed to display non-blocking, animated text panels on the player's screen. It's perfect for announcing the name of a newly discovered area, showing a short instructional tip, or displaying quest-related notifications without interrupting gameplay with a full dialogue box.

**Core Concept:** This node queues a request to a `PresentationManager` in your game, which is responsible for displaying the actual UI element.

**How to Use:**
1.  First, you'll need to create your own UI scenes for the messages and register them in a `PresentationRegistry` resource (see advanced topics for details).
2.  In the Properties Panel of the node:
    *   **`Message Type`**: Select the type of panel you want to show (e.g., "AreaName", "Instruction").
    *   **`Title Override` / `Message Override`**: You can enter custom text here to override the default text in your UI scene.
    *   **`Wait For Completion`**: If **checked**, the quest will pause until the UI message has finished its entire animation cycle (in, hold, out). If **unchecked**, the message will appear, and the quest will continue to the next node instantly.
    *   **Animation Settings:** You have full control over the in/out animations, easing, duration, and even per-character text effects.

---

### Play Cutscene Node

![Play Cutscene Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_playCutscene_docs.png?raw=true)

The **Play Cutscene Node** allows you to trigger an animation from any `AnimationPlayer` node in your scene. It's a simple yet powerful way to integrate in-game cinematics, scripted events, or environmental animations directly into your quest flow.

**Core Concept:** This node finds an `AnimationPlayer` by its path and tells it to play a specific animation.

**How to Use:**
1.  In the Properties Panel:
    *   **`Animation Player Path`**: Provide the `NodePath` to the `AnimationPlayer` in your scene that you want to control.
    *   **`Animation Name`**: Enter the exact name of the animation you wish to play from that player's library.
    *   **`Wait For Completion`**:
        *   If **checked**, the quest will pause at this node until the entire animation has finished playing. The `On Finish` output will then fire.
        *   If **unchecked**, the animation will start, and the quest will immediately continue from the `On Start` output, without waiting. The `On Finish` output will still fire later when the animation actually completes.

---

### Event Node

![Event Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_event_docs.png?raw=true)

The **Event Node** is your quest's "mouth." It allows the quest to send a global message out to the rest of your game. Any other system in your project—be it a level manager, an NPC's AI, or your audio system—can listen for this event and react to it. This makes it the primary tool for triggering custom, complex actions in your game world as a direct consequence of quest progression.

**Core Concept:** This node fires a named, global signal via `QuestWeaverGlobal`, broadcasting a specific, quest-related moment to any other part of your game that cares to listen.

**How to Use:**
1.  Place the `Event Node` in your graph at the exact point where a world event should be triggered (e.g., after the player talks to a ghost).
2.  In the Properties Panel:
    *   **`Event Name`**: Give the event a clear, unique name that describes what happened (e.g., `ghost_revealed_secret`, `main_power_deactivated`).
    *   **`Payload`**: This is an optional but powerful `Dictionary` where you can add extra context. For example, for a `door_unlocked` event, you could add `{ "door_id": "cellar_door_01" }` to the payload, so your game knows *which* door to unlock.
3.  In another script in your game (like a level manager), connect to the `QuestWeaverGlobal.quest_event_fired` signal and write the logic to react when the specific `event_name` is received.

*(For a more detailed guide on the two-way communication of events, see the **[[Using Global Events]]** page.)*