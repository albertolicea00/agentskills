# Cover Art for a Game Library

Use this reference to add `cover.png` to each game folder of a local catalog. Folder layout and the `README.md` fields the script reads are defined in [`catalog-organization.md`](catalog-organization.md).

---

## Workflow

Use the companion script `scripts/downloads/dl-game-covers.sh` in [`agentscripts`](agentscripts.md). It walks `<LIBRARY_ROOT>` for `README.md` files, reads `Title`, `Platform`, `Title ID`, `Region`, `Content Notes`, matches them against the Libretro thumbnails catalog (by serial first, then normalized title + region), and writes `cover.png` beside each README.

Always in this order:

1. **Preview, no writes:**

   ```bash
   make run-dl-game-covers ARGS='"<LIBRARY_ROOT>" --report "<SCRATCH_DIR>/covers.csv"'
   ```

   Report counts per platform: matched, uncertain, no artwork, skipped (DLC/updates).
2. **Trial on a small scope the user picks** (one series or ~10–20 folders), then stop and let the user look at the images:

   ```bash
   make run-dl-game-covers ARGS='"<LIBRARY_ROOT>" --platform PS4 --title-prefix "<Series>" --apply --report "<SCRATCH_DIR>/trial.csv"'
   ```

3. **Fill gaps with a cover map** for folders Libretro lacks (common for PS4 and newer): a CSV with `folder` (relative to the library root) and `cover_url`. List several verified URLs per folder on separate rows; the script keeps the one with the most pixels.

   ```csv
   folder,cover_url
   GAMES PS4/Example Quest [CUSA00000] [EU] [EN-ES] [v1.04] [9.85 GiB],https://<source-1>/front.jpg
   GAMES PS4/Example Quest [CUSA00000] [EU] [EN-ES] [v1.04] [9.85 GiB],https://<source-2>/front.png
   ```

   ```bash
   make run-dl-game-covers ARGS='"<LIBRARY_ROOT>" --cover-map "<SCRATCH_DIR>/map.csv" --apply --upgrade --report "<SCRATCH_DIR>/upgrade.csv"'
   ```

   Keep the map outside the script and outside `agentscripts`; it is per-library data.
4. **Full run** only after the user approves the trial, platform by platform, with a report each time.
5. **Second source for the gaps** (mainly PS4, also PS3/Xbox): add VideoGameShelf catalogs with `--vgs-source` (repeatable). `--vgs-only` skips Libretro, for a second pass over folders Libretro left as `missing-cover`:

   ```bash
   make run-dl-game-covers ARGS='"<LIBRARY_ROOT>" --vgs-source <VGS_SOURCE_URL_1> --vgs-source <VGS_SOURCE_URL_2> --vgs-only --apply --jobs 8 --report "<SCRATCH_DIR>/vgs.csv"'
   ```

### High-resolution covers and banners (`dl-game-art.py`)

`dl-game-covers.sh` fills gaps from catalogs (Libretro, VGS, cover maps). When the user wants **sharp, large art for a whole platform**, including `banner.png`, use `scripts/downloads/dl-game-art.py` from [`agentscripts`](agentscripts.md):

```bash
make run-dl-game-art ARGS='"<LIBRARY_ROOT>/GAMES <PLATFORM>" --report "<SCRATCH_DIR>/art_missing.csv"'
# options: --only cover|banner|both  --min-cover-width 600  --min-banner-width 1280
#          --max-cover-width 660  --max-banner-width 1920  --force  --dry-run  --limit N
```

| Image | Switch | Other platforms (PS4, PS5…) |
|---|---|---|
| `cover.png` (portrait) | SteamGridDB grid 600×900 / 660×930 | same |
| `banner.png` (landscape) | official eShop art 1920×1080 from `titledb` `bannerUrl`, matched by Title ID (no key needed) | SteamGridDB hero, downscaled to 1920 px wide |

