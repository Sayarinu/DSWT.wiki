A release is **DSWT Patcher** for Windows, macOS and Linux. Each app carries one patch per supported cartridge, so players download one file. Releases never contain ROMs: unchanged parts of the game always come from the player's own copy.

## Supported cartridges

[`client/games/compatibility.json`](https://github.com/Sayarinu/DSWT/blob/main/client/games/compatibility.json) lists every verified dump: game, header game code, revision, language, size and checksums. A patch is chosen by the dump's full SHA-256 only. File names, labels and game codes can't select one, because some regions share a game code. European English Platinum, for example, reads `CPUE` revision 10.

- Each dump must be decrypted and full size (64 MiB for Diamond and Pearl, 128 MiB for the others). A trimmed dump is accepted if padding it with `0xFF` gives a listed checksum.
- A new cartridge needs its own verified dump, its own target and its own tests before it's supported.
- `python3 scripts/port/identify-rom.py ROM` checks a dump without changing it.

## Make a patch bundle

Generation needs Python 3.12+ and Docker, and a clean, committed tree. On Apple Silicon, Diamond, Pearl, Black 2 and White 2 need an x86-64 Linux host ([Docker on Apple Silicon](Build-from-Source#docker-on-apple-silicon)).

```sh
python3 tools/bps-patch/patcher.py prepare   # build the pinned Flips tool once
ROM_REVISION=1 ./scripts/build/build-rom.sh --pristine
WONDER_TRADE_PROFILE=game/dswt-production/tls/connection.json ROM_REVISION=1 ./scripts/build/build-rom.sh
python3 tools/bps-patch/patcher.py create --version 0.1.0 \
  --profile game/dswt-production/tls/connection.json --output game/bundles/0.1.0 \
  --pair game/roms/us-rev1.nds game/roms/us-rev1-wt.nds
python3 tools/bps-patch/patcher.py package game/bundles/0.1.0 --output game/bundles/dswt-0.1.0.zip
```

Add one `--pair BASE TARGET` per cartridge. Copy each built ROM out of `game/` before the next build overwrites it.

`create` patches several cartridges at once, largest first, and prints a line to stderr as each one finishes. Flips needs about 2.8 GB of Docker memory for a 128 MiB cartridge and 5 GB or more for Black, White, Black 2 and White 2, so Docker's memory limit sets how many runs overlap. With Docker Desktop's default of about 8 GB, all supported cartridges take about 20 minutes. Raising the limit in Docker Desktop's Resources settings lets more runs overlap. `--jobs N` caps how many cartridges are in progress at once, and `--jobs 1` patches them one at a time. The bundle is the same either way. French, German, Italian and Spanish Platinum targets come from `scripts/port/port-platinum.py`, run after the production build ([Retail Ports](Retail-Ports)).

Every patch applies to the player's ROM followed by its unpacked game code. HeartGold and SoulSilver compress their code, so this lets their patches copy unchanged code from the player's own ROM; Platinum, Diamond and Pearl have nothing to unpack. Generic BPS patchers can't build that input, which is why only DSWT Patcher is supported.

## Release checks

Generation stops, publishing nothing, if a patch or the game it builds holds anything that doesn't belong in a release:

- **Retail game content:** any run of 47 or more bytes copied from any supplied cartridge or its unpacked code, or any recompressed module whose unpacked code holds such a run.
- **Private keys:** any `*.key` beside the profile, as PEM, DER or raw key bytes.
- **Build-machine paths** or key markers that the original game doesn't contain.
- **Test endpoints:** reserved hostnames such as `.test` or `localhost`, or a non-public address.

Each patch is made twice and must match byte for byte, then applied by both Flips and the project's own applier, and through DSWT Patcher's code path, to reproduce the build exactly. The `audit/` folder keeps the evidence and is never packaged.

## Apply a patch

```sh
python3 tools/bps-patch/patcher.py apply --manifest game/bundles/0.1.0/manifest.json \
  --input /path/to/game.nds --output /path/to/game-wt.nds
```

It checks the input's checksum, the patch, every patch step and the result, then writes a new file. It never replaces an existing file or changes the input.

## Publish a release

1. Merge to `main`, then build and generate the bundle from that commit with the production profile.
2. Package it and upload a draft release tagged at the bundle's commit:

   ```sh
   python3 tools/patcher-app/release.py draft --version 0.1.0 --archive game/bundles/dswt-0.1.0.zip
   ```

3. Run the **Release patcher** workflow on `main` with that version. It checks the draft, builds DSWT Patcher on each system, makes each one patch a test dump and refuse bad input, then uploads the apps and `SHA256SUMS`, removes the patch archive from the draft (each app carries it) and publishes.

Release notes use a collapsed **Core changes** list. Write short player-facing bullets and link each to its pull request. When the companion is included, publish `dswt.nds` and `dswt-companion-VERSION.zip`. The ZIP contains the ROM, installation instructions and its notices. Players can generate a private seed on the console during setup.

ROMs never leave the maintainer's machine; CI sees only the patches. The apps are unsigned.

The desktop build needs Git and a JDK with `javac` (use OpenJDK 21). It verifies the original UPR ZX 4.6.1 archive, applies the DSWT source changes in `tools/randomizer/` and packages the resulting jar, complete modified source and license. To build offline, pass the cached upstream archive to `build_app.py --randomizer-source FILE`. The source zip includes `dswt/build.py`, which rebuilds the jar with Python and a JDK.

For a cartridge regression check, export a settings file in the editor and compare the two fixed-seed outputs locally. The checker requires OpenJDK, the original UPR ZX 4.6.1 jar, the DSWT jar and your own ROMs. It checks NitroFS files and individual NARC members and flags content changed by both the game patch and the randomizer for review.

```sh
python3 tools/randomizer/__tests__/check_settings.py \
    --upstream-jar /path/to/PokeRandoZX.jar --dswt-jar /path/to/dswt-randomizer.jar \
    --reference /path/to/reference.nds --patched /path/to/wonder-trade.nds \
    --settings /path/to/settings.rnqs
```

Run DSWT Patcher from source with `python3 tools/patcher-app/dswt_patcher.py --bundle DIR`. It also has a command-line mode (`--input ROM [--output FILE]`, `--self-test`). Its look is drawn from scratch in `menu_style.py`; nothing comes from any game.

## Service image audit

The **Publish service images** workflow builds the server and validator images and audits them before pushing to private packages. You can run the same audit locally:

```sh
python3 tools/image-audit/audit.py run --workspace game/image-audit --platform linux/amd64
python3 tools/image-audit/audit.py verify --workspace game/image-audit
```

It builds only the files each image's `Dockerfile.dockerignore` lists, scans every layer with a pinned Trivy, records a software bill of materials and licences, checks project notices and source archives, and rejects game files, save files and private keys. A pass means the audit ran, not that there were no findings.
