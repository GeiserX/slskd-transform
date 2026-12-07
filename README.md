<p align="center">
  <img src="docs/images/banner.svg" alt="slskd-transform" width="900"/>
</p>

<p align="center">
  <strong>Bulk-upgrade your music library from lossy to lossless via Soulseek</strong>
</p>

<p align="center">
  <a href="https://github.com/GeiserX/slskd-transform/releases"><img src="https://img.shields.io/github/v/release/GeiserX/slskd-transform?style=flat-square" alt="Release"></a>
  <a href="https://github.com/GeiserX/slskd-transform/actions/workflows/tests.yml"><img src="https://img.shields.io/github/actions/workflow/status/GeiserX/slskd-transform/tests.yml?style=flat-square&label=tests" alt="Tests"></a>
  <a href="https://github.com/GeiserX/slskd-transform/blob/main/LICENSE"><img src="https://img.shields.io/github/license/GeiserX/slskd-transform?style=flat-square&color=FF6F00" alt="License"></a>
  <a href="https://github.com/GeiserX/slskd-transform/stargazers"><img src="https://img.shields.io/github/stars/GeiserX/slskd-transform?style=flat-square&color=FFD54F" alt="Stars"></a>
  <a href="https://codecov.io/gh/GeiserX/slskd-transform"><img src="https://img.shields.io/codecov/c/github/GeiserX/slskd-transform?style=flat-square" alt="Coverage"></a>
  <a href="https://owndata.club/projects/music/"><img src="https://owndata.club/assets/badge/member.svg" alt="Member of OwnDataClub"></a>
</p>

**slskd-transform** is a command-line tool that scans your music library, searches the [Soulseek](https://www.slsknet.org/) network through [slskd](https://github.com/slskd/slskd) for a FLAC version of each track, and queues the matches for download. It searches by the file name, then queues only a copy whose length is within 15 seconds of your track, so a live cut or an extended mix is not queued. Installs with pip; needs a running slskd.

## Features

- Matches tracks by audio duration, within 15 seconds by default, not by file name alone.
- Scans an existing library recursively with `--recursive`.
- Runs searches on several threads (5 by default).
- Enqueues matched FLACs straight through the slskd API.
- Writes tracks it could not find to `unfound_songs.csv`.
- Renames downloads to `Artist - Title.flac` from their FLAC tags.
- Takes settings from a config file, `SLSKD_` environment variables or CLI flags.

## Quick start

```bash
pip install git+https://github.com/GeiserX/slskd-transform.git
export SLSKD_API_KEY="your-api-key-here"
slskd-transform search --music-dir /path/to/library --recursive
```

When the downloads land, `slskd-transform rename --source-dir /path/to/downloads --dest-dir /path/to/organized` files them by tag. The config file and the other settings are in [Configuration](https://geiserx.github.io/slskd-transform/configuration/).

## Documentation

The docs are at [geiserx.github.io/slskd-transform](https://geiserx.github.io/slskd-transform/).

- [Getting started](https://geiserx.github.io/slskd-transform/getting-started/): prerequisites, install, the first run
- [Usage](https://geiserx.github.io/slskd-transform/usage/): the two commands, examples and every flag
- [Configuration](https://geiserx.github.io/slskd-transform/configuration/): the config file, environment variables and defaults
- [How it works](https://geiserx.github.io/slskd-transform/how-it-works/): what `search` and `rename` do, step by step
- [Troubleshooting](https://geiserx.github.io/slskd-transform/troubleshooting/): the errors people hit and what to put in an issue
- [Development](https://geiserx.github.io/slskd-transform/development/): running from a checkout, tests, releases

## Related projects

| Project | Description |
|---------|-------------|
| [telegram-slskd-local-bot](https://github.com/GeiserX/telegram-slskd-local-bot) | Automated music discovery and download via Telegram |
| [audio-transcode-watcher](https://github.com/GeiserX/audio-transcode-watcher) | Automated multi-format audio transcoding with lyrics fetching |
| [quality-gate-encoder](https://github.com/GeiserX/quality-gate-encoder) (formerly jellyfin-encoder) | Automatic 720p HEVC/AV1 transcoding for Jellyfin |

## Support this project

**Disclosure.** The links below are affiliate links. The maintainer may earn a commission at no extra cost to you.

- Get [20% off your first eligible Hostinger VPS plan](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB) with code `ZETQINFOOMAB`.
- Get [$20 in Railway starter credit](https://railway.com?referralCode=QfZlHJ) when you sign up through the link and upgrade to a paid plan.
- [Stream with Jellyfin or Plex on a managed RapidSeedbox](https://members.rapidseedbox.com/aff.php?aff=2342) with a compatible plan.

[CashPilot](https://github.com/GeiserX/CashPilot) can earn passive income by running apps on a machine you already have.
Earnings depend on your country, ISP and hardware. CashPilot's referral links also support GeiserX projects.

Find more offers in the [GeiserX referral directory](https://geiserx.github.io/referrals/).

Star the project on GitHub or give directly through [GitHub Sponsors](https://github.com/sponsors/geiserx), [Patreon](https://www.patreon.com/geiser) or [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).

## License

[GPL-3.0-or-later](LICENSE)
