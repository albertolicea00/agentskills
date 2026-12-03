# Local Catalog, `README.md`, `.webloc` & Audit Mechanics

Standard layout, metadata schema, size formatting, macOS `.webloc` shortcuts, and integrity/formatting audits for local game catalogs (`<LIBRARY_ROOT>`, chosen by the user).

---

## 1. Directory Structure

```text
<LIBRARY_ROOT>/
├── GAMES PS2/
│   ├── <Collection Part 1>.webloc
│   └── <Title> [<Region>] [<Langs>] [<Size>]/
│       ├── README.md
│       ├── cover.png
│       └── banner.png      # optional, see cover-art.md
├── GAMES PS3/
├── GAMES PS4/
├── GAMES SWITCH 1/
├── GAMES SWITCH 2/
├── GAMES XBOX/
└── GAMES XBOX 360/
```

- One top-level folder per platform, named `GAMES <PLATFORM>`. If the user wants totals, append `[<SIZE>]` (`GAMES PS2 [2.08 TiB]`), computed from the `Size` field of every README in it, including nested DLC/updates, because the folders hold metadata, not game data. List folders without a size, leave empty platforms unsized, and recalculate after every move; the `REMOVED` tree can carry totals too, to show what would be freed. Scripts must find platform folders by prefix (`GAMES <PLATFORM>*`) once sizes are appended. Split a console generation into its own folder when the hardware differs (`GAMES SWITCH 1` / `GAMES SWITCH 2`); a Switch 1 game that only gets a free Switch 2 patch stays in Switch 1, while a "Nintendo Switch 2 Edition" goes to Switch 2.
- Add-ons live inside their game folder (`DLC/`, `UPDATE/`, `KEY/`, `PATCH/`) once the library has been curated ([`library-curation.md`](library-curation.md#5-add-ons-updates-keys-and-non-game-content)). Ask before inventing a new platform folder name; the user may already have one.
- A game folder holds `README.md` and, once fetched, `cover.png` and optionally `banner.png` ([`cover-art.md`](cover-art.md)). No download links or part lists unless the user asks.

### Folder name

```text
<Title> [<TITLE-ID>] [<REGION>] [<LANGS>] [v<VERSION>] [<SIZE>]
```

- Include a bracket **only when the value is confirmed** ([`game-metadata.md`](game-metadata.md) source priority). Omit unknown blocks; never write `UNKNOWN` or `LANG-UNKNOWN` in a folder name.
- `TITLE-ID` only if the source shows it or it is verified (`CUSA00000`, `SLUS-00000`, Xbox 360 hex). Never invent one.
- `REGION` as the source states it (`EU`, `US`, `JP`, `PAL`, `NTSCU`, `RF`). `LANGS` as uppercase codes joined with `-` (`EN-ES`).
- `SIZE` follows §4. No content-type tags (`BASE`, `PATCH`, `DLC`) in the name — they go in `Content Notes`.
- Examples: `Example Quest [CUSA00000] [EU] [EN-ES] [v1.04] [9.85 GiB]`, `Pixel Racer [PAL] [6.80 GiB]`.

---

## 2. `README.md` Schema

Every game folder contains a `README.md` with consistent fields:

```markdown
# <Title>

- Title: <Title>
- Platform: <Platform>
- Title ID: <Title ID or "Not specified">
- Region: <Region>
- Languages: <Comma-separated or "Not specified">
- Version: <Version or "Not specified">
- Size: <Formatted Size>
- Content Notes: <Optional notes, e.g. "Disc, Update">
- Audio Languages: <Optional, only when confirmed>
- Subtitle Languages: <Optional, only when confirmed>
- Source: Internet Archive
- Source URL: https://archive.org/details/<identifier>
- Source File: <Exact filename on Archive.org>
```

**Same title in several sources** (two collections, or `.nsp` and `.xci` of one game): one folder, and repeat the three source bullets per package under a `## Source packages` heading, adding `Archive.org access: Marked private` when the file has `private: true`. Keep every schema field above it; a README with only `Title`/`Platform`/`Title ID` breaks the audits and the cover script's region matching.

```markdown
## Source packages

- Source URL: https://archive.org/details/<identifier-1>
  - Source File: <file-1>
  - Size: <size>
  - Archive.org access: Marked private
- Source URL: https://archive.org/details/<identifier-2>
  - Source File: <file-2>
  - Size: <size>
```

**Alternative non-Archive.org source** for a game you already have: add another entry to `## Source packages` with `Source: <site>` plus the `Title ID`, `Version`, and `Size` that page states. Check Title IDs copied from third-party pages against `titledb`: a 15-character ID is a typo, not an ID. Convert sizes the site gives in GB/MB to GiB/MiB (§4) before using them in folder names, so one platform folder never mixes the two.

`Platform` uses the same value as every other README of that platform folder (check with `grep -rh '^- Platform:' "<LIBRARY_ROOT>/GAMES <PLATFORM>" | sort | uniq -c`); do not write `Nintendo Switch` in one batch and `SWITCH` in another.

**README language:** write READMEs in English whatever language the conversation is in. Only titles stay as published.

**Source trust status.** When a source looks unreliable, add `- Status: SUSPICIOUS` or `- Status: CAUTION`, a one-line warning under the heading, and a `## Why it is suspicious` / `## Caution notes` section with concrete reasons. Red flags:
- extra executables bundled with the game (`.elf`, `.exe`, installers) — SUSPICIOUS;
- a very recent, very large release offered within days of launch, or "playable on" an emulator that cannot run it — SUSPICIOUS;
- the page says ISO but the file is an archive, scene `.nfo` only, unsourced ratings, empty comments, or redirecting download hosts — CAUTION.
Never download from a SUSPICIOUS source without the user's explicit OK after reading the reasons.

**Upcoming games:** a folder may exist before release. Use `Status: UPCOMING`, the official release date and Title ID if the store already lists them, and a `## To do after release` list (region, languages, version, size, format, source check, drop any date from the folder name).

**Replacing a source:** move the old one to `## Previous source (replaced)` instead of deleting it. When a page offers several releases of a game, pick the one matching the user's language rule and list the others in the README.

Field names are fixed: scripts such as `dl-game-covers.sh` parse these bullets. Unknown values are `Not specified` in the README, while the folder name omits them. Mark DLC, updates, patches, themes, and demos in `Content Notes` so cover tools skip them. The reverse also holds: `dl-game-covers.sh` skips any folder whose `Content Notes` contains `DLC`, `update`, `patch`, `add-on`, `theme`, or `demo` as a word, so describe a base game bundled with its update as `Base game, bundled with a later version`, not `Base + Update`.

---

## 3. Adding an Archive.org Collection to the Library

When the user points at a collection and asks which games they already have and to create the rest:

1. **Fetch** `https://archive.org/metadata/<identifier>` (public listings need no cookies; see [`archive-search.md`](archive-search.md)). Drop Archive.org-generated files.
2. **Classify each file** with [`game-metadata.md`](game-metadata.md): base game, update, DLC, demo/alpha/trial.
3. **Match against local READMEs**, strongest first: Title ID (`CUSA`, Switch title ID) → normalized title. A title-only match whose local README has no Title ID is reported as *possibly another region or edition*, not as a confirmed duplicate.
4. **Propose before writing.** Show three lists: already in the library (with how it matched), folders to create (exact names, §1), and updates/DLC. Wait for the user's OK.
5. **Updates and DLC get no folder of their own.** Record them in the base game's README (`Content Notes` plus a source-package entry). If the base game is not in the library, list them as orphans; if the local base README has no Title ID, note that compatibility is unverified.
6. **Create** folders and READMEs, then verify the count on disk matches the proposal. Covers follow [`cover-art.md`](cover-art.md).

Report: `example-collection-00: 58 entries | 9 already local (1 by Title ID, 8 by title only) | 49 folders created | 8 updates + 3 DLC attached to base games`.

---

## 4. Size Formatting Rules

Never leave `[0.00 GiB]` on folders or `README.md`. Always compute from exact byte `size` in `https://archive.org/metadata/<identifier>`:

| Byte range | Unit | Format |
|---|---|---|
| `>= 1 GiB` (`1024^3`) | `GiB` | `f"{b / 1024**3:.2f} GiB"` |
| `>= 1 MiB` (`1024^2`) | `MiB` | `f"{b / 1024**2:.2f} MiB"` |
| `>= 1 KiB` (`1024`) | `KiB` | `f"{b / 1024:.2f} KiB"` |
| `< 1 KiB` | `B` | `f"{b} B"` |

---

## 5. macOS `.webloc` Generation & Validation

Create `.webloc` XML plists pointing to Archive.org `/details/<id>` or `/download/<id>` (e.g., `a`–`z` shards):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>URL</key>
	<string>https://archive.org/download/<identifier></string>
</dict>
</plist>
```

Always validate generated `.webloc` files on macOS:
```bash
plutil -lint path/to/*.webloc
plutil -extract URL raw path/to/file.webloc
```

---

## 6. Catalog Audit & Common Fixes

Run an audit across all console folders after building or importing a catalog:

1. **Literal `\n` in `README.md`:** Check for `"\\n" in txt and "\n" not in txt` (e.g., escaped JSON strings written raw) and replace `\\n` with real newlines.
2. **Trailing ` -` before `[` in titles/folders:** Strip trailing ` -` from `# Title`, `- Title:`, and folder names (`Title - [US]` → `Title [US]`), checking for folder collisions before `os.rename`, while keeping `- Source File:` untouched.
3. **Consistency checks:**
   - `empty_dirs == 0`, `no_readme == 0`, `empty_readme == 0`
   - `# <Heading>` matches `- Title:`
   - No double spaces in titles (`"  "`)
   - Every `README.md` has a valid `Source URL:`
4. **Completeness check:** Extract distinct `Source URL`s, check for gaps in part numbers or `a`–`z` letters, and query `https://archive.org/metadata/<missing_id>` to confirm whether missing parts are absent on Archive.org (`{}` / `is_dark: true`).
5. **Uploader separators and scene names:** many source files put ` - ` before tags (`Example Quest - [US] [EN] [1.04].pkg`); strip it from the title, never from `- Source File:`. Scene-style dot names (`EXAMPLE.QUEST.PS4-GROUP`) are the uploader's identifier; keep them unless the user asks to humanize them.
6. **Field-name variants:** count every bullet key across all `README.md` files (`- <Key>:`) and report keys that differ only by plural, case, or spacing (`Source File` vs `Source Files`). Scripts that read a field must accept every variant found, or they silently skip those folders. Normalize the files to the schema name only after the user agrees — a whole collection may use the variant consistently.

   ```bash
   grep -rhoE '^- [A-Za-z ]+:' --include=README.md "<LIBRARY_ROOT>" | sort | uniq -c | sort -rn
   ```

