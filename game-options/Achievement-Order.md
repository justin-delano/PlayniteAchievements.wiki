## What this tab does

The Achievement Order tab replaces provider order with your own custom per-game ordering.

## What the controls do

- **Achievement list**: Shows the order that will be used for the game.
- **Drag and drop**: Moves achievement rows to a new position.
- **Multi-select**: Supports Shift and Ctrl selection before moving rows.
- **Reset**: Removes the custom order and returns the game to provider order.

## What persists across cache clears

- Custom achievement order persists across cache clears because the full per-game order is stored as an override.
- Changes are saved immediately.

## How it interacts with settings

- The order defined here affects views that preserve provider/custom order.
- A custom order also sets the default category order everywhere: categories appear in the order they first appear in this list, unless categories were manually reordered in the [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories) tab.
- Display settings can still apply a default sort. Choose a `None` or default/source-order sort where you want this custom order to show directly.
- Sorting by unlock time also uses this order to break ties: achievements sharing the same unlock time, and the entire locked section (which has no unlock times), display in custom order when one exists, otherwise provider order.
- Unlock notifications follow the same order: when several achievements unlock at the same moment, their notifications appear in custom/provider order.

## Related docs

- [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories)
- [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)

## Gotchas

- This tab is only useful after the game already has cached achievements.
- Resetting order removes the override for that game only.
