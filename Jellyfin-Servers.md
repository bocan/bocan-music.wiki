Bòcan plays the music on a Jellyfin server alongside your local library and your Subsonic servers.

## Adding a Jellyfin server

Open **Bòcan → Settings… → Sources**, choose **Jellyfin** in the switch at the top, then click **Add Server**. Enter the server URL (including `http://` or `https://`) and click **Test Server**. Then sign in in one of two ways:

- **Password:** enter your user name and password and click **Sign In**.
- **Quick Connect:** click **Use Quick Connect**. Bòcan shows a code. In a Jellyfin app where you are already signed in, open Quick Connect and enter that code. The page waits until you approve it. Quick Connect must be switched on for the server in the Jellyfin dashboard.

Bòcan keeps only a sign-in token in your Keychain, never the password. The server's Devices page lists this Mac by its name.

## Signing in again

If the server stops accepting the saved sign-in, for example after the device is removed in the Jellyfin dashboard, the server's dot turns orange and the banner offers **Sign in again**. It opens **Settings → Sources**, where you sign in once more.

## Connection status dots

The dots work as they do for [[Subsonic servers|Subsonic-Servers]]:

| Indicator | Meaning |
|---|---|
| Spinner | Connecting |
| Green | Online |
| Orange | The server does not accept the sign-in |
| Red | Unreachable or server error |
| Grey | Not checked yet |

Every dot has a VoiceOver label announcing the server name and current state.

## Browsing a Jellyfin server

Each Jellyfin server has its own sidebar section under your Subsonic servers: Songs, Albums, Artists, Genres, Playlists, Starred, Random, Recently Added and Most Played. Songs is the whole library, loaded page by page as you scroll. When a server you are browsing goes offline, an orange banner appears with a **Retry now** button.

## Searching your Jellyfin servers

Type in the search field in a Jellyfin server's Songs, Albums or Artists view. Bòcan searches every Jellyfin server that has **Include in global search** switched on, in parallel, and each result shows which server it is from.

## Favourites

Starring a song, in the star column or from the right-click menu, marks it as a favourite on the server, so the Jellyfin apps show it too. With **Sync starred items** switched off in the server's settings, a star is not sent and is lost when you quit.

## Streaming from Jellyfin

Songs play through the same audio engine as local files. Each song downloads completely before it starts, so seeking is exact. In the server's settings you can:

- ask for MP3, Opus, AAC or FLAC instead of the original file,
- cap the bitrate (this needs a format other than Original),
- fetch the next song in the queue while one plays.

The player bar shows the format, bitrate, sample rate and channels of the downloaded song.

## Play reports

With **Scrobble to this server** switched on, Bòcan tells the server when a song starts and when it ends, so its play counts and listening history stay current. The same plays also go to the scrobbling services you connected under **Settings → Scrobbling**.

## Removing a Jellyfin server

Select the server in **Settings → Sources** and click **Remove**, or right-click the server in the sidebar and choose **Remove…**. Bòcan asks the server to end the sign-in, then deletes the token, the downloaded songs and the saved server details.

## Server shortcuts

`⌘⇧1` through `⌘⇧9` expand or collapse the first nine servers in the sidebar, Subsonic and Jellyfin together, in the order they appear there.
