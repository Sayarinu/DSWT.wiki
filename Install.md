DSWT is a patch for your own copy of the game. We do not provide any Nintendo files. Playing on a DSi or 3DS instead? See **[DS Companion](DS-Companion)**.

## What You Need

- **A dump of your own cartridge** of a Gen IV or Gen V game listed on **[Language Support](Language-Support)**. Trimmed dumps work.
- **melonDS 1.1.** Patched Gen V games run in DS mode, which is melonDS's default.
- **DSWT Patcher** for Windows, macOS or Linux, from the **[latest release](https://github.com/Sayarinu/DSWT/releases/latest)**.

Use DSWT Patcher for every game. Other patching tools such as Flips don't work, because DSWT Patcher unpacks part of your ROM before patching.

## Patch Your Game

1. Back up your save file.
2. Open DSWT Patcher, choose your ROM and save the patched copy. It checks your ROM, explains any problem and verifies the result. Your original file is never changed.
3. Give the patched ROM the same name as your save, then open it in melonDS. melonDS finds a save by name: `Platinum.nds` uses `Platinum.sav`.

## First Launch

The apps aren't code-signed:

- **Windows:** if SmartScreen warns you, choose **More info → Run anyway**.
- **macOS** (Apple silicon): Control-click the app, choose **Open**, then confirm.
- **Linux:** mark `DSWT Patcher` as executable, then run it.

`SHA256SUMS` on the release page lists every file's checksum.

**Next:** [Trading](Trading)
