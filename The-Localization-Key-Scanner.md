# Tools: The Localization Key Scanner

Quest Weaver comes with a powerful built-in tool to help you manage the translation (localization) of your game's text. The **Localization Key Scanner** is a one-click solution that automatically finds all player-facing text within your quests and prepares it for translation.

This guide will walk you through the entire workflow, from initial setup to seeing translated text in your game.


## The Concept: How It Works

Manually tracking every piece of dialogue and every quest title for translation is tedious and prone to errors. The scanner automates this process:

1.  You write all your quest text (titles, descriptions, log entries, etc.) in your native language (e.g., English) directly in the Quest Weaver editor.
2.  You click the **"Update Localization Keys"** button.
3.  The scanner recursively searches through every `.quest` file in your designated `Quest Scan Folder`.
4.  It intelligently extracts all text from fields that are meant for the player to see.
5.  It compares this text against a CSV (Comma-Separated Values) spreadsheet file.
6.  Any text string that is **not** already in your CSV file is added as a new "key," ready for you or a translator to work on.

This ensures your translation file is always up-to-date and you never miss a line of text.

## Step 1: Setting Up Your CSV File

First, you need to create and configure a CSV file where Godot will store all your translations.

#### 1. Create the CSV File
*   You can use any spreadsheet program like LibreOffice Calc, Microsoft Excel, or Google Sheets.
*   Create a new, empty spreadsheet.
*   The **first row must be the header row**. It tells Godot which language each column represents. The first column **must be `keys`**. The following columns are the language codes (e.g., `en` for English, `de` for German, `es` for Spanish).
*   Your header should look like this: `keys,en,de,es`
*   Save this empty file somewhere in your Godot project, for example, as `res://translations/game_translations.csv`.

#### 2. Link the CSV in Quest Weaver Settings
Now, you need to tell Quest Weaver where to find this file.
1.  Open your `quest_weaver_settings.tres` resource.
2.  In the Inspector, find the **`[Automation]` -> `[Localization]`** section.
3.  Drag your newly created `game_translations.csv` file into the **`Localization Csv Path`** field.

## Step 2: Running the Scanner

This is the easy part!
1.  Work on your quests and write your text in English (or your base language).
2.  Whenever you've added new dialogue or text, simply click the **"Update Localization Keys"** button at the bottom of the Side Panel in the Quest Weaver editor.
3.  The scanner will run and print a confirmation in the Godot output log, telling you how many new keys were added.

When you open your CSV file now, you'll see all the new text has been added. The `keys` column and the column for your base language (e.g., `en`) will be automatically filled with the text you wrote.

```csv
keys,en,de,es
"Accept your duty!","Accept your duty!","",""
"Gather Metal (0 / 10)","Gather Metal (0 / 10)","",""
```

Now you or your translators can simply fill in the blank columns (`de`, `es`, etc.) with the correct translations.

## Step 3: Integrating Translations into Godot

The final step is to tell Godot to actually *use* your CSV file.

1.  In Godot, go to **Project -> Project Settings**.
2.  Navigate to the **Localization** tab.
3.  Under the **Translations** section, click **"Add..."**.
4.  Select your `game_translations.csv` file.

That's it! Godot now knows about all your translations.

When you run your game, Quest Weaver's UI components (like the `QuestLogUI`) will automatically use Godot's built-in `tr()` function. This function looks at the player's current language setting and replaces the English "key" with the appropriate translation from your CSV file.

By following this workflow, you can seamlessly manage localization for hundreds of lines of quest text with just a few clicks.