# Tutorial 2: The Daily Patrol (Repeatable Quests)

Welcome to the second tutorial! Now that you've mastered the basics, let's dive into a more advanced and powerful feature: creating **repeatable quests**. This is the foundation for daily missions, procedural bounty boards, or any scenario where you want the player to be able to do a section of a quest more than once.

In this guide, we will build a simple "daily patrol" quest that can be reset and played again. You will learn:
*   How to define a repeatable section using `Start Scope` and `End Scope` nodes.
*   How to use the `Reset Progress Node` to make a quest loop.
*   A practical application for the `Branch Node` to check a condition.

## The Concept

The core idea is to create a quest with two main paths:
1.  **The Patrol Loop:** The actual task the player performs (in our case, interacting with three checkpoints).
2.  **The Reset Path:** A separate branch that the player can trigger (e.g., by talking to the quest giver a day later) to reset the patrol loop.

## Step 1: Basic Setup

Let's start by setting up the quest structure.
1.  Create a new quest file named `daily_patrol.quest` in your `res://quests/` folder.
2.  Add a **`Start Node`** and an **`End Node`**.
3.  Add a **`Quest Context Node`** and configure it:
    *   **`Quest ID`**: `daily_patrol`
    *   **`Quest Title`**: `The Daily Patrol`
    *   **`Quest Description`**: `The captain of the guard has asked me to make a patrol round to ensure all checkpoints in the village are secure.`

## Step 2: Defining the Scope

Now, we'll define the part of our quest that will be repeated. We use `Start Scope` and `End Scope` for this.

1.  Add a **`Start Scope Node`**.
2.  Add an **`End Scope Node`**.
3.  In the Properties Panel for **both** nodes, set the **`Scope ID`** to the exact same name: `patrol_loop`. This links them together.

Your basic structure is now in place. All the nodes we place *between* these two will belong to our repeatable "patrol_loop".

## Step 3: Creating the Patrol Tasks

Our patrol will consist of checking three different checkpoints. We'll use simple `Task Nodes` for this.

1.  Between your Scope nodes, add three **`Task Nodes`** in a sequence.
2.  **Configure each Task Node** with a `MANUAL` trigger type and a unique description. This is because we'll imagine the player is reaching a location, and we will complete these objectives manually for this example.
    *   **Task Node 1:**
        *   Objective Description: `Check the North Gate`
        *   Trigger Type: `MANUAL`
    *   **Task Node 2:**
        *   Objective Description: `Check the Old Well`
        *   Trigger Type: `MANUAL`
    *   **Task Node 3:**
        *   Objective Description: `Check the Merchant's Stall`
        *   Trigger Type: `MANUAL`
3.  Add a **`Give/Take Item Node`** after the third task. Configure it to **GIVE** the player `50` `gold_coin` as a reward for completing the patrol.

## Step 4: Connecting the Patrol Loop

Now, wire up the main quest flow for a single run-through.

1.  `Start Node` (`Out`) -> `Quest Context Node` (`In`)
2.  `Quest Context Node` (`Out`) -> `Start Scope Node` (`In`)
3.  `Start Scope Node` (**`On Start`**) -> Task Node 1 (`In`)
4.  Task Node 1 (`Out`) -> Task Node 2 (`In`)
5.  Task Node 2 (`Out`) -> Task Node 3 (`In`)
6.  Task Node 3 (`Out`) -> The "GIVE" `Give/Take Item Node` (`In`)
7.  The "GIVE" node (`Success`) -> `End Scope Node` (`In`)
8.  `End Scope Node` (**`Scope Completed`**) -> `End Node` (`In`)

If you were to play this now, it would be a simple, one-time quest. Now for the fun part!

![Quest Graph showing only the main patrol loop](URL_TO_YOUR_PATROL_LOOP_IMAGE.png)

## Step 5: Creating the Reset Path

We need a way to reset the `patrol_loop` scope. We'll create a separate branch for this, simulating the player asking the guard captain for the quest again.

1.  Add a **`Branch Node`**. Place it somewhere below your main questline. We'll connect it later.
2.  In the Properties Panel for the Branch Node, add one condition:
    *   **Condition Type**: `CHECK_QUEST_STATUS`
    *   **Expected Status**: `COMPLETED`
    *   **Quest ID**: `daily_patrol` (the ID of this very quest!)
3.  Add an **`Event Listener Node`**. This will simulate the player talking to the NPC again.
    *   **Event Name**: `talked_to_captain`
4.  Add a **`Reset Progress Node`**.
    *   In its Properties Panel, set the **`Target Scope ID`** to `patrol_loop`.
    *   Make sure **`Restart Scope On Completion`** is **checked**.

## Step 6: Connecting the Reset Logic

Now, let's wire up this new branch.

1.  Connect the `Start Node`'s `Out` port **also** to the `Event Listener Node`'s `In` port. A `Start Node` can begin multiple branches at once!
2.  Connect the `Event Listener Node` (`On Event`) -> `Branch Node` (`In`).
3.  Connect the `Branch Node` (**`True`**) -> `Reset Progress Node` (`In`).

**The Logic:**
*   When the quest starts, it also begins listening for the `talked_to_captain` event.
*   If that event fires, the `Branch Node` checks: "Is the 'daily_patrol' quest completed?"
*   If `True`, it means the player has done the patrol at least once and is now asking to do it again. The flow proceeds to the `Reset Progress Node`.
*   The `Reset Progress Node` then resets all nodes inside the "patrol_loop" and automatically restarts the quest from the `Start Scope Node`. Awesome!

Here is what your final, magnificent graph should look like:

![Final Daily Patrol Quest Graph with Reset Loop](URL_TO_FINAL_GRAPH_WITH_LOOP_IMAGE.png)

## Step 7: Save and Experiment!

Save your quest file. To test this, you would need to manually fire the `talked_to_captain` event from your game after the quest is first completed.

You have now created a fully repeatable quest! This powerful pattern allows for endless replayability and is a cornerstone of dynamic game design. You can use this for any system that requires players to repeat a set of actions.
