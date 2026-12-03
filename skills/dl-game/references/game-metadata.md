# Game Identification: Region, Languages, Content Type & Cover Art

Use this reference when the user asks which region or languages a file has, wants to filter by language, needs to tell base games from updates/DLC, or wants cover art.

## Source priority

Resolve every attribute from the most reliable source available, and label the source in the report:

1. **Title ID / serial lookup** in a public database (`titledb`, GameTDB, Redump). Most reliable.
2. **Package metadata** (`PARAM.SFO`, PS4 PKG header, NSP ticket name). Exact, but some fields need the file or a byte-range fetch.
3. **Filename tags** (`(USA)`, `[EU]`, `(En,Es)`, `[MULTi5]`). Only as good as the uploader's naming — report as inferred.
4. **Unknown.** Say so. Never guess languages from region alone without labeling it as an assumption.

Report format:

```text
Example Quest 3 [v1.02].pkg — Region: USA (content ID) | Languages: En, Fr, Es (titledb) | Type: base game (CATEGORY=gd)
Pixel Racer (Europe).chd — Region: Europe (filename) | Languages: unknown (no tag; Europe releases vary)
```

---

## 1. Filename conventions

### No-Intro / Redump (cartridge and disc preservation sets)

```text
Title (Region[, Region]) (Lang[,Lang]) (Rev N) (Beta|Demo|Proto)
Example Quest (USA, Europe) (En,Fr,De,Es,It) (Rev 1).zip
```

- Regions are full words: `USA`, `Europe`, `Japan`, `World`, `Spain`, `Germany`, `France`, `Korea`, `Asia`, `Brazil`.
- Languages are two-letter capitalized ISO 639-1: `En`, `Fr`, `De`, `Es`, `It`, `Ja`, `Pt`, `Nl`, `Sv`, `Zh`, `Ko`, `Ru`.
- No language tag means the set considers the language implied by the region (`USA` → `En`, `Japan` → `Ja`). `Europe` without a tag is ambiguous: report languages as unknown.

### TOSEC

```text
Title (Year)(Publisher)(Country)(Language)[flags]
Example Quest (1994)(Fictional Soft)(US)(en)[!]
```

Country is uppercase two-letter (`US`, `EU`, `JP`, `DE`), language is lowercase (`en`, `de`). Multiple values join with `-` (`(en-de)`).

### GoodTools (older ROM sets)

`(U)` USA, `(E)` Europe, `(J)` Japan, `(UE)` USA+Europe, `(W)` World, `(F)` France, `(G)` Germany, `(S)` Spain. `[!]` marks a verified good dump; `[b]` bad dump, `[h]` hack, `[T+Spa]` fan translation.

### Scene / uploader tags (modern consoles)

`[US]`, `[EU]`, `[JP]`, `[ASIA]`, `[MULTi5]` (count of languages, not which), `[v1.02]`, `[BASE]`, `[UPDATE 1.05]`, `[DLC]`, and Switch Title IDs in brackets (`[0100ABCD12340000]`). Treat these as inferred.

Parse tags with a regex over the filename, not substring matching — `(En,Es)` must not match a title containing "Esports":

```python
import re
NOINTRO = re.compile(r"\((?P<regions>[A-Z][A-Za-z]+(?:, [A-Z][A-Za-z]+)*)\)(?: \((?P<langs>[A-Z][a-z](?:,[A-Z][a-z])*)\))?")
m = NOINTRO.search("Example Quest (USA, Europe) (En,Fr,De) (Rev 1).zip")
# m["regions"] == "USA, Europe", m["langs"] == "En,Fr,De"
```

---

## 2. Title IDs and serials → region

| Platform | Format | Region code |
|---|---|---|
| PS1 / PS2 | `SLUS-12345` | `SLUS`/`SCUS` USA · `SLES`/`SCES` Europe · `SLPS`/`SLPM`/`SCPS` Japan |
| PSP | `ULUS-12345` | `ULUS`/`UCUS` USA · `ULES`/`UCES` Europe · `ULJS`/`ULJM`/`UCJS` Japan |
| PS3 | `BLUS30000` | `BLUS`/`BCUS`/`NPUB` USA · `BLES`/`BCES`/`NPEB` Europe · `BLJM`/`BCJS`/`NPJB` Japan · `BLAS`/`BCAS`/`NPHB` Asia (`BL`/`BC` disc, `NP` digital) |
| PS Vita | `PCSE00000` | `PCSE`/`PCSA` USA · `PCSB`/`PCSF` Europe · `PCSG`/`PCSC` Japan · `PCSH` Asia |
| PS4 | Content ID `UP0000-CUSA00000_00-XXXXXXXXXXXXXXXX` | Title ID prefix is `CUSA` everywhere; region is the content ID prefix: `UP` USA · `EP` Europe · `JP` Japan · `HP` Asia |
| GameCube / Wii | 6 chars, e.g. `GABE01` | 4th char: `E` USA · `P` Europe · `J` Japan · `K` Korea · `D` Germany · `F` France · `S` Spain · `I` Italy |
| 3DS / DS | Product code `CTR-P-ABCE` | Last char, same letters as Wii |
| Xbox / Xbox 360 | 8 hex Title ID, e.g. `4D530000` | First 4 hex = publisher letters in ASCII (`4D53` = `MS`); region is not in the ID — see below |
| Switch | 16 hex, e.g. `0100ABCD12340000` | Region-free; languages come from the title's NACP or `titledb` |

