Battle.net tracks World of Warcraft, World of Warcraft Classic, World of Warcraft: Forever and StarCraft II achievements through Blizzard's official API, which needs an API client you create yourself; read this page to set up the credentials, choose whose WoW characters are read, and sign in to Data for Azeroth for WoW rarity.
The Enable this platform switch at the top of the page turns Battle.net tracking on or off.

## Which games it covers

- Games from the Battle.net library plugin whose name contains World of Warcraft (or is WoW) are tracked as World of Warcraft, as World of Warcraft Classic when the name also contains Classic, and as World of Warcraft: Forever when it also contains Forever.
- Games from the Battle.net library plugin whose name contains StarCraft II or StarCraft 2 (or is SC2) are tracked as StarCraft II.
- Any other game can be forced to one of the four titles with the Battle.net Game platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab.
- World of Warcraft and Classic read either every character on the signed-in account or one character you name, and Classic also needs the API credentials or a Blizzard sign-in.
- Forever always reads the signed-in account's characters, so it needs a Blizzard sign-in.
- StarCraft II needs the API credentials plus a Blizzard sign-in and has no character fields, because its profile is discovered during the refresh.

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

- **Region**: your account's region, us, eu or kr, used for the sign-in and every WoW lookup; changing it clears the chosen realms (us).
- **Client ID** and **Client Secret**: the credentials of your Blizzard API client (empty).
- **Redirect URI**: must match the client's redirect URI exactly (`http://127.0.0.1:55431/`).
- **Signed-in account** or **One character** in the World of Warcraft section: Signed-in account reads the achievements of every character on the account you signed in with, leaving out characters below level 10, and One character reads only the characters named below (Signed-in account).
- **Realm** and **Character**, shown for One character: the retail character whose achievements are read, with the realm picked from the region's realm list (empty).
- **World of Warcraft Classic** > **Realm** and **Character**, shown for One character: the Classic character whose achievements are read; the realm list fills once the Client ID and Client Secret are entered (empty).
- **Use Data for Azeroth for WoW Rarity**: fills global rarity percentages for retail WoW and WoW Forever from Data for Azeroth while the achievement data still comes from Blizzard; WoW Classic has no rarity (on).

## Notes

- While you are not signed in to Data for Azeroth, WoW achievements keep syncing; only the rarity percentages pause, and percentages already stored are kept.
- An achievement Data for Azeroth does not list shows as 0%, since no player the site tracks has earned it.
- The status line in the World of Warcraft section names the signed-in account, reads Character ready once One character has a realm and character, and otherwise asks you to sign in or choose a realm and character.
- With One character, update the realm and character fields before refreshing a different character.
- Exophase can take over Battle.net games when Battle.net is checked under Managed Platforms on the [Exophase](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase) page.
