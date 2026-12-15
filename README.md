# Origin for webOS, patched

[Origin](https://github.com/betterstremio/origin) (GPL-3.0) for LG webOS TVs, with one local patch on top:
[patches/origin.diff](patches/origin.diff). Unofficial and not affiliated with the Origin project, Stremio or Nuvio.

What the patch changes:
- Picture compression (ETC2) is off and bigger artwork sizes are used (TMDB `w500`, Metahub `large`), so cards are sharper.
- Old TheTVDB episode pictures (400x225) are swapped for TMDB's (`w780`, via metahub), with the TVDB picture kept as a fallback.
- The app's own update check looks at this repository's builds instead of the official ones, so "Update" in the app
  installs the next patched build.
- "Force original language" also works for anime opened by `kitsu:` / `mal:` ids: the title's `imdb_id` is looked up, else Japanese.
- Dolby Vision profile 8 from Matroska through a repacking server (`dv-hls`, optional): LG's player shows a Matroska
  file's Dolby Vision as HDR10, but the same picture repacked as HLS fMP4 as Dolby Vision, with DD+ (Atmos) passed
  through. With `dvPiUrl` set in the app's `state.json` (e.g. `http://server:8779`), an http file whose head says
  profile 8 with a DD+/AC3/AAC sound plays from that server; subtitles are still read from the file, and any error
  goes back to the file itself at the same place. Without the setting nothing changes. When the server doesn't answer
  within a second, the file plays as usual.
- Casts from a phone: the TV picks the source as for a play from its own remote (Settings > Playback, "Phone casts: the
  TV picks the source", on by default), and a cast file's head is read too, so Dolby Vision works for casts as well.
- Pictures the TV can't decode (HEVC 4:2:2 / 4:4:4 "Range Extensions", AVC 10-bit / 4:2:2 / 4:4:4) are recognised from
  the file's head: LG's player buffered them for ever with no error; now the next source is tried, or the reason shown.
- Audio tracks: LG's player lists the file's default track first; when its order differs from the file's, the tracks
  are matched by language, codec and channels, so the language picked is the one heard.
- Embedded subtitles: an HTTP refusal before the first cue (often passing, on a debrid link) is tried again.
- The TV's pointer arrow hides together with the player's controls.

Upstream issues: https://github.com/betterstremio/origin/issues/300 (pictures), https://github.com/betterstremio/origin/issues/331 (pointer)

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
