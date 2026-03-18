# The Editor UI: The Graph View

The **Graph View** is your creative canvas. This large, grid-based area is where you will visually design, connect, and organize the logic of your quests. It provides an intuitive, top-down perspective of your entire narrative flow, allowing you to see at a glance how every part of your story connects.

## Core Concepts

Working in the Graph View is all about creating and connecting nodes. Think of it like building a flowchart:

*   **Nodes are the steps** in your process (e.g., "Start Quest," "Give Task," "Check Condition").
*   **Connections are the arrows** that define the order of those steps, showing the path the quest will take at runtime.

## Navigation and Controls

Getting around the Graph View is simple and designed to feel familiar to users of other node-based editors.

*   **Pan the View:** Click and hold the **Middle Mouse Button** and drag to move the canvas around. You can also use the scroll bars at the edge of the view.
*   **Zoom In and Out:** Use the **Mouse Wheel** to zoom in for a detailed look at a specific node or zoom out to get a high-level overview of your entire quest.
*   **Select Nodes:**
    *   Click on a single node to select it.
    *   Hold **`Shift`** and click on multiple nodes to add them to your selection.
    *   Click and drag on an empty part of the canvas to draw a selection box and select multiple nodes at once.
*   **Move Nodes:** Click and drag any selected node to reposition it on the canvas.

## Building Your Quest

Creating a quest is a tactile and intuitive process.

#### Adding Nodes

The primary way to add a node is with the **Add Node Menu**.
1.  **Right-click** on any empty space in the graph where you want to add a new node.
2.  A context menu will appear, listing all available node types, neatly organized by category (Flow, Logic, Action, etc.).
3.  Click on the node type you wish to create, and it will appear on the graph at your cursor's position.

#### Making Connections

Connections define the flow of your quest. Data flows from the output ports (on the right side of a node) to the input ports (on the left side of another node).

1.  Click and hold on an **output port** of a node.
2.  Drag your mouse over to an **input port** of another node.
3.  Release the mouse button to create the connection wire.

A single output port can only have one outgoing connection. If you drag a new wire from an already connected output port, the old connection will be replaced.

#### Copy and Paste

*   **Copy:** Select one or more nodes and press **`Ctrl+C`** (or `Cmd+C` on Mac). Nodes and their connections (within the selection) are copied.
*   **Paste:** Press **`Ctrl+V`** (or `Cmd+V` on Mac) to paste at the cursor position. Pasted nodes receive new unique IDs.

#### Deleting Nodes and Connections

*   **To delete nodes:** Select one or more nodes and press the **`Delete`** key.
*   **To delete a connection:** Right-click on the connection wire. A "Disconnect" button will appear; click it to remove the wire.

The Graph View provides all the tools you need to visually construct your narrative, making the process of quest creation feel less like programming and more like storytelling.