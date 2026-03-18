# Quick Start: Your First Quest ("The First Errand")

Welcome to your first adventure with Quest Weaver! This tutorial will guide you step-by-step through the process of creating a complete, classic "fetch quest."

### What You Need Before Starting

*   Quest Weaver **installed and enabled** (see **[[Installation]]**).
*   A **Quest Scan Folder** configured (Step 0 below).
*   For this fetch quest to work at runtime: a **GameState** and **Inventory Adapter** must be set up. If you skip them, the quest graph will be valid, but Give/Take Item and ITEM_COLLECT objectives will not function. See **[[Setting up the GameState]]** and **[[The Inventory Adapter]]** for setup.

By the end of this guide, you will have learned:
*   How to properly set up your project for Quest Weaver.
*   How to create and connect the basic nodes of a quest.
*   How to define a quest's identity using the `Quest Context Node`.
*   How to create a "collect item" objective with the `Task Node`.
*   How to reward the player and officially complete the quest.

Let's get started!

### Step 0: A Critical First Step - Setting Your Scan Folder

Before we create our first quest, there's one crucial setup step. Quest Weaver needs to know where you plan to save all your quest files so it can automatically discover them and register their unique IDs.

1.  In the Godot FileSystem dock, create a new folder where all your quests will live. A good choice is `res://quests/`.
2.  Find and open your `quest_weaver_settings.tres` resource file.
3.  In the Inspector, find the **`[Automation]`** group.
4.  Drag your newly created `quests` folder into the **`Quest Scan Folder`** field.

![Setting the Quest Scan Folder](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QWSettings_QuestFolder.png)

**Golden Rule:** From now on, **always save your quest files inside this folder** (or any subfolder within it). This ensures that features like Quest ID autocompletion will work correctly. You can always change this folder later if you decide to restructure your project.

### Step 1: Create a New Quest File

With our project configured, let's make our first quest!

1.  Open the Quest Weaver main view (click the "Quest Weaver" tab at the top of the editor).
2.  In the Side Panel on the left, click the **"New"** button.
3.  A file dialog will appear. Navigate into your `res://quests/` folder.
4.  Name the file `first_errand.quest` and click **Save**.

The Graph View is now a blank canvas, ready for your story!

### Step 2: Place the Essential Nodes

Every quest graph needs a beginning and an end.

1.  **Right-click** anywhere in the empty graph. The "Add Node" menu will appear.
2.  Select **`Start Node`**. A "Start" node will appear on your graph.
3.  **Right-click** again somewhere to the right of the Start Node.
4.  Select **`End Node`**.

You now have the two essential boundary nodes for any quest flow.

### Step 3: Define the Quest's Identity

Now, let's give our quest its name and purpose. For this, we use the `Quest Context Node`.

1.  Right-click between the Start and End nodes and add a **`Quest Context Node`**.
2.  In the Properties Panel on the right (if it's not visible, select the `Quest Context` node again), fill in the following details:
    *   **`Quest ID`**: `first_errand` (This must be a unique ID across your entire project).
    *   **`Quest Title`**: `The First Errand` (This is what the player will see).
    *   **`Quest Description`**: `The village blacksmith needs help. He has run out of scrap metal and has asked me to gather some from the nearby fields.`
    *   **`Log On Start`**: `I've agreed to help the blacksmith by gathering 5 pieces of scrap metal.`

### Step 4: Create the Objective

This is the core task for the player. We need them to collect 5 pieces of `metal_scraps`.

1.  Right-click and add a **`Task Node`**.
2.  In the Properties Panel for the Task Node, you'll see an "Objectives" section. Click the **"Add Objective"** button.
3.  A new objective editor will appear. Configure it as follows:
    *   **`Description`**: `Gather Metal Scraps`
    *   **`Trigger Type`**: Choose `ITEM_COLLECT` from the dropdown.
    *   New fields will appear. In the **`Item ID`** field, type `metal_scraps`.
    *   In the **`Amount`** field, set the value to `5`.

### Step 5: Define the Reward and Conclusion

After the player completes the task, we need to take the quest items, give a reward, and officially mark the quest as "completed".

1.  Add a **`Give/Take Item Node`**. In its Properties Panel, set it up to **TAKE** 5 `metal_scraps` from the player.
2.  Add a second **`Give/Take Item Node`**. Set this one up to **GIVE** 1 `quest_foliant` to the player as a reward.
3.  Add a **`Set Quest Node`** (also shown as "Quest Manipulator" in older docs). This node will tell the system that the quest is officially done.

### Step 6: Save and Register the Quest ID

This is a crucial workflow step in Quest Weaver. For our **Set Quest Node** to know *which* quest to complete, the quest's ID must first be registered by the system. The easiest way to trigger this is to save the file.

1.  Click the **Save** button in the Side Panel (or press `Ctrl+S`).
2.  In the Godot Output log at the bottom, you will see a message like `[QuestRegistrar] Quest Registry updated.` This confirms that Quest Weaver now knows about your new "first_errand" quest.

### Step 7: Configure the Final Node

Now that the ID is registered, we can configure our final node.

1.  Select the **`Set Quest Node`**.
2.  In the Properties Panel, click into the **`Target Quest ID`** field. A dropdown with autocompletion should appear!
3.  Select or type **`first_errand`**.
4.  Ensure the **`Action`** is set to `COMPLETE`.

### Step 8: Connect Everything!

Let's wire up the final flow.

1.  `Start Node` (`Out`) -> `Quest Context Node` (`In`)
2.  `Quest Context Node` (`Out`) -> `Task Node` (`In`)
3.  `Task Node` (`Out`) -> The "TAKE" `Give/Take Item Node` (`In`)
4.  The "TAKE" node (`Success`) -> The "GIVE" `Give/Take Item Node` (`In`)
5.  The "GIVE" node (`Success`) -> `Set Quest Node` (`In`)
6.  `Set Quest Node` (`Out`) -> `End Node` (`In`)

Your final graph should look something like this:

![Completed First Errand Quest Graph](https://github.com/undomick/godot_quest_weaver/blob/main/docs/media/QW_FirstQuest_docs.png)

### Step 9: Save and Celebrate!

Click the **Save** button one last time.

**Congratulations!** You have just created your first fully functional quest in Quest Weaver. You've learned how to define a quest, create an objective, reward the player, and formally complete the quest. With these fundamental skills, you are now ready to explore more complex nodes and build incredible adventures!

---

### Troubleshooting

*   **Give/Take Item or ITEM_COLLECT doesn't work in-game?** — Make sure you've registered an **Inventory Adapter** in Quest Weaver Settings and set up a **GameState**. See **[[The Inventory Adapter]]** and **[[Setting up the GameState]]**.
*   **Quest ID autocompletion is empty?** — Save your quest file first so it gets registered. Check that the file is inside your **Quest Scan Folder**.
*   **Quest doesn't appear in the game?** — You must call `QuestWeaverGlobal.start_quest_id("first_errand")` from your game (e.g. when the player talks to the NPC). See **[[API Reference]]**.
