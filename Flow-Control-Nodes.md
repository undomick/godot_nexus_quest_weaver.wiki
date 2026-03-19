# Node Reference: Flow Control Nodes

Flow Control nodes are the backbone of your quest's narrative structure. They direct the sequence of events, create choices, handle parallel tasks, and manage the overall progression of your story.

> **Note:** The **Event Listener** node (Game → Quest) is documented in **[[Using Event & EventListener Nodes]]**.

---

### Branch Node

![Branch Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_branch_docs.png)

The **Branch Node** is the primary tool for creating choices and conditional logic in your quests. It evaluates a list of one or more conditions and directs the quest flow down one of two paths: `True` or `False`. This allows you to create dynamic quests that react to the player's actions, stats, or the state of the game world.

**Core Concept:** At its heart, the Branch Node asks a question. If the answer is "yes" (all conditions are met), the `True` branch is taken. If the answer is "no", the `False` branch is taken.

**How to Use:**
1.  Connect the incoming quest flow to the `In` port.
2.  In the Properties Panel, select a **Logic Operator**:
    *   `AND`: **All** conditions in the list must be true for the result to be `True`.
    *   `OR`: **Any** single condition in the list can be true for the result to be `True`.
3.  Click **"Add Condition"** to define your checks. This can be anything from checking if the player has an item (`CHECK_ITEM`) to checking a global game variable (`CHECK_VARIABLE`).
4.  Connect the `True` output port to the nodes that should execute if the conditions are met.
5.  Connect the `False` output port to the nodes that should execute if the conditions are not met. (This is optional-an unconnected branch simply ends.)

---

### Parallel Node

![Parallel Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_parallel_docs.png)

The **Parallel Node** allows you to activate multiple quest branches simultaneously. When the quest flow enters this node, it immediately triggers all of its output ports at the same time. This is perfect for creating quests where the player is given multiple objectives that can be completed in any order.

**Core Concept:** The Parallel Node splits one path into multiple, independently running paths.

**How to Use:**
1.  Connect the incoming flow to the `In` port.
2.  By default, the node has two outputs. You can add or remove ports in the Properties Panel using the **"Add Output"** button.
3.  Each output port can have an optional **condition**. If a condition is set, that specific branch will only fire if its condition is met. If no condition is set, it will always fire.
4.  Connect each output port to the start of a separate quest branch. These branches will now run at the same time.

---

### Synchronize Node

![Synchronize Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_synchronize_docs.png)

The **Synchronize Node** is a **Pattern Matching Gate**. Unlike the simple **All Complete** or **Any Complete** nodes, it lets you define *which combination* of parallel arrivals triggers *which* output(s). Each output has a pattern: for every input, you set **Ignore** (-), **Required** (✓), or **Forbidden** (X). When the current input state matches a pattern, that output fires. This supports success/partial/failure branches, race outcomes, and custom merge logic.

**Core Concept:** Multiple parallel branches feed into inputs. When they arrive, the node checks each output’s pattern. An output fires if its pattern matches (all Required inputs have arrived, no Forbidden inputs have arrived, Ignored inputs don’t matter). **Logic Mode** controls whether only the first match fires (Exclusive) or all matches fire (Parallel).

**How to Use:**
1.  Connect the ends of your parallel branches to the **Input** ports (In 1, In 2, …). Use "Add Input" / "Add Output" in the Properties Panel.
2.  Configure the **Pattern Matrix** (rows = inputs, columns = outputs). Each cell sets how that input affects that output:
    *   **`-` (Ignore)**: This input does not matter for this output.
    *   **`✓` (Required)**: This input *must* have received flow for this output to fire.
    *   **`X` (Forbidden)**: This input *must not* have received flow (e.g. "A arrived but B did not").
3.  Set **Logic Mode**:
    *   **Exclusive (Priority)**: The **first** matching output fires; others are skipped. Use for mutually exclusive outcomes (Success / Partial / Failure).
    *   **Parallel (Gateway)**: **All** matching outputs fire. Use when several paths should continue at once.
4.  **Keep Listening**: If enabled, the node can fire again when new inputs arrive (for loops). If disabled, it fires once and completes.
5.  Name output ports (e.g. "Success", "Partial", "Failure"). Each can have an optional **Condition** for extra checks after the pattern matches.
6.  Connect each output to the next step in your quest.

**Example:** Inputs A, B, C from three parallel branches. Output "All Done" has `[Required, Required, Required]` → fires when all three arrive. Output "Partial" has `[Required, Ignore, Forbidden]` → fires when A arrived and C did not (B ignored). In Exclusive mode, the first match in output order wins; in Parallel mode, both could fire.

---

### Random Node

![Random Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_random_docs.png)

The **Random Node** introduces an element of chance into your quests. When activated, it will randomly select and fire only **one** of its output ports based on a weighted probability. This can be used for random loot, unpredictable NPC reactions, or procedural quest elements.

**Core Concept:** The Random Node takes a single path and randomly directs it down one of several possible outcomes.

