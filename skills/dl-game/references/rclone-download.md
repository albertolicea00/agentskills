# rclone Transfers (Google Drive ↔ Local, Archive.org → Drive)

Use this mode when:

- Files already sit in Google Drive (usually placed there by the Colab pipeline) and the user wants them on the local machine.
- Colab keeps dropping, asks for Drive OAuth on every new runtime, or burns compute units for a plain copy.
- The user wants Archive.org → Drive without Colab and accepts that data flows through the local connection.

Companion helpers in [`agentscripts.md`](agentscripts.md): `colab-rclone.sh` reuses this token on a Colab VM (opt-in), and `dl-gdrive-resilient.py` handles shared Drive links that `rclone` cannot reach.

`rclone` authorizes Google Drive **once**, stores the token locally, and every later copy resumes from the terminal with no browser prompt.

---

## Prerequisites

- `rclone` installed (`brew install rclone`, `sudo apt install rclone`, or <https://rclone.org/downloads/>). Check with `rclone version`.
- A Drive remote. Check first; create only if missing:

  ```bash
  rclone listremotes            # expect: <DRIVE_REMOTE>:
  rclone config create <DRIVE_REMOTE> drive scope=drive
  ```

  `config create` opens the browser for Google OAuth. The user approves it; the page ends with `Success! All done. Please go back to rclone.` Never automate or bypass that approval.
- Optional Archive.org remote for direct transfers (`rclone config create <IA_REMOTE> internetarchive`). Add the user's Archive.org S3 keys (`access_key_id`, `secret_access_key`) only if files are `private=True`; never print them.

---

## 1. Drive → local

```bash
mkdir -p "<LOCAL_DEST>/<FOLDER>"
rclone copy "<DRIVE_REMOTE>:<FOLDER>" "<LOCAL_DEST>/<FOLDER>" \
  --transfers 4 --checkers 8 \
  --retries 10 --retries-sleep 30s --low-level-retries 20 \
  --stats 1m --stats-one-line -v \
  --log-file "<LOCAL_DEST>/<FOLDER>.rclone.log"
```

- `copy` never deletes at the destination. Never use `sync` or `move` unless the user explicitly asks; both can remove files.
- Run it as a background job and read progress from the log file instead of keeping a terminal attached.
- To resume after any stop, run the **same command** again. `rclone` skips files whose size and modification time already match.
- `rclone` writes each in-flight file to a temporary `*.partial` and renames it when complete. An interrupted file restarts from zero; it does **not** resume mid-file. That is why large games should be split into small parts (below) before copying from Drive.

### Split large files before a Drive → local copy

The Colab route already splits files > 1 GiB into 100 MB RAR volumes by default ([`colab-download.md` § Split stage](colab-download.md#split-stage)). If a large unsplit file is already in Drive, split it on Colab first rather than copying it whole. Then verify locally with the `<NAME>.sha256` manifest (`shasum -a 256 -c` on macOS, `sha256sum -c` on Linux). Record the expected byte size of every part (`rclone lsjson "<DRIVE_REMOTE>:<FOLDER>"`) before starting the download — it is the reference for progress and completeness.

---

## 2. Archive.org → Drive without Colab

```bash
rclone copy "<IA_REMOTE>:<item>/<FILENAME>" "<DRIVE_REMOTE>:<FOLDER>/" \
  --transfers 4 --retries 10 --low-level-retries 20 \
  --stats 1m --stats-one-line -v --log-file "<LOG_PATH>"
```

- Bytes go Archive.org → local machine → Drive. Use it when the local uplink is decent; otherwise prefer Colab ([`colab-download.md`](colab-download.md)).
- No FUSE involved, so the Colab "silent Drive truncation" failure does not apply; still run the verification in section 4.

### Measure the source before promising an ETA

Run [`speed-test.md`](speed-test.md) first; this route is used only when the user explicitly chose it over Colab. Archive.org throttles per file and per mirror; the client's bandwidth is rarely the limit. Quick per-mirror check:

```bash
# 1. Find the mirror URL Archive.org redirects to
curl -sI "https://archive.org/download/<item>/<URL_ENCODED_FILENAME>" | grep -i '^location:'
# e.g. https://<MIRROR_HOST>/<N>/items/<item>/<FILENAME>

# 2. Time a 50 MB range on each candidate host (same path, swap only the host)
for host in <MIRROR_HOST_1> <MIRROR_HOST_2> <MIRROR_HOST_3>; do
  curl -s -r 0-52428799 -o /dev/null -w "$host %{speed_download} B/s\n" \
    "https://$host/<N>/items/<item>/<URL_ENCODED_FILENAME>"
done
```

Candidate hosts are the primary and backup servers listed in `https://archive.org/metadata/<item>` (`server`, `d1`, `d2`, `workable_servers`). Report each mirror's speed and the resulting ETA. If no mirror meets the user's time target, say so before starting.

---

## 3. Monitoring

Check every 30 minutes (or when the user asks) and report:

```text
Progress (<FOLDER>): parts complete 76 / 103 (contiguous 001–076) | Missing: 077–101 | Extra present: 102, 103
Transfer: 2.33 GiB remaining @ 212 KiB/s | ETA: 3h05m | rclone: running 1h04m | Errors: 0
```

How to measure, in this order:

1. `pgrep -fl "rclone copy"` — is it still running?
2. Last `--stats-one-line` entry in the log — transferred bytes, speed, ETA.
3. Count complete parts **by exact expected size**, never by file count:

   ```bash
   rclone lsjson "<DRIVE_REMOTE>:<FOLDER>" > expected.json
   python3 -c '
   import json, os, sys
   exp = {f["Path"]: f["Size"] for f in json.load(open(sys.argv[1])) if not f["IsDir"]}
   ok = sorted(p for p, s in exp.items() if os.path.isfile(os.path.join(sys.argv[2], p)) and os.path.getsize(os.path.join(sys.argv[2], p)) == s)
   missing = sorted(set(exp) - set(ok))
   print(f"complete {len(ok)}/{len(exp)} | missing {len(missing)}: {missing}")
   ' expected.json "<LOCAL_DEST>/<FOLDER>"
   ```

   `rclone` copies several files in parallel and not in name order, so a high-numbered part can finish before lower ones. Report the contiguous complete range and the missing list separately.
4. Use real on-disk usage (`du -sh`), never `ls -l` sizes — preallocated files show their final size before the data arrives.

If `rclone` stopped, read the last `ERROR` lines in the log, report the cause, then resume with the same command.

---

## 4. Verification

```bash
rclone check "<DRIVE_REMOTE>:<FOLDER>" "<LOCAL_DEST>/<FOLDER>" --one-way
```

- Compares sizes and the hash both sides support (Drive exposes MD5/SHA-1/SHA-256; local computes it). Report the summary verbatim: `0 differences found`, `N matching files`.
- If the log says hashes were not compared, run `rclone check ... --download` for a byte-for-byte comparison.
- For split RAR sets, also run `unrar t` on the first volume locally before telling the user it is ready.
- When the files originated from Archive.org, the end-to-end proof is still the Archive.org SHA-1 of the original file: `scripts/ia_verify.py --sha1` on the unsplit file, or the Colab log that recorded the SHA-1 match before splitting.

Final summary:

```text
Verified on <LOCAL_DEST>/<FOLDER>: 103 / 103 files | rclone check: 0 differences | unrar t: OK
```

---

## Rules

1. **Never delete or overwrite complete parts.** Remove only files the size check proves incomplete, and only after showing the user the list.
2. **No unattended supervisor unless asked.** Do not install cron jobs, launch agents, or watchdog loops that auto-restart `rclone`. Check the job yourself on schedule and report; restart it only after reading why it stopped.
3. **Never use `sync`, `move`, `delete`, `purge`, or `dedupe`** without an explicit request naming the target.
4. **Do not expose tokens.** The OAuth token lives in `rclone.conf`; never print that file or paste it into logs or messages.

---

## Edge cases

- **DNS / network failure** (`dial tcp: lookup www.googleapis.com: no such host`): `rclone` exits after its retries. Report it, confirm connectivity (`ping -c1 www.googleapis.com`), resume with the same command.
- **`403 rateLimitExceeded` / `userRateLimitExceeded` / `downloadQuotaExceeded`:** Drive is throttling. Lower `--transfers` to 2, add `--tpslimit 4`, retry later. `downloadQuotaExceeded` usually clears within 24 h.
- **Very low Drive speed (tens of KiB/s):** report the real speed and ETA; try `--transfers 8` once and compare. Do not promise a target the source cannot meet.
- **OAuth token expired or revoked** (`invalid_grant`): run `rclone config reconnect <DRIVE_REMOTE>:` and ask the user to approve the browser prompt.
- **Folder name with spaces or brackets:** always quote remote and local paths. `[` `]` are literal in paths but special in `--include` filters; escape them there as `\[` `\]`.
- **Destination disk too small:** compare `rclone size "<DRIVE_REMOTE>:<FOLDER>"` with `df -h "<LOCAL_DEST>"` before starting.
