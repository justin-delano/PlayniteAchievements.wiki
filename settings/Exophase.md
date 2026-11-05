Exophase is an aggregator that can supply achievement data for games on the platforms you let it manage, and it is the only data source for Apple and Google Play games; read this page to sign in, choose the managed platforms, and set up those two platforms.
The Enable this platform switch at the top of the page turns Exophase on or off.

## Which games it covers

- Exophase must be enabled, and the game must either carry a per-game Exophase override or belong to a platform checked under Managed Platforms.
- The game's platform is recognised from its library Source name first (Steam, GOG, Epic, Battle.net or Blizzard, EA or Origin, Google Play or Android, Apple, App Store or iOS, Ubisoft or Uplay), then from its Playnite platform (PlayStation, Xbox, RetroAchievements, Android, Apple).
- A game on an unchecked platform can still be included one at a time from Manage Achievements.

## Sign in

- **Sign in** opens a browser window where you sign in to Exophase; the session is cookie based.
- **Check** re-tests the stored session and updates the status card.
- **Sign out** clears the stored session.

Refreshes of Exophase-managed games need a valid sign-in, and so do definitions linked from Exophase while Require Exophase Authentication is on in [Custom](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom) settings.

## Settings

- **Managed Platforms**: check the platforms whose games Exophase should track instead of their native platform; the choices are Steam, PlayStation, Xbox, GOG, Epic Games, Battle.net, EA, Google Play, Apple, Ubisoft and RetroAchievements (Google Play and Apple checked).

## Apple and Google Play

Apple and Google Play appear in the Platforms list as entries marked Uses Exophase, and clicking one opens this page.
They have no settings of their own.
To track them, enable Exophase, sign in, and keep the platform checked under Managed Platforms.
Their games are recognised from a library Source or platform named after the store, as listed above, and are otherwise included per game from Manage Achievements.

## Notes

- A per-game Exophase override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab assigns that game to Exophase exclusively, either to the Exophase game picked with Select or, with none picked, to the one matched by name.
- Exophase is a friends source; friends are added by Exophase username on the [Friends](https://github.com/justin-delano/PlayniteAchievements/wiki/Friends) page.
- The Exophase, PlayStation and Xbox sources on [Metadata](https://github.com/justin-delano/PlayniteAchievements/wiki/Metadata) read public Exophase pages and need neither this sign-in nor Exophase enabled.
- Games tracked by Exophase stay grouped under their own platform in platform-based views rather than under a separate Exophase group.
