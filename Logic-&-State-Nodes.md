# Node Reference: Logic & State Nodes

Logic and State nodes are the brain of your quest. They manage the quest's core data, interact with your global game state, and manipulate the status of other quests. These nodes allow your story to have a memory and a lasting impact on the game world.

---

### Quest Context Node

![Quest Context Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_questContext_docs.png)

The **Quest Context Node** is the official starting point and definition for any quest. It holds the essential metadata that the `QuestController` and your game's UI (like a quest log) will use. Every quest graph *must* contain exactly one Quest Context Node to be considered a valid, startable quest.

**Core Concept:** This node acts as the "header" for your quest file, defining its identity and player-facing information.

**How to Use:**
1.  While `start node` starts whatever follows immediately, `Quest Context` is the real starting point of the quest. if you want to start the quest as soon as quest weaver knows about it, your quest would look like: start node > quest context > complicated stuff > quest manipulator (to close the quest). It might sound overcomplicated to have different `start nodes` at this point, but it makes sense... believe me. Remind me later, to give you a proper tutorial on this topic!
2.  In the Properties Panel, fill out the critical information:
    *   `Quest ID`: A **unique**, project-wide identifier for this quest (e.g., `main_story_01`, `side_boar_hunt`). This is how other systems will refer to this quest.
    *   `Quest Title`: The name of the quest displayed to the player. This field is localization-ready.
    *   `Quest Description`: The descriptive text for the player, often shown when the quest is accepted or in the quest log.
    *   `Log On Start`: Optional text that will be automatically added as the first entry in the player's quest log when the quest begins.

---

### Set Quest Node (Quest Manipulator)

![Set Quest Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_questManipulator_docs.png)

The **Set Quest Node** (formerly "Quest Manipulator") allows one quest to directly affect the status of another. This is a powerful tool for creating dependencies, chains, and Quest Board workflows.

**Core Concept:** This node sends a command to the `QuestController` to change the state of a different quest.

**How to Use:**
1.  Place the node where you want the status change to occur (e.g., at the end of a quest branch).
2.  In the Properties Panel:
    *   `Target Quest ID`: Enter the unique ID of the quest you wish to affect. The field provides autocompletion for all known quest IDs in your project.
    *   `Action`: Choose the desired operation:
        *   `START`: Activates the target quest, setting its status to `ACTIVE`. The target quest will begin executing from its `Start Node`.
        *   `COMPLETE`: Marks the target quest as successfully completed.
        *   `FAIL`: Marks the target quest as failed.
        *   `MARK_AVAILABLE`: Sets the target quest to `AVAILABLE` (e.g. for Quest Boards, quest chains). The quest appears as offerable without starting automatically.
        *   `MOVE_TO_CUSTOM_POOL`: Moves the quest to a custom pool (e.g. "daily", "seasonal"). Requires `Custom Pool ID` to be set. Custom pools must be registered in **Quest Weaver Settings** → `additional_pool_scripts`. (v1.5+)

---

### Set Variable Node

![Set Variable Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_setvar_docs.png)

The **Set Variable Node** is your direct link to modifying your game's central state. It can create, overwrite, or mathematically alter variables within your designated `GameState` singleton. This is essential for tracking story progress, character stats, or world states that persist outside of a single quest.

**Core Concept:** This node acts as a direct command to your game's data layer, allowing quests to have a tangible and permanent effect on the game world.

**How to Use:**
1.  In the Properties Panel:
    *   `Variable Name`: The name of the variable you want to change in your `GameState` (e.g., `player_gold`, `met_the_king`).
    *   `Operator`: Choose how you want to modify the variable:
        *   `SET (=)`: Overwrites the variable with the new value.
        *   `ADD (+=)`, `SUBTRACT (-=)`, etc.: Performs the mathematical operation.
        *   `TOGGLE (~=)`: Flips a boolean value from `true` to `false` or vice-versa.
    *   `Value To Set`: The value to be used in the operation. This can be a static value (e.g., `100`, `true`, `"some_text"`) or a dynamic reference to another `GameState` variable by prefixing it with a dollar sign (e.g., `$other_variable`).

---

### Text Node

![Text Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_questText_docs.png)

The **Text Node** is used to update or add to a quest's player-facing text *after* it has already started. This is perfect for dynamically changing the quest description as the player makes progress or for adding new log entries that document their journey.

**Core Concept:** This node modifies the descriptive text associated with the currently running quest.

**How to Use:**
1.  Place the node at the point in the quest where the text should be updated.
2.  In the Properties Panel:
    *   `Target Property`: Choose what you want to modify:
        *   `ADD_TO_QUEST_LOG`: Appends the `Text Content` as a new entry in the quest log.
        *   `SET_QUEST_DESCRIPTION`: Overwrites the quest's main description with the `Text Content`.
    *   `Text Content`: Write the multi-line text you want to use for the log entry or the new description. This text is localization-ready.

---

### Set Objective Node (Complete Objective)

![Set Objective Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_completeObjective_docs.png)

