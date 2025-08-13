# Advanced Topics: Validation and Debugging

Quest Weaver is designed not just to help you build quests, but to help you build *better* quests. To achieve this, it comes with a powerful suite of built-in tools designed to catch errors, hunt down bugs, and give you a clear view of what's happening under the hood.

## The Quest Validator: Your Personal Quality Assurance Robot!

Ever built a huge, complex quest, only to find a single broken link meant the player could never complete it? The **Quest Validator** is your secret weapon against these kinds of frustrating logical errors.

Located in its own dock at the bottom of the Godot editor, the Validator is an automated proofreader for your quests. With a single click, it scans your entire active quest graph and runs a comprehensive set of checks to find common mistakes and potential problems.

![The Quest Validator Dock](https://github.com/undomick/godot_quest_weaver/raw/main/docs/media/QWvalidator_docs.png)

### How to Use The Validator

The workflow is beautifully simple:
1.  Work on your quest graph in the main editor view.
2.  When you're ready for a check-up, click the **"Validate Active Quest"** button in the Validator dock.
3.  The Validator will instantly run its analysis and present a list of its findings.

If the list is empty, you'll get a satisfying "No issues found." message. Congratulations! If it finds problems, they will be neatly organized in a list, color-coded by severity.

### Understanding the Results

The Validator categorizes its findings to help you prioritize what needs fixing:

*   <span style="color:red;">**ERROR**</span>: This is a critical, quest-breaking issue. An error means the quest flow is guaranteed to fail or get stuck at this point. **You should always fix these immediately.**
    *   *Examples:* An output port on a critical node is unconnected, leaving the player stranded. A `Quest Manipulator` node is trying to complete a Quest ID that doesn't exist.

*   <span style="color:orange;">**WARNING**</span>: This is a potential problem or a violation of best practices. While the quest might not technically break, a warning often indicates unintended behavior or a "dead" branch of your quest that can never be reached.
    *   *Examples:* You've created a series of nodes that have no incoming connections, making them impossible for the player to ever trigger. A `Branch Node` has both of its outputs unconnected.

*   <span style="color:lightblue;">**INFO**</span>: This is not an error, but a friendly suggestion from the Validator. It's a way of pointing out things you might have overlooked.
    *   *Examples:* A `Text Node` is empty. A `Compound Condition` has no sub-conditions.

### Jump Directly to the Problem!

This is where the Validator truly shines. You don't have to hunt for the problematic node in a massive graph.

**Just click on any entry in the results list.**

The Graph View will instantly pan and zoom directly to the node in question, selecting it so you can immediately inspect it in the Properties Panel and fix the issue. It's an incredibly fast and efficient way to debug your narrative logic and ensure your players have a smooth, bug-free experience.

---

## The QWLogger: Your In-Game Crystal Ball!

Next to the "Validation" tab in the bottom dock, you'll find the **"Debug Log Settings"** tab. This panel is your control center for Quest Weaver's built-in logging system, the `QWLogger`.

While the Validator checks your quests for errors *before* you run the game, the `QWLogger` gives you a live, detailed report of what your quests are doing *while* you play. It's an indispensable tool for understanding the runtime flow and diagnosing complex behavior.

![The Debug Log Settings Tab](https://github.com/undomick/godot_quest_weaver/raw/main/docs/media/QWlogger_docs.png)

### What is the Logger?

The `QWLogger` is a simple but powerful service that prints categorized messages to the Godot output console during gameplay. When you press **F5** to run your game, the logger becomes active. Different parts of the Quest Weaver engine will report their actions, such as:
*   When a quest starts or completes.
*   Which node is currently being executed.
*   Whether a `Branch Node` returned `True` or `False`.
*   When the system checks the player's inventory.
*   When a `Timer Node` starts, ticks, or finishes.

This provides a step-by-step text trace of your quest's execution, making it easy to see exactly where something might be going wrong.

### Controlling the Noise: Debug Categories

A complex quest can generate hundreds of log messages, which can be overwhelming. To solve this, the logger organizes messages into categories. The **Debug Log Settings** panel is a list of checkboxes that lets you turn these categories on or off **in real-time, without restarting the game!**

This allows you to filter the output and focus only on what you need to debug right now.

**The default categories include:**
*   **System:** Core plugin messages, like initialization status.
*   **Flow:** The most important category! Tracks which nodes are being activated and completed, and how the quest is progressing.
*   **Executor:** Detailed messages from the individual node logic scripts.
*   **Inventory:** Messages specifically related to inventory checks, like `give_item`, `take_item`, and objective progress for item collection.
*   **Animation:** Logs related to presentation nodes like `ShowUIMessageNode`.
*   **SaveLoad:** Messages from the persistence system when saving or loading the quest state.

#### How to Use the Debug Settings:

1.  Open the Quest Weaver editor and navigate to the **Quest Validator** dock at the bottom.
2.  Click on the **"Debug Log Settings"** tab.
3.  **Check** the categories you are interested in. For general quest flow debugging, `Flow` and `Executor` are the most useful. To debug an inventory issue, you might only enable `Inventory`.
4.  Press **F5** to run your game.
5.  Watch the Godot **Output** console. You will now only see messages from the categories you enabled.

Your settings are saved in the `addons/quest_weaver/debugger/debug_settings.tres` file, so they will persist between editor sessions. This gives you a powerful and flexible way to get exactly the information you need to build and debug your quests with confidence.