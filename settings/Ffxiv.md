Final Fantasy XIV imports one character's achievement definitions and unlock state, and there is no account sign-in; read this page to identify the character and verify it with Check.
The Enable this platform switch at the top of the page turns Final Fantasy XIV tracking on or off.

## Which games it covers

- A game whose title contains Final Fantasy XIV, Final Fantasy 14, FFXIV or FF14.
- Any other game given a Final Fantasy XIV platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab.
- Achievements belong to the character, so the imported set is the same whichever client or store version the library entry came from.

## Sign in

The character is identified by its profile URL from the Lodestone or FFXIV Collect.
Unlock data comes from FFXIV Collect at ffxivcollect.com/characters, which indexes characters on demand: search for the character there, and if the result offers **Add** rather than **View**, select Add once to import it.
Achievements must be set to public on the Lodestone.
**Check** reads the character from FFXIV Collect and the status card reports the outcome: the character and server on success, or that the URL contains no character id, that the character is not yet on FFXIV Collect, or that its achievements are private.

## Settings

- **Lodestone or FFXIV Collect character profile URL**: the character's profile page, for example `https://na.finalfantasyxiv.com/lodestone/character/12345678/` or `https://ffxivcollect.com/characters/12345678`; the number on its own also works (empty).

## Notes

- Editing the URL clears the verified state, so run Check again after a change.
- When the achievements are private, a refresh reports the problem and leaves the achievements already imported untouched.
- Final Fantasy XIV is not polled while the game runs; unlocks appear on the next refresh.