The **Set Objective Node** (often used as "Complete Objective") changes the status of a specific manual objective from anywhere in your quest graph. Use it when an objective is fulfilled by reaching a story point rather than an automatic game event.

**Core Concept:** This node sends a direct command to the `QuestController` to find a specific, active objective and set its status.

**Actions:** `COMPLETE`, `FAIL`, or `RESET`. Default is `COMPLETE`.

**How to Use:**
1.  Ensure you have a `Task Node` elsewhere in your quest with an objective whose **Trigger Type** is set to `MANUAL`. Give this objective a unique ID (e.g., `sabotaged_the_engine`).
2.  Place the Set Objective Node at the point where the objective should change.
3.  In the Properties Panel, enter the objective ID into **`Target Objective ID`** and choose the desired **Action**.
4.  When the quest flow reaches this node, the system will update the objective's status.

---

### Start Scope / End Scope Nodes

![Start Scope Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_startScope_docs.png) ![End Scope Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_endScope_docs.png)

The **Start Scope** and **End Scope** nodes work together to define a self-contained, repeatable section within your quest graph. Any nodes placed between a `Start Scope` and an `End Scope` belong to that scope and can be reset by other nodes. This is a powerful feature for creating daily quests, repeatable mission loops, or quests with fail-states that require the player to retry a section.

**Core Concept:** These nodes act like parentheses `()` around a part of your quest, giving it a unique ID so it can be managed as a single unit.

**How to Use:**
1.  Place a `Start Scope Node` at the beginning of the repeatable section.
2.  Place one or more `End Scope Node`s at the end points of that section.
3.  In the Properties Panel for both the start and end nodes, assign the **exact same `Scope ID`** (e.g., `daily_delivery_loop`). This links them together.
4.  The `Start Scope Node` also has a `Max Executions` property. Set it to `0` for infinite repeats, or any other number to limit how many times the player can enter the loop. If the limit is reached, the `On Max Reached` output port will be triggered instead.
5.  Use a `Reset Progress Node` (see below) pointing to this `Scope ID` to reset the progress of all nodes within the scope.

---

### Reset Progress Node

![Reset Progress Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_resetScope_docs.png)

The **Reset Progress Node** is the control switch for your defined scopes. When activated, it finds all nodes within a target scope, reverts their status from `COMPLETED` or `ACTIVE` back to `LOCKED`, and optionally restarts the scope from its beginning.

**Core Concept:** This node "turns back the clock" for a specific section of your quest.

**How to Use:**
1.  Make sure you have a section of your graph defined by a matching `Start Scope` and `End Scope` with a unique `Scope ID`.
2.  Place the Reset Progress Node somewhere *outside* the scope you want to reset (e.g., in a failure branch or a "Take quest again" dialogue branch).
3.  In the Properties Panel:
    *   `Target Scope ID`: Enter the ID of the scope you wish to reset.
    *   `Restart Scope On Completion`: If checked, the quest flow will immediately jump back to the corresponding `Start Scope Node` after the reset is complete. If unchecked, the flow will continue from the `On Reset` output port of this node.

---

### Cancel Scope Node (v1.5+)

The **Cancel Scope Node** aborts a scope from outside—cleaning up all nodes within it (timers, listeners, state) and resetting the scope's execution counter—but **without** restarting the scope. The flow continues from this node's `Out` port. Use it when the player abandons a task, a timeout occurs, or an external event should stop the scope permanently.

**Core Concept:** Unlike Reset Progress, Cancel Scope does **not** jump back to the Start Scope. It stops the scope and moves on.

**How to Use:**
1.  Place the Cancel Scope Node outside the scope (e.g., connected to an Event Listener that fires on "player_abandoned" or "timeout").
2.  In the Properties Panel, set **Target Scope ID** to match the scope you want to abort.
3.  Connect the `Out` port to the next step (e.g., a failure branch, a dialogue, or an End Node).

---

### Sub Graph Node

![Sub Graph Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_subgraph_docs.png)

The **Sub Graph Node** allows you to execute an entirely different quest graph file from within your current quest. It's the equivalent of calling a function in programming. This is an incredibly powerful tool for reusing common logic, breaking massive quests into smaller, manageable parts, and keeping your graphs clean.

**Core Concept:** This node temporarily pauses the current graph, runs another quest graph from start to finish, and then returns to continue the original graph.

**How to Use:**
1.  Create a separate, self-contained quest file that you want to reuse (e.g., a complex dialogue sequence, a standard bounty-hunting procedure).
2.  In your main quest graph, add a Sub Graph Node.
3.  In the Properties Panel:
    *   `Quest Graph Path`: Select the `.quest` file you want to execute.
    *   `Wait For Completion`:
        *   If **checked (default)**, the main quest will pause at this node, wait for the entire sub-graph to reach an `End Node`, and only then will it activate its own `Out` port. This is the most common use case.
        *   If **unchecked**, the sub-graph will be started in the background, and the main quest will continue **immediately** without waiting for it to finish.