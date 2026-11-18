pret's decompilations build the US English games only. For other languages DSWT adds Wonder Trade to the cartridge's own game instead of rebuilding it. French, German, Italian, Spanish, Japanese and Korean Platinum, and French, German and Spanish HeartGold, are built this way.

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

The language is `fr`, `de`, `it`, `es`, `ja` or `ko`. The dump must match its entry in `patches/compatibility.json`. The connection profile is the one the Wonder Trade workspace was built with. Intermediate files go to `game/retail-port/<language>/`.

## Japanese and Korean

Japanese and Korean Platinum leave out some of the text banks the US game has, so later banks have different numbers. The port matches each bank to its US counterpart by the bank's encryption key, which every language keeps, and builds Wonder Trade with those numbers. Korean games also mark their save blocks with their own number, `0x20070903`, which the port uses too.

A few game functions differ from US only in small, checked details, such as a text bank number. `REVIEWED` in `scripts/retail_port/platinum.py` lists each one with exactly how many bytes may differ; any other difference stops the port.

## Menu labels

The Platinum start menu fits about 88 pixels of text. The label comes from `WonderTrade_Text_MenuLabel` in `client/res/text/wonder_trade.json`: Italian and Spanish use **SCAMBIO PRODIG.** and **INT. PRODIGIOSO**; Japanese and Korean use **ミラクルこうかん** and **미라클교환**.

## HeartGold

`scripts/port-hgss.py` ports HeartGold the same way, with these differences:

- **Compressed code.** Retail HeartGold compresses its main program and overlays. The tool expands them, finds the size it needs from the program's module parameters, and writes the patched code back uncompressed.
- **Two pieces.** Resident code (the redirects' targets, TLS and journal) loads as a module at the arena start. Wonder Trade's own screens go in their own overlay, linked right after overlay 0, as in the US build. A placement check refuses a resident object that lands in the overlay, because that code would run while the overlay isn't loaded.
- **Assembly.** Some replaced functions come from `asm/overlay_27.s`, which is checked like the C files.
- **Text and icon.** Wonder Trade's text is a new bank, 829, at the end of the message archive. Its menu icon is added as a new member of the icon archive `a/0/1/4`.
- **Port-only source.** `client/retail/heartgold-port.patch` shares three `main.c` variables with the game instead of giving the module its own copies.

```sh
ROM_GAME=heartgold ./scripts/build-rom.sh --pristine
WONDER_TRADE_PROFILE=game/local-e2e/tls/connection.json ROM_GAME=heartgold ./scripts/build-rom.sh
python3 scripts/port-hgss.py heartgold fr /path/to/your/french-heartgold.nds game/roms/heartgold-fr.nds
```

The language is `fr`, `de` or `es`. Rebuild the Wonder Trade workspace after changing its text: the port compiles against that build, including its generated text header.

Still to do:

- **Italian:** differs from US only in the mail templates (`sMailMsgTemplates`), which needs a data delta first.
- **Japanese and Korean:** need the text bank remap, start menu and save footer differences, as Platinum did.
- **SoulSilver:** uses the same tool.

The harness's `inspect` command reads Platinum saves only, so it fails on any HeartGold profile.

### What went wrong the first time

Both bugs showed up as a black screen after **Continue**, and both came from GNU ld behaving differently from the original compiler:

- **Shared variables.** Relinked overlay 27 code got its own copy of that overlay's variables, so the rest of the overlay never saw its writes. The tool now points those references at the game's copy, whose address it reads from the dump's own literals.
- **Thumb bit.** The original compiler sets the Thumb bit on a code address it takes through a section symbol; GNU ld doesn't. One task callback then ran Thumb code as ARM and crashed. The tool now sets the bit from the object's mapping symbols.

## Menu labels on HeartGold

The HeartGold menu slot fits 72 pixels and an action button shows about 107. HeartGold reads its own bank (`client/files/msgdata/msg/msg_0829.json`), so its labels can differ from Platinum's:

- **Menu entry:** `WonderTrade_Text_MenuLabel`, which is **ECH. MIRACLE** in French and **INT. PRODIG.** in Spanish.
- **Buttons:** the Spanish trade button reads **Int. Prodigioso** and the German withdraw button **Zurückziehen**.

Measure a new label with the game's font before using it. The widths are in `files/graphic/font/font_00000000.bin`: the header's second word is the offset of one width byte per glyph, indexed by the character code from `tools/msgenc/charmap.txt` minus one.

## When a port boots but misbehaves

The port checks catch most mistakes before a ROM is written. When a ROM passes and still fails in the emulator, work through these steps in order:

1. **Rule out slow boot.** In the emulator, a port takes about 80 seconds to reach the title, the HeartGold title needs a touch, and a black screen for a few seconds after **Continue** is normal. Take screenshots over a minute before calling it a hang.
2. **Build a US control.** Port the US cartridge with the same tool, mapping it to itself. If the US control fails the same way, the bug is in the tool, not in the language.
3. **Bisect by file.** Build one ROM per replaced file, each with that file's redirects left out. The file whose removal fixes the game is the one to examine.
4. **Look at the CPU.** Run melonDS with its GDB stub: set `Enabled = true` under `[Instance0.Gdb]` and turn the JIT off. melonDS rewrites its config on exit, so edit it while the emulator is stopped. Connect `gdb-multiarch` to port 3333 and read `pc`, `lr` and `lr_usr`. A `pc` near `0xffff0010` or `0xffff0104` is the exception vector, which means a crash. Name the addresses with `game/retail-port/<language>/link/blob.elf.nm` for module code and the US symbols for game code.
5. **Compare with the dump.** The dump's own literals show what the original compiler produced, such as a set Thumb bit or the real address of a variable. Where the relinked code differs from them, the linker is the cause.
