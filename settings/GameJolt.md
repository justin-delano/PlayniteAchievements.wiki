Game Jolt tracks trophies for games the plugin can match to a Game Jolt game ID and needs a Game Jolt sign-in; read this page to sign in and to see which games qualify.

## Which games it covers

- Games imported by the Game Jolt Library plugin, whose Playnite game id is already the numeric Game Jolt game id.
- Any other game given a numeric Game Jolt Game ID through the platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab; the override wins when both are present.

## Sign in

- **Sign in** opens a browser window where you sign in to Game Jolt; the session is cookie based, so there is no key to enter.
- **Check** re-tests the stored session and updates the status card.
- **Sign out** clears the stored session.

## Settings

- **Enable this platform**: turns Game Jolt tracking on or off (on). The page has no other settings.

## Notes

- Refreshes need a valid sign-in; enabling the platform alone is not enough.
- Only your own unlocked trophies are read, because Game Jolt exposes nothing without a session.
- The override expects the numeric Game Jolt game id, not a slug or URL.
- There is no friends support for Game Jolt.

See also: [Troubleshooting](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting) for sign-in problems.
