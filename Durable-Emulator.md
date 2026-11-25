A normal emulator writes your save to disk when it gets around to it. If it crashes first, the save on disk can fall behind what the server knows, which can lose or duplicate a Pokémon. The durable build of melonDS 1.1 for Linux closes that gap. It's optional, and is mainly used for testing.

## What it does

- Every save write the game makes is stored safely on disk before the game continues. Only the changed parts are written, to a log beside the save, so in-game saving runs at normal speed.
- On exit, and whenever the log grows large, the log is folded into the save and its two checked copies.
- If the disk write fails, the emulator stops instead of carrying on.
- After a crash, the next start replays the log and repairs a half-finished write. Until then the `.sav` file shows the last fold, not the last write. Anything it can't explain stays untouched.
- Savestates and loading another save mid-game are refused.

It needs an ext4, Btrfs or XFS disk that honours `fsync`. Memory and network filesystems are refused.

## Build

```sh
bash scripts/build-emulator.sh
```

Or build the container, which also runs the crash and fault tests without any ROMs or saves:

```sh
docker build -f emulator/Dockerfile -t dswt-emulator-builder .
```

## Run

Start each save through the launcher. It locks the save and refreshes its randomness before the emulator opens:

```sh
python3 scripts/run-emulator.py --save game/device-test/a.sav --target us-rev1 \
  --store-tool game/save-store-build/dswt-save-store -- /path/to/melonDS /path/to/game.nds
```

`--target` is the game's entry in `patches/compatibility.json`, such as `us-rev1`, `europe`, `france`, `germany`, `italy`, `spain`, `diamond-us-rev5` or `heartgold-us-rev0`. The emulator's save file name must match `--save`.

Each save has a private `.dswt` recovery folder and lock beside it. Keep them together, and never restore an older copy.

## Limits

- These are process and system-call tests. They don't simulate pulling the power on a real machine.
- They cover melonDS only. On a DSi or 3DS, the [DS Companion](DS-Companion) trades from a save on the SD card.

The emulator patch is GPL. Keep [`emulator/NOTICE`](https://github.com/Sayarinu/DSWT/blob/main/emulator/NOTICE) and the matching source with any binary you share.
