# Origin for webOS, patched

[Origin](https://github.com/betterstremio/origin) (GPL-3.0) for LG webOS TVs, with one local patch on top:
[patches/origin.diff](patches/origin.diff). Unofficial and not affiliated with the Origin project, Stremio or Nuvio.

What the patch changes:
- TMDB posters at `w500` in the recommendations and "more like this" rows (upstream keeps `w342` there).
- Old TheTVDB episode pictures (400x225) are swapped for TMDB's (`w780`, via metahub), with the TVDB picture kept as a fallback.
- The app's own update check looks at this repository's builds instead of the official ones, so "Update" in the app
  installs the next patched build.
- "Force original language" for anime opened by `kitsu:` / `mal:` ids whose details give no IMDb id: Japanese first.
- Dolby Vision profile 8 from Matroska through a repacking server (`dv-hls`, optional): LG's player shows a Matroska
  file's Dolby Vision as HDR10, but the same picture repacked as HLS fMP4 as Dolby Vision, with DD+ (Atmos) passed
  through. With `dvPiUrl` set in the app's `state.json` (e.g. `http://server:8779`), an http file whose head says
  profile 8 with a DD+/AC3/AAC sound plays from that server; subtitles are still read from the file, and any error
  goes back to the file itself at the same place. Without the setting nothing changes. When the server doesn't answer
  within a second, the file plays as usual.
- Casts from a phone: the TV always picks the source as for a play from its own remote (the phone's link plays only
  when it sent no title id), and a cast file's head is read too, so Dolby Vision works for casts as well.
- AVC pictures the TV can't decode (10-bit Hi10P, 4:2:2, 4:4:4) are recognised from the file's head, as upstream
  does for HEVC 4:2:2 / 4:4:4: LG's player buffered them for ever with no error; now the next source is tried.
- dv-hls playback and remote files the TV reads itself: the TV's player gets its own buffer control (start after 4 s,
  hold up to 20 s), so a 60-100 Mb/s 4K remux plays without stalls (before: about 3 s ahead, 8-12 stalls a minute).
- Audio track choice, for a TV passing sound to a receiver: within the wanted language DTS / TrueHD set to Off in
  Settings > Audio comes first (a rooted TV with DTS Enabler passes it whole over eARC), then a 5.1 / 7.1 E-AC3 or AC3 (it passes as it is, and can go through dv-hls), then a stereo track (lossless first), then DTS /
  TrueHD (converted to Dolby Digital 5.1), last a 5.1 FLAC / PCM / AAC, which the TV decodes and sends on as stereo.
- Audio tracks on LG, which leaves a file's TrueHD / DTS out of its list: when the usual matching can't tie the
  file's tracks to the TV's, they are tied by position without those tracks, so the Audio menu can switch.
- Embedded subtitles: an HTTP refusal before the first cue (often passing, on a debrid link) is tried again.

Taken upstream and dropped from this patch: a failed stream left out by its file when the addon gives it a new address (3.3.17, #494 / #495), HEVC 4:2:2 / 4:4:4 failing at once (#364 / #385), the audio track picked in the menu playing that track when LG lists the file's default track first (3.3.8, #365 / #383), the pointer fix (3.3.3, #331 / #337), bigger pictures and uncompressed textures on TVs with the memory, and the IMDb id lookup for anime ids (3.3.4, #300 / #310 / #328 / #327).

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
