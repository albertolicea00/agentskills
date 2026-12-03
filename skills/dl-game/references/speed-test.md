# Route Speed Test & ETA (run before every download)

Colab is the default bridge: Archive.org → Colab VM → Google Drive. Local and rclone routes are used only when the user explicitly asks for them. Either way, measure first and show the user how long each route will take **before** anything starts — a 3-day ETA is a reason to filter, pick another mirror, or cancel, and the user must get that choice up front.

---

## 1. What to measure

| # | Measurement | Why |
|---|---|---|
| A | User's own internet connection (down / up) | Decides whether a local or rclone route is even viable, and whether a slow job is the user's line or the source |
| B | Each Archive.org mirror, measured **from the machine that will download** | Archive.org throttles per file and per mirror; the source is usually the bottleneck, not Colab |
| C | Drive → local (only if the user wants the files on their machine afterwards) | Drive downloads can run at tens of KiB/s; this leg often dominates the total |

Measure B from Colab for the Colab route and from the local machine for the local route — the numbers differ.

---

## 2. Commands

### A. User's connection

```bash
# macOS 12+ (built in): JSON with dl_throughput / ul_throughput in bits per second
networkQuality -s -c

# Linux / fallback: 100 MB download, prints bytes per second
curl -s -o /dev/null --max-time 30 -w '%{speed_download}\n' "https://speed.cloudflare.com/__down?bytes=100000000"
```

### B. Archive.org mirrors

```bash
# 1. Candidate hosts and the directory for the item
curl -s "https://archive.org/metadata/<item>" | python3 -c '
import json, sys
m = json.load(sys.stdin)
print("dir", m.get("dir"))
print("hosts", " ".join(h for h in dict.fromkeys([m.get("server"), m.get("d1"), m.get("d2"), *m.get("workable_servers", [])]) if h))
'

# 2. Time up to 50 MB (max 20 s) from each host; run locally AND over `ssh <COLAB_HOST>`
for host in <HOST_1> <HOST_2> <HOST_3>; do
  curl -s -r 0-52428799 --max-time 20 -o /dev/null -w "$host %{speed_download}\n" \
    "https://$host<DIR>/<URL_ENCODED_FILENAME>"
done
```

For `private=True` files add the `Cookie:` header used for downloads. `--max-time` keeps a slow mirror from stalling the test; `curl` still prints the average speed when it times out.

### C. Drive → local

```bash
rclone copy "<DRIVE_REMOTE>:<FOLDER>/<ONE_PART>" "<SCRATCH_DIR>" --max-duration 30s --stats 5s --stats-one-line -v
```

Skip C if no file of the job is in Drive yet; then reuse A's download speed as an optimistic estimate and say so.

---

## 3. ETA

```text
ETA = total_bytes / measured_bytes_per_second
```

- Use the **fastest mirror from the downloading machine**. The single-connection `curl` figure is conservative; `aria2c -x8` can be faster when a mirror limits per connection, so present the ETA as "up to".
- Chained routes add their legs: Colab → Drive → local = Archive.org leg (from Colab) + Drive → local leg.
- Always state ETAs in plain units: `45 min`, `6 h 20 min`, `2 days 4 h`. Never only in MiB/s.

---

## 4. Report to the user, then wait

Present this and **do not start until the user picks a route**:

```text
Job: 3 files | 37.80 GiB | private: 0
Your connection: 92 Mbps down / 11 Mbps up (networkQuality)

Mirrors (from Colab):  ia80xxxx 4.38 MB/s · ia90xxxx 0.87 MB/s · dn72xxxx 1.52 MB/s
Mirrors (from local):  ia80xxxx 3.90 MB/s · ia90xxxx 0.80 MB/s · dn72xxxx 1.40 MB/s

| Route                                   | Bottleneck              | ETA          |
|-----------------------------------------|-------------------------|--------------|
| Colab → Drive  (default)                | mirror ia80xxxx, 4.4 MB/s | up to 2 h 35 min |
| Local direct                            | mirror ia80xxxx, 3.9 MB/s | up to 2 h 55 min, uses 37.8 GiB local disk |
| Colab → Drive → local (rclone)          | Drive → local, 220 KiB/s  | 2 h 35 min + 2 days 2 h |

⚠ No route finishes under 1 h. Options: download only <subset> (12.4 GiB, ~50 min via Colab), try again later, or look for another copy of the same file.
Proceed with Colab → Drive?
```

Warn explicitly, on its own line, when:

- any chosen route exceeds **1 h** — say the ETA in hours;
- it exceeds **24 h** — say the ETA in days and recommend filtering or another source before starting;
- the user's connection is the bottleneck (A slower than B) — say that a faster network, not Colab or a mirror change, is the fix.

Offer concrete alternatives with their own ETAs: a smaller subset by extension/title, the fastest mirror pinned, another Archive.org item with the same file (same SHA-1), or the item's torrent.

---

## Edge cases

- **Colab not connected yet:** measure A and B from local, mark the Colab row `pending — measured after connecting`, and run B from Colab as the first step after the SSH session opens. Report the updated ETA before the transfer starts.
- **All mirrors time out or return 401/403:** the item is private, dark, or overloaded. Stop and report; do not estimate from zero.
- **Speeds swing wildly between runs:** run B twice, 1 minute apart, and report the range (`2.1–4.4 MB/s → 2 h 35 min to 5 h 20 min`).
- **User already accepted a long ETA earlier:** acceptance covers that job only. Re-measure and re-confirm for the next one.
- **Mid-transfer slowdown that pushes the ETA up by > 50 %:** report it at the next check-in and offer to pause, switch mirror, or continue.
