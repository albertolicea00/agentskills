# Colab-to-Drive Download & Verification

Default route for every Archive.org download (see Rule 8 in `SKILL.md`). Runs over a Colab SSH host (`<COLAB_HOST>`) and lands files in Google Drive, split into 100 MB RAR volumes by default.

## Prerequisites

- Working SSH alias to a Colab runtime (`ssh <COLAB_HOST>`).
- Google Drive mounted at `/content/drive/MyDrive` on the Colab VM.
- Optional: Archive.org `ia.ini` with `logged-in-user` and `logged-in-sig` cookies if any file has `private=True`.
- Prefer the companion scripts in [`agentscripts.md`](agentscripts.md): `.colab-connect/` to open the SSH session, `colab-archive-dl.sh` for the whole pipeline, and `docs/colab-limits.md` for VM lifetime and retry rules.

## Pipeline Pattern

1. **Check Drive mount & free space** before starting:
   ```bash
   ssh <COLAB_HOST> 'df -h /content/drive/MyDrive /content'
   ```
2. **Download per-file with `aria2c` + SHA-1 checksum**:
   - Download into `/content/downloads/<item>/verified/<filename>`.
   - Pass `--checksum=sha-1=<expected_sha1>` when available in Archive.org metadata.
   - Pass `--header="Cookie: logged-in-user=...; logged-in-sig=..."` for `private=True` items.
   - Use `-c -x8 -s8 --summary-interval=15` for fast, resumable multi-connection downloads.
3. **Split into RAR volumes (default for files > 1 GiB)** — see [Split stage](#split-stage) below. Skip only when the user asked to keep originals or chose another part size.
4. **Copy to Drive and clean `/content/` immediately**:
   - Skip files (or complete volume sets) that already exist on Drive with matching byte sizes.
   - Copy each verified file or volume to `<DRIVE_DEST>/<FOLDER>/` and delete the `/content/` copy immediately so Colab's ~108 GiB disk never fills up.
5. **Wrap in an SSH retry loop**:
   Colab SSH sessions drop periodically (`exit 255`) or briefly reject reconnects with HTTP 429 (`Already-active SSH session`). Retry with a 25-second delay:
   ```bash
   for attempt in $(seq 1 10); do
     echo "=== [<item>] Attempt $attempt ==="
     <download_command> && break
     rc=$?
     echo "=== exited with $rc; waiting 25s before retry ==="
     sleep 25
   done
   ```
6. **Post-copy verification on Drive**:
   Drive FUSE copies can occasionally truncate a file without raising an error. For unsplit files run `scripts/ia_verify.py` remotely; for volume sets use the manifest check in the split stage. Unsplit example:
   ```bash
   ssh <COLAB_HOST> 'python3 -u -' < scripts/ia_verify.py --dir /content/drive/MyDrive/<dest>/<item> --item <item>
   # Add --sha1 for full bit-for-bit readback verification from Google Drive
   ```
   If any file reports `SIZE_MISMATCH` or `SHA1_MISMATCH`, delete only that file from Drive and re-run the download command.

---

## Split stage

Why: a 30 GiB `.pkg` copied out of Drive as one file restarts from zero on every interruption (`rclone`, browser and Drive clients do not resume mid-file). As 100 MB volumes, an interruption costs at most one part, and partial progress survives days of on-and-off downloading.

Defaults — ask only if the user wants something different:

| Setting | Default | User may choose |
|---|---|---|
| Split threshold | files > 1 GiB | split everything, never split, another threshold |
| Volume size | `100000000` bytes (100 MB) | any size, e.g. 50 MB, 500 MB, 1 GB |
| Format | RAR, store only (`-m0`) | 7z (`-mx0`), raw `split` + `cat` |
| Folder | `<DRIVE_DEST>/<Game folder name>/` | any |

State the choice in the route report (`Packaging: RAR volumes, 100 MB`).

### Order of operations (per file)

1. `aria2c` finishes and the Archive.org SHA-1 matches. **Never split a file that has not passed SHA-1** — the original hash is the only end-to-end proof.
2. Check disk: volumes need about the file's size again. If `/content` has ≥ 2× the file size free, write volumes to `/content/split/<NAME>/`; otherwise write them straight to the Drive folder.
3. Create volumes with an explicit byte size (avoids `m`/`M` unit ambiguity between tools):

   ```bash
   command -v rar >/dev/null || sudo apt-get install -y -qq rar   # 7z fallback: p7zip-full
   cd /content/downloads/<item>/verified
   rar a -m0 -ep1 -v100000000b "/content/split/<NAME>/<NAME>.rar" "<FILENAME>"
   # 7z fallback: 7z a -mx0 -v100000000b "/content/split/<NAME>/<NAME>.7z" "<FILENAME>"
   ```

4. Test the set from its first volume (tests every volume through CRC). RAR pads the number to the volume count — `part1`, `part01` or `part001` — so never hardcode it:

   ```bash
   cd "/content/split/<NAME>"
   rar t "$(ls <NAME>.part*.rar | sort | head -1)"
   ```

5. Write a manifest and a source note next to the volumes and copy both with them:

   ```bash
   sha256sum <NAME>.part*.rar > "<NAME>.sha256"
   echo "source=<FILENAME> sha1=<ARCHIVE_SHA1> size=<BYTES> item=<item>" > "<NAME>.source.txt"
   ```

6. Copy volumes to Drive one by one, deleting each local volume after its copy; delete the original from `/content` once the set is tested.
7. Verify on Drive: `cd "<DRIVE_DEST>/<FOLDER>" && sha256sum -c "<NAME>.sha256"`. Re-copy only the volumes that fail.

Final report line:

```text
Packed on Drive: <NAME> → 103 volumes × 100 MB (last 47.3 MB) | rar t: OK | sha256 manifest: 103 / 103 OK | source SHA-1 (Archive.org): OK
```

To rebuild: put all volumes in one folder and extract the first volume (`<NAME>.part1.rar` / `.part01.rar` / `.part001.rar`) (`unrar x`, 7-Zip, The Unarchiver). Raw `split` parts are joined with `cat` instead — never run `unrar` on them. Numbered archive volumes from other sources (`<NAME>.zip.001`, `<NAME>.7z.001`) are real archives: extract them with `7z x <NAME>.zip.001` from the folder holding every part, never with `cat`. Check the result against the source SHA-1 either way.

