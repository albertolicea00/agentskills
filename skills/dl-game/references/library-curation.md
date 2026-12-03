# Curating a Game Library (Duplicates, Cross-Platform, Add-ons)

Use this reference when the user asks to remove duplicates, pick one version of a game across regions or platforms, or tidy DLC, updates, keys, and other non-game folders in a local catalog ([`catalog-organization.md`](catalog-organization.md)).

Which copy "wins" depends on the hardware the user owns, how they play, and the languages they read. Those are **the user's rules, not the skill's**: this reference supplies the method and the facts (what is really a duplicate, what each file contains, how platforms relate), and the user supplies every preference. Ask for them, write them down, and never carry one user's choices into another library or present them as a recommendation.

---

## 1. The user's rules file

Before the first analysis, look for `<LIBRARY_ROOT>/LIBRARY-RULES.md`. If it exists, follow it and mention which rules applied. If it does not, ask the user these questions in one message, then create the file with their answers:

1. Which consoles do you own (or emulate), and which of them can run another's games? This is what makes a platform priority make sense.
2. Platform priority, best first, and any exceptions (series or games judged one by one).
3. Languages, in order of preference, and whether multi-language beats a single preferred language.
4. **Can language override platform?** For example, keep an older-console copy in your language when the preferred console only has a foreign one. Yes, no, or only between certain platforms.
5. Same game twice on one console: newest patch, most DLC, or ask each time?
6. Handheld consoles: played portable or on a TV?
7. Content you never want to keep (demos, themes, soundtracks…).

```markdown
# Library rules

## Platform priority (best first)
<Console A> > <Console B> > <Console C>
Why: <the user's reason, e.g. "Console A also runs Console C's games">
Exceptions: <series or games judged one by one>

## Languages
<Preferred language(s) in order; whether multi-language beats a single preferred language>
Language overrides platform: <no | yes | only between X and Y>

## Same game, several copies on one platform
<ordered criteria>

## Handheld vs TV
<how each handheld is played: portable, docked on a TV, both>

## Never keep
<content types the user never wants, e.g. demos or themes>

## Per-game decisions
| Game | Keep on | Note |
```

Append every new decision the user makes during the session (rule changes, per-game picks) to this file before acting on it. When the user revokes a rule, remove it from the active rules and keep one line `Revoked (<date>): "<rule>". Do not apply it.` so a later agent does not re-introduce it. When a new platform or rule is added, re-read the per-game table: entries decided before it (e.g. "keep on <old console>") may now mean "the newest console in that family". Ask instead of guessing.

---

## 2. Workflow: analyze → plan → approve → move

1. **Never delete.** Removing means moving to a sibling `<LIBRARY_ROOT> REMOVED/` with the same platform subfolders. Check that the destination exists and is empty, or matches earlier runs, before the first move.
2. **Plan first.** Write the candidate list to a CSV and summarize it per platform (count, size). Move nothing until the user approves.

   ```text
   platform,folder,reason,kept_instead
   ```

3. **Log every move** to `<LIBRARY_ROOT> REMOVED/_moves.csv` with `platform,folder,reason,kept_instead,source,destination`, appending rather than overwriting. Renames and restores get rows too, so any step can be undone.
4. **When a rule changes, rerun the whole analysis** over both the library and `REMOVED`. Restore anything the new rule keeps, and report moves and restores separately.
5. **Finish with a full re-scan** for duplicates. The first pass always misses some (§4), so report what remains instead of saying "none left".

---

## 3. Choosing between copies

Precedence: **the user's `LIBRARY-RULES.md` and per-game decisions > the defaults below > ask.** Never fill a gap in the user's rules with your own taste; put the case in a *Needs your decision* group instead.

Decision order for every game title:

1. **Group** every folder that is the same game (§4), across all platforms, including copies inside collections.
2. **Within each platform**, keep one copy per the user's same-platform criteria. The losers are *same-platform duplicates*.
3. **Across platforms**, compare the survivors with the user's platform priority and exceptions. The losers are *cross-platform duplicates*, unless the user lets language override platform and the loser is the only copy in their preferred language.
4. Anything a rule does not settle goes to *Needs your decision*, with a one-line recommendation and its basis (files vs your general knowledge).

