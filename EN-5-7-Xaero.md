# Map Integration Module

<p><strong><a href="5-7-Xaero">中文版本</a></strong> <span style="opacity:.55">|</span> <span style="opacity:.65">English version</span></p>

## Function

This module syncs server-side `warp` data and each player’s `home` data into supported map mods as waypoints. Existing teleport commands remain unchanged; this mainly adds more direct map visibility and usage.

The standard build currently includes Xaero and JourneyMap integrations. The core build does not include bundled map integrations.

## Related Commands

```bash
/tpc enable integration
/tpc disable integration
/tpc config integration syncIntervalSeconds <seconds>
/maphome <name> <true|false>
/mapwarp <name> <true|false>
/gwarpmap <name> <true|false>
```

## Required Client Components

Base teleport commands do not require anything on the client. Map integration only enhances the experience when the client also has the matching map environment.

Supported client setups:

- TeleportCommandsFabric client mod.
- Xaero's Minimap / Xaero's World Map.
- JourneyMap.

With server-side installation only, commands such as `home` and `warp` still work, but map waypoint display, map interaction teleporting, and synced waypoint deletion mapping are not available. If map-mod dependencies are required by the corresponding map mod, follow the launcher or log message.

## Configuration

This config group controls the global switch, sync interval, persistence behavior, and display names for warp/home sets. The config field remains named `xaero` for backward compatibility; runtime commands use the module name `integration`. Current config shape:

```json
"xaero": {
  "enabled": true,
  "syncIntervalSeconds": 10,
  "persistWaypointSets": true,
  "warpSetName": "Default",
  "homeSetName": "Default"
}
```

## Behavior Notes

Runtime flow is straightforward. After player joins, client requests sync once. Server tracks map-integration-capable players, then continues periodic sync by `syncIntervalSeconds`, so this value directly affects visible refresh rhythm on the server side.

Synced content comes from existing server `warp` and `home` data. Disabling sync does not necessarily clear local waypoint cache immediately, which matters when troubleshooting display behavior.

By default, both `warpSetName` and `homeSetName` use `Default`. If an older config still contains `TeleportCommands Warps`, `TeleportCommands Homes`, `default`, `current`, or a blank value, it is normalized back to `Default` during config load.

At this point, the module is not only about showing waypoints. For TeleportCommands-tagged waypoints, map teleport actions are routed back into the corresponding `home` / `warp` command flow whenever possible. Deleting those synced waypoints is also interpreted more like a visibility change than a server-side data deletion. Death waypoint teleport can also bridge directly into `/back death` on the supported path.

Xaero and JourneyMap organize visible waypoints differently. Xaero follows the configured set names. JourneyMap places synced warps and homes into separate TPC groups so they remain distinguishable from the player's own regular waypoints.

If you only want to hide one point on your own map, use `/maphome` or `/mapwarp`. If you are an admin and want to decide whether a warp should continue syncing as a public waypoint for everyone, use `/gwarpmap <name> <true|false>` or the admin controls in `/warps`. These represent per-player visibility and global visibility, respectively.

Focus on these points:

- `syncIntervalSeconds` directly controls server-side periodic sync rhythm.
- `Default` is the default group name, and legacy equivalent values are normalized automatically during load.
- Sync content originates from server-side `warp` and `home`.
- `maphome` / `mapwarp` affect the current player's own map visibility, while `gwarpmap` affects global warp waypoint visibility.
- After disabling sync, previously visible local waypoints may not disappear immediately.

## Experience Comparison by Client Setup

Server-side teleport commands work regardless of client mods installed. The table below compares client-side experience.

| Scenario | No Client Mod | Client Mod Only | Client Mod + Supported Map Mod |
| --- | --- | --- | --- |
| Home and warp teleport | Stable via `/home`, `/warp` | Same | Same, plus waypoints visible on map |
| Command execution feel | Standard vanilla flow | Smoother sending for some clickable commands | Same as middle |
| Point awareness | Relies on command names and chat hints | Still command-driven | Map helps quickly recognize point relationships |
| Daily travel | Often requires re-querying or memorizing names | Command operations smoother | Map targeting more direct, round-trip more efficient |
| Troubleshooting scope | Focus on server commands and config | Also confirm client mod is loaded | Also check map mod install, `integration` module switch, and `syncIntervalSeconds` |

If you prefer pure commands, skip the client mod. If you want smoother command operation, install the client mod. If you also want waypoint visualization and map integration, use the full combination with a supported map mod.
