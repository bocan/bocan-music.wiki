# Bòcan Features

A complete catalog of what Bòcan Music does, grouped by category. Bòcan is a native Swift 6 music player for macOS 15 (Sequoia) and later. No Electron, no Catalyst, no subscription, no cloud. Licensed under Apache 2.0.

This page describes shipped functionality. Anything designed but not yet built is listed honestly at the end under [Planned and Not Yet Shipped](#planned-and-not-yet-shipped).

## Table of Contents

- [Playback and Audio Engine](#playback-and-audio-engine)
- [DSP, Equaliser and Loudness](#dsp-equaliser-and-loudness)
- [Supported Formats](#supported-formats)
- [What Bòcan Does Not Play](#what-bòcan-does-not-play)
- [Library Management and Scanning](#library-management-and-scanning)
- [Library Summary and Insights](#library-summary-and-insights)
- [Browsing, Search and Navigation](#browsing-search-and-navigation)
- [Queue, Shuffle and History](#queue-shuffle-and-history)
- [Playlists](#playlists)
- [Metadata and Tagging](#metadata-and-tagging)
- [Lyrics](#lyrics)
- [Visualizers](#visualizers)
- [Now Playing, Mini Player, Dock and Menu Bar](#now-playing-mini-player-dock-and-menu-bar)
- [Podcasts](#podcasts)
- [Internet Radio](#internet-radio)
- [Streaming Servers (Subsonic Family)](#streaming-servers-subsonic-family)
- [Scrobbling and Listening History](#scrobbling-and-listening-history)
- [Phone Sync](#phone-sync)
- [Appearance and Theming](#appearance-and-theming)
- [Accessibility](#accessibility)
- [Windows, Menus and App Lifecycle](#windows-menus-and-app-lifecycle)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Settings Reference](#settings-reference)
- [Privacy, Logging and Diagnostics](#privacy-logging-and-diagnostics)
- [Backups and Data Resilience](#backups-and-data-resilience)
- [Updates and Distribution](#updates-and-distribution)
- [Engineering and Quality](#engineering-and-quality)
- [Planned and Not Yet Shipped](#planned-and-not-yet-shipped)

---

## Playback and Audio Engine

- **Dual-decoder architecture.** Apple's AVFoundation handles the natively supported formats; a bundled LGPL FFmpeg build handles everything else. A format sniffer picks the right decoder per file.
- **True gapless playback** with sample-accurate scheduling: the next track's buffers are queued on the same audio node with nanosecond `AVAudioTime` anchoring. Classical transitions, live albums, and DJ mixes play with zero silence and zero clicks. Configurable pre-roll (1 to 15 seconds, default 5) and an opt-in toggle for gapless across different albums.
- **Configurable crossfade** (0 to 10 seconds, equal-power), with an option to keep transitions within an album gapless and crossfade only at album boundaries.
- **Anti-pop fades.** A roughly 10 ms volume ramp before every stop, pause, seek, and track change, so nothing ever clicks.
- **Playback speed** from 0.5x to 2.0x with pitch correction, plus quick rates (0.75 / 1.0 / 1.25 / 1.5 / 2.0) in the Playback menu. Podcasts get their own default speed and per-show overrides.
- **Sleep timer** with presets from 15 to 120 minutes. It survives an app relaunch, handles system wake correctly, and can fade the volume gracefully over the final 30 seconds instead of cutting mid-note.
- **Stop After Current** (⌘⌥.), also available from the Dock menu.
- **Output-device following.** When the system default output changes (headphones plugged in, a DAC switched), the engine reconnects at the new hardware sample rate automatically.
- **Stream resilience.** Network streams get FFmpeg's own reconnect logic first, then up to three app-level decoder rebuilds, with the retry budget restored once playback has stabilised.
- **CUE sheets as chapter markers.** A single-file album rip keeps its track list: Previous and Next jump between cue points, the progress bar shows a tick at each boundary, and the player bar names the current cue's title and performer. Sheets attach automatically during scans; a Markers tab in Get Info lists every cue point. A CUE that is really just a playlist is treated as one instead.
- **Volume control done properly:** 10% keyboard steps, mute/unmute, and a trackpad haptic when you release the volume slider.

## DSP, Equaliser and Loudness

The full DSP chain lives in the Equaliser and DSP window (⌘⌥E):

- **10-band graphic EQ** with plus or minus 12 dB per band and a bypass toggle.
- **EQ scopes.** Apply settings globally, to the current album, or to the current track, with per-scope save and a Clear Override button.
- **Presets.** Ten built-ins (Flat, Rock, Jazz, Classical, Electronic, Vocal Boost, Bass Boost, Treble Boost, Loudness, Spoken Word) plus user presets with rename, duplicate, and delete.
- **Bass Boost:** a low-shelf filter at 80 Hz, 0 to 12 dB.
- **Headphone crossfeed:** a Bauer stereo-to-binaural matrix, adjustable 0 to 100%.
- **Stereo width:** mid/side processing from 0.5x to 2.0x.
- **Peak limiter and gain staging** at the end of the chain.
- **ReplayGain** applied at playback time, in Off, Track, Album, or Auto mode, with a pre-amp of plus or minus 12 dB and a clipping guard that holds peaks at or below -0.5 dBFS. Missing tags are analysed in the background using EBU R128 loudness; batch actions can compute missing values or recompute everything.

## Supported Formats

Bòcan detects formats by **magic bytes**, never by file extension, so renamed files decode correctly. Two back-ends do the work: AVFoundation (Apple's built-in stack) and a bundled **LGPL-only FFmpeg** build (no GPL codecs, no plug-ins, no extra installs).

### Lossless PCM

| Format | Extensions | Engine |
|---|---|---|
| WAV / RIFF PCM | `.wav` | AVFoundation |
| AIFF / AIFF-C | `.aiff` `.aif` | AVFoundation, FFmpeg fallback for exotic AIFF-C compression |
| AU / SND | `.au` `.snd` | FFmpeg |
| Wave64 | `.w64` | FFmpeg (removes the 4 GB WAV size limit) |
| RF64 / Broadcast Wave | `.wav` `.bwf` | FFmpeg, detected by magic bytes |

### Lossless Compressed

| Format | Extensions | Engine |
|---|---|---|
| FLAC | `.flac` | AVFoundation, FFmpeg fallback for unusual streams |
| ALAC | `.m4a` `.alac` `.mp4` | AVFoundation |
| Monkey's Audio | `.ape` | FFmpeg |
| WavPack | `.wv` | FFmpeg (lossless, hybrid-lossy, and DSD modes) |

### Lossy

| Format | Extensions | Engine |
|---|---|---|
| MP3 | `.mp3` | AVFoundation |
| MP2 / MP1 | `.mp2` `.mp1` | FFmpeg |
| AAC | `.aac` `.m4a` `.m4b` `.mp4` | AVFoundation |
| Ogg Vorbis / Speex / Ogg FLAC | `.ogg` | FFmpeg, content type detected automatically |
| Opus | `.opus` `.ogg` | FFmpeg |
| WMA | `.wma` | FFmpeg (ASF container) |
| Musepack | `.mpc` | FFmpeg |
| AC-3 / Dolby Digital | `.ac3` | FFmpeg |
| DTS | `.dts` | FFmpeg |
| TTA (True Audio) | `.tta` | FFmpeg |

### DSD

DSD is decoded to PCM via DoP (DSD over PCM) for output to standard DACs. Native DSD output is not supported.

| Format | Extensions | Engine |
|---|---|---|
| DSF (Sony DSD Stream File) | `.dsf` | FFmpeg |
| DFF / DSDIFF (Philips) | `.dff` | FFmpeg |

### Containers

| Format | Extensions | Engine |
|---|---|---|
| Matroska / WebM | `.mkv` `.mka` `.webm` | FFmpeg, audio tracks extracted automatically |
| MP4 / M4A | `.mp4` `.m4a` `.m4b` | AVFoundation |

### Output

Everything is decoded internally to 32-bit float PCM. Hardware output supports up to 32-bit / 384 kHz. DSD goes out via DoP.

## What Bòcan Does Not Play

Just as important as the format list is what is deliberately or unavoidably absent:

- **TAK.** Patent-encumbered; there is no LGPL-safe decoder, and Bòcan ships an LGPL-only FFmpeg build.
- **SACD ISO images.** Raw disc images are not read. Extract individual DSF or DFF tracks and those play fine.
- **RealAudio** (`.ra`, `.rm`). No LGPL-safe decoder exists.
- **WMA Lossless and WMA Pro.** These may fall back to an FFmpeg probe, but results vary; standard WMA works, the professional variants are unreliable at best.
- **Encrypted and DRM files.** Apple FairPlay purchases and WMA DRM files will not play, period. Bòcan never attempts to strip DRM.
- **GPL-only codecs generally.** The bundled FFmpeg is built LGPL-only, so anything requiring a GPL component is out.
- **TrueHD.**
- **HDCD decoding.** HDCD-encoded CD rips play as ordinary 16-bit PCM; the hidden extra bits are not decoded.
- **xHE-AAC / USAC.** Bòcan supports AAC generically and does not enumerate profiles. AVFoundation on modern macOS can decode xHE-AAC, so it may work, but it is untested and unclaimed.
- **Free-format and very high bitrate MP3** (up to 640 kbps). Bòcan relies on AVFoundation for MP3, which does not handle free-format streams.
- **APL** (APE linking files).
- **TwinVQ.**
- **ATRAC3.**
- **General IFF** (8SVX and friends). Bòcan only handles the DSDIFF branch of the IFF family.
- **WSD** (Wideband Single-bit Data).
- **Shorten** (SHN).
- **MIDI** and all the synth infrastructure that goes with it (SoundFont/DLS, OPL3, SC-55 emulation, Audio Unit synthesizers).
- **Tracker music** (the libopenmpt family, AHX/HVL, Syntrax).
- **SID.**
- **The entire game-music family:** NSF, GBS, SPC, VGM/VGZ, PSF, SSF, Dreamcast DSF, QSF, USF, 2SF/NCSF, Organya, and vgmstream-style streamed rips.
- **Playing audio out of archives** (ZIP, RAR, GZip, 7z). Extract first.
- **Embedded chapter atoms in MP4 and Matroska containers.** Bòcan has CUE-sheet markers and Podcasting 2.0 chapters, but does not read MP4/MKV chapter metadata.

## Library Management and Scanning

- **Folder-based and non-destructive.** Point Bòcan at your music directories and it indexes without touching a single file. Multiple library roots are supported, managed in Settings with per-root removal.
- **Live folder watching.** An FSEvents watcher picks up new and changed files automatically (toggleable).
- **Quick and full rescans** (⌘⌥R / ⌘⌥⇧R), cancellable, with a live banner showing the current path. A quit guard intercepts ⌘Q while a scan or ReplayGain analysis is running.
- **Deduplication** via mtime plus content fingerprints keeps re-scans clean; every track gets a content hash, backfilled in the background.
- **Sidecar cover art.** `cover.jpg`, `folder.png`, and friends are picked up at scan time when tags carry no embedded art.
- **Compilation grouping.** Files flagged as compilations group under a single "Various Artists" album even when the Album Artist tag is empty, and split albums self-heal on the next scan.
- **Duplicate finder** (Tools, Find Duplicates) groups tracks sharing title, artist, and duration, shows the bitrate of each copy, and removes copies from the library only, never from disk.
- **Remove from Library and Delete from Disk are separate actions.** Deletion moves files to the Trash, with a permanent-delete fallback if trashing fails and a "Don't ask again" option.
- **Provenance analysis** (Tools, Analyse Provenance). Decodes sample windows from every lossless file and looks for the hard spectral shelf a lossy encoder leaves behind, then files a confidence-weighted Suspected Transcodes report ("87% confident, shelf at 16 kHz"). Suspected, never accused: nothing is deleted or retagged, verdicts persist, and changed files re-queue automatically.
- **Last.fm history import** (Tools, Import Last.fm History). Parses a Last.fm export and matches years of scrobbles into your library by MusicBrainz ID and normalised titles. Unmatched listens are kept patiently, and imported history never inflates local play counts.
- **Sandbox-friendly.** Security-scoped bookmarks keep access to your folders across launches without broad disk permissions.

## Library Summary and Insights

Tools, Library Summary (⌘⇧Y) opens six tabs of answers about your collection, all computed locally:

- **Basic Info.** Totals at a glance: songs, albums, artists, album artists, and total playback duration in days, hours, minutes, and seconds.
- **Library Hygiene.** Problems worth fixing: track-number gaps, albums exploded into one-track shards by inconsistent tags, implausible or contradictory years, albums missing artwork, year, or MusicBrainz IDs, and tracks whose files vanished from disk. Every offender is one click from its album with the guilty song selected.
- **Audio Quality.** Codec, sample-rate, bit-depth, and bitrate distributions; the lossless-to-lossy split by song count and by gigabytes; mixed-format albums; true-peak clipping; and the Suspected Transcodes report from provenance analysis.
- **Collection Shape.** A release-year histogram, ownership versus listening per decade, the one-track guest long tail against your ten-plus-album lifers, longest and shortest songs and albums, and average album length by decade.
- **Listening Behaviour.** Utilisation and a play-count Gini coefficient, skip-rate delete candidates with average bail-out points, dormant favourites, the abandoned-albums report, an hour-by-weekday listening heatmap, a discovery-rate chart of new artists per month, and the artists who only exist for you in December.
- **Podcasts.** The unheard backlog in hours with a projection against your actual listening rate, dead feeds with one-click unsubscribe, the downloaded-but-never-played hoard per show with its disk bill, completion rates with average abandonment points, episode length creep by year, and Reap Now to delete listened episodes still hoarding disk. Both destructive actions are confirmed and reaping never runs on its own.

## Browsing, Search and Navigation

- **Sidebar sections:** Songs, Albums, Artists, Genres, Composers, Podcasts, and Radio under the local library; Subsonic servers under Sources; Recently Added, Recently Played, and Most Played under Recents; Up Next; and Playlists with folders.
- **List or album-grid views** for Artists, Genres, and Composers, toggled in-view or from the View menu. Grid cards show a 2x2 mosaic of that collection's album covers. The choice is remembered per section.
- **Flexible sorting** for Albums, Artists, Genres, Composers, and Podcasts (by name, count, year, unplayed episodes, and more), remembered across launches.
- **Album-artists filter.** The Artists view can hide one-song guest credits and "feat." appearances; the funnel icon fills while the filter is active and the choice sticks.
- **Type-to-search anywhere.** Start typing over any view and the first letter jumps straight into the search box; ⌘F focuses it too. Search is SQLite FTS5 full-text across tracks, albums, and artists.
- **Browse history** with toolbar back/forward chevrons, ⌘[ and ⌘], and mouse thumb-button support.
- **Esc drills out** sensibly: it leaves search, cancels renames, and closes sheets first, then climbs from an album to the artist you came from to the Artists list.
- **Position memory.** Scroll halfway down a list, open something, and going back returns you to the same spot. Column order and scroll positions persist across launches.
- **Double-click any album cover to play it**; a single click opens its track list.
- **Deep track table:** more than two dozen optional columns including Codec, Bitrate, Sample Rate, Bit Depth, Channels, Lossless, BPM, Key, Plays, Skips, Rating, Loved, Date Added, Last Played, File Size, and MusicBrainz ID, with saved order and click-to-sort headers.
- **A rich context menu** on every track: play now/next, queue, playlists, love and rate, shuffle exclusion, go to artist or album, lyrics, Show in Finder, re-scan, Get Info, Identify Track, ReplayGain, and removal actions.

## Queue, Shuffle and History

- **Up Next** (⌘⌥U) is a drag-reorderable list and a drop target; missing files are marked and explained. Drag a streamed Subsonic song straight in alongside local tracks.
- **Full queue operations:** play from here, play next, move to bottom, insert, remove (playback advances safely if you remove the current item), reorder around the playing track, clear (⌘⇧⌫).
- **Live playlist sync.** Add or remove tracks from a manual playlist while it plays and Up Next updates immediately. Sequential mode keeps your position and reorders around it; shuffle drops removed tracks and slots new ones in.
- **Repeat modes** off, all, and one, cycled with ⌘⇧E. Repeat-one only governs automatic end-of-track advance; pressing Next deliberately moves on, matching Apple Music and Spotify behaviour.
- **Seeded shuffle.** Turning shuffle off restores the original order from the current item. Two strategies ship: classic Fisher-Yates and Smart Shuffle, which weights by rating, loved status, and play count, penalises tracks played in the last 24 hours, and spaces out same-album tracks.
- **Per-track shuffle exclusion** from the context menu or a table column.
- **Queue persistence** across launches, and a **crash-recovery banner** after an unclean exit offering Recover or Start Fresh.
- **Play and skip recording** feeds play counts, skip counts, last-played dates, and the scrobblers, including for streamed Subsonic songs.

## Playlists

- **Manual playlists** (⌘⇧N), **smart playlists** (⌘⌥N), and **playlist folders**, nested arbitrarily, each with an optional accent colour.
- **Sortable manual playlists.** Click a column header to browse sorted; your hand-arranged order is kept underneath and a "Playlist Order" button returns to it. Drag-to-reorder pauses while a column sort is active so the saved order is never scrambled.
- **Smart playlists compile to live SQL** and update automatically as the library changes. Around thirty rule fields (title, artist, genre, year, play count, skip count, rating, BPM, bitrate, duration, date added, last played, loved, lossless, has-artwork, has-lyrics, file format, playlist membership, path, and more) with a full comparator set including regex matching, date windows ("in last N days/months/years"), ranges, and null checks, combinable in nested AND/OR groups.
- **Multi-key sorting** with priorities (say artist, then track number, then title), each ascending or descending, plus on-the-fly column-header re-sorting.
- **Live versus snapshot mode** per smart playlist, with a configurable debounce and a manual refresh for snapshots.
- **Starter smart playlists** seeded on first run: Recently Added, Top 25 Most Played, Unrated, Loved, Never Played, Five Stars, High Bitrate.
- **Import** M3U, M3U8, PLS, XSPF, CUE, and iTunes `Library.xml` (⌘⌥⇧O), with fuzzy track matching and a preview of matched, missing, and station counts. Stream URLs inside imported playlists become radio stations instead of missing tracks.
- **Export** M3U, M3U8, PLS, and XSPF with absolute or relative paths.

## Metadata and Tagging

Get Info (⌘I) opens a tabbed editor; selecting multiple tracks switches to batch mode automatically.

- **Details:** title, artist, album artist, album, genre, composer, comment, track and disc numbering, BPM, key, ISRC, MusicBrainz identifiers, and rating.
- **Artwork:** drag-and-drop or pick embedded cover art (JPEG, PNG, HEIC, and AVIF), plus Fetch Cover Art from MusicBrainz and the Cover Art Archive.
- **File Info:** format, bit depth, sample rate, bitrate, duration, channels, lossless flag, ReplayGain values, size, location, and dates.
- **Sorting fields** (sort artist, sort album artist, sort album) and an **Advanced** tab with edit history (a Manually Edited flag protects your edits from being overwritten by rescans) and play statistics.
- **Markers tab** listing CUE points, when the track has them.
- **Batch tools:** renumber 1 to N in the current sort order, set Album Artist from Artist, and per-field text-case transforms with a live "N fields will be updated" counter.
- **Conflict detection.** If a file changed on disk after you started editing, a banner offers Keep My Edits, Take Disk Version, or a side-by-side diff.
- **Undo support** in the sheet, backed by an edit transaction log and a backup ring.
- **Tag formats written:** ID3v2, Vorbis Comments, MP4/iTunes atoms, and APEv2, via TagLib.
- **AcoustID identification** (⌘⌥I). Chromaprint fingerprints the audio, AcoustID and MusicBrainz propose matches, and you pick the exact release you own (original pressing, reissue, territory variant). Every proposed change is previewed side by side with the current value; tick only the fields you want, optionally including ISRC, track totals, and Picard-compatible MusicBrainz IDs.
- **Batch cover-art fetching** (Tools, Fetch Missing Cover Art) walks every album with no artwork, respecting the MusicBrainz rate limit, with live progress and cancel.
- **Embedding is opt-in.** By default fetched artwork lives in Bòcan's cache; a setting lets you embed it into the audio files themselves, with a clear warning that files get rewritten.

## Lyrics

- **A proper LRC parser:** standard and extended timestamps, multi-timestamp lines, metadata tags, millisecond offsets, and word-level enhanced markers (parsed and stored for future use). Malformed lines degrade to unsynced text.
- **Five sources, resolved in priority order:** your own edits, embedded synced lyrics (SYLT/MP4), sidecar `.lrc` files, embedded unsynced lyrics, and an opt-in LRClib fetch. A badge shows where the current lyrics came from, and the priority order is configurable.
- **Karaoke-style lyrics pane** (⌘⌥L) beside the queue, with the current line highlighted in time with playback and a per-track offset adjustment in milliseconds.
- **Lyrics editor** (⌘⌥⇧L) with an Auto / Synced / Plain mode picker; auto mode detects LRC timestamps. Works on any track, not just the one playing, and batch mode can apply lyrics to all selected tracks.
- **Write-back is optional:** lyrics can be saved into the files themselves (USLT / Vorbis LYRICS) or kept in Bòcan's database only.

## Visualizers

- **Six modes:** Spectrum Bars, Oscilloscope, Halo (a breathing spectrum ring with beat ripples), Cascade (a scrolling spectrogram waterfall), Starfield (a frequency-coloured warp field that stretches into streaks on the beat), and Nebula (a luminous gas cloud driven by a live shader simulation).
- **All GPU-rendered with Metal,** so they stay smooth at full-screen native Retina resolution. Nebula is Metal-only and politely disables itself (with an explanatory tooltip) when Metal is unavailable or Reduce Motion is on.
- **Six palettes:** Accent, Spectrum, Mono, Ember, Drift (hue steered by the music), and Thermal (magnitude mapped to heat).
- **Three surfaces:** a dockable pane (⌘⇧V), a dedicated full-screen window (⌘⇧F), and a Mini Player layout.
- **Hover controls** let you step through modes and palettes right on the visualizer.
- **Real analysis, not decoration:** a genuine FFT from an audio tap, with spectral centroid, flux, and onset detection feeding palette and motion.
- **Battery-aware:** an optional simpler-on-battery mode caps the frame rate at 30 fps and switches to Spectrum Bars.

## Now Playing, Mini Player, Dock and Menu Bar

- **Now Playing strip** with artwork, marquee title, CUE marker ticks on the scrubber, love and rating controls, jump-to-current (⌘J), go-to-album (⌘⌥A) and go-to-artist (⌘⌥G), and mute (⌘⌥Z). When a podcast plays, the transport swaps to skip-back/skip-forward with a chapter list and speed picker.
- **Mini Player** (⌘⌥M) in four layouts (Strip, Compact, Square, Visualizer) with always-on-top pinning. Swapping between Mini Player and main window uses a soft cross-fade rather than a blink, and the last window mode can be restored on launch.
- **Dock integration:** album art as the Dock icon while playing, a play/pause badge, and a thin progress bar, each independently toggleable, plus a Dock menu with transport controls and Stop After Current.
- **Optional menu bar extra** with title, artist, a position scrubber, and transport buttons.
- **System Now Playing integration:** Control Center and the media-key overlay show the current track with real album artwork, live radio titles included. Media keys, Control Center, and Siri work through the standard remote-command centre, with podcast-appropriate skip commands swapped in automatically.
- **Track-change notifications** (opt-in) fire only when Bòcan is not the frontmost app; tapping one brings the app forward.
- **Trackpad haptics** on love, rate, seek, and volume-release, honouring the system haptics setting.

## Podcasts

- **Subscribe by URL or search** across both Podcast Index and the Apple iTunes catalogue simultaneously, with deduplicated results and source badges, plus a storefront country picker.
- **RSS and Atom feeds**, including the Podcasting 2.0 namespace.
- **Podcasting 2.0 support:** chapters (jump-to list, integrated with Now Playing), transcripts (view, download, clean up), host and guest credits, funding links (with a confirmation before opening), and a Podroll shelf of shows the publisher recommends.
- **Show notes** rendered from sanitised HTML, reachable from the player bar.
- **Downloads:** per-episode, batch, and optional per-show auto-download of the newest N episodes. Episode rows show unplayed, in-progress (with time remaining), and played states.
- **Per-episode resume.** Every episode remembers where you stopped.
- **Per-show settings:** playback speed override, episode order, retention policy (in-progress, played, and downloaded episodes are always kept), and auto-download.
- **Global settings:** refresh interval, refresh on launch, skip intervals, default speed, and storefront.
- **OPML import and export** of subscriptions, and Mark All as Played across every show.

## Internet Radio

- **A first-class station catalog** in the sidebar, seeded with a starter pack of twelve stations.
- **Add stations by stream URL,** or paste a `.pls` or `.m3u` playlist URL and every stream inside is offered as a station. Importing or dropping a playlist file turns its stream entries into stations too.
- **Live now-playing titles.** The ICY (and, for Ogg streams, in-stream) title takes the player's title line, the station moves to the artist line, and the macOS Now Playing widget follows.
- **Stream details sheet:** container, codec and profile (LC versus HE-AAC), sample rate, channels, claimed bitrate, and whether the station sends titles at all. These facts, plus the station's own name, genre, and homepage from its headers, are cached per station so the sheet works offline.
- **Honest live-stream semantics:** no fake timeline, no seeking, automatic reconnection, and station idents never pollute your scrobbles or play history.
- **Station management:** edit, delete (confirmed), Get Info, and next/previous walking the station list.

## Streaming Servers (Subsonic Family)

Subsonic, Navidrome, Airsonic, and OpenSubsonic servers are first-class sources alongside the local library:

- **Up to nine servers,** each with its own sidebar section and ⌘⇧1 through ⌘⇧9 to jump straight to it.
- **Per-server browsing:** Songs, Albums, Artists, Genres, Playlists, Starred, Random, Recently Added, and Most Played, plus Internet Radio, Podcasts, and Bookmarks where the server supports them.
- **Capability detection.** Bòcan probes each server for its type, version, and advertised OpenSubsonic extensions, and only shows what the server can actually do.
- **Secure auth:** token-plus-salt or API key, stored in the macOS Keychain.
- **Per-server controls:** bitrate cap and preferred transcode format, next-track pre-caching, self-signed TLS allowance, inclusion in global search, sidebar visibility, scrobble-to-server, and starred/rating sync.
- **Federated search** across every server that opts in.
- **Offline handling:** per-server status dots, offline banners with one-tap retry, and a connection monitor.
- **Streams play through the same gapless engine** as local files, with a local stream cache, and stars and ratings write back to the server.

## Scrobbling and Listening History

- **Three scrobbling services:** Last.fm, ListenBrainz, and Rocksky, all opt-in, plus optional per-server Subsonic scrobbling.
- **Correct eligibility rules:** at least 30 seconds long and played at least 50% or 4 minutes, with paused time excluded.
- **Offline-resilient queue** with retry backoff, a dead-letter queue, pending and sent-today counts, and explicit Retry Failed and Discard Failed controls.
- **Credentials in the Keychain,** never in preferences files.
- **Recent Scrobbles sheet** (⌘⌥⇧S) shows the last 50 tracks with their submission status.
- Radio streams never scrobble.

## Phone Sync

One-way, local-network sync to the companion [Bòcan for Android](https://github.com/bocan/bocan-music-android) app, implementing an open, documented sync protocol:

- **The Mac is the source; the phone keeps a copy.** Nothing is ever written back to your files or database.
- **No cloud, no account, no relay.** The Mac advertises via Bonjour on your LAN only.
- **Pairing takes seconds and is genuinely secure.** A six-digit code, derived from both devices' cryptographic identities on that exact connection, verifies the channel; trust is granted only when you confirm "Pair with this phone?" on the Mac. Pairing attempts are rate-limited.
- **Mutual TLS with certificate pinning in both directions.** Revoking a phone in Settings blocks it at the TLS layer on its very next connection.
- **Sync profiles** choose what travels: everything, or just selected playlists, with downloaded podcast episodes optional. A live size estimate shows the total before the phone pulls anything.
- **Background preparation.** A "Ready to sync" counter tracks the Mac fingerprinting each track (the phone verifies downloads against these hashes); tracks appear on the phone as they become ready.
- Serves tracks, artwork, lyrics, chapters, and podcast episodes, with gzip, ranged requests, and conditional fetches.

## Appearance and Theming

- **Theme:** System, Light, or Dark.
- **Accent colours:** System, Blue, Purple, Pink, Red, Orange, Yellow, Green, Teal, and Bòcan's own Will-o'-the-Wisp. Individual playlists can carry their own accent colour.
- **Row density:** Compact, Regular, or Spacious.
- **System-respectful:** Reduce Motion is honoured everywhere (including disabling the Nebula visualizer), Reduce Transparency makes panels fully opaque, and Increase Contrast upgrades translucent materials.

## Accessibility

Bòcan aims to be fully usable without a mouse or a screen:

- **VoiceOver-first track list:** each row announces "Title, Artist, Album, Duration" as one spoken sentence instead of reading every column separately.
- **Live now-playing announcements:** VoiceOver speaks the new track name automatically on track change.
- **Full keyboard navigation** with logical focus sections and no focus traps.
- **Dynamic Type throughout:** every label, badge, and table cell scales with the macOS text size setting.
- **Grouped elements:** album cells, artist rows, and genre chips read as single logical elements.
- **Stateful controls:** transport buttons carry their state ("Shuffle, on, button") and EQ sliders report gain meaningfully ("80 Hz, +3.0 dB").
- **A built-in colour-contrast audit** in Settings checks the app's own palette against WCAG 2.1 AA.
- Accessibility identifiers cover every surface, verified by automated tests. The README is candid that this is ongoing work.

## Windows, Menus and App Lifecycle

- **Dedicated windows** for the main browser, Mini Player, Settings, Equaliser and DSP, Library Summary, Full-screen Visualizer, Track Info, Log Console, Help, About, and Notices and Licences (third-party licences rendered in-app, no browser).
- **Single-instance enforcement:** launching a second copy just activates the running one.
- **Launch at login** option, window-mode restoration, and a quit guard during scans and analysis.
- **In-app Help** (⌘?) covering Getting Started, Keyboard Shortcuts, Mouse Buttons, Formats, and Subsonic, kept byte-identical to the macOS Help Book by automated parity tests.
- Native window tabbing is deliberately disabled: every main window shares one view model, so tabs would have been a lie.

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Play / Pause | Space |
| Play Selection Now | ⌘↩ |
| Play Selection Next | ⌘⇧↩ |
| Add Selection to Queue | ⌘⇧Q |
| Next / Previous Track | ⌘→ / ⌘← |
| Restart Track | ⌘⌥← |
| Stop After Current | ⌘⌥. |
| Toggle Shuffle | ⌘⇧S |
| Cycle Repeat | ⌘⇧E |
| Increase / Decrease Speed | ⌘⌥↑ / ⌘⌥↓ |
| Reset Speed | ⌘⌥0 |
| Increase / Decrease Volume | ⌘↑ / ⌘↓ |
| Mute / Unmute | ⌘⌥Z |
| Back / Forward | ⌘[ / ⌘] |
| Find | ⌘F |
| Select All / Deselect All | ⌘A / ⌘⇧A |
| Jump to Current Track | ⌘J |
| Go to Current Album | ⌘⌥A |
| Go to Current Artist | ⌘⌥G |
| Show Up Next | ⌘⌥U |
| Show Lyrics | ⌘⌥L |
| Edit Lyrics | ⌘⌥⇧L |
| Show Visualizer | ⌘⇧V |
| Open Fullscreen Visualizer | ⌘⇧F |
| Toggle Miniplayer | ⌘⌥M |
| Add Files / Add Folder | ⌘O / ⌘⇧O |
| Import Playlist | ⌘⌥⇧O |
| New Playlist | ⌘⇧N |
| New Smart Playlist | ⌘⌥N |
| Quick / Full Rescan | ⌘⌥R / ⌘⌥⇧R |
| Library Summary | ⌘⇧Y |
| Get Info | ⌘I |
| Love / Unlove | ⌘L |
| Rate 1 to 5 Stars / Clear Rating | ⌘1 to ⌘5 / ⌘0 |
| Identify Track | ⌘⌥I |
| Reveal in Finder | ⌘R |
| Clear Queue | ⌘⇧⌫ |
| Equaliser and DSP | ⌘⌥E |
| Recent Scrobbles | ⌘⌥⇧S |
| Jump to Source Server 1 to 9 | ⌘⇧1 to ⌘⇧9 |
| Log Console | ⌘⇧L |
| Help | ⌘? |

In the tag editor: ⌘Z undoes, ⌘↩ saves, Esc cancels. In a playlist, ⌫ removes the selection from the playlist.

## Settings Reference

Settings uses the modern macOS System Settings layout, organised into sections:

- **General:** launch at login, window-mode restoration, menu bar extra, the three Dock options, and track-change notifications.
- **Appearance:** theme, accent colour, row density.
- **Library:** folder watching, quick-scan default, cover-art embedding, and library roots management.
- **Sources:** the Subsonic server list and per-server editors, with Test Connection and Test All.
- **Smart Playlists:** live-update default, observation debounce window, and random-order re-rolling.
- **Podcasts:** refresh, auto-download, skip intervals, default speed, storefront, and Podcast Index API status.
- **Phone Sync:** the enable toggle, paired phones with revocation, pairing, and sync profiles.
- **Playback:** default speed, gapless pre-roll, cross-album gapless, sleep-timer fade.
- **Equaliser, Effects, and ReplayGain:** the full DSP chain described above.
- **Lyrics:** auto-show, font size, source priority, LRClib opt-in, and write-back.
- **Visualizer:** mode, palette, frame-rate cap, battery mode, sensitivity.
- **Scrobbling:** provider connections, queue statistics, and failure handling.
- **Advanced:** iCloud and local database backups, log level, and database tools.
- **Diagnostics:** crash-report consent, local diagnostic reports, log capture, and the colour-contrast audit.

## Privacy, Logging and Diagnostics

- **No analytics, no network telemetry, no usage stats.** The app's privacy manifest declares no tracking and an empty tracking-domains list. Telemetry means Instruments signposts on your own machine, nothing more.
- **Crash reporting is consent-gated and off by default.** MetricKit diagnostic payloads are written to a local folder, never logged (they contain stack frames and paths), and shared only if you choose to attach one to an issue.
- **In-app Log Console** (⌘⇧L): every log line since launch with live tailing, level and category filters, free-text search, pause and resume, copy, and export to a `.log` file. Diagnose a problem without leaving the app. Log capture itself can be switched off.
- **Log redaction** keeps file paths and identifiers out of the system log.

## Backups and Data Resilience

- **iCloud Drive backup:** three rolling snapshots of the library database, taken on launch and on demand.
- **Local backups:** on-launch snapshots with configurable retention (1 to 20), revealed in Finder on request.
- Both use the SQLite backup API for consistent snapshots of the live database.
- **Tag edits are protected** by an edit-transaction log and backup ring, and a Manually Edited flag stops rescans from overwriting your work.
- **Crash recovery:** after an unclean exit, a banner offers to restore the previous queue or start fresh.

## Updates and Distribution

- **Signed and notarized DMG** from [bocan.app/download](https://bocan.app/download) or GitHub Releases, and a **Homebrew tap** (`brew tap bocan/bocan && brew install bocan`).
- **Sparkle in-app updates** with EdDSA-signed appcasts: checks automatically, never installs silently.
- **Sandboxed and hardened:** app sandbox with user-selected file access and security-scoped bookmarks.

## Engineering and Quality

For the technically curious, the foundations under all of the above:

- **Swift 6 strict concurrency:** `@MainActor` isolation, `Sendable` where it matters, zero data races by design.
- **Twelve clean SPM modules** (Observability, Persistence, AudioEngine, Metadata, Acoustics, Subsonic, Library, Playback, Scrobble, Podcasts, SyncServer, UI) with no upward imports and their own test suites.
- **An 80% line-coverage gate in CI**; the build fails if coverage drops.
- **GRDB 7** with typed repositories, FTS5 full-text search, reactive observation, and 38 numbered schema migrations.
- **A serious end-to-end XCUITest suite:** menu crawls, shortcut-parity tests, settings and window crawls, visualizer liveness checks, accessibility audits, and hermetic loopback servers standing in for radio stations and podcast feeds.
- **XcodeGen** project generation, CodeQL, SwiftLint, SwiftFormat, and Dependabot on every pull request, and a weekly automated dependency-freshness check.
- **Localization-ready** with a full String Catalog (about 1,900 keys), though English is currently the only shipping language.

## Planned and Not Yet Shipped

Listed so this page never oversells:

- **File management tools** (move, rename, organise from within the library) are on the roadmap.
- **Remote control apps** (iPhone and Android controlling playback on the Mac) are designed but not built. The shipped LAN feature is Phone Sync, which is one-way file serving, not remote control.
- **Continue Listening rail** for podcasts: fully specced, not yet implemented.
- **AirPlay route picker:** designed; today the engine follows the system default output device. Google Cast is explicitly a non-goal.
- **Rebuild Full-Text Search Index** and **Export Diagnostics** appear in Settings but are not functional yet.
- **Sparkle beta channel:** the update feed is pinned to stable for now.
- **No AppleScript, Shortcuts, or URL-scheme automation yet.** Automation today means media keys, Control Center, and Siri through the system remote-command centre.
- **Translations:** the infrastructure is in place, but only English ships today.
