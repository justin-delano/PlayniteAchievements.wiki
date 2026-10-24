This page covers manual tracking, which links a Playnite game to a Steam or Exophase achievement list and lets you record unlocks yourself; read it for games no platform tracks for you.

## What manual tracking does

Manual tracking links a Playnite game to a source game on Steam or Exophase, lists that source's achievements against the game, and lets you keep your own unlock state and unlock times for them.
The link, your unlocks and the chosen display platform are part of the game's custom data and survive cache clears.

## Which games offer it

Manual tracking is offered for a game that already has a link, whatever platform services it.
Otherwise it is offered when the game is not excluded and either has no cached achievements or has none from another platform.
Enable Manual Tracking Override in [Manual](https://github.com/justin-delano/PlayniteAchievements/wiki/Manual) settings offers it for every game, including games another platform already tracks; linking such a game asks for confirmation, because the manual link can replace that platform's cached data.
Require Exophase Authentication in the same settings decides whether Exophase links use your Exophase sign-in; with it on, sign in under [Exophase](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) before linking, and with it off links work without a sign-in but achievement text may be English only.

## The link wizard

The Manual Tracking button in the [Editor](https://github.com/justin-delano/PlayniteAchievements/wiki/Editor) tab's header opens the wizard in its own window, and the same button relinks a linked game.

- Manual Source chooses Steam or Exophase.
- The search box and results list find the source game to link, and a pasted page link or ID finds it directly (see [Game search](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview#game-search)).
- Next saves the link and fetches the source's achievements.
- Cancel abandons the search or the running fetch.

The window closes itself once the link is saved, and the Editor grid then lists the linked achievements.

## Recording unlocks

Unlocks are edited in the Editor grid: the Unlocked column is editable on a manually tracked game, and Unlock Time stores a date and time for each unlocked achievement.
Edits save immediately, and the row menu in the achievement views offers Unlocked on a locked achievement for recording a single unlock without opening the window.

## Display platform

A manually tracked game displays as the platform derived from its link: Steam for a Steam link, the platform named in the slug for an Exophase link, or Manual when none can be told.
The Platform dropdown in the Editor header overrides this; Default keeps the derived platform, and the rest of the list is every platform the plugin supports.
It changes display only, so the data still comes from the linked source, and it is not the Platform Override on the [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab, which decides which platform fetches the data.

## Removing a link

Unlink Manual Tracking in the Editor header removes the link, its unlock times and the game's cached data.
Clear on the Overview tab does the same as part of clearing the game's cached data.
