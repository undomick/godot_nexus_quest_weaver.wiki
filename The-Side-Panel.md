# The Editor UI: The Side Panel

The **Side Panel** is your command center for project management within Quest Weaver. It sits on the left side of the editor and allows you to create, open, organize, and save your quest graphs efficiently.

![The Side Panel showing several open files](https://github.com/undomick/godot_quest_weaver/raw/main/docs/media/QWpanel_Side_docs.png)

## Toolbar

The toolbar at the top provides quick access to file operations and project-wide tools.

### 1. Create Quest (Cyan)
*   **New File:** Toggles a quick-input field below the toolbar.
*   **Usage:** Enter a name (e.g., `kill_rats` or `act1_intro`) and press Enter.
*   **Result:** Creates a new `.quest` file in your configured *Quest Scan Folder* and automatically adds a mandatory **Start Node**.

### 2. Open Quests (Orange)
*   **Open File:** Opens a standard file dialog to select a single `.quest` file.
*   **Open Folder:** Opens a directory selection dialog. Quest Weaver will recursively scan the selected folder and open **all** `.quest` files found inside. This is perfect for loading a specific "Act" or "Chapter" of your game at once.

### 3. Save (Green)
*   **Save Active:** Saves the currently focused quest graph.
*   **Save All:** Saves **all** currently open quests that have unsaved changes. This is a massive time-saver when refactoring multiple quests.

### 4. Localization (Magenta)
*   **Update CSV:** Scans all quest files in your project for translatable text (Titles, Descriptions, Messages) and updates your localization CSV file defined in the *Quest Weaver Settings*. It adds new keys automatically while preserving existing translations.

---

## The Quest Tree

The list below the toolbar displays all currently open quest files.

### Categories
Quest Weaver organizes your files automatically. It reads the **"Graph Category"** property from the **Start Node** of each quest and groups them accordingly in the tree (e.g., `!UberQuest`, `Act 1`).
*   Files without a specific category in their Start Node appear under `Uncategorized`.

### Status Indicators
*   **White Text:** The file is saved and up to date.
*   **Orange Text + (*):** The file has unsaved changes.

---

## Interactions

### Context Menu
**Right-click** on any file or category to access advanced options:
*   **Open / Activate:** Switches the main editor view to this quest.
*   **Save / Save All:** Saves specific files.
*   **Close:** Removes the file from the list (does not delete it).
*   **Show in FileSystem:** Highlights the file in Godot's FileSystem dock.
*   **Copy Path / UID:** Copies the resource path or the unique ID to your clipboard.
*   **Collapse All Other Categories** *(v1.3+):* Right-click on a category or file to collapse all other categories. Useful to focus on one group without closing others.

### Drag & Drop
You can drag a quest file from the Side Panel tree and drop it into specific fields in the [**Properties Panel**](https://github.com/undomick/godot_nexus_quest_weaver/wiki/The-Properties-Panel).
*   **Example:** Drag a quest file into the `Quest Graph Path` property of a **SubGraph Node** to quickly link them.