- **API key:** SteamGridDB needs a free key. The user stores it themselves so the agent never sees it: `! mkdir -p ~/.config/steamgriddb && read -s -p "SGDB key: " k && echo "$k" > ~/.config/steamgriddb/key && chmod 600 ~/.config/steamgriddb/key` (or `SGDB_API_KEY` in the environment). Without a key only Switch banners run; start those while waiting for it.
- **Size thresholds decide what gets replaced:** existing images narrower than `--min-cover-width` / `--min-banner-width` are redownloaded, larger ones are skipped, so reruns resume where the last one stopped. Small GameTDB-style covers (352×570) are what users call "tiny"; 600 px wide is the floor.
- **Parallelism:** `--workers N` processes N games at once. `--workers 8` ran several thousand games without a single HTTP 429 from SteamGridDB; drop to 4 only if 429s appear. Do not go above 8: when SteamGridDB is slow, more workers only add network errors.
- **Throughput (measured, `--workers 4`–`8`):** Switch/PS4 2.5–3.5 games/min, Xbox 360 3–7 games/min, original Xbox 2–3 games/min. Older platforms are slower because most lookups miss and each miss costs extra searches. Rates swing ±50 % with SteamGridDB latency (check with `curl -o /dev/null -w '%{time_total}' https://www.steamgriddb.com/`; > 2 s means a slow hour). Give the ETA as a range from these numbers, recompute it from the log at each check, and count processed lines (`grep -cE '^\[[0-9]+/' <log>`) instead of reading the last index — with workers, lines finish out of order.
- **Expect missing art by platform:** Switch/PS4 ~3 % of images, Xbox 360 ~15 %, original Xbox much more. Report it as a number, not a failure.
- **Caveat — SteamGridDB grids are community art.** Most are box-style, but some are fan-made or show another edition, and PS4/PS5 lookups match by title, not Title ID. After a run, spot-check a sample per platform and check titles with numbers, subtitles, or remasters; fix wrong ones with `--force` on that folder or a cover map.
- Games with no art end up in the report CSV; fill them with the gap pass below, then [`dl-game-covers.sh`](#workflow) cover maps.

#### Order of passes per platform

1. **Full run** in the background with a log: `--workers 8 --report "<LOGS_DIR>/art_missing_<platform>.csv" > "<LOGS_DIR>/art_run_<platform>.log" 2>&1`. Keep logs and reports in a persistent per-library logs folder, not in a session scratch directory that disappears.
2. **Retry pass:** rerun the same command once it ends. It skips every image already ≥ the minimum width, so it only retries `not found` and `error` rows; network errors (`error` in the log) mostly come in bursts and succeed on the retry. The report CSV is rewritten at the end of each run, so read it only after the run prints `Done.`.
3. **Gap pass** for what is still missing. The report's titles usually miss because of naming, not because no art exists:
   - **Search another name.** Strip disc/edition noise (`[DVD2]`, `Ultimate`, `GOTY`, `HD`), restore punctuation (`S.T.A.L.K.E.R.`, `SPY×ANYA`, `NieR:Automata`), use the full series name (`CTR: Crash Team Racing - Nitro-Fueled`), and pick the right SteamGridDB game ID by hand when autocomplete returns several.
   - **Relax the shape, not the quality.** Accept any portrait grid ≥ 600 px wide (not only 600×900/660×930) and any static hero ≥ 1280 px wide.
   - **Borrow the Switch eShop banner by name** for games that also shipped on Switch (`titledb` `bannerUrl`, matched on the normalized name). It is official 1920×1080 art; it is slightly taller than SteamGridDB heroes (1920×620), which is fine.
   - In the real run this recovered 40 of 78 missing PS4/Switch images.
   - These options belong in `dl-game-art.py` as generic flags (alias map CSV `title,sgdb_id_or_search_term`, relaxed sizes, eShop-by-name fallback). If the checkout lacks them, add them via the [PR workflow](agentscripts.md#missing-tooling--pr-workflow) instead of an inline helper.
4. **What stays missing** is usually one of: PlayStation PlayLink party games, karaoke series with numbered regional editions (e.g. `Let's Sing 8`–`13`), tiny indie or budget titles, and compilation/demo discs. Leave them in the CSV for the user.
5. **Flag non-games the art pass exposes.** A title like `The Art of <Game>` (digital artbook) or a disc compilation getting no art is often content the library rules exclude; report it for curation and never move it during the art pass.
6. **Guessed matches** (an ambiguous title such as `<Publisher> Collection` matched to one specific collection) must be listed for the user to confirm.

#### Pausing, resuming, and moving the job to another machine

- **Pause briefly:** `kill -STOP <pid>` / `kill -CONT <pid>`. Long pauses drop open connections; those games end up as `error` and the retry pass fixes them.
- **Stop and resume:** killing the run loses nothing but the in-flight games and the report CSV (written only at the end). Rerunning the same command resumes because finished images are skipped.
- **Hand off to an always-on machine** (mini PC, home server) for long platforms:
  1. Stop the local run first (`kill <pid>`) and confirm with `pgrep -f dl-game-art.py`. Two machines writing the same library at once race on the same files.
  2. On the new machine: clone or pull `agentscripts`, install Pillow, and have the user store their own SteamGridDB key there (same `read -s` command as above, or `SGDB_API_KEY`). Never copy the key between machines yourself.
  3. The library must be the same files (shared disk, network share, or synced folder). Check with `ls` that the platform folder name, including its `[size]` suffix, matches.
  4. Run inside `tmux`/`screen` or `nohup` so it survives the SSH session, with the same `--report` and a log path on that machine.
  5. Write a handoff note in the library (`<LIBRARY_ROOT>/ART-HANDOFF.md`): platforms done, platform in progress and its last processed count, pending passes (retry, gap pass), the missing-art CSV locations, and open questions for the user. The next agent reads it before starting.

### Running the batch

The script does the work; the agent launches it and monitors. Do not re-analyze individual images, rewrite matching logic, or research new sources while a batch runs.

- **Check the network first.** A full run with GitHub unreachable marks every folder `catalog-error` (`nodename nor servname provided`, `HTTP Error 500`, `timed out`). Run `curl -sI https://api.github.com | head -1` before starting.
- **Launch once, in the background**, with a log file. Progress lines read `Processed <N>/<TOTAL> cover requests`.
- **Monitor every 10–15 minutes:** last progress line, and `find "<LIBRARY_ROOT>" -name cover.png | wc -l`. Report both numbers and stop there.
- **Retry only the failures.** If the connection drops mid-batch, build a map from the report's `download-error*` rows and rerun with fewer jobs:

  ```bash
  python3 - "<SCRATCH_DIR>/full.csv" "<SCRATCH_DIR>/retry-map.csv" <<'PY'
  import csv, sys
  with open(sys.argv[1]) as f, open(sys.argv[2], "w", newline="") as out:
      w = csv.writer(out); w.writerow(("folder", "cover_url"))
      for row in csv.DictReader(f):
          if row["status"].startswith("download-error"):
              w.writerow((row["folder"], row["cover_url"]))
  PY
  make run-dl-game-covers ARGS='"<LIBRARY_ROOT>" --cover-map "<SCRATCH_DIR>/retry-map.csv" --apply --jobs 6 --report "<SCRATCH_DIR>/retry.csv"'
  ```

- **A non-zero exit code is normal** when some folders have no cover; read the status counts instead of treating the run as failed.

### Report statuses

| Status | Meaning | Action |
|---|---|---|
| `downloaded` | New `cover.png` written | none |
| `existing` | Folder already had a cover | `--upgrade` only with a better candidate |
| `missing-cover` | No catalog entry for the title/serial | second source, then cover map |
| `region-mismatch` | Only other-region art found | leave it; ask the user before using another region's cover |
| `skipped-content` | DLC, update, theme, or other non-game content | none — those folders get no cover |
| `catalog-error` | Catalog could not be fetched | fix network, rerun |
| `download-error*` | Image fetch failed | retry map above |

At library scale expect large `skipped-content` and `missing-cover` counts (one real run: 13,793 folders → 4,199 skipped content, 5,791 missing after Libretro alone). Report them as numbers, not as failure.

### Quality rules

- **Best quality always.** Prefer, in order: front box art that matches the folder's region and edition (e.g. PEGI-rated cover for `EU`) → highest resolution among those → square store art only if no front cover exists.
- **Pixels are not sharpness.** An upscaled image can be larger and still blurry. When the user reports a cover looks pixelated, open the candidates at the same display size, compare title text and artwork edges, and if a smaller image is clearly sharper use `--apply --replace --cover-map` with that single URL.
- **`cover.png` is the box front, always portrait.** Never put a landscape eShop/store banner or a square icon in `cover.png` just because it has more pixels: a folder of mixed shapes looks broken, and the user notices. Ranking within portrait candidates: matching region/edition → resolution.
- **`banner.png` is the landscape promotional art** (eShop/PS Store hero, key art), optional, saved only when the user wants it. Never upscale a small cover to match; report it as low resolution instead.
- **One `cover.png` per folder.** Non-PNG sources are converted (macOS `sips`). Existing covers are never overwritten except with `--upgrade` (larger verified candidate) or `--replace` (user-verified pick).
- **Shared art is reused.** Several folders for the same game/region (versions, sizes) share one download.
- **Never invent a match.** Uncertain matches stay in the CSV for review; ask the user rather than guessing between editions.
- **Record the source** of every cover in the report (Libretro path or map URL) so a bad one can be traced and replaced.
- Report results in numbers: `PS4: 13 / 13 covers | 6 vertical 957×1200+ | 7 square 1024×1024 | upgraded: 5 | still low quality: 1 (no better source found)`.

### Sources

| Platform | First choice | Fallback |
|---|---|---|
| PS2, PS3, Xbox, Xbox 360 | Libretro thumbnails (`Named_Boxarts`) | GameTDB (PS3), cover map |
| PS4 | Libretro (sparse) | cover map: verified front covers from retailer, publisher, or database pages |
| Switch | GameTDB box front (`art.gametdb.com/switch/cover/<REGION>/<GAMETDB_ID>.jpg`; map title ID → GameTDB ID with `switchtdb.txt`) | retailer box scans via cover map |
| Switch banner | `titledb` `bannerUrl` (`img-eshop.cdn.nintendo.net`), Nintendo store art on `assets.nintendo.com` | publisher key art |
| PS4 banner / store art | SteamGridDB heroes (`dl-game-art.py`), PlayStation Store images (`image.api.playstation.com`) | publisher key art |
| Any (sharp portrait covers) | SteamGridDB grids 600×900+ (`dl-game-art.py`, API key) | cover map |
| Retro | Libretro thumbnails | ScreenScraper (credentials) |
| Any (gaps) | VideoGameShelf catalogs (`vgs-covers-*` repos, `vgs-source.json`) | cover map |

**VideoGameShelf catalogs** are LaunchBox Games Database box art republished as per-platform JSON shards. Each `vgs-source.json` lists shards with a `sha256`; the script refuses a shard whose checksum does not match. It uses `std` editions only, `front` assets without flags, and the largest rendition, and keeps the release `region` for matching. The licence field says redistribution is `unknown`: use these covers in the user's own library only, never commit or publish them.

The upstream LaunchBox `Metadata.zip` (~110 MB, `https://gamesdb.launchbox-app.com/Metadata.zip`) holds the full database; reach for it only if a needed platform has no VGS shard, and through a generic script option, not an inline parser.

Libretro is read through the GitHub tree API (`/repos/libretro-thumbnails/<System>/git/trees/master?recursive=1`); a `truncated` tree means an incomplete catalog — stop and report instead of matching against partial data. Unauthenticated GitHub API calls are rate-limited (60/h); pass a token through the environment if the user has one, never in the command line.

---

## Edge cases

- **Demo, alpha, trial, or digital extra without its own box:** use the retail edition's front cover, or official trailer/key art if no retail game exists, and write the cover's source and why in the README `Content Notes`.
- **Bundle entry (one game sold inside a collection):** the collection's cover is acceptable only when the single release has none; note it in the README.
- **`assets.nintendo.com` URLs carry resize transforms** (`c_limit,w_1200`, `c_fill,w_1600`); request the largest width the CDN serves instead of upscaling locally.

- **Script missing or uncommitted in `agentscripts`:** follow the PR workflow in [`agentscripts.md`](agentscripts.md#missing-tooling--pr-workflow); do not rewrite it inline.
- **Script needs a case-specific tweak** (one series, one collection): pass it as arguments or map data. If an argument is missing, add a generic one via PR.
- **DNS / GitHub unreachable:** report it, leave folders untouched, retry later. Never write placeholder or blank images.
- **Folder renamed after the cover map was written:** the map is keyed by relative folder path; regenerate those rows.
- **Platform field missing in a README:** infer from the `GAMES <PLATFORM>` parent folder and report it as inferred.
