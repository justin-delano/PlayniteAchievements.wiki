Battle.net tracks World of Warcraft and StarCraft II achievements through Blizzard's official API, which needs an API client you create yourself; read this page to set up the credentials, pick your WoW character, and sign in to Data for Azeroth for WoW rarity.
The Enable this platform switch at the top of the page turns Battle.net tracking on or off.

## Which games it covers

- Games from the Battle.net library plugin whose name contains World of Warcraft (or is WoW) are tracked as World of Warcraft.
- Games from the Battle.net library plugin whose name contains StarCraft II or StarCraft 2 (or is SC2) are tracked as StarCraft II.
- Any other game can be forced to either title with the Battle.net Game platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab.
- World of Warcraft needs the Region, Realm and Character below; StarCraft II needs the API credentials plus a Blizzard sign-in and has no character fields, because its profile is discovered during the refresh.

## Sign in

The page opens with the API client steps, which you complete once.

1. Open the Battle.net Developer Portal at develop.battle.net/access/clients and create a new client; any name and details are fine.
2. Set the client's Redirect URI to exactly the value shown in the Redirect URI field; do not switch it to https or localhost.
3. Copy the client's Client ID and Client Secret into the matching fields.
4. Click **Sign in** and approve access when your browser opens.

**Check** re-tests the Blizzard sign-in and **Sign out** clears it.

The Data for Azeroth card at the bottom has its own **Sign in**, **Check** and **Sign out** buttons.
Data for Azeroth is a separate community site that you sign in to with Battle.net; the site opens in a window and the window closes on its own once you are signed in.
Signing in from your normal browser does not help, because the plugin uses its own browser session.

## Settings

- **Client ID** and **Client Secret**: the credentials of your Blizzard API client (empty).
- **Redirect URI**: must match the client's redirect URI exactly (`http://127.0.0.1:55431/`).
- **Region**, **Realm** and **Character** in the World of Warcraft section: the character whose achievements are read (empty).
- **Combine achievements from every character on the account**: merges achievements across every character on the account instead of only the one named above (on).
- **Use Data for Azeroth for WoW Rarity**: fills global rarity percentages for retail WoW and WoW Forever from Data for Azeroth while the achievement data still comes from Blizzard; WoW Classic has no rarity (on).

## Notes

- While you are not signed in to Data for Azeroth, WoW achievements keep syncing; only the rarity percentages pause, and percentages already stored are kept.
- An achievement Data for Azeroth does not list shows as 0%, since no player the site tracks has earned it.
- The settings are account and character specific; update the character fields before refreshing a different character.
- Exophase can take over Battle.net games when Battle.net is checked under Managed Platforms on the [Exophase](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) page.
