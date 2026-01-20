# Node Reference: Utility Nodes

Utility nodes are non-functional, editor-only tools designed to help you organize and document your quest graphs. They have no effect on the quest's logic or the gameplay experience at runtime; their sole purpose is to make your graphs cleaner, more readable, and easier for you and your team to understand.

---

### Comment Node

The **Comment Node** is a simple, resizable box that allows you to leave notes, reminders, or explanations directly inside your quest graph. Use them to document complex logic, explain the purpose of a particular branch, or leave to-do notes for yourself or other team members.

**Core Concept:** A digital sticky note for your quest graph. It does nothing at runtime and is purely for documentation.

**How to Use:**
1.  Add a `Comment Node` anywhere in your graph. It does not need to be connected to anything.
2.  In the Properties Panel, write your notes in the **`Text`** field. The text will automatically appear on the node in the graph.
3.  Click and drag the handles at the edges of the node in the graph to resize it to fit your text perfectly.

---

### Backdrop (currently not working as intended)

The **Backdrop** is a large, colored, and (not yet) resizable container that you can place *behind* other nodes. Its purpose is to visually group related sections of your quest graph together.

**Core Concept:** A visual grouping tool to organize your graph into logical sections like "Chapter 1: The Escape," "Optional Side Content," or "Combat Logic."

**How to Use:**
1.  **Manual Creation:** Add a `Backdrop Node` to your graph. In the Properties Panel, you can:
    *   Set a **`Title`** that will be displayed at the top of the frame.
    *   Change its **`Color`** to visually distinguish different sections.
    *   Adjust the **`Title Font Size`**.
    *   Manually resize the frame by dragging its edges in the graph, then move your other nodes on top of it.
2.  **Automatic Creation (Recommended):**
    *   Select multiple nodes in your graph by holding `Shift` and clicking on them, or by dragging a selection box around them.
    *   Right-click to open the "Add Node" menu.
    *   Select the option **"Create Backdrop from Selection"**.
    *   A Backdrop Node will be automatically created, perfectly sized and positioned to contain all the nodes you had selected.