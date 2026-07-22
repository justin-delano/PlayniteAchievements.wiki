## What this tab does

The EA tab turns EA tracking on or off, manages the EA sign-in session, and can use Exophase to fill missing metadata.

## Options

- **Enable this platform**: Turns EA scanning on or off.
- **EA auth card**: Shows whether the current EA session is valid.
- **Sign in**: Starts the EA sign-in flow.
- **Check**: Verifies the current EA session.
- **Sign out**: Clears the stored EA session.
- **Use Exophase for Metadata**: Keeps native achievement data but uses Exophase to fill missing metadata. This requires Exophase authentication.

## Common setup flow

1. Enable the platform.
2. Click **Sign in** and finish the EA account flow.
3. Use **Check** to confirm the session.
4. Enable **Use Exophase for Metadata** only if you want Exophase-backed metadata enrichment.
5. Run a refresh after the auth card verifies.

## Related docs

- [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase)
- [Custom Refresh guide](https://github.com/justin-delano/PlayniteAchievements/wiki/Custom-Refresh)
- [Troubleshooting and FAQ](https://github.com/justin-delano/PlayniteAchievements/wiki/Troubleshooting)

## Gotchas

- Metadata enrichment is not a replacement for EA authentication.
- Exophase can also manage EA data when the platform is checked in [Exophase settings](https://github.com/justin-delano/PlayniteAchievements/wiki/Exophase).
