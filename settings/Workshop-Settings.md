The Workshop tab gathers everything that touches the community [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop): browsing and installing items, what you have installed, bundles, every saved preset, and the identity your submissions carry.
It has five pages: Browse, Installed, Bundles, Presets, and Account.
**Workshop** in Playnite's main menu opens the settings window on this tab; in fullscreen mode it opens the plugin's settings popout on it.

## Browse and Installed pages

These two pages are the Browse and Installed views of the Workshop window, one per page, and behave as described on [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop).
Browse here lists every kind; a window scoped to one kind opens from the **From Workshop...** entry of a surface's Import menu, and one scoped to a game's data from the game's right-click menu.

## Bundles page

A bundle is one `.pabundle` file packing your colors, unlock sounds, notification style, and screenshot frame; showcase pages are never part of a bundle.
The page has two buttons.

- **Export bundle...**: a menu whose **To file...** entry opens the bundle composer described below and then asks where to save the composed `.pabundle` file, and whose **Share to Workshop** entry opens the same composer and then the share dialog with the composed bundle (see [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop)).
- **Import bundle...**: a menu whose **From file...** entry opens a `.pabundle` file, shows a checklist of the four parts with only the parts the file carries enabled, and saves each ticked part as a preset named after the file in its own list (color sets on the Display tab's Colors page, sound packs on the Notifications tab's Behavior page, notification and frame presets on its Appearance page) without applying anything, appending " (2)" when the name is taken and ending with a message that names the presets created; its **From Workshop...** entry opens the Workshop window scoped to bundles (see [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop)).

The bundle composer has one row per part, **Colors**, **Unlock sounds**, **Notification**, and **Screenshot frame**, each with an include checkbox and a dropdown of sources.
The dropdown lists **Current settings** first and then every saved preset of that kind by name; a preset is embedded exactly as it was saved, while **Current settings** is exported from your settings when you click **OK**, with the notification and frame parts carrying your global custom templates.
**Current settings** is offered for the sounds part only while some tier plays a file of your own or a theme sound, so with every tier on the bundled default sound the sounds row lists only your saved sound packs and is disabled when there are none.
Every row that has a source starts included, the dropdown is enabled only while its row is included and has more than one source, and **OK** with nothing included closes the composer without exporting or sharing anything.

## Presets page

One list with **Kind** and **Name** columns shows every saved preset across notification styles, screenshot frames, color sets, and sound packs, whether you saved it, imported it from a file, or installed it from the Workshop.
Select a row to enable the first two buttons.

- **Export**: a menu whose **To file...** entry saves a copy of the preset's package file wherever you choose, and whose **Share to Workshop** entry opens the share dialog with that file as the package, the item name prefilled with the preset name and, for notification styles and screenshot frames, a preview rendered from the preset rather than from your current settings, so a preset of any kind can be shared without applying it (see [Workshop](https://github.com/justin-delano/PlayniteAchievements/wiki/Workshop)).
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
