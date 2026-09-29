Epic Games tracks achievements for games from the Epic Games Store and needs an Epic sign-in; read this page to sign in, including the fallback flow for when the embedded window fails.

## Which games it covers

- Games imported by the Epic library plugin.
- Games imported by the Legendary library plugin.
- Any other game given an Epic Game ID through the platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab.

## Sign in

- **Sign in** opens an embedded Epic sign-in window; finish signing in there.
- **Check** re-tests the stored session and updates the status card.
- **Alternative Sign-In** opens Epic in your default browser; after signing in, copy the `authorizationCode` value shown on the page and paste it into the dialog the plugin opens.
- **Sign out** clears the stored session and tokens.

## Settings

- **Enable this platform**: turns Epic tracking on or off (on). The page has no other settings.

## Notes

- Refreshes and in-game unlock detection both need a valid Epic session.
- If the embedded sign-in window does not work, use Alternative Sign-In rather than retrying it.
- Signing out and back in resets a bad token state.

See also: [Troubleshooting](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting) for sign-in problems.
