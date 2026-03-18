Quest Weaver provides a suite of tools to ensure your quests logic is sound before you ship, and to visualize exactly what is happening while your game runs.

---
<br>

![The Quest Validator Dock](https://github.com/undomick/godot_quest_weaver/raw/main/docs/media/QWvalidator_docs.png)

## 1. The Quest Validator

The **Validator** is a static analysis tool found in the bottom dock of the Quest Weaver editor. It scans the currently active graph for common logic errors and potential runtime issues.

### How to use
1. Open a quest graph in the editor.
2. Open the "Quest Validator" dock at the bottom.
3. Use one of the validation buttons:
    *   **Validate Active Quest** — Use while editing a single quest for fast feedback.
    *   **Validate Opened Quests** — Use when you've been working on several open quests and want to check all of them.
    *   **Validate All Quests** — Use before releasing or after project-wide changes; scans every quest in the Quest Registry.

### Validation Checks
The tool checks for various issues, categorized by severity:
*   ❌ **Errors:** Critical issues that will likely break the quest (e.g., missing Quest IDs, infinite loops, missing target references).
*   ⚠️ **Warnings:** Logical flaws that might be intentional but are risky (e.g., unconnected output ports, unreachable/orphan nodes).
*   ℹ️ **Info:** Suggestions or minor observations.

### Jump to Node
If the Validator finds an issue, you can **click on the error message** in the list. The Graph Editor will automatically focus, center, and zoom in on the specific node responsible for the issue.

---
<br>

![The Live-Debugger](https://github.com/undomick/godot_quest_weaver/raw/main/docs/media/live-debugger.gif)
## 2. The Live Debugger

Quest Weaver features a fully integrated **Live Debugger**. It allows you to watch the flow of your quests in real-time within the Graph Editor while your game is running.

### Quest Weaver Debugger Tab (v1.2+)
When running the game, open the Godot **Debugger** bottom panel and select the **"Quest Weaver"** tab. It shows active instances, status, variables, and objective states for real-time inspection.

### How to use
There is no setup required.
1. Open the Quest Weaver Editor.
2. **Run your game** (F5 / Play Button) from the Godot Editor.
3. Select the quest file you want to observe in the Side Panel.

### Visual Feedback
The nodes in the graph will change their appearance based on their runtime state:

*   🟧 **Pulsing Orange Border:** The node is **Active**. It is currently executing logic or waiting for a condition/timer/event.
*   🟩 **Green Border:** The node is **Completed**. The flow has passed through this node successfully.
*   🟥 **Red Border:** The node has **Failed** (e.g., failed to take items or a specific failure path was chosen).

> **Note:** You can switch between different quest files in the editor while the game runs. The debugger will automatically update the visuals to reflect the state of the currently viewed quest.

---
<br>

![The Debug Log Settings Tab](https://github.com/undomick/godot_quest_weaver/raw/main/docs/media/QWlogger_docs.png)

## 3. Console Logging

For a more detailed, text-based history of what is happening under the hood, Quest Weaver writes logs to the Godot Output console.

### Performance Monitors (v1.4+)
In debug builds, the Debugger → **Monitors** panel shows Quest Weaver metrics: `RuntimeTotal`, `StateActive`, `StateCompleted`, `StateFailed`, `StateAvailable`, `StateUnavailable`. Use these to profile quest system performance.

### Configuring Logs
You can filter which systems should write to the console by editing the **Debug Settings**:
1. Locate `res://addons/quest_weaver/core/debug_settings.tres`.
2. Toggle the categories you are interested in:
    *   **Flow:** Node activation, connection traversal, state changes.
    *   **Inventory:** Item checks, give/take operations.
    *   **Executor:** Detailed execution logic of specific nodes.
    *   **System:** Core system messages (Save/Load, Cleanup).