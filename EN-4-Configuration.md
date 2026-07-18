# 4 Configuration File

<p><strong><a href="4-Configuration">中文版本</a></strong> <span style="opacity:.55">|</span> <span style="opacity:.65">English version</span></p>

Config file path: `config/teleport_commands.json`

This page explains config structure and what common fields control. For daily online tuning, admin commands are usually enough. Come back here when you need batch edits, generated output checks, or detailed config troubleshooting.

## Current Structure

```json
{
  "version": 3,
  "debugEnabled": false,
  "teleporting": {
    "delay": 0,
    "cooldown": 3,
    "preloadEnabled": false,
    "preloadRadiusChunks": 1,
    "defaultSafetyCheck": false,
    "teleportEffects": true,
    "restoreRotation": true
  },
  "back": {
    "enabled": true,
    "deleteAfterTeleport": true
  },
  "home": {
    "enabled": true,
    "playerMaximum": 10,
    "deleteInvalid": false,
    "temporaryHomeTtlSeconds": 604800,
    "sharedHomeMaximum": 1,
    "sharedHomeBroadcastCooldownSeconds": 60
  },
  "tpa": {
    "enabled": true,
    "requestExpireTime": 120
  },
  "warp": {
    "enabled": true,
    "maximum": 0,
    "deleteInvalid": false
  },
  "worldSpawn": {
    "enabled": true,
    "world_id": "minecraft:overworld"
  },
  "rtp": {
    "enabled": true,
    "maxRadius": 32,
    "minRadius": 4
  },
  "wild": {
    "enabled": true,
    "minRadius": 512,
    "maxRadius": 4096
  },
  "xaero": {
    "enabled": true,
    "syncIntervalSeconds": 10,
    "persistWaypointSets": true,
    "warpSetName": "Default",
    "homeSetName": "Default"
  },
  "storage": {
    "autoSaveIntervalSeconds": 15
  }
}
```

## Field Notes

### Root

`debugEnabled`: controls extra debug log output. It is disabled by default. Use `/tpc debug true` while troubleshooting and `/tpc debug false` afterwards.

### `teleporting`

This section acts as global teleport behavior for most command paths.

`teleporting.delay`: seconds between command execution and actual teleport. Shared globally by `/home`, `/sharedhome`, `/warp`, `/back`, `/worldspawn`, `/rtp`, and `/wild`. `0` means no wait.

`teleporting.cooldown`: cooldown after a completed teleport before next teleport can be initiated. Also global. `0` disables cooldown.

`teleporting.preloadEnabled`: whether destination chunks should be briefly preloaded before final teleport execution. Known-target teleport safety checks depend on this option. To avoid concurrent safety checks reading non-preloaded areas and triggering extra chunk loading that may cause deadlock, safe-landing search for `home`, `sharedhome`, `warp`, `back`, and `worldspawn` does not run when `preloadEnabled=false`.

`teleporting.preloadRadiusChunks`: square chunk radius used when preload is enabled. The valid range is `0` to `3`; `0` means only the destination chunk is preloaded, and larger config values are normalized to `3` during loading.

`teleporting.defaultSafetyCheck`: default target-teleport safety behavior when no explicit `<disableSafetyCheck>` argument is provided. Target teleport safety checks only run when `teleporting.preloadEnabled=true`; if target preloading is disabled, known-target teleports such as home, sharedhome, warp, back, and worldspawn use the original target directly. RTP and Wild use their own destination safety logic and are not affected by this option.

`teleporting.teleportEffects`: whether to play particle effects and enderman sound on teleport.

`teleporting.restoreRotation`: whether teleports to homes, warps, or back records with saved orientation restore their yaw and pitch. Enabled by default.

### `back`

Controls `/back` availability and death-record retention behavior.

`back.enabled`: module switch for `/back`.  
`back.deleteAfterTeleport`: whether to delete death record after successful `/back`. The current default is `true`.

### `home`

Controls personal home system.

`home.enabled`: module switch for home commands, including shared-home commands, `updatehome`, paged lists, and related map-visibility operations.
`home.playerMaximum`: maximum homes per player.  
`home.temporaryHomeTtlSeconds`: lifetime of temporary homes (`/tmphome`) in seconds, after which they are cleaned automatically. Default is `604800` (7 days).  
`home.sharedHomeMaximum`: maximum shared homes one player may publish at the same time. Default and minimum are both `1`. It does not limit subscriptions.
`home.sharedHomeBroadcastCooldownSeconds`: minimum interval between broadcasts by one player. Default is `60` seconds and minimum is `10`.
`home.deleteInvalid`: whether an invalid home is deleted when a `/home`-style teleport finds that its target world is unavailable. Storage loading preserves homes even if a dimension is not available yet.

### `tpa`

Controls teleport-request workflow.

`tpa.enabled`: module switch for TPA commands.  
`tpa.requestExpireTime`: request lifetime in seconds.

### `warp`

Controls global shared warp system.

`warp.enabled`: module switch for player/admin warp commands, including `updatewarp`, map visibility operations, and `/gwarpmap`.  
`warp.maximum`: max global warp count (`0` means unlimited).  
`warp.deleteInvalid`: whether an invalid warp is deleted when a `/warp`-style teleport finds that its target world is unavailable. Storage loading preserves warps even if a dimension is not available yet.

