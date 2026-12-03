# Automated Media Stack (*arr / Servarr)

Alternative automated pipeline for tracking, downloading, renaming, subtitling, and organizing TV series, movies, and music into a Plex/Jellyfin/Kodi-ready library.

## Guides and Documentation

- **Servarr Wiki** (`https://wiki.servarr.com` / `servarr.com`) — official project encyclopedia covering OS-specific installation instructions, FAQs, and direct links.
- **TRaSH Guides** (`https://trash-guides.info`) — community-standard guide for optimal folder layouts (hardlinks / atomic moves) and quality profiles.

## Core Ecosystem & Official Sites

| App | Official Site | Role |
| --- | --- | --- |
| **Sonarr** | `https://sonarr.tv` | TV series — monitors episodes and downloads new releases automatically |
| **Radarr** | `https://radarr.video` | Movies — monitors upcoming and released films |
| **Prowlarr** | `https://prowlarr.com` | Indexer manager — connects Sonarr/Radarr/Lidarr to torrent and Usenet indexers |
| **Lidarr** | `https://lidarr.audio` | Music — manages and downloads artist discographies |
| **Bazarr** | `https://bazarr.media` | Subtitles — pairs with Sonarr and Radarr to fetch subtitles in preferred languages |
| **Overseerr / Jellyseerr** | — | Request UI — Netflix-style web frontend where users search and request titles to trigger the pipeline |

## Why Docker Containers

Running 4–6 separate background services directly on a host OS creates dependency clutter and update friction. With Docker:

- Each app runs in its own lightweight, isolated container.
- Updates take a single command (`docker compose pull && docker compose up -d`).
- Shared media/download volumes let apps move and hardlink files cleanly without duplicating disk space.

## How the Pipeline Works Together

The stack operates as an automated assembly line:

1. **Request:** Add a movie or show in Radarr/Sonarr (or via Overseerr/Jellyseerr), even before its release date.
2. **Search:** Prowlarr queries your configured torrent/Usenet indexers and selects the best release matching your quality rules (1080p, 4K, language, file size).
3. **Download:** The app sends the release automatically to your download client (e.g., qBittorrent or Transmission).
4. **Organize:** Once complete, the file is cleanly renamed, artwork/metadata is fetched, Bazarr downloads matching subtitles, and the result is moved into the exact library folder watched by Plex, Jellyfin, or Kodi.
