# Integrity Check of Files the User Already Has

Use this when the user asks whether a local file (a `.pkg`, `.iso`, `.nsp`, an archive part…) is intact or matches its Archive.org source, even if this skill did not download it. Post-download verification of a whole job stays in `SKILL.md` Step 5 (`scripts/ia_verify.py`).

---

## What Archive.org publishes

`https://archive.org/metadata/<item>/files` lists, per file: `size`, `md5`, `sha1`, `crc32` (and `mtime`, `private`). It does **not** publish SHA-256 or SHA-512. The listing is public even when the file itself is `private: true`, so no cookies are needed to verify.

Users often ask for a hash the source does not have ("sha5", "sha512"). Say which hashes exist, verify against those, and offer the local SHA-256 only as a fingerprint for the future, never as a check against the source.

---

## One read, every hash

Large files are read once and hashed with every algorithm at the same time:

```python
import hashlib, json, os, sys, urllib.request, zlib

def local_hashes(path):
    md5, sha1, sha256, crc, size = hashlib.md5(), hashlib.sha1(), hashlib.sha256(), 0, 0
    with open(path, "rb") as f:
        while chunk := f.read(8 << 20):
            size += len(chunk); crc = zlib.crc32(chunk, crc)
            md5.update(chunk); sha1.update(chunk); sha256.update(chunk)
    return {"size": str(size), "md5": md5.hexdigest(), "sha1": sha1.hexdigest(),
            "crc32": f"{crc & 0xffffffff:08x}", "sha256": sha256.hexdigest()}

item, paths = sys.argv[1], sys.argv[2:]
meta = {f["name"]: f for f in json.load(urllib.request.urlopen(
    f"https://archive.org/metadata/{item}/files"))["result"]}
for p in paths:
    name = os.path.basename(p); remote = meta.get(name)
    if not remote:
        print(f"{name}: not in {item}"); continue
    local = local_hashes(p)
    for k in ("size", "md5", "sha1", "crc32"):
        if k in remote:
            print(f"{name} | {k}: {'OK' if local[k] == remote[k].lower() else 'MISMATCH'}")
    print(f"{name} | sha256 (local only, not published): {local['sha256']}")
```

Run it as `python3 -I check.py <item> "<file1>" "<file2>"` from a scratch directory, not from the folder holding the downloaded files.

- **Matching by name:** the local filename must equal the Archive.org `name`. If the user renamed the file, match by exact `size` first, then confirm with SHA-1.
- **Files inside a subfolder of the item:** `name` includes the path (`sub/file.pkg`); compare against the basename and say which entry matched.
- **Split parts:** verify each part against its own entry. For volumes the skill created (RAR), use the `<NAME>.sha256` manifest; for a rebuilt original, compare the joined file's SHA-1 with the original entry.

---

## Report

One table per file, local vs source, with a verdict per field:

```text
Example Quest - [EU] [EN] [1.07].pkg
| Field  | Local                                    | Archive.org | Status    |
| Size   | 453181440                                | 453181440   | Match     |
| SHA-1  | 1114f3…3396                              | 1114f3…3396 | Match     |
| MD5    | 4aaac1…d588                              | 4aaac1…d588 | Match     |
| CRC32  | 55c4bf0f                                 | 55c4bf0f    | Match     |
| SHA-256| a43a44…2806                              | not published | —       |
Verdict: intact (SHA-1 + MD5 + CRC32 match)
```

- **SHA-1 match** is the verdict that counts. MD5 and CRC32 agreeing is supporting evidence; on their own they are weak.
- **Size mismatch:** the file is incomplete or a different release. Do not compute hashes to "confirm"; say so and stop.
- **Hash mismatch with equal size:** corrupted in transfer or a different build with padding. Re-download only that file (Range resume is not enough: restart it) and check again.
- Never call a file "verified" when only size was compared; say "size matches, hashes not checked".
