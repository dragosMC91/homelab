# Recyclarr — Quality Profiles for Sonarr and Radarr

[Recyclarr](https://recyclarr.dev) writes the quality profiles, size limits and custom formats in `config/` into Sonarr and Radarr through their APIs. It runs on the Pi 5 (`dragospi5`) next to the [arr stack](../arr-stack/) and re-applies the config every Monday at 05:00, so the files here are the source of truth: a setting changed by hand in the apps is reverted at the next sync.

The goal of the config is good 1080p quality at a bounded file size, because the media volume is limited.

## What It Sets Up

| App | Profile | Allowed, best first | Use for |
|-----|---------|---------------------|---------|
| Radarr | `Movies 1080p` | 1080p (Bluray, WEB), then 720p | All movies |
| Sonarr | `TV 1080p` | 1080p (Bluray, WEB, HDTV), then 720p | Standard series |
| Sonarr | `Anime` | 720p, then 1080p | Anime series |

Remux, BR-DISK, 2160p and SD are off in all three. Recyclarr creates these profiles next to the existing ones and never deletes a profile.

Three things decide what gets downloaded:

1. **Size limits** set the budget, in MB per minute of runtime. They apply to the whole app, including profiles Recyclarr does not manage.

   | Quality | Radarr (min / preferred / max) | Sonarr (min / preferred / max) |
   |---------|-------------------------------|--------------------------------|
   | WEB 1080p | 20 / 45 / 70 (8.2 GiB per 2 h) | 15 / 35 / 65 (2.9 GiB per 45 min) |
   | Bluray-1080p | 20 / 50 / 85 (10.0 GiB per 2 h) | 15 / 35 / 60 |
   | 720p | 12 / 28 / 45 | 8 / 20 / 40 |

2. **Blocked custom formats** (score -10000) remove junk: BR-DISK, low-quality groups such as YTS, upscales, AV1 (the NUC cannot hardware-decode it) and Dolby Vision without an HDR fallback.
3. **Scored custom formats** pick the release inside the budget: reputable x265 groups (+2000), TRaSH release group tiers (+1600 to +1800), any other x265 (+100), HDR (-500), TrueHD and DTS-HD MA / DTS:X audio (-1000). A release needs a total of 0 or more, so a release with HDR or one of these audio formats passes only when it comes from a tiered group.

Upgrades stop once a file is at the profile's top quality with a score of 0 or more. A file that is fine is never replaced only to chase a higher score. Recyclarr also sets Propers and Repacks (Settings > Media Management) to Do Not Prefer in both apps. With the app default, a PROPER or REPACK outranks any score and replaces a file that is fine.

## Layout

```
services/recyclarr/
├── docker-compose.yml
├── .env                        # API keys (git-ignored)
├── config/                     # mounted read-only at /config
│   ├── settings.yml            # sync schedule, local custom format folders
│   ├── configs/radarr.yml      # Radarr profile, size limits, scores
│   ├── configs/sonarr.yml      # Sonarr profiles, size limits, scores
│   └── custom-formats/         # custom formats that are not in the TRaSH Guides
└── data/                       # sync state, logs, TRaSH Guides clone (git-ignored)
```

## Setup

Sonarr and Radarr must be running (`make up-arr-stack`).

```bash
cd ~/homelab/services/recyclarr
cp .env.example .env
sed -i "s|^RECYCLARR_API_KEY=.*|RECYCLARR_API_KEY=$(openssl rand -hex 32)|" .env
sed -i "s|^RADARR_API_KEY=.*|RADARR_API_KEY=$(grep -oP '(?<=<ApiKey>)[^<]+' ../arr-stack/data/radarr/config.xml)|" .env
sed -i "s|^SONARR_API_KEY=.*|SONARR_API_KEY=$(grep -oP '(?<=<ApiKey>)[^<]+' ../arr-stack/data/sonarr/config.xml)|" .env
cd ~/homelab && make up-recyclarr
```

The first start downloads the TRaSH Guides, which takes a few minutes. Wait until `docker ps` shows the container as `healthy`, then preview and apply:

```bash
docker exec recyclarr recyclarr sync --preview   # shows the changes, writes nothing
docker exec recyclarr recyclarr sync             # applies them
```

An error in `settings.yml` stops the server at startup, and with `restart: unless-stopped` the container then restarts in a loop. An error in `config/configs/` does not: the container stays `healthy`, and the broken app keeps its last working config or, after a restart, is left out of syncs. `docker logs recyclarr` names the problem in both cases.

## Using the Profiles

Syncing only creates the profiles. Titles use them once you assign them. Assigning existing titles is optional: a title left on its old profile keeps its files, and only the size limits apply to it.

- **New requests**: in Seerr, Settings > Services, edit the Radarr server and set Quality Profile to `Movies 1080p`. Edit the Sonarr server and set Quality Profile to `TV 1080p` and Anime Quality Profile to `Anime`. Click Test first if the profile lists are empty.
- **One existing title**: open the movie or series > Edit (wrench icon) > Quality Profile > Save.
- **Many existing titles**: Radarr > Movies > Edit Movies > tick the movies > Edit > Quality Profile `Movies 1080p` > Apply Changes. Sonarr > Series > Select Series > tick the series > Edit > Quality Profile `TV 1080p` or `Anime` > Apply Changes.

After a title moves to a new profile, Radarr and Sonarr replace its file on their own in three cases. They do so when a suitable release appears in the indexers' new releases, or when you search the title (magnifier icon):

- The file is below the profile's top quality: 720p in `Movies 1080p` and `TV 1080p`, 1080p in `Anime`.
- The file is in a quality the profile has off (Remux, 2160p, SD). These rank below everything allowed, so even a 720p release replaces them.
- The file scores below 0, for example a YTS release.

A file at the top quality that is merely too large stays until you replace it by hand.

## Replacing an Oversized Title

1. Assign the title to the new profile (see above), so the search uses its scores. Then open the movie or the season and run **Interactive Search** (the person icon). While the old file exists, every release shows a red rejection icon; hover it to read the reasons. A release is usable when its only reason is about the existing file (it already meets the cutoff, or the release is not an upgrade). A reason about size or custom format score means the profile rejects that release. If no usable release has a size you accept, stop: nothing smaller is available.
2. Delete the existing files in the app (Radarr: the Files section of the movie page > delete icon; Sonarr: season > Manage Episodes > select all > Delete). Do not skip this. Radarr and Sonarr refuse to import a download that scores lower than the file they hold, and a smaller replacement often does. Such a download stays in Activity > Queue, completed but not imported, until the old file is deleted; it then imports within a few minutes.
3. In qBittorrent, right-click the old torrent > Remove > tick **Also remove the content files**. The library file is a hardlink of the torrent's file, so the space is freed only once both are gone. On a private tracker, check the torrent has met its seeding requirement first.
4. Run Interactive Search again and click the download icon of the release you chose in step 1. The automatic search (magnifier icon) ranks by score before size, so it can fetch the same large release again.

## Changing the Config

Edit the files in `config/configs/` and commit them. The server reloads them within a minute; then run:

```bash
docker exec recyclarr recyclarr sync --preview
docker exec recyclarr recyclarr sync
```

`settings.yml` and the files in `config/custom-formats/` are read only at startup: run `make restart-recyclarr` after changing them.

Trash IDs for more custom formats come from `docker exec recyclarr recyclarr list custom-formats radarr` (or `sonarr`).

## Local Custom Formats

`config/custom-formats/` holds custom formats that do not exist in the TRaSH Guides, in the same JSON format:

| File | Custom format | Purpose |
|------|---------------|---------|
| `radarr/efficient-hevc.json`, `sonarr/efficient-hevc.json` | `Efficient HEVC` | 1080p x265 releases from groups known for efficient encodes that are not over-compressed (QxR, TAoE, HONE and others). The groups and patterns come from the [Dictionarry database](https://github.com/Dictionarry-Hub/database) as of 2026-12-12: its "1080p Efficient" tiers 1 to 4, with the movie and TV lists merged into one, plus HONE. Each group is matched on the release group the app parses. Sonarr parses no group from names ending in `QxR)` or `[TAoE]`, so those releases score only as plain x265 there. Releases named `+ Extras` are common from these groups, which is why the TRaSH `Extras` custom format is not blocked. |
| `radarr/lq.json` | `LQ (homelab)` | A copy of the TRaSH Guides `LQ` custom format (2026-12-11) without the `Tigole` entry. Tigole is a QxR encoder, and a blocked group cannot also be preferred. This copy does not follow later changes to the guide's list. |
