# 7 Data and Storage

<p><strong><a href="7-Data-and-Storage">中文版本</a></strong> <span style="opacity:.55">|</span> <span style="opacity:.65">English version</span></p>

## Config File

- Path: `config/teleport_commands.json`
- Created automatically on first startup
- Includes `version` field; checked/migrated on startup

## Persistent Data

- Path: `TeleportCommands/storage.json` under world save directory
- Contents: global `warp` and player `home`
- Created automatically on first startup

## Non-Persistent Data

- Latest death location is maintained in-memory by `DeathLocationStorage`
- `/back` death records are cleared on server restart
- Teleport cooldowns and scheduled teleports are also cleared on server startup

## Cleanup Behavior

- With `home.deleteInvalid=true`, invalid homes are cleaned on storage load
- With `warp.deleteInvalid=true`, invalid warps are cleaned on storage load
- If storage schema version is newer than supported by current mod, startup fails fast with error

