pret's decompilations build the US English games only. For other languages DSWT adds Wonder Trade to the cartridge's own game instead of rebuilding it. French, German, Italian, Spanish, Japanese and Korean Platinum, French, German, Italian and Spanish HeartGold, SoulSilver, Diamond and Pearl, Korean HeartGold, SoulSilver, Diamond and Pearl, and Japanese HeartGold and SoulSilver, are built this way.

## How a Port Works

1. **Map the game.** The pristine US Rev 1 build lists every function and its address. `scripts/port/port-platinum.py` finds each one in your dump by matching its bytes, ignoring the parts that hold addresses, and then follows calls and data references from the ones it found.
2. **Prove the code matches.** The files the Wonder Trade patch changes (`main.c`, `savedata.c`, `start_menu.c`, `game_start.c`) are compiled for your language, unpatched, and must match the dump byte for byte. Where a European cartridge differs from US Rev 1, the difference is written down in `src/client/games/retail/platinum-european-build.patch`.
3. **Build the module.** The same files, now with Wonder Trade, and the Wonder Trade code are compiled for your language and linked at the first free address after the game's code, against the addresses found in step 1. SDK routines the game never included are copied from the SDK.
4. **Redirect.** Each replaced function in the dump starts with a jump into the module. The module loads with the game's code, one more heap ID is reserved, and the start menu gets its Wonder Trade entry.

`src/client/games/retail/platinum-port.patch` holds the few source changes only a port needs: the start menu keeps its retail layout because untouched game code still reads it, and `main.c` shares the game's own wake flag.

## What Is Checked

The tool writes a ROM only if every check passes:

- The unpatched files match the dump exactly.
- Every call and pointer in those files, read from the dump, agrees with the address map.
- Every call and pointer in the linked module lands on its target, in the right ARM or Thumb mode.
- Functions the patch leaves alone call and point where the dump does.
- A changed function too small to redirect is not called by any game code that stays.
- Data the module owns isn't also written by game code that stays.
- At least 32 KiB of main memory stays free after the game sets up its heaps.
- Reading the new ROM back, the game's code changed only at the redirects, the heap count, the arena start and the module's load entry.

## Build a Port

```sh
ROM_REVISION=1 ./scripts/build/build-rom.sh --pristine
WONDER_TRADE_PROFILE=game/local-e2e/tls/connection.json ROM_REVISION=1 ./scripts/build/build-rom.sh
python3 scripts/port/port-platinum.py fr /path/to/your/french-platinum.nds game/roms/france-wt.nds
```

The language is `fr`, `de`, `it`, `es`, `ja` or `ko`. The dump must match its entry in `src/client/games/compatibility.json`. The connection profile is the one the Wonder Trade workspace was built with. Intermediate files go to `game/retail-port/<language>/`.

## Japanese and Korean

Japanese and Korean Platinum leave out some of the text banks the US game has, so later banks have different numbers. The port matches each bank to its US counterpart by the bank's encryption key, which every language keeps, and builds Wonder Trade with those numbers. Korean games also mark their save blocks with their own number, `0x20070903`, which the port uses too.

A few game functions differ from US only in small, checked details, such as a text bank number. `REVIEWED` in `scripts/port/retail_port/platinum.py` lists each one with exactly how many bytes may differ; any other difference stops the port.

## Menu Labels

The Platinum start menu fits about 88 pixels of text. The label comes from `WonderTrade_Text_MenuLabel` in `src/client/games/res/text/wonder_trade.json`: Italian and Spanish use **SCAMBIO PRODIG.** and **INT. PRODIGIOSO**; Japanese and Korean use **ミラクルこうかん** and **미라클교환**.

## HeartGold

`scripts/port/port-hgss.py` ports HeartGold and SoulSilver the same way, with these differences:

