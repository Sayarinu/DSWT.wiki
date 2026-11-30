DSWT is a patch. It changes your own copy of the game; no game files are included.

## What you need

- **A dump of your own cartridge**: the US version of Platinum, Diamond, Pearl, HeartGold or SoulSilver, or a language listed on **[Language Support](Language-support)**. Black, White, Black 2 and White 2 (USA/Europe) are supported from the next release after v0.2.0; patched Gen V games run in DS mode only, which is melonDS's default.

  Trimmed dumps work. DSWT Patcher tells you if your version isn't supported.
- **melonDS 1.1.** The patched game is tested in melonDS only. To trade on a DSi or 3DS, use the **[DS Companion](DS-Companion)** instead.
- **DSWT Patcher** for your computer, from the **[latest release](https://github.com/Sayarinu/DSWT/releases/latest)**.

Other patching tools such as Flips don't work: DSWT Patcher unpacks part of your ROM before patching.

## Patch your game

1. Back up your save file.
2. Choose your cartridge dump or an unrandomized Wonder Trade ROM from the matching release.
3. To randomize, install Java 11 or later, open the **Randomizer** tab in DSWT Patcher, pick your settings, then choose **Save Randomized ROM**. Java runs in the background. The editor offers Pokémon stats, types, abilities, evolutions, starters, wild and static encounters, trainers, moves, TMs/HMs, tutors, in-game trades, field items, shops, Pickup and game-specific tweaks. Open **Presets & Seeds** to share a preset or enter a settings string. Switching to the **Patcher** tab keeps your selections. Race mode, custom names and batch exports are available in the editor.
4. For a patch-only copy, choose **Save Patched ROM**. For the five common switches, open **Quick Settings**, choose starters, trainers, wild encounters, static encounters or trade evolutions, then return and save in the patcher.
5. A used output name gets a number. Match your save to the filename shown after export.

The DSWT editor recognizes all 45 verified 0.6.0 Wonder Trade outputs. Each game exposes the features its ROM implements. Japanese Diamond and Pearl lack UPR's Double Battle Mode hook.

## First launch

The apps aren't code-signed:

- **Windows:** if SmartScreen warns you, choose **More info → Run anyway**.
- **macOS** (Apple silicon): Control-click the app, choose **Open**, then confirm.
- **Linux:** mark `DSWT Patcher` as executable, then run it.

`SHA256SUMS` on the release page lists every file's checksum.

**Next:** [Trading](Trading)
