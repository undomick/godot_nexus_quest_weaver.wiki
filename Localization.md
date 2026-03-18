Quest Weaver comes with a built-in localization system that integrates seamlessly with Godot's native **CSV-to-Translation** workflow. This allows you to write your quest texts inside the editor and automatically generate translation files for them.

**EditorTranslationParserPlugin (v1.2+):** `.quest` files are recognized by Godot's standard localization pipeline. In **Project → Project Settings → Localization**, Quest Weaver's parser plugin ensures that quest text keys are included when you export or scan for translatable strings.

## 1. Setup

Before you start translating, you need to tell Quest Weaver where to store the data and which languages you want to support.

1.  Locate the **Quest Weaver Settings** resource in your FileSystem:
    *   `res://addons/quest_weaver/quest_weaver_settings.tres`
2.  Look for the **Localization** section.
3.  **Localization Csv Path:** Define where the CSV file should be created.
    *   *Example:* `res://localization/quests.csv`
    *   *Note:* You can enter a path to a file that does not exist yet. Quest Weaver will create it for you.
4.  **Supported Locales:** Add the language codes you want to support (e.g., `en`, `de`, `es`, `jp`).
    *   Column 1 in the CSV will always be `keys`.
    *   These codes correspond to the subsequent columns.

---

## 2. Writing Quest Text

You can write text directly into the nodes of your Quest Graph. It is considered **Best Practice** to use unique **Keys** (IDs) instead of full sentences, but Godot supports both.

**Example:**
Instead of writing *"Find the lost sword"*, you write `QUEST_01_TITLE`.

### Supported Nodes
The scanner automatically looks for text in the following nodes and properties:

*   **Quest Context Node:** Title, Description, Log on Start
*   **Task Node:** Objective Descriptions
*   **Show UI Message Node:** Title, Message
*   **Text Node:** Text Content

---

## 3. Generating the CSV

Once you have written your keys/texts in the graphs:

1.  Open the [**Side Panel**](https://github.com/undomick/godot_nexus_quest_weaver/wiki/The-Side-Panel).
2.  Click the **Localization Button** (Translate Icon) in the toolbar.

**What happens now:**
1.  Quest Weaver scans **all** `.quest` files in your configured scan folder.
2.  It reads your existing CSV file (if present) to preserve existing translations.
3.  It adds new keys found in the quests.
4.  It adds new columns if you added new languages in the Settings.
5.  It saves the merged CSV file to disk.

---

## 4. Translating

1.  Open the generated `.csv` file in an external spreadsheet editor (LibreOffice Calc, Excel, Google Sheets).
2.  You will see the `keys` column filled with your quest texts.
3.  Fill in the translations for the other columns (`en`, `de`, etc.).
4.  **Save** and **Close** the file.

> **⚠️ Important:** Always close the CSV file in your external editor before clicking the "Update" button in Godot again. Spreadsheet software often locks the file, preventing Quest Weaver from writing new keys to it.

---

## 5. Using Translations in Game

Godot automatically imports `.csv` files as translation resources. You don't need to do anything else.

*   **Quest Log UI:** The provided example UI automatically uses `tr()` on titles and descriptions.
*   **Messages:** The `Show UI Message` node sends the text to your Presentation Manager, which should also use `tr()` before displaying it.

If you see your keys (e.g., `QUEST_01`) in the game instead of the text, make sure you have:
1.  Saved the CSV with the correct delimiter (Comma).
2.  Godot has re-imported the file.
3.  You have configured a default locale in your **Project Settings -> Localization**.

---

## 6. Changing the Language (Runtime)

Since Quest Weaver relies entirely on Godot's standard localization system, you change the language using the `TranslationServer`.

To change the language via code (e.g., in a Settings Menu or for testing):

```gdscript
# Switch to German
TranslationServer.set_locale("de")

# Switch back to English
TranslationServer.set_locale("en")
```

### Note on UI Updates
If you change the language while the game is running:
*   **Static UI:** Labels in your scenes that use keys directly in the inspector usually update automatically.
*   **Dynamic UI (Quest Log):** Since the Quest Log fetches text via code (`tr(quest_title)`), the text won't change magically while the window is open. You usually need to **close and re-open** the Quest Log (or call its update function) to see the new language.

### Quick Test
To quickly test if your CSV works without building a Settings Menu, you can force a language in your **Project Settings**:
1.  Go to **Project -> Project Settings**.
2.  Search for **Locale**.
3.  Set **Internationalization -> Locale -> Test** to `de` (or your target language code).
4.  Run the game. Godot will now start in that language.