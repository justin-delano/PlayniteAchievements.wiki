The Workshop tab gathers everything that touches the community [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop): browsing and installing items, what you have installed, theme bundles, every saved preset, and the identity your submissions carry.
It has five pages: Browse, Installed, Themes, Presets, and Account.
**Workshop** in Playnite's main menu opens the settings window on this tab; in fullscreen mode it opens the plugin's settings popout on it.

## Browse and Installed pages

These two pages are the Browse and Installed views of the Workshop window, one per page, and behave as described on [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop).
Browse here lists every kind; a window scoped to one kind opens from the **From Workshop...** entry of a surface's Import menu, and one scoped to a game's data from the game's right-click menu.

## Themes page

A theme is one `.patheme` file bundling your colors, unlock sounds, notification style, and screenshot frame; showcase pages are never part of a theme.
The page has three buttons.

- **Export theme...**: shows a part picker for **Colors**, **Unlock sounds**, **Notification**, and **Screenshot frame** with every part ticked, then saves the ticked parts as a `.patheme` file; a ticked sounds part is left out when every tier is on the bundled default sound, and the notification parts carry your global custom templates.
- **Import theme...**: opens a `.patheme` file, shows the same picker with only the parts the file carries enabled, and saves each ticked part as a preset named after the file in its own list (color sets on the Display tab's Colors page, sound packs on the Notifications tab's Behavior page, notification and frame presets on its Appearance page) without applying anything; " (2)" is appended when the name is taken, and a message names the presets created.
- **Share to Workshop**: opens the share dialog for the theme (see [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop)).

## Presets page

One list with **Kind** and **Name** columns shows every saved preset across notification styles, screenshot frames, color sets, and sound packs, whether you saved it, imported it from a file, or installed it from the Workshop.
Select a row to enable the first two buttons.

- **Export**: saves a copy of the preset's package file wherever you choose.
- **Delete**: removes the preset after confirmation.
- **Refresh**: reloads the list.

Applying a preset stays on the card that owns its kind; see [Display](https://github.com/justin-delano/PlayniteAchievements/wiki/Display) and [Notifications](https://github.com/justin-delano/PlayniteAchievements/wiki/Notifications).

## Account page

The **Account** section holds who you are on the Workshop.

- **Your name**: the author name shown on your submissions; the share dialog starts from it, and the name you submit with is saved back here (blank; up to 40 characters).
- **Submitter key**: the read-only key that ties your submissions to this install and is what lets you update them later. **Copy** puts it on the clipboard so another Playnite install can take over the same identity; **Paste** replaces it with the key on the clipboard after a confirmation, rejects clipboard text that is not a key, and leaves items submitted with the old key unupdatable from this install until you paste that key back.

The **Advanced** section points the plugin at a different Workshop.

- **Workshop index URL**: the item index the Browse and Installed pages read (blank, which uses the official Workshop).
- **Workshop submission service URL**: the service that receives Share to Workshop uploads (blank, which uses the official Workshop). Set both to use a fork or a local test service.
