# Modular Smithing 2 — Releases

Download page for **Modular Smithing 2**, a crafting mod for Mount & Blade II: Bannerlord.

- **Latest build:** see [Releases](https://github.com/PlueRyvius/Modular-Smithing-2-Releases/releases/latest)
- **Steam Workshop:** https://steamcommunity.com/sharedfiles/filedetails/?id=3790263286

This repository holds release archives only. Each release here is mirrored automatically from the mod's development repository, with the same archive, checksum and notes.

## Installing from an archive

Do not extract over an existing `ModularSmithing2` folder.

1. Close Bannerlord.
2. Move any existing `Modules/ModularSmithing2` to a backup location outside `Modules`.
3. Extract the archive's `ModularSmithing2` folder into `Modules`.
4. Check that the launcher shows the version named in the release.

Each archive comes with a `.sha256` file for verifying the download.

## Requirements

- Mount & Blade II: Bannerlord v1.5.7 (v0.9.50 and later; v0.9.49 was the last for v1.4.8)
- Optional: Bannerlord Coop. Co-op is lockstep, so the host and every client must run the same Modular Smithing 2 version.

## Console commands

Since v0.9.55 MS2 has console commands for checking an install and reporting problems. Open the game's console (with the Developer Console mod, or Alt + ~ where the console is enabled) and type a command. They also work for a player in Co-op.

**Something wrong? Run `msmith.report` and attach the file it names to your bug report.**

### Checking your install (safe: they only read)

| Command | What it shows |
|---|---|
| `msmith.help [command]` | every command, or one command's line |
| `msmith.diagnose` | which MS2 version loaded and from where, other copies (Workshop or `Modules`), whether the ballista yumi's files and item are in place, and the Co-op match code |
| `msmith.report` | writes diagnose, config, coop_status, list_crafted and why to one file in `Documents\Mount and Blade II Bannerlord`, to attach to a bug report |
| `msmith.why` | with the designer open: how the preview's look was chosen, and why there is none |
| `msmith.config` | the current settings and the settings file's path |
| `msmith.config_reload` | re-reads the settings file after you edit it |
| `msmith.coop_status` | how MS2's Co-op support loaded |
| `msmith.catalog_hash` | a fingerprint of MS2's parts data; differs when the files differ |

`msmith.diagnose` ends with a **Co-op match code** and the settings behind it. In Co-op the host refuses to craft for a player whose code differs, so player and host can compare that line.

A `PROBLEM:` line in `msmith.diagnose` or `msmith.why` says what is wrong. The common one: *the copy that is NOT loaded is newer*. That means two copies are installed (for example a Workshop subscription and an archive in `Modules`) and the game is using the old one. Remove or unsubscribe one.

### Crafted items

| Command | What it does |
|---|---|
| `msmith.list_crafted` | every crafted item MS2 keeps a record of |
| `msmith.item_info [name part]` | what the game loaded for crafted items (usage, class, flags) |
| `msmith.verify_crafted` | checks every crafted item's stats and where it is now |
| `msmith.prune_lost` | drops records of crafted items that no longer exist (sold, lost); run after loading a save |

### Testing tools

`msmith.help` also lists commands for testing MS2 (crafting test items, free crafting, dye tests). They change your game, so leave them alone in a campaign you care about.