Show the plan in those three groups (same-platform, cross-platform, needs decision), each with `kept_instead`, so the user can veto a single line.

### Same platform

Apply the user's ordered criteria. When they have none, offer these as options, not as decisions, and record what they choose:

- Newest version / latest patch.
- Same version: the larger copy, which usually bundles more DLC. Check that it is not the same package plus junk.
- More DLC vs a much newer patch: show both. Say which part of your recommendation comes from the files and which from general knowledge (e.g. a launch `v1.00` is often much buggier than the final patch).
- Regional copies: the release whose languages match the user's language rule.

Facts to apply whatever the preference:

- **Tags can be unreliable.** Some collections tag every entry `[EN]` regardless of real language support (common in PS4 sets), so a language tag must not outrank a real difference such as a much newer version unless the user says so. When `Languages` is `Not specified`, say so and do not assume.

### Cross-platform

The user's platform priority decides. A per-game decision in `LIBRARY-RULES.md` always beats it. With no priority on file, do not invent one: ask, or put every cross-platform pair in *Needs your decision*. The facts below decide only *whether two folders are the same game*, never which one the user should keep.

- **Collections count as owning the game.** A trilogy or HD collection covers the single releases inside it.
- **PS2 Classics on PS3** are the PS2 image in an emulator wrapper. The PS3 source filename says `(PS2 Classics)`. Treat them as the same game; a larger PS3 file is packaging, not extra content.
- **HD remasters and remakes are different releases** with their own trade-offs (content, performance, language). List them as a pair for the user's rule to settle.
- **Same name, different game:** reboots and yearly sports titles (2006 vs 2017 releases, a PS2 title vs its 2012 reboot). Check the year or size before pairing them.
- **Backward compatibility is partial.** When the user's priority rests on "Console A runs Console B's games", only some of B's catalog actually runs (emulated PS2 titles on PS4, original Xbox on Xbox 360). Before removing the *only* copy of a game because the newer console "covers" it, check the published compatibility list (PSDevWiki for PS2 Classics, the official Xbox backward-compatibility list). Games not on it go to *Needs your decision*.
- **Remasters, collections, and complete editions under another name.** A remaster or collection on a higher-priority platform covers the original even when the titles differ (an HD trilogy covers its three games). Sequels and reboots do not. Some remasters are worse than the original; list known cases as *Needs your decision* instead of replacing automatically.
- **Handheld vs TV:** describe frame rate, resolution, and port quality for how *this* user plays (their answer to question 6), plus where the rest of the series lives. A "Switch 2 Edition" or a specific Switch 2 patch is needed for a Switch 1 game to run better on Switch 2; plain backward compatibility does not raise a 30 fps cap. Give a per-game recommendation and let the user pick.

---

### Redundant series (not duplicates)

Yearly sports and music series (FIFA, NBA 2K, Madden, karaoke packs) produce many different games that a newer entry largely replaces. They are not duplicates, so remove them only when the user asks. Then propose, per series: the newest entry stays, the rest go, plus any classic or spin-off worth keeping. Mark which "classic" judgments are your own. Regional content packs of one series (karaoke song lists, league editions) are different content: filter them by the user's region or language rule, not by recency. Online-only or free-to-play entries that need servers are worth flagging.

## 4. Finding duplicates the first pass misses

- **Numbered titles:** `Call of Duty 6 Modern Warfare 2` vs `Call of Duty Modern Warfare 2`. Strip leading series numbers when building the match key.
- **Translated titles:** the same game under a localized name. Match by close file size plus shared keywords, then review every group by hand. False positives are common: regional party or karaoke editions with different song lists, and sports editions for different leagues or teams.
- **Separators and junk in names:** `_`, `.iso`, scene names (`TITLE.PS4-GROUP`), `Name.iso [PAL]`.
- **Same game with different PSN/Title IDs:** digital (`NP**`) and disc (`BL**`/`BC**`) IDs of one PS3 game, or re-releases under a new ID.

