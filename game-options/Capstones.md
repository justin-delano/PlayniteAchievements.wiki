## What a capstone is

A capstone is an achievement that stands for finishing the category it sits in.
Unlocking a game's capstones marks the game as completed.
The completed state applies library-wide: summaries, tags, and theme bindings all treat the game as completed.
A capstone unlock shows its own enhanced unlock notification in its own wave, with its own Capstone sound (shared with game completion, and replaceable under Settings > Notifications) and completion-colored glow, and it always bypasses the capture rarity filters.
It does not fire the standalone 100% completion notification, which appears only when every achievement in the game is unlocked.

## One capstone per category

A game can hold several capstones, but at most one per category.
A capstone belongs to the category its own achievement sits in, so nominating a second achievement in the same category moves the capstone rather than adding one.

A category with no capstone of its own inherits the one on its nearest ancestor category.
There is no game-wide fallback: a category that inherits nothing stands on no capstone at all.
Because an assignment is stored against the achievement rather than against a category label, renaming or re-nesting a category keeps its capstone.

## Provider capstones and your own

Providers that flag a completion achievement (PSN platinum trophies, for example) seed the game's capstones.
The first capstone edit you make on a game writes the provider's whole set into that game's custom data, and from then on the stored set is the only thing read for that game: provider flags no longer apply to it, and an empty stored set means the game has no capstones.
A provider-seeded capstone and one you nominated are therefore the same thing, with no precedence rule between them.

A stored capstone whose achievement the provider has stopped sending stays in the set but is not counted, so the game is not left permanently one capstone short of complete; it counts again if the achievement comes back.

## What counts as completed

- A game is completed when every achievement in it is unlocked, or when every one of its capstones is unlocked. Every capstone, not any one of them: a platinum earned while a DLC capstone is still locked does not finish the game.
- Completions are counted one per capstone earned. A game that names no capstone at all counts one completion for a clean 100%.
- The completion badge under a progress bar carries a count when the game has more than one capstone, and stands alone when there is only one finish to report.

## Setting a capstone

Capstones are set on the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab, and from any achievement row's context menu in the achievement views.

The Editor's **Capstone** column pairs a muted tick with a small button.
The tick reports state: it is ticked when that achievement is one of the game's capstones.
The button is what acts, and its glyph and tooltip say what the click will do — plus adds, a double arrow replaces, and minus removes.

The Editor's details pane carries the same pair with the action spelled out in words, beside the completion badge:

- **The checkbox** is a state indicator rather than a control. It is ticked when the selected achievement is one of the game's capstones.
- **The button** is what acts, and its label says what the click will do: **Add** when the achievement's category has no capstone of its own, **Replace** when it already has one (the tooltip names the capstone that would be displaced), and **Remove** when this achievement is already a capstone.
- **Current category capstone** names what this achievement's own category stands on, which may be a capstone inherited from an ancestor category rather than anything in this category. It is hidden when this achievement is that capstone.
- **Current game capstone** appears only while the game holds exactly one capstone, which is the only case where a single capstone stands for the whole game.

With several achievements selected, the checkbox and the button are both disabled unless every selected achievement sits in a different category; two in the same category would only displace each other, leaving one capstone and no sign of which.
The Editor grid's own row menu offers **Capstone** for a single-row selection, for the same reason.

An achievement row's context menu in the achievement views carries the same decision as a **Capstone** entry labeled with Add, Replace, or Remove, naming the displaced capstone when it replaces one.

The [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab's **Current Capstone** row is the only place that names the game's active capstone outright.
It names one capstone, so on a game holding several it reports only the first.

## The automatic capstone

The **Auto-capstone** button in the Editor tab's header points a capstone at the game's platinum trophy, authoring one when the game has no platinum of its own.

- When the game's achievements sit in more than one category, it first asks which category the capstone should stand for. A game whose achievements all sit in one category is not asked, and its capstone stands for the game as a whole.
- Adopting a real platinum happens only for the game as a whole. A platinum is never awarded for finishing one DLC, so a capstone for a chosen category is always an authored achievement.
- When several platinums exist (DLC trophy sets alongside the base game's), the one in the provider's base set is chosen, falling back to the earliest in the achievement order when nothing is typed.
- An authored capstone takes the game's name as its title, "Obtain all Achievements." as its description, and the platinum trophy type. Its unlocked icon is the game's Playnite icon, its cover when it has no icon, and the plugin's own mark when it has neither; its locked art is left unset, so it renders as a greyscale of the unlocked art.
- Its rarity, unlocked state, and unlock time are derived from the achievements it stands for, so a game that is already finished gets a capstone that is already unlocked and no crossing is announced on the next refresh. The derivation is repeated on every refresh; the category it is filed in is set once at authoring, so moving it afterwards sticks.
- If the chosen category already has an automatic capstone, that one is brought up to date rather than joined by a second.

## What persists across cache clears

- A game's capstone set persists across cache clears because it is stored as per-game custom data.

## How it interacts with settings

- Provider data affects which achievements are available to pick.
- PSN trophy data implies a natural capstone, which you can then replace, add to, or remove.

## Related docs

- [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor)
- [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview)
- [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Setting a capstone needs the game's achievements loaded; without them there is nothing to seed the stored set from, and the edit is refused.
- Adding a capstone to a category means the game is not finished until that category is.
- If provider data changes and drops the achievement a capstone points at, that capstone stops counting until the achievement returns.
