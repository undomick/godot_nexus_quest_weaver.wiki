Welcome to the official documentation for **Quest Weaver**, a powerful and flexible node-based quest editor for Godot 4.x!

This wiki is your comprehensive guide to understanding, using, and extending the plugin. Whether you're a designer, a writer, or a programmer, you'll find everything you need to start weaving incredible stories.

![Quest Weaver Editor Screenshot]

---

## First Time Here?

If you're brand new to Quest Weaver, follow this path—you won't get lost:

1.  **[[Installation]]** — Install the plugin and enable it in Godot.
2.  **Set up your project** — Before creating quests, configure the **Quest Scan Folder** and (for fetch/inventory quests) the **GameState** and **Inventory Adapter**. The [[Quick Start: Your First Quest]] tutorial walks you through this in Step 0.
3.  **[[Quick Start: Your First Quest]]** — Create your first quest in about 10 minutes.

---

## Where to Start?

Whether you're new to Quest Weaver or a returning user, here are the best places to begin:

*   **New Users:** The **[[Quick Start: Your First Quest]]** tutorial is the perfect place to start. In just 10 minutes, you will create a complete, functional quest and learn the core concepts of the editor.

*   **Developers:** If you want to connect Quest Weaver to your game's existing systems, head over to the **[[API Reference]]** section. You'll find guides on setting up your `GameState`, connecting your inventory, Quest Boards, Pools, and the event system.

## Core Concepts

Quest Weaver is built on a few simple but powerful ideas:

*   **Graphs are Quests:** Every quest is a visual graph made of nodes and connections. This makes it easy to see the flow of your narrative at a glance.
*   **Nodes are Actions:** Each node represents a specific action or logical check, like displaying text, giving an item, or branching the story based on a player's choice.
*   **Decoupled by Design:** The plugin is designed to be non-intrusive. It manages the quest logic internally and communicates with your game through clean interfaces like adapters and global events, keeping your codebase tidy.
*   **Blueprint & Instance:** Every quest file (`.quest`) is a blueprint. When a player accepts or starts a quest, Quest Weaver creates a runtime instance. That separation lets you save/load progress, run multiple quests in parallel, and keep your graphs clean.

## Navigating the Documentation

Use the sidebar on the right to navigate through the different sections of the wiki.

*   **Getting Started:** Covers installation and your first tutorial.
*   **The Editor UI:** A detailed breakdown of the different parts of the Quest Weaver editor.
*   **Node Reference:** A comprehensive encyclopedia of every available node and what it does.
*   **Integrating with Your Game:** Technical guides for programmers to connect the plugin to their projects.
*   **Advanced Topics:** For power users who want to create custom nodes or understand the deeper mechanics.
*   **Frequently Asked Questions (FAQ):** Find quick answers to common problems and questions.

I hope you enjoy using Quest Weaver. Happy developing!