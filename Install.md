DSWT is a patch. It changes your own copy of the game; no game files are included.

## What you need

- **A dump of your own cartridge**: the US version of Platinum, Diamond, Pearl, HeartGold or SoulSilver, or a language listed on **[Language Support](Language-support)**. Black, White, Black 2 and White 2 (USA/Europe) are supported from the next release after v0.2.0; patched Gen V games run in DS mode only, which is melonDS's default.

  Trimmed dumps work. DSWT Patcher tells you if your version isn't supported.
- **melonDS 1.1.** The patched game is tested in melonDS only. To trade on a DSi or 3DS, use the **[DS Companion](DS-Companion)** instead.
- **DSWT Patcher** for your computer, from the **[latest release](https://github.com/Sayarinu/DSWT/releases/latest)**.

Other patching tools such as Flips don't work: DSWT Patcher unpacks part of your ROM before patching.

## Patch your game

1. Back up your save file.
2. Open DSWT Patcher and choose your ROM.
3. To randomize, install Java 11 or later and open **Randomizer**. Toggle starters, trainers, wild encounters, static encounters or trade evolutions, then choose **Back**. All settings start off. The release includes the randomizer.
4. Choose **Save patched ROM**. A used filename gets a number, such as `Platinum (1).nds`. Match your save to the filename shown when saving finishes.

Randomization supports English Gen V, the supported French, German, Italian, Spanish and Korean Gen IV revisions, and Japanese Platinum, HeartGold and SoulSilver. You can still patch the other supported cartridges for Wonder Trade.

## First launch

The apps aren't code-signed:

- **Windows:** if SmartScreen warns you, choose **More info → Run anyway**.
- **macOS** (Apple silicon): Control-click the app, choose **Open**, then confirm.
- **Linux:** mark `DSWT Patcher` as executable, then run it.

`SHA256SUMS` on the release page lists every file's checksum.

**Next:** [Trading](Trading)