### Xbox / Xbox 360

- **Region tags in filenames:** `PAL`, `NTSC`/`NTSC-U`/`US`, `NTSC-J`/`JP`, `RF` = region free. Uploaders also embed languages in square brackets (`[RF][En,Fr,De]`); parse them like No-Intro language tags.
- **Original Xbox (`.iso`/XISO):** region and Title ID live in the `default.xbe` certificate (`game region` flags: `0x1` North America, `0x2` Japan, `0x4` rest of world). Reading it needs the image extracted (`extract-xiso`); prefer filename tags + Redump unless the user wants certainty.
- **Xbox 360 (`.iso`, GOD folders, `.zip`/`.rar` of them):** region flags live in `default.xex`; reading them needs extraction tools. Prefer the filename tag, then Redump / dbox.tools by title.
- **Content type (Xbox 360 GOD/STFS layout):** `Content/0000000000000000/<TitleID>/<type>/`, where `00007000` = Games on Demand, `000D0000` = Arcade (XBLA), `00000002` = DLC, `000B0000` = title update. Fan translations and language patches are their own entries; mark them in `Content Notes`, never as the base game.
- **Covers:** Libretro has `Microsoft - Xbox` and `Microsoft - Xbox 360` box art ([`cover-art.md`](cover-art.md)).

### Switch content type from Title ID

- Base game: ends in `000` (e.g. `0100ABCD12340000`).
- Update: base with `800` ending (`0100ABCD12340800`). Version in filenames is `[v65536]`, `[v131072]`…: the internal version counter in multiples of 65536 (`v0` = launch). It does not map to the display version (`1.0.1`); look that up in `titledb` `versions`.
- DLC: base XOR `0x1000`, then index from `001` (`0100ABCD12341001`, `0100ABCD12341002`…).
- An explicit `[Base]`, `[UPD]`, or `[DLC]` tag in the filename wins over the version number: a base game can ship as `[Base][v65536]` (a later cartridge or eShop revision). Treat `v<N>` alone as *update* only when the Title ID ends in `800`.

---

## 3. Reading package metadata

Archive.org honors HTTP `Range` requests. Fetch only the header bytes to identify a multi-GiB file **before** downloading it:

```bash
curl -s -r 0-65535 "https://archive.org/download/<item>/<URL_ENCODED_FILENAME>" -o "<SCRATCH_DIR>/head.bin"
```

For `private=True` files add the same `Cookie:` header used for downloads. Keep fetched bytes in a scratch directory, never inside the download destination.

### PARAM.SFO (PS3, PS4, PSP, Vita)

Little-endian. Header: magic `\0PSF`, version, key table offset, data table offset, entry count. Entries are 16 bytes each starting at offset `0x14`.

```python
import struct

def parse_sfo(b: bytes) -> dict:
    magic, _ver, kt, dt, n = struct.unpack_from("<4sIIII", b, 0)
    if magic != b"\x00PSF":
        raise ValueError("not a PARAM.SFO")
    out = {}
    for i in range(n):
        ko, fmt, ln, _mx, do = struct.unpack_from("<HHIII", b, 0x14 + i * 16)
        key = b[kt + ko : b.index(b"\0", kt + ko)].decode()
        raw = b[dt + do : dt + do + ln]
        out[key] = struct.unpack("<I", raw)[0] if fmt == 0x0404 else raw.rstrip(b"\0").decode("utf-8", "replace")
    return out
```

Useful keys:

- `TITLE`, `TITLE_ID`, `CONTENT_ID`, `APP_VER`, `VERSION`.
- `CATEGORY` (PS4): `gd` base game, `gp` patch/update, `ac` add-on content.
- `TITLE_00` … `TITLE_29`: localized titles. Their presence shows which languages the **store title** is localized into — not proof of audio or subtitle languages. Label it that way.

### PS4 `.pkg` header

Big-endian. Magic `\x7FCNT` at `0x00`. Content ID is the 36-byte ASCII string at `0x40` — enough for region and Title ID from the first 128 bytes. The entry table offset is the `u32` at `0x18`, entry count the `u32` at `0x10`; each entry is 32 bytes: `id, filename_offset, flags1, flags2, offset, size` (`u32` each) plus 8 bytes padding.

Entry IDs of interest: `0x1000` `param.sfo`, `0x1200` `icon0.png` (512×512 cover icon). Skip any entry with `flags1 & 0x80000000` (encrypted). Range-fetch the entry's `offset`/`size` to read it.

If the magic or offsets do not match, stop parsing and fall back to filename tags — confirm layouts against <https://www.psdevwiki.com/ps4/PKG_files> rather than guessing.

### Switch `.nsp` (PFS0)

