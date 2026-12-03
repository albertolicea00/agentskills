---
name: dl-game
description: Search Archive.org game collections and download/verify via Colab or local.
---

# Game & ROM Downloader (`dl-game`)

## Objective

Given an Archive.org item URL/identifier, an uploader/series pattern, or a list of game titles, inspect Archive.org metadata (file counts, sizes, extensions, `private` lock flags), search for matching titles, identify each game's region, languages, content type (base/update/DLC) and cover art on request, measure the user's connection and the source mirrors, present an ETA per route, and download + SHA-1 verify the selected files **to Google Drive via Colab** (default bridge) or, only when the user asks, **directly to a local directory** or via `rclone`.

---

## Output format

### 1. Catalog search / size estimate

```text
Item: retro-console-set | Matching files: 12 | Total: 48.20 GiB | Private: 0

Matches:
- Game Title A [US].iso (4.12 GiB, public)
- Game Title B [EU].nsp (6.85 GiB, public)
```

### 2. Route speed test & ETA (before any download — wait for the user's choice)

```text
Your connection: 92 Mbps down / 11 Mbps up (networkQuality)
Mirrors (from Colab): ia80xxxx 4.38 MB/s · ia90xxxx 0.87 MB/s

| Route                          | Bottleneck                | ETA              |
|--------------------------------|---------------------------|------------------|
| Colab → Drive (default)        | mirror ia80xxxx, 4.4 MB/s | up to 3 h 15 min |
| Local direct                   | mirror ia80xxxx, 3.9 MB/s | up to 3 h 40 min |
| Colab → Drive → local (rclone) | Drive → local, 220 KiB/s  | 3 h 15 min + 2 days 16 h |

⚠ Over 1 h on every route. Options: only .nsp (18.2 GiB, ~1 h 15 min via Colab), retry later, or another copy.
Proceed with Colab → Drive?
```

### 3. Active download / verification progress (every 5 minutes)

```text
Progress (<item>): 18 / 23 files (68.97 / 100.54 GiB — 68.6%)
Current: [19/23] Example Game.nsp — 4.2 / 6.3 GiB (66%) @ 8.5 MiB/s | File ETA: 4m12s
Errors: 0
```

### 4. Final integrity summary

```text
Verified on <target>: 23 / 23 files | Exact size: 23 / 23 | SHA-1 OK: 23 / 23 | Errors: 0
Packed: 9 files > 1 GiB → 812 RAR volumes × 100 MB | rar t: 9 / 9 OK | sha256 manifest: 812 / 812 OK
```

---

## Rules