**How to Use:**
1.  Connect the incoming flow to the `In` port.
2.  In the Properties Panel, you can add or remove output choices.
3.  For each output, assign a **Weight**. The weight is not a percentage, but a relative chance.
    *   *Example:* If "Choice A" has a weight of `75` and "Choice B" has a weight of `25`, Choice A is three times more likely to be chosen than Choice B. The editor will automatically calculate and display the percentage chance for you.
4.  Connect each output port to the start of a different outcome branch.

---

### Wait Node

![Wait Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_wait_docs.png)

The **Wait Node** is a simple but essential tool for pacing. It pauses the entire quest flow at its position for a specified duration before continuing. This can be used to create dramatic pauses, wait for an animation to finish playing, or simply to time events.

**Core Concept:** This node blocks its branch of the quest from continuing for a set amount of time.

**How to Use:**
1.  Place the Wait Node in your quest graph where you need a pause.
2.  In the Properties Panel, set the **Wait Duration** in seconds (can be a fraction, e.g., `0.5`).
3.  The quest flow will automatically continue from the `Out` port once the timer has finished.

---

### Timer Node

![Timer Node](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWnodes_timer_docs.png)

The **Timer Node** is a more advanced, non-blocking timer. Unlike the Wait Node, it allows the quest to continue immediately while the timer runs in the background. It provides multiple outputs to trigger different events as the timer runs.

**Core Concept:** This node starts a background timer and fires signals at different points without stopping the main quest flow.

**How to Use:**
1.  Connect the incoming flow to the `In` port. This will start the timer.
2.  In the Properties Panel, set the **Duration** in seconds.
3.  Connect the output ports:
    *   `On Start`: Fires **immediately** when the timer begins. This is useful for continuing the main quest line while the timer runs.
    *   `On Tick`: Fires **every second** that the timer is running. Useful for periodic events.
    *   `On Finish`: Fires once the timer's duration has been reached.

---

### Anchor Node

The **Anchor Node** is a named target point for **Jump To** nodes. It has no input ports-only an `Out` port that activates when a Jump To node targets it. Use anchors to organize long graphs without drawing wires across the entire canvas.

**Core Concept:** A bookmark or label that Jump To nodes can jump to by name.

**How to Use:**
1.  Place an Anchor Node where you want the flow to land.
2.  In the Properties Panel, set a unique **Anchor Name** (e.g., `daily_loop_start`, `failure_branch`).
3.  Use a **Jump To** node elsewhere in the graph and set its **Target Anchor Name** to match.

---

### Jump To Node

The **Jump To Node** teleports the execution flow to an **Anchor Node** with the matching name within the same quest graph. After jumping, all currently active nodes in that branch are stopped.

**Core Concept:** A goto-style control flow. Use for loops, skip sequences, or simplifying complex wiring.

**How to Use:**
1.  Add an Anchor Node and give it a name.
2.  Place a Jump To node in your flow.
3.  Set **Target Anchor Name** in the Properties Panel to the Anchor's name. The flow will jump there when this node is reached.

---

### Any Complete Node (v1.3+)

The **Any Complete Node** continues as soon as the **first** of multiple parallel inputs completes. It is the opposite of the **All Complete Node**—here you want a race pattern (e.g., "first to reach the finish line wins").

**Core Concept:** Merges multiple paths and proceeds when any one of them completes.

**How to Use:**
1.  Connect 1–16 input ports from different parallel branches.
2.  Connect the single `Out` port to the next step. As soon as any input receives flow, the node fires and continues.
3.  Use the Properties Panel to add or remove input ports (1–16).

---

### All Complete Node (v1.5+)

The **All Complete Node** is the opposite of the Any Complete Node. It continues only when **all** of its parallel inputs have completed. This is ideal for synchronizing multiple branches-for example, when the player must finish all three objectives before a reward is triggered.

**Core Concept:** Merges multiple paths and proceeds only when every input has received flow.

**How to Use:**
1.  Connect the ends of your parallel branches to the various `In` ports. Use the Properties Panel to set the **Input Ports** count (1–16).
2.  Connect the single `Out` port to the next step. The node will fire only after every connected input has completed.
3.  Use it after a Parallel Node when you need all branches to finish before continuing (gateway pattern).

---

### Switch Node (v1.5+)

The **Switch Node** performs variable-based branching. It reads a value from the GameState or Quest Instance (a variable set by a **Set Variable Node** or similar) and routes the flow to the matching output port. If no case matches, the flow goes to the **Default** port.

**Core Concept:** Like a switch/case statement in programming-routes flow based on a variable's value.

**How to Use:**
1.  In the Properties Panel, enter the **Variable** name (e.g., `quest_phase`, `player_choice`, `difficulty`).
2.  Add cases: each case has a **Value** (e.g., `1`, `true`, `"hard"`) and a **Port Name** (e.g., `Phase 1`, `Easy Mode`).
3.  Connect each output port (including Default) to the appropriate branch.
4.  Ensure the variable is set earlier in the quest (e.g., via a Set Variable Node) or in your GameState before the Switch is reached.

---
