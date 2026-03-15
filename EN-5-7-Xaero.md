# Xaero Integration Module

<p><strong><a href="5-7-Xaero">中文版本</a></strong> <span style="opacity:.55">|</span> <span style="opacity:.65">English version</span></p>

## Function

This module syncs server-side `warp` data and each player’s `home` data into Xaero waypoint sets. Existing teleport commands remain unchanged; this mainly adds more direct map visibility and usage.

## Admin Commands

```bash
/tpc enable xaero
/tpc disable xaero
/tpc config xaero syncIntervalSeconds <seconds>
```

## Configuration

This config group controls the global switch, sync interval, persistence behavior, and display names for warp/home sets. Current config shape:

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

Runtime flow is straightforward. After player joins, client requests sync once; first time opening Xaero world map also triggers sync. Server tracks Xaero-capable players, then continues periodic sync by `syncIntervalSeconds`, so this value directly affects visible refresh rhythm on the server side.

Synced content comes from existing server `warp` and `home` data. Disabling sync does not necessarily clear local waypoint cache immediately, which matters when troubleshooting display behavior.

By default, both `warpSetName` and `homeSetName` use `Default`, which means the sync writes into Xaero's default waypoint set. If an older config still contains `TeleportCommands Warps`, `TeleportCommands Homes`, `default`, `current`, or a blank value, it is normalized back to `Default` during config load.

Focus on these points:

- `syncIntervalSeconds` directly controls server-side periodic sync rhythm.
- `Default` means Xaero's default waypoint set, and legacy equivalent values are normalized automatically during load.
- Sync content originates from server-side `warp` and `home`.
- After disabling sync, previously visible local waypoints may not disappear immediately.

