This page covers custom tracking, where you track a game's achievements yourself: linked definitions supply the achievement list from Steam or Exophase, and you or a linked file record the unlocks; read it for games no platform tracks for you.

## Terms

- Custom tracking: the game's achievements are tracked by you rather than by a platform.
- Custom achievements: achievements you author in the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor).
- Linked definitions: the Steam or Exophase achievement list a custom-tracked game is linked to.
- Linked file: a file on this PC read for unlock status (see [Linked Files](https://github.com/justin-delano/PlayniteAchievements/wiki/Linked-Files)).

## What custom tracking does

Linking definitions connects a Playnite game to a source game on Steam or Exophase, lists that source's achievements against the game, and lets you keep your own unlock state and unlock times for them.
The linked definitions, your unlocks and the chosen display platform are part of the game's custom data and survive Clear Platform Data and Clear Metadata.

## Which games offer it

Custom tracking is offered for a game that already has linked definitions, whatever platform services it.
Otherwise it is offered when the game is not excluded and either has no cached achievements or has none from another platform.
Enable Custom Tracking Override in [Custom](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom) settings offers it for every game, including games another platform already tracks; linking such a game asks for confirmation, because the linked definitions can replace that platform's cached data.
Require Exophase Authentication in the same settings decides whether Exophase links use your Exophase sign-in; with it on, sign in under [Exophase](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) before linking, and with it off links work without a sign-in but achievement text may be English only.

## Linking definitions

The Link Definitions button in the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab's header opens the link window, and the same button relinks a linked game.

- Definitions Source chooses Steam or Exophase.
- The search box and results list find the source game to link, and a pasted page link or ID finds it directly (see [Game search](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview#game-search)).
- Next saves the link and fetches the source's achievements.
- Cancel abandons the search or the running fetch.

The window closes itself once the link is saved, and the Editor grid then lists the linked achievements.

## Recording unlocks

Unlocks are edited in the Editor grid: the Unlocked column is editable on a custom-tracked game, and Unlock Time stores a date and time for each unlocked achievement.
Edits save immediately, and the row menu in the achievement views offers Unlocked on a locked achievement for recording a single unlock without opening the window.
A [linked file](https://github.com/justin-delano/PlayniteAchievements/wiki/Linked-Files) can record unlocks instead, from a checklist or save file on this PC; its next read replaces Editor edits to the rows it contains.

## Display platform

A custom-tracked game displays as the platform derived from its linked definitions: Steam for a Steam link, the platform named in the slug for an Exophase link, or Custom when none can be told.
Games under Custom share one entry with games made only of custom achievements in the platform filters, the provider column and chart legends.
The Platform dropdown in the Editor header overrides this; Default keeps the derived platform, and the rest of the list is every platform the plugin supports.
It changes display only, so the data still comes from the linked source, and it is not the Platform Override on the [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab, which decides which platform fetches the data.

## Removing the link

Unlink Definitions in the Editor header removes the linked definitions, their unlock times and the game's cached data.
Clear on the Overview tab does the same as part of clearing the game's cached data.
