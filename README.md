# ASE-TransferBufferGuard

Mitigates the Outgoing Reliable Buffer Overflow crash on server transfer by capping engram count, and optionally handling item overflow via ARK's native tribute-upload system.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).
- [`release-pve`](release-pve): the PvE cluster's copy of the configs.

## How it works
**Commands**
- `TransferBufferGuard.Reload` (console, admin)
- `TransferBufferGuard.Reload` (RCON, admin)

**Main settings** (all in `config.json`, explained in `config-commented.jsonc`)
- `MaxEngramCount`: Maximum engrams a character is allowed to have unlocked. Blocks new unlocks once a character hits this cap; never touches existing engrams. Community reports of the "Outgoing Reliable Buffer Overflow" transfer crash...
- `LogBlockedAttempts`: Log every time an unlock is blocked for being over the cap.
- `WarnOnOverCapLogin`: On login, warn in the log if this character is already over the cap (e.g. from before this plugin was installed, or an admin force-unlock). They're still at risk of the buffer overflow crash on their next transfer.
- `EnableTempEngramRemoval`: The temporary-removal-and-restore behavior this used to enable on logout is PERMANENTLY DISABLED in source - it required calling UClass::GetPathName() to identify an engram's class for saving across a transfer, and...
- `ItemUploadsAndOverflowProtection`: Item-side counterpart to the engram cap, using ARK's own native tribute-upload system (the same one behind vanilla "Upload" in a tribute terminal) so item quality/stats/durability are preserved exactly.
- `MaxInventoryItemCount`: General inventory item-count cap. When AutoUploadOnTransfer is on, items beyond this count are automatically uploaded on logout the same way overflow protection does.
- `DownloadDelay`: Seconds after respawning (not after connecting - see AutoDownloadOnLogin) before an auto-download is delivered.
- `ItemsExpireAfterMinutes`: Manual fallback expiration threshold in minutes, used only when UseServerTributeItemExpiration is false. Informational only - this plugin never destroys items on its own regardless of this value; it only affects the...
- `UseServerTributeItemExpiration`: When true (recommended), the "may have expired" download warning reads this server's own live AShooterGameMode .TributeItemExpirationSeconds (the real GameUserSettings.ini ARK Data expiration setting) instead of...
- `CommandText`: Chat command that removes every eligible item from the player's inventory (shop-sell style - see IsSafeToUpload() in source; not a configured list of item classes) and stores it, so it survives a transfer instead of...
- `CommandText2`: Chat command that retrieves anything currently sitting in tribute storage - whatever was uploaded via the command above, plus anything auto-uploaded by overflow protection.
- `RequireTributeTerminal`: When true (this server's setting), /upload and /download only work after the player has recently opened a tribute terminal (Obelisk/Supply Drop/Transmitter/Mission Terminal) - see TributeTerminalGraceSeconds for how...

The `release-pve` folder holds the PvE cluster's copy.

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/TransferBufferGuard/` and run `plugins.load TransferBufferGuard` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
