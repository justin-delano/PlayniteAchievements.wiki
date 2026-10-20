PlayStation tracks trophies for your PSN account and signs in with the NPSSO cookie from Sony's website; read this page to get the cookie and enter it.

## Which games it covers

- Games whose Playnite game id starts with or contains CUSA, PPSA or NPWR, which is how PlayStation library plugins identify titles.
- Games whose library source name contains PlayStation or is PSN.
- Any other game given a PSN NP Communication ID through the platform override on the Manage Achievements [Overview](https://github.com/justin-delano/PlayniteAchievements/wiki/Overview) tab.

## Sign in

The page walks you through three steps.

1. Sign in at PlayStation.com and check Trust this browser.
2. Open the Sony SSO cookie page and copy the npsso value; the page shows `{"npsso":"xxx"}` and only the `xxx` part is needed.
3. Paste the value into the NPSSO Cookie field and press Enter.

- **Sign in** applies the pasted cookie.
- **Check** re-tests the stored sign-in and updates the status card.
- **Sign out** clears the stored sign-in.

## Settings

- **NPSSO Cookie**: the field that holds the copied value (empty).

## Notes

- NPSSO is a browser cookie; when it expires or stops validating, fetch a new one the same way.
- Trophy groups become categories; how they are named and given a kind is described on [Categories](https://github.com/justin-delano/PlayniteAchievements/wiki/Categories).
