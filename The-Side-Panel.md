# The Editor UI: The Side Panel

The **Side Panel**, located on the left-hand side of the Quest Weaver editor, is your central hub for managing your quest files. It acts as a bookmarking system and file browser, allowing you to quickly create, open, and navigate between your different quest graphs.

![The Side Panel showing several open files](https://github.com/undomick/godot_quest_weaver/raw/main/docs/media/QWpanel_Side_docs.png)

## Core Concept: A Bookmark System for Your Quests

Instead of digging through your project's file system every time, the Side Panel keeps a persistent list of your "open" quest files for the current session. This allows you to treat your quests like tabs in a browser, making it incredibly fast to switch between the main story, a side quest you're working on, and a reusable sub-graph.

## Features and Functionality

#### File Management Buttons

At the very top of the panel, you'll find three essential buttons:

*   **New:** Opens a file dialog to create and save a new, empty `.quest` graph file.
*   **Open:** Opens a file dialog to browse for an existing `.quest` file and add it to your open files list.
*   **Save:** Saves all unsaved changes for the **currently active** quest graph. This button is only enabled when there are unsaved changes.

#### The Open Files List

This is the main area of the panel. It shows an alphabetized list of all the quest files you currently have "open."

*   **Selecting a file:** Clicking on any file name in this list will immediately make it the active graph in the Graph View.
*   **Unsaved Indicator:** Files with unsaved changes will be marked with a `(*)` suffix, just like unsaved scripts in the Godot editor.
*   **Filtering:** Use the search bar at the top of the list to quickly filter your open files by name.

#### Context Menu (Right-Click)

Right-clicking on any file in the list will open a powerful context menu with several useful actions:

*   **Close:** Closes the selected file, removing it from the open files list. If it has unsaved changes, you will be prompted to save or discard them first.
*   **Close All Others:** Closes every file *except* for the one you right-clicked on.
*   **Close All:** Closes all currently open files.
*   **Save:** Saves just the selected file (this is useful for saving a background file without switching to it).
*   **Save All:** Saves all files in the list that have unsaved changes.

#### Additional Tools

*   **Update Localization Keys:** This button, located at the bottom of the panel, triggers the **[[Localization Scanner]]**. It will scan all quests in your configured `Quest Scan Folder` for player-facing text and add any new, untranslated keys to your localization CSV file.
*   **Documentation & Support Links:** Quick links to open the official documentation or support pages.

The Side Panel is designed to streamline your file management, keeping you focused on creating quests instead of searching for files.