### `worldSpawn`

Controls `/worldspawn`.

`worldSpawn.enabled`: module switch.  
`worldSpawn.world_id`: target dimension ID for worldspawn teleport.

### `rtp`

Controls short-range random teleport `/rtp` only.

`rtp.enabled`: RTP module switch. Disabling it does not disable the independent `/wild` module.
`rtp.maxRadius`: maximum search radius for random teleport.  
`rtp.minRadius`: minimum search radius. Both should be at least `1`.

### `wild`

Controls the independent long-range `/wild` teleport.

`wild.enabled`: Wild module switch.
`wild.minRadius`: minimum search radius; default `512`, minimum `128`.
`wild.maxRadius`: maximum search radius; default `4096`, maximum `30000000`. Minimum is never kept above maximum.

Wild loads distant candidate chunks in bounded batches and checks surface destinations. It does not reuse RTP radius settings, candidate search, or execution scheduling.

### `xaero`

Controls map integration behavior. The config file field remains named `xaero` for backward compatibility; the runtime admin module name is `integration`.

`xaero.enabled`: global map-integration switch. Disabling it stops Xaero/JourneyMap waypoint sync and clears the marker set published by this mod to BlueMap.

`xaero.syncIntervalSeconds`: server-side update interval for changed client waypoint snapshots and BlueMap warp markers. Larger values display changes more slowly; smaller values check and update more frequently. The current minimum is `1` second. Client request throttling is handled separately.

`xaero.persistWaypointSets`: whether synced waypoint groups should be persisted in client map mods that support this setting. It does not affect BlueMap.

`xaero.warpSetName` / `xaero.homeSetName`: display names for supported client waypoint groups. BlueMap always uses its `Warps` marker set and is not renamed by these values. The current default is `Default`.

If an older config still uses a blank value, `default`, `current`, or the legacy `TeleportCommands Warps` / `TeleportCommands Homes` names, config loading normalizes it back to `Default`. This keeps older configs compatible and avoids inconsistent grouping behavior caused by historical naming.

### `storage`

Controls the autosave rhythm for storage data.

`storage.autoSaveIntervalSeconds`: maximum interval between autosaves after runtime data has been marked dirty. It does not change command semantics directly, but it does affect how often in-memory changes are flushed to disk. The current implementation clamps this value between `1` and `300` seconds.

## Command Behavior and Config Impact

Use this table to quickly check which common commands are affected by global teleport settings. Exact permission behavior still depends on server permission setup and command registration.

| Command type | Sender | delay/cooldown | Safety behavior | Notes |
| --- | --- | --- | --- | --- |
| `/home`, `/sharedhome`, `/warp`, `/back`, `/worldspawn` | Player | Affected | Controlled by both `defaultSafetyCheck` and `preloadEnabled` | `<disableSafetyCheck>` only affects this known-target teleport group |
| `/rtp` | Player | Affected | Uses RTP-specific safety checks | Not affected by `defaultSafetyCheck` or target preloading |
| `/wild` | Player | Affected | Uses Wild-specific chunk loading and surface safety checks | Not affected by target preload, RTP radius, or default safety settings |
| `/tpa`, `/tpahere`, `/tpaaccept` | Player | Affected during accepted execution | Does not use known-target safety search | Request, accept, and expiration are managed by TPA module |
| `/sethome`, `/delhome`, `/renamehome`, `/updatehome`, `/defaulthome` | Player | Not applicable | Not applicable | Data management commands; they do not directly teleport |
| `/setwarp`, `/delwarp`, `/renamewarp`, `/updatewarp`, `/gwarpmap` | Admin | Not applicable | Not applicable | Public warp management commands |
| `/tpc ...` | Admin or console | Not applicable | Not applicable | Module, config, and debug-log administration |

## Tuning Recommendations

Usually safe to adjust:

- `teleporting.delay`
- `teleporting.cooldown`
- `home.playerMaximum`
- `home.temporaryHomeTtlSeconds`
- `home.sharedHomeMaximum`
- `home.sharedHomeBroadcastCooldownSeconds`
- `tpa.requestExpireTime`
- `warp.maximum`

Adjust carefully:

- `teleporting.preloadEnabled`: keeps target chunks available before known-target teleport execution. It may improve landing experience, but adds extra work and affects safety checks.
- `teleporting.preloadRadiusChunks`: larger radius holds more chunks. Avoid increasing it without a concrete reason.
- `teleporting.defaultSafetyCheck`: only the default behavior. Players can still override a single teleport with the `<disableSafetyCheck>` argument. Known-target safety search only runs when `preloadEnabled=true`.
- `rtp.maxRadius`: capped at `128`; do not increase random range blindly just to make RTP “more random”.
- `wild.minRadius` / `wild.maxRadius`: control the long-range chunk selection area. A larger radius does not increase candidates per operation, but it can move exploration into farther, not-yet-generated regions.
- `xaero.syncIntervalSeconds`: smaller values sync more frequently; the current minimum is `1` second. Avoid setting it very low unless there is an actual sync-delay problem.
- `storage.autoSaveIntervalSeconds`: too small increases save frequency; too large delays dirty-data flushes.

## How Changes Take Effect

When changed via admin commands, config is saved immediately.  
If you edit file manually, run `/tpc reload` to apply.