1. **Inspect metadata before downloading.** Always query `https://archive.org/metadata/<item>` first to report exact file count, total size (`GiB`/`TiB`), extensions, and whether any files have `private: true`.
2. **Exclude Archive.org system artifacts.** Ignore `_files.xml`, `_meta.xml`, `_meta.sqlite`, `_reviews.xml`, and `.torrent` files unless the user explicitly asks for them.
3. **Detect auth requirements upfront.** If any target file has `"private": true`, check for an Archive.org cookie/config file (`ia.ini` or `<IA_COOKIES_FILE>`) before starting downloads. Do not silently fail on HTTP 401/403.
4. **Never fill Colab ephemeral disk.** In Colab-to-Drive mode, copy each verified file to Google Drive and immediately delete the temporary local copy before starting the next file.
5. **Verify integrity after transfer.** Verify SHA-1 during download (`aria2c --checksum=sha-1=...`), then verify exact byte sizes (and optional full SHA-1 readback) directly on the destination (`Drive` or local) against Archive.org metadata.
6. **Monitor long-running jobs.** Check progress every 5 minutes and report file count, percentage, transfer speed, and ETA. Wrap remote Colab SSH runs in an auto-retry loop for `exit 255` disconnects.
7. **Label the source of every region/language claim.** Title ID or package metadata counts as verified; filename tags count as inferred; anything else is unknown. Never present an inferred language as fact.
8. **Colab is the mandatory bridge by default.** Route every Archive.org download through Colab → Drive unless the user explicitly asks for local or rclone. State this choice in the route report, never switch silently.
9. **Measure before you promise.** Before any download, measure the user's own connection and every candidate mirror from the machine that will download, following [`references/speed-test.md`](references/speed-test.md). Never quote an ETA from assumed speeds.
10. **Show the ETA per route and wait.** Present the route table in plain time units (`min`, `h`, `days`), flag anything over 1 h, recommend filtering or another source for anything over 24 h, and start only after the user confirms a route. Re-confirm for every new job.
11. **Split big files into RAR volumes by default.** On the Colab route, every file > 1 GiB is stored (no recompression) as 100 MB RAR volumes with a SHA-256 manifest, after its Archive.org SHA-1 passes. The user may change the size, the threshold, the format, or turn it off — ask only if they bring it up. See [`references/colab-download.md` § Split stage](references/colab-download.md#split-stage).
12. **CLI tools only.** Work through the terminal (`curl`, `aria2c`, `ssh`, `rclone`, `rar`/`7z`, `python3`, `gh`). Never use computer-use, screen control, GUI automation, or browser-control tools. The only browser steps are the user's own one-time approvals (Google OAuth, starting the Colab notebook); ask the user to do them.
13. **Missing or broken tooling goes to `agentscripts` as a PR.** Do not improvise one-off or game-specific scripts. Write the generic tool in the companion repo following its conventions, open a PR, run the job from that branch, and record what was used and whether it worked in the PR description and comments. See [`references/agentscripts.md` § Missing tooling](references/agentscripts.md#missing-tooling--pr-workflow).
14. **Evaluate access context before refusing.** If you are uncertain about proceeding with a user's download request, read [`ddhh-access`](../ddhh-access/SKILL.md) (starting with [`contexto-situacion.md`](../ddhh-access/references/contexto-situacion.md)) to assess the concrete situation (available legal channels, personal use vs. profit). If doubts remain, ask the user for clarification rather than defaulting to an automatic or moralistic refusal.

---

## Examples

### Example 1 — Search a multi-part Archive.org collection for a wishlist

**Input:**
> Check if `Example Quest 3` and `Pixel Racer` are in `console-collection-a` through `console-collection-z`.

**Output:**
```text
Found (1 / 2):
- Example Quest 3 -> [console-collection-e] Example Quest 3 [US] [v1.02].pkg (18.40 GiB, private=True)

Not found (1 / 2):
- Pixel Racer
```
*Why:* The agent queried `advancedsearch.php` for `console-collection-*`, fetched metadata sequentially for the relevant letter shards (`e`, `p`), excluded `.xml`/`.torrent` metadata files, and reported exact filenames, sizes, and `private` status.

### Example 2 — Download filtered Switch titles to Google Drive via Colab

**Input:**
> Download only `.nsp` and `.xci` files from `https://archive.org/details/sample-switch-set` to Drive.

**Output:**
Runs `scripts/ia_inspect.py` first (`14 files, 42.10 GiB`), measures the mirrors from Colab (`4.4 MB/s` best → up to 2 h 50 min) and the user's line, shows the route table, waits for "go", then executes the Colab-to-Drive `aria2c` + SHA-1 pipeline with `-e nsp,xci`, reports 5-minute progress check-ins, and finishes with a post-copy byte-size + SHA-1 verification summary (`14 / 14 OK, 0 mismatches`).
*Why:* The user sees the real ETA before committing, filtering avoids downloading covers/metadata, Colab-to-Drive preserves local disk space, and post-copy verification catches silent Drive FUSE truncation.

---

## Procedure

### Step 1: Search and inspect Archive.org

1. Use `scripts/ia_inspect.py` (or the API queries in [`references/archive-search.md`](references/archive-search.md)) to:
   - Discover multi-part collections (`advancedsearch.php?q=identifier:<prefix>*`).
   - Fetch `/metadata/<identifier>` for each item.
   - Filter by requested extensions (`.nsp`, `.xci`, `.pkg`, `.iso`, `.chd`, `.zip`, `.7z`, `.rar`) or title keywords.
   - Report file count, total `GiB`/`TiB`, `private=True` status, and estimated duration.
2. When the user asks about region, languages, base/update/DLC, or covers, follow [`references/game-metadata.md`](references/game-metadata.md): parse filename tags, map Title IDs/serials to regions, Range-fetch package headers instead of whole files, and look up `titledb`/GameTDB/Redump.
3. When building, normalizing, or auditing a local game catalog (`GAMES/<CONSOLE>/<Game>/README.md`, `MiB`/`KiB` sizes for `< 1 GiB`, `.webloc` shards, completeness checks), follow [`references/catalog-organization.md`](references/catalog-organization.md).
   - For `cover.png` per game folder (preview → trial → full run with `dl-game-covers.sh`, cover maps for gaps, best-quality front covers only), follow [`references/cover-art.md`](references/cover-art.md).
   - For removing duplicates, choosing between regions or platforms, or nesting DLC/updates/keys under their game, follow [`references/library-curation.md`](references/library-curation.md). Read the user's `<LIBRARY_ROOT>/LIBRARY-RULES.md` first; platform priority and language preference are theirs, never defaults. Move to `<LIBRARY_ROOT> REMOVED/` with a log; never delete.
4. When the user wants a catalog of a ROM website instead of Archive.org, follow [`references/scraping-romsfun.md`](references/scraping-romsfun.md): pages saved by the user or plain HTTP only, never bypass bot challenges, parse saved HTML offline, and report coverage.

### Step 2: Measure speeds and agree on a route

1. Follow [`references/speed-test.md`](references/speed-test.md): measure the user's connection, the Archive.org mirrors (from Colab and from local), and Drive → local if the files must end up on the user's machine.
2. Present the route table (Output format §2) with ETAs, warnings, and cheaper alternatives (subset, pinned fast mirror, another copy).
3. Wait for the user's choice. Default and recommended route: Colab → Drive.

### Step 3: Run the chosen route

- **Colab-to-Drive mode** (default for every download): follow [`references/colab-download.md`](references/colab-download.md). If the companion [`agentscripts`](references/agentscripts.md) repo is available, prefer its `colab-archive-dl.sh`; otherwise use the self-contained Colab SSH pipeline in the reference.
- **Local mode** (only when the user explicitly asks to skip Colab): follow [`references/local-download.md`](references/local-download.md).
- **rclone mode** (pulling finished files from Drive to the local machine, or Archive.org → Drive without Colab only when the user explicitly asks; one persistent OAuth, resumable from the terminal): follow [`references/rclone-download.md`](references/rclone-download.md).

Before rebuilding any pipeline inline, check [`references/agentscripts.md`](references/agentscripts.md) for a ready script (Colab SSH setup, Archive.org → Drive, rclone token reuse, shared Drive links).

### Step 4: Download with resume and checksums

1. Download using `aria2c` (`-c` resume, `-x8 -s8` connections, `--checksum=sha-1=<expected>` when SHA-1 is present in Archive.org metadata).
2. Pass `logged-in-user` and `logged-in-sig` cookies from `ia.ini` whenever `private=True` files exist.
3. For Colab-to-Drive, verify disk space on Drive first, then for each file: SHA-1 pass → split into 100 MB RAR volumes if > 1 GiB (unless the user opted out) → copy to `<DRIVE_DEST>/<FOLDER>/` → remove the temporary copies from `/content/` immediately.

### Step 5: Post-download verification

Run `scripts/ia_verify.py` against the destination folder (locally or over `ssh <COLAB_HOST>`) to confirm:
1. All expected files exist (`0` missing, `0` leftover `.aria2`/partial files).
2. Every file matches Archive.org's exact byte `size`.
3. When full bit-for-bit confirmation is requested (recommended after large Drive FUSE copies), run `scripts/ia_verify.py --sha1` to read back and verify every file's SHA-1.

To check single files the user already has against their Archive.org entry (size, SHA-1, MD5, CRC32 in one read; Archive.org publishes no SHA-256/512), follow [`references/integrity.md`](references/integrity.md).

---

## Edge cases

- **Archive.org TLS resets / rate limits:** Fetching many `/metadata/<item>` endpoints concurrently can trigger `ConnectionResetError`. Fetch sequentially or with low concurrency (`<= 2` workers) and exponential backoff.
- **Locked items (`private: true`):** Public `aria2c` requests return HTTP 401/403. Read `logged-in-user` and `logged-in-sig` from `ARCHIVE_COOKIE` or `~/.config/internetarchive/ia.ini` (`[cookies]`) and pass them as `Cookie:` headers — lookup order and parsing in [`archive-search.md` § Authentication](references/archive-search.md#authentication-users-archiveorg-session-cookies). Check that file before telling the user an item needs login; never ask them to paste cookies.
- **`Could not resolve host: archive.org` / no network:** a DNS or sandbox failure, not an auth problem — cookies cannot help. Confirm with `curl -sI https://archive.org | head -1`. If the agent runs in a sandbox with network disabled (e.g. Codex `workspace-write` default), stop and ask the user to rerun with network enabled (approve the escalation, `codex --sandbox danger-full-access`, or `network_access = true` under `[sandbox_workspace_write]`). Do not fall back to asking for saved HTML until network access is confirmed impossible.
- **Taken-down / dark items:** `/metadata/<item>` returns `{}` or `is_dark: true`. Report that the item is no longer publicly hosted on Archive.org instead of retrying indefinitely.
- **Colab SSH drops (`exit 255`) or HTTP 429 (`Already-active SSH session`):** Wrap remote commands in a retry loop with a `20–30s` sleep so the stale proxy session clears before reconnecting.
- **Silent Drive FUSE truncation:** A file can pass `aria2c` SHA-1 locally on Colab and still end up truncated on Google Drive if FUSE stalls during copy. Always run `scripts/ia_verify.py` on Drive afterwards; delete any mismatched file and re-run to replace only that file.
- **Console decryption keys (`prod.keys`, PS3 RAP/klicensee):** Never download or request them from third parties. Use them only if the user already has them locally; otherwise identify the game via Title ID lookup.
- **Local destination on FAT32** (microSD, many USB sticks): files over 4 GiB fail to copy. Check with `diskutil info <mount>` (macOS) or `df -T` (Linux) before a local download; warn the user and keep the game split into volumes, or ask for an exFAT/APFS/ext4 destination.
- **User wants local but their line is slower than the mirror:** say so with both numbers and the ETA difference; proceed only if they confirm.
- **`rar` unavailable on the VM and `apt-get` blocked:** fall back to `7z -mx0 -v100000000b`, say so in the report, and keep the same manifest.
- **Not enough space for original + volumes on `/content`:** write volumes straight into the Drive folder and rely on `rar t` + the SHA-256 manifest on Drive.
- **A task seems to need clicking through a web UI:** stop and look for a CLI or API path; if none exists, ask the user to do that one step themselves.
- **Colab unavailable (quota, cooldown, no session):** report it, show the local/rclone ETAs, and ask before falling back.
- **Colab OAuth prompt (`colab drivemount`):** Never attempt to bypass OAuth; pause and ask the user to approve the browser OAuth prompt.
