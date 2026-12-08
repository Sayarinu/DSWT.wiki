Every step of a trade is saved, so an interrupted trade picks up where it left off.

## Common Problems

| Problem | What to do |
|---|---|
| A connection error | Choose **Retry**. Your Pokémon and your place are kept. A trade can wait a few seconds while the server secures it, and longer if the server is down. |
| The game closed or crashed during a trade | Start the game normally. It finishes what it can on its own, and anything that needs the server finishes the next time you open Wonder Trade. You can play and save as usual in the meantime. |
| "Trade recovery required" at startup | The game found a step it can't finish safely by itself. Choose **Connect and retry**. |
| "The save file is corrupted. The previous save file will be loaded." | The game's normal message after a save was cut off. Continue; Wonder Trade checks your trade on its own. |
| "Your result is kept pending. Make space…" | Your party and PC are full. Make space, then collect again. |
| Support code -41 | This save is an older copy of one that has traded since, for example a restored backup or savestate. It can't use Wonder Trade again. Choose **Exit** or press B to keep playing, or go back to your newest save. |
| Support code -42 | This save is registered with a different Wonder Trade server, for example one used with another build of the game. It can't trade here. Choose **Exit** or press B to keep playing. |
| Error -52000 on melonDS | Quit melonDS completely and open it again. |
| Any other error | Note the support code and [open an issue](https://github.com/Sayarinu/DSWT/issues). |

Using the DS Companion on a DSi or 3DS? Its Wi-Fi, backup and support codes are on the **[DS Companion](DS-Companion#troubleshooting)** page.

## Keep Your Save Safe

- **Don't** restore an old save, load a savestate or copy a save to get around an error. The server tracks each save's progress, so an older copy stops at verification and can lose its pending trade.
- **Let the game finish saving** and close melonDS normally. On a normal emulator, a crash before the save reaches your disk can put your save behind the server, which can lose or duplicate a Pokémon.
- **Backups made before your first Wonder Trade** join as a different player.
- Patching only changes the ROM. Keep your save, and any recovery files beside it, together.
