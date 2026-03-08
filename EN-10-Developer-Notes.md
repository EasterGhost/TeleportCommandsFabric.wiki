# 10 Developer Notes

## Code Entry Points

Main entry locations:

- Server init: `TeleportCommands.java`
- Command registration: `commands/` and `commands/admin/`
- Config management: `storage/ConfigManager.java`
- Persistent storage: `storage/StorageManager.java`
- Xaero server logic: `xaero/XaeroSyncServer.java`
- Xaero client logic: `client/XaeroSyncClient.java`

## Current Admin Command Status

The repository currently contains a refactored admin command implementation under `commands/admin/`. The older `commands/Admin.java` still exists. This wiki follows current mainline behavior and command surface, and does not expand old internal details.

## Documentation Maintenance Advice

When adding commands, update [3 Commands and Configuration](EN-3-Commands).  
When adding config fields, update [4 Configuration File](EN-4-Configuration).  
When introducing new modules, add module pages and also update [5 Module Details](EN-5-Module-Details) and sidebar navigation.

Chinese version: [10-Developer-Notes](10-Developer-Notes)
