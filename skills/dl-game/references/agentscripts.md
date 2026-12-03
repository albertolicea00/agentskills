# Companion Scripts (`agentscripts`)

The [`albertolicea00/agentscripts`](https://github.com/albertolicea00/agentscripts) repo holds tested, reusable scripts for the same pipelines this skill describes. When they are available, run them instead of rebuilding the pipeline inline from the other references.

## Locating the repo

1. If the current workspace is a checkout of `agentscripts` (`git remote -v` shows `agentscripts`), use it directly.
2. Otherwise ask the user once whether a local checkout exists and where; do not search the whole disk.
3. If none exists and the user agrees, clone it into a scratch or tools directory: `git clone https://github.com/albertolicea00/agentscripts.git`.
4. If the user declines, fall back to the inline procedures in the other references and say so once.

Read each script's `--help` (or header comment) before the first run; flags change between versions. Never edit the scripts to fit one game or one collection — they are generic by design. Pass filters and destinations as arguments.

---

## Script map

| Task | Script | Use with |
|---|---|---|
| Archive.org → Drive via Colab SSH, with extension/regex filters, size cap, cookies for `private` files, SHA-1 check on Drive, and temp-file cleanup | [`scripts/downloads/colab-archive-dl.sh`](https://github.com/albertolicea00/agentscripts/blob/main/scripts/downloads/colab-archive-dl.sh) | [`colab-download.md`](colab-download.md) |
| Dry-run size/file listing before committing to a download | `colab-archive-dl.sh --list` | Step 1 of `SKILL.md` |
| Open an SSH session to a Colab VM (notebook + Cloudflare Tunnel, `make setup-colab`, `make connect-colab`, `run.sh` for non-interactive commands) | [`scripts/.colab-connect/`](https://github.com/albertolicea00/agentscripts/tree/main/scripts/.colab-connect) + [`notebooks/utils/colab-connect.ipynb`](https://github.com/albertolicea00/agentscripts/blob/main/notebooks/utils/colab-connect.ipynb) | [`colab-download.md`](colab-download.md) prerequisites |
| Colab-only notebook alternative (torrent with HTTPS fallback, ISO filter) when SSH is not set up | [`notebooks/downloads/archive-torrents.ipynb`](https://github.com/albertolicea00/agentscripts/blob/main/notebooks/downloads/archive-torrents.ipynb) | [`colab-download.md`](colab-download.md) |
| Reuse the local rclone Drive token on a Colab VM so new runtimes skip browser OAuth (opt-in, `--enable` / `--disable` / `--status`) | [`scripts/utils/colab-rclone.sh`](https://github.com/albertolicea00/agentscripts/blob/main/scripts/utils/colab-rclone.sh) | [`rclone-download.md`](rclone-download.md), [`colab-download.md`](colab-download.md) |
| Pull files or split parts from a **shared Drive link** (not the user's own remote) with range resume and optional auto-join | [`scripts/downloads/dl-gdrive-resilient.py`](https://github.com/albertolicea00/agentscripts/blob/main/scripts/downloads/dl-gdrive-resilient.py) | [`rclone-download.md`](rclone-download.md) fallback |
| High-res `cover.png` + `banner.png` per platform folder (SteamGridDB grids/heroes with the user's API key, Switch eShop banners from titledb, size thresholds, resumable, missing-art CSV) | [`scripts/downloads/dl-game-art.py`](https://github.com/albertolicea00/agentscripts/blob/main/scripts/downloads/dl-game-art.py) | [`cover-art.md`](cover-art.md) |
| Batch cover art for catalog folders (`README.md` → `cover.png`, Libretro match, VideoGameShelf catalogs via `--vgs-source`, `--cover-map`, `--upgrade`, `--replace`, `--jobs`, CSV report) | [`scripts/downloads/dl-game-covers.sh`](https://github.com/albertolicea00/agentscripts/blob/main/scripts/downloads/dl-game-covers.sh) | [`cover-art.md`](cover-art.md) |
| Colab VM lifetime, idle timeouts, single-SSH-tunnel limit, `exit 255` retry pattern, Archive.org throttling numbers | [`docs/colab-limits.md`](https://github.com/albertolicea00/agentscripts/blob/main/docs/colab-limits.md) | [`colab-download.md`](colab-download.md), edge cases in `SKILL.md` |

---

## Usage notes

### `colab-archive-dl.sh`

```bash
# Size check first, no Colab connection needed
./scripts/downloads/colab-archive-dl.sh --list -e nsp,xci <item>

# Real run, one collection at a time, retried on SSH drops
for attempt in 1 2 3 4 5; do
  ./scripts/downloads/colab-archive-dl.sh -e nsp,xci <item> && break
  sleep 10
done
```

- Re-running skips files already verified on Drive, so a retry after a VM reset is safe.
- Never chain several items with `|| continue`; finish one item before starting the next (see `docs/colab-limits.md`).
- Cookies for `private=True` files come from `--cookie`, `ARCHIVE_COOKIE`, or the user's `ia.ini`. Never print them.

### `colab-rclone.sh`

Copies the user's local `rclone.conf` (which contains the Drive OAuth token) onto a Colab VM. It is disabled by default and asks for confirmation. Run `--enable` only after the user explicitly agrees, and run `--disable` when the job ends so the token does not stay on the VM.

### `dl-gdrive-resilient.py`

Reads Google cookies from the user's browser and, on macOS, reloads the Drive tab through AppleScript to refresh them. Tell the user that before the first run and get their OK. Prefer `rclone` for folders in the user's own Drive; use this script for public or shared links that `rclone` cannot reach, or when Drive returns `downloadQuotaExceeded` on a shared file.

---

## Missing tooling → PR workflow

When the job needs something no script covers, or a script fails, fix it **in `agentscripts`** instead of improvising inline code:

1. **Read the repo's own rules first:** `AGENTS.md`, `CONTRIBUTING.md`, and the area's `AGENTS.md`/`README.md`. At the time of writing they require: English everywhere; `scripts/<category>/<name>.sh`, executable; line 2 `# <short description>`; `set -euo pipefail` on line 3; no hardcoded paths (env vars or args); dependency checks at the top; a row in `scripts/README.md`; an entry in `scripts/CHANGELOG.md` (or `notebooks/CHANGELOG.md`) before every commit; an accurate `Co-authored-by` trailer for the assistant actually doing the work. Those files win over this summary.
2. **Make it generic.** Parameters, not constants: no game titles, item identifiers, personal paths, or Drive folder names in the code. If it only works for one game, it is not ready.
3. **Fork or branch, then PR.** Decide where to push by who is logged in:

   ```bash
   me=$(gh api user --jq .login)
   owner=$(gh repo view albertolicea00/agentscripts --json owner --jq .owner.login)
   ```

   - **`me` == `owner`** (the repo owner's own account): push the branch straight to `origin`.
   - **Anyone else, including collaborators with write access:** fork and push to the fork. Never push to the upstream repo.

     ```bash
     gh repo fork albertolicea00/agentscripts --clone=false --remote --remote-name fork
     git push -u fork <branch>
     ```

   Branch off the upstream default branch (`feat/<script-name>` or `fix/<script-name>`); never commit to the default branch itself. Open a **draft** PR against upstream with `gh pr create --draft --repo albertolicea00/agentscripts` (from a fork, add `--head <me>:<branch>`). Tell the user the PR URL and whether it came from a fork or a direct branch.
4. **Use the branch's code for the real job.** Run the script from that checkout, not a copy pasted into the terminal, so what is tested is what is proposed.
5. **Record findings on the PR**, in English, without secrets, cookies, tokens, or personal paths:
   - **Description:** what the tool does, why it was needed, how it was tested.
   - **One comment per real run:**

     ```text
     Run: <date> | Env: Colab free tier, Standard VM | Command: colab-archive-dl.sh -e pkg <item>
     Result: OK | 3 files, 37.8 GiB, best mirror 4.4 MB/s, 2 h 41 min | SHA-1 3/3 | Volumes 387/387 OK
     Findings: rar not preinstalled on Colab; apt-get install took 9 s.
     ```

   - **On failure:** comment the exact error, push the fix to the same branch, and comment what changed and why.
6. **Finish:** when runs pass, mark the PR ready for review (`gh pr ready`) and summarize the findings in the description. Never merge it yourself unless the user asks.


- **Script missing from the GitHub checkout but mentioned by the user:** it may exist only in their local working tree (not committed). Ask for the local path; do not guess or reimplement silently.
- **Script fails on a flag listed here:** trust `--help` over this file, and tell the user this reference is out of date.
- **Raw byte-split parts named `.rar`:** some chunking helpers use `split` and only name the chunks `partNNN.rar`. Those are not RAR volumes: rejoin them with `cat part*.rar > <original>` and verify the original's SHA-1. Do not run `unrar` on them. Check with `file part001.rar` (`RAR archive data` versus `data`).
