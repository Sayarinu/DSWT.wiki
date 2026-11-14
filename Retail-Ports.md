pret's decompilations build the US English games only. For other languages DSWT adds Wonder Trade to the cartridge's own game instead of rebuilding it. French, German, Italian and Spanish Platinum are built this way.

## How a port works

1. **Map the game.** The pristine US Rev 1 build lists every function and its address. `scripts/port-platinum.py` finds each one in your dump by matching its bytes, ignoring the parts that hold addresses, and then follows calls and data references from the ones it found.
2. **Prove the code matches.** The files the Wonder Trade patch changes (`main.c`, `savedata.c`, `start_menu.c`, `game_start.c`) are compiled for your language, unpatched, and must match the dump byte for byte. Where a European cartridge differs from US Rev 1, the difference is written down in `client/retail/platinum-european-build.patch`.
3. **Build the module.** The same files, now with Wonder Trade, and the Wonder Trade code are compiled for your language and linked at the first free address after the game's code, against the addresses found in step 1. SDK routines the game never included are copied from the SDK.
4. **Redirect.** Each replaced function in the dump starts with a jump into the module. The module loads with the game's code, one more heap ID is reserved, and the start menu gets its Wonder Trade entry.

`client/retail/platinum-port.patch` holds the few source changes only a port needs: the start menu keeps its retail layout because untouched game code still reads it, and `main.c` shares the game's own wake flag.

## What is checked

The tool writes a ROM only if every check passes:

- The unpatched files match the dump exactly.
- Every call and pointer in those files, read from the dump, agrees with the address map.
- Every call and pointer in the linked module lands on its target, in the right ARM or Thumb mode.
- Functions the patch leaves alone call and point where the dump does.
- A changed function too small to redirect is not called by any game code that stays.
- Data the module owns isn't also written by game code that stays.
- At least 32 KiB of main memory stays free after the game sets up its heaps.
- Reading the new ROM back, the game's code changed only at the redirects, the heap count, the arena start and the module's load entry.

## Build a port

```sh
ROM_REVISION=1 ./scripts/build-rom.sh --pristine
WONDER_TRADE_PROFILE=game/local-e2e/tls/connection.json ROM_REVISION=1 ./scripts/build-rom.sh
python3 scripts/port-platinum.py fr /path/to/your/french-platinum.nds game/roms/france-wt.nds
```

The language is `fr`, `de`, `it` or `es`. The dump must match its entry in `patches/compatibility.json`. The connection profile is the one the Wonder Trade workspace was built with. Intermediate files go to `game/retail-port/<language>/`.

## Menu labels

The Platinum start menu fits about 88 pixels of text. The label comes from `WonderTrade_Text_MenuLabel` in `client/res/text/wonder_trade.json`: Italian and Spanish use **SCAMBIO PRODIG.** and **INT. PRODIGIOSO**.
