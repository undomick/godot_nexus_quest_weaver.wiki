# The Editor UI: The Properties Panel

The **Properties Panel** is your primary interface for editing the details of your quests. It's a context-sensitive window that automatically displays all the editable settings for whatever node you currently have selected in the Graph View.

![The Properties Panel showing a Task Node](https://github.com/undomick/godot_quest_weaver/raw/main/docs/media/QWpanel_Properties_docs.png)

## Core Concept: Select a Node, Edit its Properties

The workflow is simple and intuitive:

1.  **Click on any node** in the main Graph View to select it.
2.  The Properties Panel will instantly populate with all the unique settings for that specific node type.
3.  Modify the fields, type in text, or select options from dropdown menus.
4.  Your changes are automatically saved to the quest data and registered with the Undo/Redo system.

This panel is where the magic happens. It's where you'll write dialogue, define quest objectives, set conditions, and configure the behavior of every single step in your story.

## Key Features

#### Context-Sensitive Display
The panel is smart. It knows whether you've selected a `Task Node`, a `Branch Node`, or a `Set Variable Node`. You will only ever be shown the properties that are relevant to your current selection, which keeps the interface clean and focused.

#### Undo/Redo Integration
Every change you make in the Properties Panel is a recorded action. If you accidentally change a setting or delete an objective, you can simply press `Ctrl + Z` (or `Cmd + Z`) to undo the action. This encourages experimentation and allows for a worry-free workflow.

#### Real-time Graph Updates
Changes made in the panel are often reflected immediately in the Graph View. For example:
*   Changing the **Title** of a `Backdrop Node` updates the title on the graph.
*   Modifying the **summary text** of a `Comment Node` live-previews the text on the node itself.
*   Adding or removing ports on a `Parallel` or `Random Node` will immediately redraw the node with the correct number of connection slots.

#### Built-in Helper Tools
To make your life easier, many fields in the Properties Panel come with helper tools. For example, fields that require an **Item ID** or a **Quest ID** will provide an auto-completing dropdown menu, populated with all the known items and quests in your project. This prevents typos and saves you from having to memorize every single ID.

The Properties Panel is designed to be the fastest and most efficient way to bring your quest ideas to life. By combining selection in the graph with editing in the panel, you have a complete, two-part system for building your game's narrative.