- **Compressed code.** Retail HeartGold compresses its main program and overlays. The tool expands them, finds the size it needs from the program's module parameters, and writes the patched code back uncompressed.
- **Two pieces.** Resident code (the redirects' targets, TLS and journal) loads as a module at the arena start. Wonder Trade's own screens go in their own overlay, linked right after overlay 0, as in the US build. A placement check refuses a resident object that lands in the overlay, because that code would run while the overlay isn't loaded.
- **Assembly.** Some replaced functions come from `asm/overlay_27.s`, which is checked like the C files.
- **Text and icon.** Wonder Trade's text is a new bank, 829, at the end of the message archive. Its menu icon is added as a new member of the icon archive `a/0/1/4`.
- **Port-only source.** `src/client/games/retail/heartgold-port.patch` shares three `main.c` variables with the game instead of giving the module its own copies.

```sh
ROM_GAME=heartgold ./scripts/build/build-rom.sh --pristine
WONDER_TRADE_PROFILE=game/local-e2e/tls/connection.json ROM_GAME=heartgold ./scripts/build/build-rom.sh
python3 scripts/port/port-hgss.py heartgold fr /path/to/your/french-heartgold.nds game/roms/heartgold-fr.nds
```

The game is `heartgold` or `soulsilver` (build the workspaces with `ROM_GAME=soulsilver` for SoulSilver), and the language is `fr`, `de`, `it`, `es`, `ko` or `ja`. Japanese and Korean renumber the message banks the code uses, as Japanese and Korean Platinum do. Japanese also applies `src/client/games/retail/heartgold-japanese-build.patch`, its start menu, save and touch menu code, and assembles overlay 27 from that source instead of reusing the workspace's object. Rebuild the Wonder Trade workspace after changing its text: the port compiles against that build.

## Menu Labels on HeartGold

The HeartGold menu slot fits 72 pixels and an action button shows about 107. HeartGold reads its own bank (`src/client/games/files/msgdata/msg/msg_0829.json`), so its labels can differ from Platinum's:

- **Menu entry:** `WonderTrade_Text_MenuLabel`, which is **ECH. MIRACLE** in French and **INT. PRODIG.** in Spanish.
- **Buttons:** the Spanish trade button reads **Int. Prodigioso** and the German withdraw button **Zurückziehen**.

## Diamond and Pearl

`scripts/port/port-dp.py` ports Diamond and Pearl the same way as Platinum: one module at the arena start. The differences:

- **Make build.** The decompilation builds with make under Wine. The port compiles each object with the command make itself would run.
- **Start menu.** The start menu's text bank gets the Wonder Trade entry, in the cartridge's language.
- **Text and icon.** Wonder Trade's text bank 624 is appended to the message archive, and its menu icon to `graphic/menu_gra.narc`.
- **Heaps.** The game keeps its heap count.
- **Port-only source.** `src/client/games/retail/diamond-port.patch` shares one `main.c` variable with the game.

```sh
ROM_GAME=diamond ./scripts/build/build-rom.sh --pristine
WONDER_TRADE_PROFILE=game/local-e2e/tls/connection.json ROM_GAME=diamond ./scripts/build/build-rom.sh
python3 scripts/port/port-dp.py diamond fr /path/to/your/french-diamond.nds game/roms/diamond-fr.nds
```

The game is `diamond` or `pearl` (build both workspaces with `ROM_GAME=pearl` for Pearl), and the language is `fr`, `de`, `it`, `es` or `ko`. The start menu label is the same as Platinum's.

### Japanese

Japanese Diamond (Rev 1) and Pearl (Rev 6) were compiled with Metrowerks 1.2/sp4, which also lays out each file's functions in reverse order. The port builds, once, a copy of the US tree compiled with 1.2 (`src/client/games/retail/diamond-japanese-matching.patch`) and maps symbols with it. The start menu is written out from your own dump at port time and Wonder Trade's changes are applied on top (`src/client/games/retail/diamond-japanese-start-menu.patch`); no cartridge code is stored in the repository.

### Korean

Korean Diamond and Pearl were built later than the other languages:

- **Compiler.** The game's own code was compiled with Metrowerks 2.0/sp1p6, which the port uses for Korean. `src/client/games/retail/diamond-korean-build.patch` gives the save blocks the Korean number, `0x20070903`.
- **Libraries.** The cartridge carries the newer Nitro SDK, Wi-Fi and Wi-Fi Connection libraries that Platinum has. The port finds the library functions Wonder Trade calls by Platinum's build of them, so it also needs the pristine US Rev 1 Platinum build.
- **Text.** The message banks are renumbered, as in Korean Platinum.

```sh
ROM_REVISION=1 ./scripts/build/build-rom.sh --pristine
python3 scripts/port/port-dp.py diamond ko /path/to/your/korean-diamond.nds game/roms/diamond-ko.nds
```

`--library` points at a Platinum build somewhere other than `game/pokeplatinum-pristine`.

## Black and White

Black and White are not relinked. aletheia's link output is the game's own symbol map, and `scripts/port/port-bw.py` adds the Wonder Trade module through a new ARM9 autoload entry at the start of the main arena. ARM9 entries are patched in the cartridge, and overlay entries are written in RAM after the SDK checks each overlay's digest, so every overlay file stays the cartridge's own, including the anti-piracy overlay 230. The port refuses to write a ROM if any check fails: the dump, aletheia's link, the changed sources, the links, free main RAM (at least 16 KiB) or the read-back.

```sh
DSWT_BW_ROM=/path/to/your/black.nds WONDER_TRADE_PROFILE=game/local-e2e/tls/connection.json ROM_GAME=black ./scripts/build/build-rom.sh
```
