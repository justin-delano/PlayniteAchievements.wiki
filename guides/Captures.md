This page describes how saved unlock screenshots and clips are shown and stored, for anyone who has turned on screenshots or recordings.
The capture settings themselves are on the [Notifications](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications) tab's Captures page.

## The Captures column

Achievement grids and game grids have a **Captures** column holding a play button, hidden on rows without captures.
The column is visible by default on your own grids (Overview, View Achievements and theme grids) and never on friend grids; toggle it through the column header menu.
Clicking the button opens the gallery for that achievement or game.

## View Captures

**View Captures** also appears in the Playnite game menu when the game has captures, in the game row menu (disabled when the game has none) and in the achievement row menu.

## The gallery

The gallery has a tab per variant present: **Clean**, **Notification**, **Framed** and **Video**.
Opened for one achievement it shows that achievement's captures; opened for a game it adds previous and next buttons across the game's achievements with an `n / m` readout.
Clips play in the window with play/pause, stop, a seekable timeline, an elapsed/total readout, and mute and volume controls; clicking the video toggles play/pause, and volume and mute carry across clips until Playnite restarts.
**Fullscreen** opens the current image or clip full screen with the same controls.
Left, Right and Space keys and controller navigation work throughout; Shift+Left and Shift+Right seek a clip by five seconds, and in the fullscreen viewer plain Left and Right seek instead.
A tab with nothing to show reads *No captures of this type*.
A clip that cannot be played reports that Windows Media Player components may be missing; Windows N and KN editions need the Media Feature Pack.

## Files

Screenshots are saved under the screenshot folder as `<Game>\NNN_AchievementName_<suffix>.png`, where NNN is the achievement's position padded to at least three digits and the suffix is the variant's filename suffix (`clean`, `notification` or `framed` by default).
Clips are saved under the recording folder, or the screenshot folder when the recording folder is blank, as `<Game>\NNN_AchievementName.mp4`.
The gallery and the Captures column read the files directly rather than an index, so renaming files or changing a variant's suffix changes what is grouped and detected.
When a file name is already taken, the new capture is saved with ` (2)`, ` (3)` and so on before the extension; the gallery lists every copy, while the Captures column and themes use the lowest-numbered one, so with **Also capture at the moment of unlock** on they show the unlock-time capture until that file is deleted.
Only files whose names start with a three- to five-digit number and an underscore count as captures, so screenshots other tools save into the same game folders stay out of the gallery, the Captures column and the showcase slideshow.
Retriggered captures go to a shared `Test` subfolder while **Write retriggers to a test folder** is on, and the gallery ignores that folder.
