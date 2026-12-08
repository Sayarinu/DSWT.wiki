The DS Companion lets you Wonder Trade and trade with friends on a real console. It's a separate app that runs on a DSi or 3DS through TWiLight Menu++, connects over normal WPA2 Wi-Fi and trades from a save on your SD card or a supported cartridge in the game card slot. It works with saves from the [patched game](Install) and with saves from the unmodified game.

## Which Games

| Game | Companion |
|---|---|
| Diamond, Pearl, Platinum, HeartGold, SoulSilver | Supported |
| Black, White, Black 2, White 2 | Supported |

One `dswt.nds` handles all of them. A Gen IV save on the companion trades with players of every Gen IV game, and a Gen V save with players of every Gen V game, including those on the patched game in melonDS.

## What You Need

- **A DSi or 3DS with [TWiLight Menu++](https://github.com/DS-Homebrew/TWiLightMenu)**, able to start the companion in **DSi mode**. A DS Lite or original DS can't join WPA2 networks.
- **For an SD save, your own ROM of the game.** The companion reads names, moves and other game data from your ROM; nothing from the game is built in. The ROM must have the save's exact name: `Platinum.sav` needs `Platinum.nds`.
- **A Wi-Fi network** using WPA2 (AES), WEP or no password.
- **Space on the SD card** for backups: half a megabyte per save.

## Install

1. Download [`dswt.nds`](https://github.com/Sayarinu/DSWT/releases/latest/download/dswt.nds) or extract it from the Companion ZIP on the latest release. Copy it to `sd:/roms/nds/dswt.nds`, replacing the existing file when updating.
2. Insert your game card before opening DSWT if you want to trade from the cartridge.
3. In TWiLight Menu++, select DSWT, press **Y** and set **Run in** to **DSi mode**.
4. For a physical cartridge, back up your save, insert the game, open DSWT and choose **Game Card**. See [Trading from a game card](#trading-from-a-game-card).
5. For games on SD, DSWT follows TWiLight Menu++’s save location and active save slot, including numbered slots. Supported saves are 512 KiB. Common locations include:

   - `sd:/roms/nds/saves/X.sav` with the ROM at `sd:/roms/nds/X.nds` (TWiLight Menu++'s default);
   - `X.sav` beside `X.nds` in `sd:/roms/nds/`, or in a folder one level down such as `sd:/roms/nds/pokemon/` (and that folder's `saves/`);
   - `sd:/_nds/dswt/X.sav` with `sd:/_nds/dswt/X.nds`.

The companion keeps its own files in `sd:/_nds/dswt/`: its log, your saved network and your backups.

## First Run

1. Pick your language. DSWT remembers it the next time you open the app.
2. Choose whether to **Allow custom** and confirm. The checkbox starts
   off. Change it from **Custom Pokémon** in the source menu. It applies to the
   next offer from any save on this SD card. See [Custom Pokémon](Trading#custom-pokémon).
3. Choose **Select Game**, highlight the cartridge or save on the upper screen and press **A**.
4. Follow the on-screen setup prompt. DSWT registers the save, makes a backup and opens Wonder Trade.
5. Press **Y** on a party member to see its summary. Use **L** and **R** to switch between stats, IVs, EVs and moves. A message appears when a match is ready to collect.

**"Load this save in the game and save once first"** means the file has never been saved by the game. Open it in the game, save once, then try again.

**"This save holds a downloaded musical. Trading would erase it."** appears only in Black, White, Black 2 and White 2. Wonder Trade keeps its record where the game stores a downloaded Pokémon Musical, so the companion leaves this save unchanged and won't trade from it. (The patched game erases the musical instead.)

If first-time setup asks you to draw loops on the touch screen, follow the prompt. DSWT uses that input to generate a private seed on your console. Existing installations can keep their private seed file.

## Wi-Fi

When it starts, the companion joins Wi-Fi in the background while you choose a save:

1. the network you last joined in the companion's **Wi-Fi settings**, then
2. the console's own saved connections, including the DSi's WPA2 connections.

If none of them works, the **Wi-Fi settings** screen opens. You can also open it any time from the save list.

- It lists the networks in range with their security and signal. A network the companion can't join is greyed out, and the screen says why.
- Choose your network, type its password on the keyboard and choose **Connect**. **Show** reveals what you typed.
- Once connected, the network is saved and joined by itself next time. **Forget network** removes it.

Good to know:

- **The password is stored as plain text** in `sd:/_nds/dswt/wifi.cfg`. Anyone with your SD card can read it. To remove it, choose **Forget network**, or delete the file on a computer.
- **WPA2 passwords** have 8 to 63 characters. Type the password itself: a raw 64-digit hex key doesn't work.
- **WEP keys** have 5 or 13 characters, or 10 or 26 hex digits.
- **Not supported:** WPA with TKIP (set the router to WPA2 with AES), and 802.1X (enterprise) networks that need a username.
- **WPA2 works only in DSi mode.** In DS mode, WPA2 networks are greyed out.

## Trading

Trading works the same as in the patched game ([Trading](Trading)):

- **Wonder Trade** offers a party Pokémon. It leaves your party and waits on the server.
- **Collect result** checks for a match. If one came in, you see a card with what you received, who sent it and **Trade completed!** It goes to the end of your party, or the first free PC slot if your party is full. Trade evolutions happen when you collect, and the Pokémon is registered in your Pokédex as caught, as in a normal trade (both species after a trade evolution). The patched Black, White, Black 2 and White 2 games do the same from their next release.
- **Cancel offer** gives your Pokémon back if nobody has matched yet.
- Greyed-out Pokémon can't be offered: an Egg, one holding Mail, one with a Ball Capsule, your last Pokémon that can battle, or an identical copy. Press A on one to see why.
- **"This game cannot hold the Pokémon you received"** means the Pokémon you were sent can't exist in your game. Your save isn't changed and the trade stays waiting on the server.

One offer at a time per save. You can turn the console off with an offer waiting and collect later.

## Friend Trade

Trade with a friend who also uses the Companion, using a short code instead of a random match.

1. Open your save and choose **Friend Trade**.
2. One player chooses **Create a code**. The Companion shows a 10-character **trade code**. Share it with your friend.
3. The other player chooses **Enter a code** and types it on the keypad (0–9 and a–f).
4. Each player chooses a Pokémon to show. **"Show this Pokémon to your friend?"** sends a preview only; nothing is traded yet.
5. Check your friend's offer and trainer, then confirm. When both confirm, the server swaps the two Pokémon at the same moment.

Good to know:

- A code works once and expires after ten minutes. **"This trade code is no longer available."** means it was used or expired; create a new one.
- Both players must choose the same **Custom** setting. If they differ, the Companion says **"Your friend chose a different Custom Trade setting."** See [Custom Pokémon](Trading#custom-pokémon).
- Both Pokémon are checked the same way as a Wonder Trade, and each must fit the other player's game.
- A lost connection or power cut during a friend trade recovers like any other trade: open the save again and the Companion finishes it.

## Trading from a Game Card

DSWT can trade straight from the Pokémon game in the console's game card slot. You don't need a ROM or a save on the SD card for this, only the SD card that holds DSWT.

1. Back up the cartridge's save with a tool such as GodMode9i or Checkpoint.
2. Insert the cartridge, then open DSWT from TWiLight Menu++ in DSi mode.
3. Choose **Select Game**, pick **Game Card** and press **A**.

Trades work as in [Trading](#trading). When DSWT writes to the cartridge, it changes only the parts of the save that differ and reads each one back to check it. Afterwards the cartridge plays normally in the game.

Cartridge trades have been tested with Platinum and White on a DSi and SoulSilver on a 3DS.

**If the power goes off or the cartridge comes out while DSWT is writing:** put the same cartridge back, with the same SD card, and open DSWT again. It keeps a record of the write in `sd:/_nds/dswt/cards/` and finishes it. Until it has finished, it shows **"Could not verify the Game Card. Retry with the same card and SD used for its last trade."** Once DSWT says it is safe to leave, the pending trade travels with the cartridge.

**If you swap cartridges while DSWT is open,** it won't use the new card for the save you had selected. It shows **"Could not read the Game Card. Reinsert it and try again."** To trade from the new card, close DSWT and open it again with that card inserted.

### Known Limits

- **Supported cartridges:** Diamond, Pearl, Platinum, HeartGold and SoulSilver in every language, and English Black, White, Black 2 and White 2. Other Gen V cartridges, and revisions DSWT doesn't recognise, show a read-only preview. Dump their save to the SD card and trade from the file instead.
- **Read-only preview:** if DSWT can't open a cartridge for trading, it shows the party as **"(read only)"** and changes nothing. This happens when the cartridge was inserted after DSWT started, when DSWT doesn't recognise it, or when its save chip isn't a type DSWT can write. Insert the cartridge before opening DSWT. `sd:/_nds/dswt/companion-log.txt` says which applies.
- **Keep the same SD card** for a cartridge between trades. Its recovery record lives on that card.

## Backups

Before it first changes a save, the companion copies it to `sd:/_nds/dswt/backups/<save name>-<8 letters and digits>/`. The letters and digits identify the save, so two saves with the same name in different folders, or a save you moved, keep their own backups.

If it can't make the backup, for example because the SD card is full, it changes nothing and shows **"Couldn't back up this save, so it was not changed."** Free some space and try again.

**Backups are for repair only.** Restoring one after a trade stops that save from trading again, because the server knows it's an older copy. Keep them in case a save is damaged, and ask in an [issue](https://github.com/Sayarinu/DSWT/issues) before restoring one.

## Moving a Save Between the Companion and the Patched Game

The companion changes a save exactly as the patched game does, so you can move a save between the two at any time, even with an offer waiting:

- **From the companion to melonDS:** copy the `.sav` to your computer and give it the patched ROM's name. Open Wonder Trade in the patched game to continue.
- **From melonDS to the companion:** copy the `.sav` to the SD card and put your ROM beside it with the same name. The companion reads game data from any copy of your ROM, patched or not.

Always move the newest copy and stop using the old one. Two copies of the same save that both trade can't both continue: the one that trades second gets its Pokémon back, and an older copy stops trading for good.

You can also play the save in the unmodified game between visits to the companion. The companion catches up with whatever you did when you open the save again. In Black, White, Black 2 and White 2 that includes a Pokémon you received and then moved to the Battle Box.

## If the Power Goes Off

Every step of a trade is saved, so a cut during a trade recovers the next time you open the save in the companion or the patched game. Still, wait for **"Saving and contacting the Wonder Trade server... Do not turn off the power."** to finish before you switch off.

Some cases the companion can't sort out by itself, all only after a cut and then playing the save in the **unmodified** game before the companion finishes:

- If the power went off while a Pokémon was being put into your save (one you collected, or an offer coming back) and you then saved in the unmodified game, the companion never adds it again, just like the patched game. It can't tell whether it never arrived or you released it, traded it away or moved it, and it will never give you the same Pokémon twice. If it did arrive, the companion finds it wherever it is now (party, PC, or the Battle Box in Black, White, Black 2 and White 2), even if it has levelled up or evolved. If the power went off before it reached your save, that Pokémon is lost.
- If that Pokémon is in the Day Care, at the GTS, on a Pokéwalker walk, in the Dream World or fused with the DNA Splicers, the companion changes nothing and waits until you take it back out in the unmodified game.
- If two Pokémon in your save share the same ID (some special Pokémon, such as N's Pokémon in Black 2 and White 2, all do), the companion won't guess which one is new. It changes nothing and the trade stays pending; ask in an [issue](https://github.com/Sayarinu/DSWT/issues).
- If you'd just offered a Pokémon and the companion was interrupted before sending it, and you then trained it, moved it, released it or traded it away in the unmodified game, the companion checks the save's history. When that shows the Pokémon never left your save for the offer, the companion cancels the unsent offer on the server and leaves the Pokémon wherever you put it. When it can't show that, it changes nothing and the trade stays pending.

If the companion was interrupted while making an offer, open the save in the **companion** again before the patched game: the patched game shows its recovery screen and changes nothing until the companion has finished. Otherwise, open the save in the companion or the patched game first after a cut, and all of these are avoided.

## Support Codes

Errors show a **Support code**. The companion uses these of its own:

| Code | Meaning | What to do |
|---|---|---|
| -20 | No saved connection worked | Check the network is in range, then choose **Wi-Fi settings** and join it |
| -21 | Wi-Fi didn't start | Check wireless communication is turned on, then restart the companion |
| -22 | The companion was busy | Choose **Retry** |
| -23 | The save couldn't be read back after a change | Restart the companion and open the save again. If it keeps happening, open an issue |
| -24 | Randomness for the connection couldn't start | Restart the companion |
| -25 | The network wasn't found | Move closer to it, or check its name |
| -26 | The network refused to connect, most often a wrong password | Check the password and try again |
| -27 | Joined the network, but it gave no IP address | Check the router's DHCP settings |
| -28 | The network didn't answer in time | Move closer to it and try again |
| -29 | The saved network couldn't be deleted from the SD card | Unlock the SD card and choose **Retry**, or delete `_nds/dswt/wifi.cfg` on a computer |
| -41 | This save is an older copy of one that has traded since, such as a restored backup | It can't trade again. Go back to your newest copy |
| -42 | This save is registered with a different Wonder Trade server | It can't trade here. Use the save with the build it was registered with |
| -90 | The backup failed, so nothing was changed | Free space on the SD card and try again |

Other codes are shared with the patched game: -15 and -30 to -34 are a problem with the connection or this save's trade record, and codes below -100 come from the server or a save step. Choose **Retry**; your Pokémon and your place are kept. If it keeps happening, note the code and [open an issue](https://github.com/Sayarinu/DSWT/issues).

## Troubleshooting

| Problem | What to do |
|---|---|
| **"No saves found."** | Check your saves are in one of the folders under [Install](#install) and are 512 KiB. |
| **"ROM not found"** or **"Matching ROM not found"** | Put the ROM beside the save with the same name, `X.nds` for `X.sav`. |
| **"This save holds a downloaded musical."** | Black, White, Black 2 and White 2 only: the companion won't trade from this save, so it isn't changed. See [First run](#first-run). |
| **"This save can't be used here."** | The file isn't a save the companion can read. `sd:/_nds/dswt/companion-log.txt` says why. |
| **WPA2 networks are greyed out** | Start the companion in DSi mode (TWiLight Menu++ → **Y** → **Run in: DSi mode**). |
| **"This network uses WPA (TKIP)"** | Set the router to WPA2 (AES), or use a phone hotspot. |
| **Connecting takes a long time** | The console's saved connections can take up to 90 seconds. Join your network once in **Wi-Fi settings**; next time it's tried first. |
| **"Trade recovery required"** | Choose **Connect and retry**. |
| **"Could not read the Game Card."** | Reinsert the cartridge firmly and try again. If you swapped cartridges, close DSWT and open it again with the new one inserted. |
| **"Could not verify the Game Card."** | A write to this cartridge didn't finish. Reinsert the same cartridge with the SD card used for its last trade and try again. See [Trading from a game card](#trading-from-a-game-card). |
| **The cartridge's party says "(read only)"** | Close DSWT, insert the cartridge, then open DSWT again. See [Known limits](#known-limits). |
| Anything else | Note the support code and [open an issue](https://github.com/Sayarinu/DSWT/issues). Attach `sd:/_nds/dswt/companion-log.txt`: it never holds your password, network name or save credentials. |

The patched game's [Troubleshooting](Troubleshooting) page applies too: don't restore old copies of a save to get around an error.
