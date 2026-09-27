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
- A filtered capstone, whether its filter scope is **Summaries** or **All**, does not count toward completion. Filtering is how a capstone is set aside without deleting it.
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

The **Auto Capstone** button in the Editor tab's header points a capstone at the game's platinum trophy, authoring one when the game has no platinum of its own.
The same kind of capstone can also be added without the button, by the **Automatically Generate Auto Capstones** setting described below.

- When the game's achievements sit in more than one category, it first asks what the capstone should stand for: **Base**, the whole base game, or one category. A game whose achievements all sit in one category is not asked, and its capstone stands for the base game.
- The button and automatic generation write the same capstone: choosing **Base** gives exactly what the setting would.
- Adopting a real platinum happens only for the game as a whole. A platinum is never awarded for finishing one DLC, so a capstone for a chosen category is always an authored achievement.
- When several platinums exist (DLC trophy sets alongside the base game's), the one in the provider's base set is chosen, falling back to the earliest in the achievement order when nothing is typed.
- An authored capstone takes the game's name as its title, "Obtain every base game achievement." as its description, and the platinum trophy type. A category capstone is titled "Game: Category" and described as "Obtain every achievement in Category." A whole-game capstone is filed with the main game; when SteamHunters gives base-game updates their own categories, that is the category of the base-game achievements that are not an update. Its unlocked icon is the game's Playnite icon, its cover when it has no icon, and the plugin's own mark when it has neither; its locked art is left unset, so it renders as a greyscale of the unlocked art.
- Its rarity, unlocked state, and unlock time are derived from the achievements it stands for, so a game that is already finished gets a capstone that is already unlocked and no crossing is announced on the next refresh. Filtered achievements are left out of what it stands for, so a filtered achievement never holds it locked.
- The category it is filed in is set once at authoring, so moving it afterwards sticks.
- If the chosen category already has an automatic capstone, that one is brought up to date rather than joined by a second.

## Keeping automatic capstones up to date

An automatic capstone's derived state is brought up to date after every refresh, including when it is filed in a category other than the default one.
It is also brought up to date right after an in-game unlock and after a manual-tracking edit, without waiting for the next refresh.
While the Manage Achievements editor is open for a game, these updates for that game wait until the editor closes.

When an in-game unlock completes an automatic capstone, the capstone's notification arrives after the notification for the achievement that earned it.
If the game is then at 100%, the game-complete notification follows the capstone's, which is the same order a PSN platinum produces.

## Generating automatic capstones for the library

The **Automatically Generate Auto Capstones** setting on the Sync & Updates page of [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General) is off by default.
When it is on, each game is handled after it refreshes, and each game is handled only once.

- A game with no provider achievement data loaded yet is skipped and tried again at a later refresh.
- A game that already has a capstone, whether provider-marked (a PSN platinum or a RetroAchievements win condition, for example) or one you nominated, is left alone. So is a game that already has an automatic capstone.
- A game with a platinum trophy that is not marked as a capstone has that platinum nominated. When there are several, the base game's platinum is chosen.
- Any other game gets an authored automatic capstone that stands for the whole game. Like a platinum, it covers only base-game achievements: rows typed DLC or Subset are excluded. It is named after the game and filed in the category all of the game's achievements share, or in the default category when they do not share one.

Once a game has been handled, the setting never touches it again, so deleting a generated capstone keeps it gone.
To set a capstone aside without deleting it, filter it instead; a filtered capstone does not count toward completion.

Turning the setting on asks whether to also add auto capstones to games already in your library.
Answering Yes runs a cancelable progress pass over the library, and games that have no achievement data yet get their capstone at their next refresh.
The work this pass does is kept even if you then cancel the settings window.
Turning the setting off stops new automatic capstones from being added, and existing capstones stay.

The **Auto Capstone** button still works on top of the setting, for example to add a per-category capstone to a game whose achievements span several categories.

## What persists across cache clears

- A game's capstone set persists across cache clears because it is stored as per-game custom data.

## How it interacts with settings

- Provider data affects which achievements are available to pick.
- PSN trophy data implies a natural capstone, which you can then replace, add to, or remove.

## Related docs

- [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor)
- [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview)
- [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories)
- [General settings](https://github.com/justin-delano/PlayniteAchievements/wiki/General)
- [Display settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Display)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Setting a capstone needs the game's achievements loaded; without them there is nothing to seed the stored set from, and the edit is refused.
- Adding a capstone to a category means the game is not finished until that category is.
- If provider data changes and drops the achievement a capstone points at, that capstone stops counting until the achievement returns.
- With **Automatically Generate Auto Capstones** on, a deleted generated capstone is not recreated, because each game is handled only once.