The PFS0 header is unencrypted. Magic `PFS0`, then `u32` file count, `u32` string table size, `u32` reserved; entries are 24 bytes (`u64 offset, u64 size, u32 name_offset, u32 reserved`), followed by the string table.

The `.tik` filename is the 32-hex rights ID; its first 16 hex characters are the Title ID. Use that Title ID with `titledb` (below) for name, languages, and art.

Reading the NACP (languages, version string) needs the user's own console keys (`prod.keys`) and `hactool`/`nstool`. Never download, request from third parties, or ship keys; use them only when the user already has them locally, otherwise use `titledb`.

### `.xci`, `.iso`, `.chd`

- Wii / GameCube ISO: the 6-char game ID is the first 6 bytes of the disc.
- PS1 / PS2: the serial is in `SYSTEM.CNF` (`BOOT2 = cdrom0:\SLUS_123.45;1`). For `.chd`, use `chdman extractcd` or match the file's SHA-1 against Redump instead.
- `.xci`: same keys constraint as `.nsp`; prefer Title ID from filename + `titledb`.
- `.nsz` / `.xcz`: compressed `.nsp` / `.xci`. Same identification rules; include them in extension filters (`--ext nsp,xci,nsz,xcz`).
- **Several formats of the same title:** prefer `.nsp` / `.xci` (open everywhere) over `.nsz` / `.xcz`. Official Ryujinx does not read the compressed formats, and decompressing them (`nsz -D`) needs the user's own `prod.keys`. Pick the compressed copy only when the user asks to save space or bandwidth, and say which one was chosen and why.

---

## 4. Lookup databases

| Source | Covers | Access | Gives |
|---|---|---|---|
| `titledb` — <https://github.com/blawar/titledb> | Switch | Public JSON per region (`US.en.json`, `GB.en.json`…) | name, `languages`, `iconUrl`, `bannerUrl`, release date |
| GameTDB — <https://www.gametdb.com> | Wii, GameCube, Wii U, DS, 3DS, Switch, PS3 | Public XML dumps (`wiitdb.xml`, …) | name per region, `<languages>`, covers |
| Redump — <http://redump.org> | Disc systems (PS1–PS3, GC, Wii, Saturn, …) | Public web/DAT | region, languages, serial, hashes |
| No-Intro DAT-o-MATIC — <https://datomatic.no-intro.org> | Cartridge / digital systems | DAT download | canonical names, hashes |
| ScreenScraper — <https://www.screenscraper.fr> | Most systems | API `api2/jeuInfos.php`; needs dev + user credentials | names, languages, box art, screenshots, matched by CRC/SHA-1 |
| IGDB — <https://api-docs.igdb.com> | All modern platforms | Twitch client ID + secret | `language_supports`, covers, release regions |

Match by hash (`sha1` from Archive.org metadata) when the database supports it — it beats name matching. Ask the user for API credentials when a source needs them; never hardcode or invent them.

---

## 5. Cover art

For batch covers on a local catalog (preview, trial, cover maps, quality rules), follow [`cover-art.md`](cover-art.md). The sources below apply to single lookups.

In order of preference:

1. **Inside the package:** PS4 `icon0.png` (entry `0x1200`), PS3/PSP/Vita `ICON0.PNG`.
2. **GameTDB** by game ID: `https://art.gametdb.com/<platform>/<type>/<region>/<GAMEID>.png` — `platform` ∈ `wii`, `ds`, `3ds`, `switch`, `ps3`; `type` ∈ `cover`, `coverfull`, `cover3D`, `disc`; `region` ∈ `US`, `EN`, `FR`, `DE`, `ES`, `JA`…
3. **`titledb`** `iconUrl` / `bannerUrl` for Switch.
4. **libretro-thumbnails** for retro systems: `https://thumbnails.libretro.com/<System>/Named_Boxarts/<No-Intro name>.png`, e.g. system `Sony - PlayStation`. Replace `&*/:\`<>?\|"` in the name with `_`. Other folders: `Named_Snaps`, `Named_Titles`. Coverage of PS4/Switch is poor.
5. **ScreenScraper / IGDB** when credentials are available.
6. **Archive.org item thumbnail:** `https://archive.org/services/img/<identifier>` — the collection's image, not per game. Image files inside the item (`.jpg`, `.png`) may be covers; check the name before assuming.

Save covers next to the game with the same basename (`Example Quest (USA).png`) unless the user's frontend expects another layout — ES-DE uses `<ES-DE home>/downloaded_media/<system>/covers/<game basename>.png`.

---

## Edge cases

- **Conflicting sources** (filename says `[EU]`, content ID says `UP`): trust the package/Title ID, report the conflict.
- **`[MULTi5]` without a list:** report "5 languages (unlisted)" and resolve via Title ID lookup if possible.
- **Region-free platforms** (Switch, most PS4/PS5 discs): region tags describe the release, not playability. Say so when the user asks "will it run on my console".
- **Fan translations and hacks** (`[T+Spa]`, `[h]`): report them separately from official languages.
- **No ID and no tags:** report unknown; offer a Range fetch of the header rather than downloading the whole file.
