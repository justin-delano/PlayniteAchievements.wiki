This page covers capstones, the achievements that mark a category or a whole game as finished; read it to understand when a game counts as completed and how to choose the achievement that decides it.

## What a capstone is

A capstone is an achievement that stands for finishing the category it sits in.
A game can hold several capstones, but at most one per category; nominating a second achievement in the same category moves the capstone rather than adding one.
A category with no capstone of its own inherits the one on its nearest parent category, and a category that inherits nothing stands on no capstone at all.
A game with exactly one capstone has a game capstone, the single achievement that stands for the whole game.
Platforms that flag a completion achievement, such as a PSN platinum trophy, supply capstones; once you edit a game's capstones, your set is the only one that counts for that game.

## What completion means

A game is completed when every achievement in it is unlocked, or when every one of its capstones is unlocked; a platinum earned while a DLC capstone is still locked does not finish the game.
A capstone with a filter scope of Summaries or All does not count, which is how a capstone is set aside without deleting it.
Completion drives the completion badge under progress bars, which carries a count when the game has more than one capstone, the completion notification and sound (see [Notifications](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications)), and the Is100Percent theme binding.

## Setting a capstone

Capstones are set on the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab: the Capstone column's button adds, replaces or removes, the row menu offers Capstone for a single row, and the details pane spells the action out and names the category's current capstone and, while the game holds exactly one, the game's.
Achievement row menus in the achievement views carry the same Capstone entry, labelled Add, Replace or Remove.
The Auto Capstone button in the Editor header points a capstone at the game's platinum trophy, or authors one that stands for the base game's achievements when the game has no platinum.
When the game's achievements sit in more than one category, Auto Capstone asks whether the capstone should stand for Base, the whole base game, or for one category; a capstone for one category is always an authored achievement.
An authored auto capstone derives its rarity, unlock state and unlock time from the achievements it stands for, so a game that is already finished gets a capstone that is already unlocked.
It also carries every tag on those achievements and the tags chosen for its kind under **Tags** on [Metadata](https://github.com/justin-delano/PlayniteAchievements/wiki/Metadata#auto-capstone), updated on each refresh and when the settings are saved; tags you set on the capstone itself take precedence.
An authored auto capstone is placed first in the achievement order, ahead of the rest of its category when it stands for one.
It also takes the type of the achievements it stands for, such as Base or DLC, so it sits with them wherever achievements are filtered by type.
A whole-game auto capstone is filed in the first category the base game sits in, and stays in the default category when that comes first.

## Auto capstone text

An authored auto capstone takes its title and description from the templates in the Auto Capstone section of [Metadata](https://github.com/justin-delano/PlayniteAchievements/wiki/Metadata), one pair for whole-game capstones and one for category capstones.
By default a whole-game capstone is titled with the game's name and a category capstone with the game's name and the category's, and the descriptions follow Playnite's language.
Saving a template updates existing auto capstones whose title or description is still default text, meaning text that any template you have used, or a shipped default in any language, produces for that game.
A title or description you edited keeps its text, and so does text that contains the game's old name after the game was renamed.
When the templates in effect differ from the ones last applied, the same update runs at startup, so changing Playnite's language also updates existing auto capstones.

## Automatic generation

Automatically Generate Auto Capstones, in the Auto Capstone section of [Metadata](https://github.com/justin-delano/PlayniteAchievements/wiki/Metadata), gives each game an auto capstone once after it refreshes if it has no capstone yet, and turning it on asks whether to add them to games already in your library.
Turning it off stops new ones and keeps existing capstones, and a generated capstone you delete is not recreated.

## Category auto capstones

Auto Capstone can also give one category its own capstone, for a game whose achievements span several categories; the setting above only ever adds one for the whole game.
A category auto capstone unlocks when every achievement in its category is unlocked, and adding one means the game is not finished until that category is.
Moving an auto capstone to a named category makes it stand for that category, and moving it back to the default category makes it stand for the whole game; renaming or nesting its category leaves what it stands for unchanged.

Capstones are part of the game's custom data: they survive Clear Platform Data and Clear Metadata and are removed by Clear Custom Data on the [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab.
