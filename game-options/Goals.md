## What this tab does

The Goals tab picks the achievements you are currently working toward and sets the order they are pinned in.
It lists the game's goals in priority order, followed by every other still-locked achievement so goals can be set from here as well.

## What the controls do

- **Goal block**: The rows above the remaining achievements are the current goals, in the order they will be pinned.
- **Drag and drop**: Moves rows within the goal block. Only goal rows offer a drag handle, and a drop onto a non-goal row is rejected.
- **Multi-select**: Supports Shift and Ctrl selection before moving goal rows.
- **Set as Goal**: Promotes a listed achievement into the goal block.
- **Remove**: Retires a goal, returning that row to the list below the goal block.
- **Clear**: Removes every goal for the game. It is only enabled while the game has goals.

## What persists across cache clears

- Goals persist as per-game custom data.
- Changes are saved immediately.
- Clearing this game's custom data removes saved goals.

## How it interacts with settings

- Goals are pinned to the front of achievement lists after sorting, so neither the active sort nor a custom order pushes them down.
- Theme-facing achievement lists use the same goals-first order.
- A goal shows a tack pin in place of the padlock, and that marker takes priority over the capstone marker.
- Goals can also be toggled from the achievement row options menu in achievement views, using **Set as Goal**.

## Related docs

- [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview)
- [Capstones](https://github.com/justin-delano/PlayniteAchievements/wiki/Capstones)
- [Achievement Order](https://github.com/justin-delano/PlayniteAchievements/wiki/Achievement-Order)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)

## Gotchas

- The tab only works when the game already has cached achievements.
- Unlocked achievements are not listed, because an unlocked achievement cannot be a goal.
- A goal clears when its achievement unlocks, and goals whose achievement has since unlocked are dropped from the stored list when this tab loads.
- Only the goal block is reorderable. The achievements below it stay in the default order.
