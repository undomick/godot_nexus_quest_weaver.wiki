# Getting Started: Installation

Welcome to Quest Weaver! Getting the plugin up and running in your Godot project is a simple process. Just follow these steps, and you'll be ready to create your first quest in minutes.

Currently, there is only one way to install the plugin: manually from GitHub.

### Method 1: Manual Installation from GitHub

1.  **Download the Plugin:**
    *   Navigate to the [Quest Weaver GitHub repository](https://github.com/undomick/godot_quest_weaver).
    *   Click the green **`< > Code`** button.
    *   In the dropdown menu, select **"Download ZIP"**.

2.  **Unzip the File:**
    *   Locate the downloaded `.zip` file on your computer (e.g., `godot-quest-weaver-main.zip`).
    *   Unzip the contents. You will now have a folder with the same name.

3.  **Copy the `addons` folder:**
    *   Open the unzipped folder. Inside, you will see an `addons` directory.
    *   **Copy the entire `addons` folder.**

4.  **Paste into Your Project:**
    *   Navigate to the root directory of your Godot project (the folder containing your `project.godot` file).
    *   **Paste the `addons` folder** here. If you already have an `addons` folder, your system will merge the contents, placing the `quest_weaver` directory inside it.

---

### Final Step: Enable the Plugin

No matter which installation method you used, you must perform this final step to activate Quest Weaver.

1.  **Open Your Project in Godot.**
2.  Go to the main menu and select **Project -> Project Settings...**.
3.  Navigate to the **Plugins** tab.
4.  You will see "QuestWeaver" in the list of installed plugins. By default, it is disabled.
5.  Check the **"Enable"** box on the right-hand side.

That's it! The "Quest Weaver" tab will now appear at the top of your editor.

---

### Before Your First Quest

The **[[Quick Start: Your First Quest]]** tutorial includes a crucial **Step 0** that many new users overlook:

*   **Quest Scan Folder** — Quest Weaver must know where your quest files live. Set this in `quest_weaver_settings.tres` before creating quests.
*   **GameState** — Required if you use `Set Variable`, `Branch` conditions, or any node that reads/writes global variables. See **[[Setting up the GameState]]**.
*   **Inventory Adapter** — Required for `Give/Take Item` nodes and `ITEM_COLLECT` objectives. See **[[The Inventory Adapter]]**.

If you skip these, your quests may not run correctly. The Quick Start guides you through the Quest Scan Folder; for inventory-heavy quests, set up the GameState and Inventory Adapter first.