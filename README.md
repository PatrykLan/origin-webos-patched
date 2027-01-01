# Origin for webOS, patched

[Origin](https://github.com/betterstremio/origin) (GPL-3.0) for LG webOS TVs, with one local patch on top:
[patches/origin.diff](patches/origin.diff). Unofficial and not affiliated with the Origin project, Stremio or Nuvio.

What the patch changes:
- TMDB posters at `w500` in the recommendations and "more like this" rows (upstream keeps `w342` there).
- Old TheTVDB episode pictures (400x225) are swapped for TMDB's (`w780`, via metahub), with the TVDB picture kept as a fallback. An anime opened by a `kitsu:` / `mal:` / `anilist:` / `anidb:` id (a season of its own) uses the video's `imdbSeason` / `imdbEpisode`, and keeps the addon's picture without them.
- The app's own update check looks at this repository's builds instead of the official ones, so "Update" in the app
  installs the next patched build.
- "Force original language" for anime opened by `kitsu:` / `mal:` ids whose details give no IMDb id: Japanese first.
- Casts from a phone: the TV always picks the source as for a play from its own remote (the phone's link plays only
  when it sent no title id). The place the phone was at, and the subtitles it sent, go with it, also when
  the first source fails and the next one is tried.
- The player's sound chip shows the format and channels of the track that plays ("DD 5.1"), not the best one the
  release's name lists ("TrueHD 7.1"). Atmos comes from the track's own first frames (TrueHD's major sync, E-AC3's
  extension flag, as FFmpeg reads them: one 3 MB read at the start), then LG's flag, then the names. A 7.1 E-AC3 that
  LG plays as its AC3 core shows as "DD 5.1", which is what a receiver gets.
- The audio menu's matching of the file's tracks to LG's list also takes a 7.1 E-AC3 that LG lists as a 6-channel
  "eac3" (with DTS Enabler's DD+ 7.1 pass-through). Upstream (3.3.19, `core/audmap.h`) takes only "ac3" there, so with
  the default track first and such a track in the file, the menu played the track next to the chosen one.
- Audio track choice, for a TV passing sound to a receiver: within the wanted language DTS / TrueHD set to Off in
  Settings > Audio comes first (a rooted TV with DTS Enabler passes it whole over eARC), then a 5.1 / 7.1 E-AC3 or AC3 (it passes as it is), then a stereo track (lossless first), then DTS /
  TrueHD (converted to Dolby Digital 5.1), last a 5.1 FLAC / PCM / AAC, which the TV decodes and sends on as stereo. A commentary or audio description track (by its name)
  comes after every other track of its language.
- LG's player gets its own buffer control for every stream (start after 4 s of film, refill below 2 s, hold up to 20 s).
  Left to itself it holds 2 to 3 s, and a debrid server slowing down for a moment, or the first read after a seek,
  stopped a 4K remux 1 to 10 times a minute on a C1. With it, remuxes at 57 to 91 Mb/s played with no stall, also
  after seeks and with ~280 Mb/s of other downloads on the same connection.
- A heavy file played through the app's connection ("Open streams with the app's connection") is read on several
  connections: ranges fetched side by side, sent to the player in order, up to 12 x 8 MiB ahead. Heavy: 20 Mb/s or more
  (its size over the length LG's player reports; before the length is known, 4 GiB or more). It starts on 2
  connections and adds one, up to 4, when the player waited for the server (`core/hpar.h`). At a busy hour a debrid
  server held one connection at 42 to 54 Mb/s, under what a remux plays at (about 75), while 4 connections got nearly
  3 times one. Upstream reads on several connections only in the DTS converter (#227). Tested with a Pi proxy capping
  each connection at 25 and 40 Mb/s: an 85 Mb/s remux played with no stall, also after seeks; an 18 Mb/s 1080p file
  stays on one connection. LG's player itself kept about 3 s ahead of a remux and 18 s of the 1080p file.
- A debrid link that dies during a film (expired, the server drops it, or it starts serving a short "link expired"
  clip) is fetched again: the addons are asked for the same file once more and the film goes on from where it was,
  with a "Got a fresh link" note. At most 2 tries per title within 30 minutes, then the usual error (upstream's own
  "OK asks for a fresh link to the same file", 3.3.19, comes after that). A link the addon lists as cached counts as
  debrid even without `behaviorHints.cached`, as with AIOStreams.
- Embedded subtitles: an HTTP refusal before the first cue (often passing, on a debrid link) is tried again.
- Launchers such as Home+: a launch with `contentTarget` (`stremio:///detail/<type>/<id>[/<video>]`) plays the title on from
  where it stopped when it is in Continue Watching, else opens its page; with `"fromStart": true` it plays from the start.
  Also when the app is already running (webOS 6+: the app takes SAM's `registerApp` over from SDL). Upstream: #929.

Dropped as no longer needed (2026-12-28): Dolby Vision profile 8 through the `dv-hls` repacking server and its buffer
control, and tying LG's audio list to the file's by position without TrueHD / DTS. With DTS Enabler, LG's player shows a
Matroska file's Dolby Vision 8 as Dolby Vision itself and lists every audio track. Also dropped: the check for AVC 10-bit / 4:2:2 /
4:4:4 pictures. On a C1, LG's player fails such a file within seconds (tested with a Hi10P episode), and upstream
then offers the next source, or takes it by itself after an autoplay pick.

Taken upstream and dropped from this patch: the audio menu with alike tracks, TrueHD as "true-hd" and a 7.1 E-AC3 as "ac3" (3.3.19, #863 / #865), a notice clip up to 10 minutes long (3.3.19, `core/noticeclip.h`; ElfHosted's runs 120 s), a failed stream left out by its file when the addon gives it a new address (3.3.17, #494 / #495), HEVC 4:2:2 / 4:4:4 failing at once (#364 / #385), the audio track picked in the menu playing that track when LG lists the file's default track first (3.3.8, #365 / #383), the pointer fix (3.3.3, #331 / #337), bigger pictures and uncompressed textures on TVs with the memory, and the IMDb id lookup for anime ids (3.3.4, #300 / #310 / #328 / #327).

## How it is built
`.github/workflows/build.yml` runs every day. When Origin has a new release, it checks out that tag, applies the patch,
builds the IPK with the project's own scripts (`tools/ci/setup.sh`, `packaging/webos/pack.sh`) and the P2P engine taken
from the official IPK, and publishes it as a release here plus a Homebrew Channel repository on GitHub Pages:

    https://patryklan.github.io/origin-webos-patched/apps.json

If the patch no longer applies or the build fails, nothing is published and the previous version stays.

Builds use placeholder app keys: Nuvio sign-in does not work, and there is no built-in TMDB key (put your own in
Settings, or in `tmdb.key` in the app's data folder).

## Source and licence
The source of each build is the upstream tag named in its release plus `patches/origin.diff`. GPL-3.0, see [LICENSE](LICENSE).
