Bòcan treats Subsonic-compatible servers (including Navidrome and Airsonic) as first-class sources alongside your local library.

## Adding a server

Open **Bòcan → Settings… → Sources**, then click **Add Server**. Enter the server URL (including `https://`), a username, and a password. Credentials are stored in the macOS Keychain; the password is never written to disk. You can connect up to nine Subsonic, Navidrome, or Airsonic servers.

## Connection status dots

Each server in the sidebar shows a coloured dot:

| Dot | Meaning |
|---|---|
| Green | Online |
| Blue, pulsing | Connecting |
| Orange | Authentication failed |
| Grey | Unreachable |
| Red | Server error |

Every dot has a VoiceOver label announcing the server name and current state.

## Offline banner

When a server you are browsing goes offline, an orange banner appears at the top of the content area with a **Retry now** button. Other servers and your local library continue to work normally.

## Browsing

Each server contributes its own sidebar section listing only the buckets it advertises: Albums, Artists, Genres, Years, Random, Recently Added, Recently Played, Most Played, Starred, Playlists, Podcasts, Radio. New buckets appear automatically when the server's capabilities change.

## Federated search

Press `⌘F` and start typing. Bòcan queries every connected server in parallel alongside your local library and groups the results by source.

## Stars and ratings

Starring a track or setting a 1 to 5 star rating writes back to the server via the standard Subsonic `star` and `setRating` calls. Changes appear on the server immediately and survive a relaunch.

## Streaming and scrobbling

Tracks stream through the same gapless audio engine as local files, with HTTP range requests for accurate seeking. Scrobbles are sent both to the server's own scrobble endpoint and to your configured Last.fm, ListenBrainz, or Rocksky accounts.

## Jump shortcuts

`⌘⇧1` through `⌘⇧9` jump straight to the first nine source servers in the order they appear in **Settings → Sources**.
