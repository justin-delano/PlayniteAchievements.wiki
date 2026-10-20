Hypixel reads a player's achievements from their public profile on hypixel.net, and there is no API key or sign-in; read this page to set the username and verify it with Check.
The Enable this platform switch at the top of the page turns Hypixel tracking on or off.

## Which games it covers

Hypixel is a Minecraft server rather than a store, so add a custom game to Playnite for it, for example one named Hypixel.

- A game whose title contains Hypixel.
- Any other game given a Hypixel platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab; the override takes no value.
- Hypixel achievements belong to the account, so the whole set goes on that one game, with one category per Hypixel minigame such as Bed Wars or SkyWars.

## Sign in

There is no sign-in; the player is identified by Minecraft username.
**Check** looks the player up on hypixel.net and the status card reports the outcome: Authenticated as the username on success, No Hypixel player found with that username, or that hypixel.net could not be reached.

## Settings

- **Username**: the Minecraft username whose public Hypixel profile is read (empty).

## Notes

- Hypixel does not record when an achievement was earned, so Hypixel achievements show no unlock date.
- Tiered achievements become one entry per tier, named with the threshold that tier is earned at, for example Collectors Edition (250), with progress toward it.
- Points come from Hypixel's achievement definitions, and rarity is shown only for one-time achievements, since Hypixel publishes completion rates only for those.
- Legacy achievements are tagged Unobtainable, and each minigame category uses that minigame's icon from hypixel.net as its art where the site shows one.
- Wool Games and Crazy Walls show no achievements, because the hypixel.net profile page lists none for them.
- Hypixel is not polled while you play: hypixel.net can serve a profile page that is hours old, so new unlocks appear on a later refresh.
- Editing the username clears the verified state, so run Check again after a change.