---

## 5. Add-ons, updates, keys, and non-game content

- **Nest add-ons under their game** rather than leaving them as top-level folders:

  ```text
  <Game folder>/
  ├── README.md
  ├── DLC/
  ├── UPDATE/
  ├── KEY/      # PS3 unlock keys (.rap/edat) for trials
  └── PATCH/    # fan translation or other community patches
  ```

  Match each add-on to its game by Title ID/content ID, not by title. One wrong title match (for example a base game whose name differs from its DLC pack names) moves hundreds of DLC to the wrong place, so check the counts per game before moving.
- **Region must match.** A DLC or update whose content ID region differs from the kept base game (EU DLC on a US base) does not work with it. Report it; do not nest it as if it did.
- **PS3 updates:** keep one chain per game, the set whose Title ID matches the kept copy, with every version (patches often install in sequence). Digital (`NPEB…`) and disc (`BLES…`) releases use different patch sets.
- **PS3 trials and unlock keys:** a trial plus its key is a full game; a trial without a key is a demo; a key without its trial only matters if the full game is in the library under another name.
- **Size thresholds misclassify.** "Under 100 MB" catches small full games (arcade and indie titles) as well as add-ons. Classify by Title ID content type and source filename, then use size as a hint only.
- **Demos hide behind other names.** Searching for `(Demo)` misses magazine demo discs (`Official <Console> Magazine`, `Bonus Demo`, `Demo Disc`), bonus discs from special editions, catalogue or "making of" videos, and digital artbooks. Search those patterns too and check each hit: some full games have "demo" in their real title.
- **Usually not games:** themes, avatars, soundtracks, demos, `TestApp` or alpha builds, and add-ons whose base game is not in the library. Show these as their own group and let the user's "never keep" list decide.
- **Tiny installers:** a recent game that weighs a few hundred MB is often an online-only installer or a launcher stub. Flag it before keeping it.
- **Leftover placeholders:** folders of a few KB named after a collection part are not games. List them for removal.

---

## 6. Collections packed as big archives

Some collections ship one ZIP per console or a whole set in one file (retro "best sets", No-Intro packs, arcade sets). The curation is the same, at pack level: decide which packs to download, which to skip, and what to pull out of the rest, without downloading everything first.

- **Compare without downloading.** A ZIP's central directory (end of the file) lists every entry's name, CRC32, and size; two or three HTTP Range requests read it from Archive.org (cookies for `private` files) or Drive (API `alt=media` with the user's rclone token). Same CRC32 + size = same dump; same normalized title = maybe another region, decided by the user's rules. 7z/RAR have no cheap index: list them on Colab.
- **Keep units whole.** Arcade sets are compared by set name and kept as complete packs (parents and BIOS are not visible in the index). Disc games keep all tracks and discs together. Two formats of one set (N64 BigEndian/ByteSwapped) are the same games.
- **Sort in place.** If the packs are already in the user's Drive, move them server-side (Drive API parent change or `rclone moveto` within the remote), never download and re-upload, into folders the user names, typically *download*, *skip*, and *originals already mined*. Titles a skipped pack adds go into a complement ZIP built on Colab, verified (`testzip`, entry count, MD5 on Drive), and only then is the original moved. Split complements into ≤ 2 GiB ZIPs if Drive returns quota errors.
- **Work in one batch** with progress reports and a resumable state file, unless the user asks to go one by one.
- **Before the user deletes originals:** only packs with a full copy verified by MD5 are safe to delete; filtered packs still hold other regions and revisions, so say what would be lost.

## 7. Reporting

After every round:

```text
Moved: 628 | Restored: 29 | Renamed: 24
| <PLATFORM A> | <PLATFORM B> | <PLATFORM C> |
| 1615 | 450 | 918 |
Pending decisions: 1 (Example Quest: handheld complete edition vs home-console remaster)
```

Separate *games* from *non-game folders* in the counts when a platform has many add-ons (PS3 especially), or the totals mislead.
