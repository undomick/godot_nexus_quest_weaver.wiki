# Integrating with Your Game: Quest Board and Pools

Quest Weaver provides built-in support for Quest Boards (offerable quests) and extensible Pool management for organizing quest states.

---

## 1. Quest Board UI (v1.3+)

The **QuestBoardUI** is a runtime widget that displays quests in the `AVAILABLE` state and lets the player accept them.

### Setup

1. Add the example scene to your game (e.g. `res://addons/quest_weaver/editor/ui_runtime/quest_board_ui.tscn`), or instantiate `QuestBoardUI` in code.
2. Create an Input Action (e.g. `toggle_quest_board`) in Project Settings if you want keyboard access.
3. The UI automatically connects to `QuestWeaverServices.quest_controller` and listens for `quest_became_available`, `quest_started`, and `quest_data_changed`.

### Making Quests Available

Use the **Set Quest Node** with action `MARK_AVAILABLE` to move a quest into the AVAILABLE state. The Quest Board will then show it. Example: when a player talks to an NPC, a quest graph fires `MARK_AVAILABLE` on a side quest.

### Accept Flow

When the player clicks "Accept" on a board entry, the UI calls `QuestController.start_quest_id(quest_id)`. The `can_accept_quest()` check runs automatically—if conditions fail, the quest will not start. Connect to `quest_accepted` or `quest_rejected` on the `QuestController` for custom logic.

### Acceptance Conditions

Add custom conditions that must pass before a quest can be accepted:

```gdscript
QuestWeaverServices.quest_controller.add_acceptance_condition("tough_quest", func() -> bool:
    return GameState.get_variable("player_level", 0) >= 10
)
```

Use `clear_acceptance_conditions(quest_id)` to remove them.

### Rejecting Quests

The player can reject an AVAILABLE quest (e.g. via a "Reject" button). Call `reject_quest_id(quest_id)` on the `QuestController`. The quest stays AVAILABLE but is marked as `rejected_by_player`. Use `was_quest_rejected(quest_id)` to hide it from the board or show different UI.

---

## 2. Pool Pattern (v1.5+)

Quest states are managed via **pools**: UNAVAILABLE, AVAILABLE, ACTIVE, COMPLETED, FAILED. Each pool holds quest instances for fast lookup.

### Built-in Pools

*   `UNAVAILABLE` – Quest exists but is not yet offered.
*   `AVAILABLE` – Quest can be accepted (e.g. on a Quest Board).
*   `ACTIVE` – Quest is running.
*   `COMPLETED` – Quest finished successfully.
*   `FAILED` – Quest failed.

### Custom Pools

You can add custom pools (e.g. "daily", "seasonal", "repeatable") to organize quests beyond the standard states.

#### 1. Create a Pool Script

Extend `BaseQuestPool` and register it:

```gdscript
# res://scripts/daily_pool.gd
extends BaseQuestPool
```

#### 2. Register in Settings

1. Open **Quest Weaver Settings** (`res://addons/quest_weaver/quest_weaver_settings.tres`).
2. In the **Pools** / **Additional Pool Scripts** section, add the path to your script (e.g. `res://scripts/daily_pool.gd`). You can use the file picker or drag & drop.

The pool ID is derived from the script filename (e.g. `daily_pool.gd` → `daily_pool`).

#### 3. Move Quests to Custom Pools

**From quest graphs:** Use the **Set Quest Node** with action `MOVE_TO_CUSTOM_POOL` and select the pool from the dropdown (populated from your additional pool scripts).

**From code:**

```gdscript
QuestWeaverGlobal.move_quest_to_custom_pool("daily_delivery", "daily_pool")
```

#### 4. Query Custom Pools

```gdscript
var ids = QuestWeaverGlobal.get_quests_in_pool("daily_pool")
var all_pools = QuestWeaverGlobal.get_all_custom_pool_ids()
```

Custom pool state is saved and restored with the game save data.
