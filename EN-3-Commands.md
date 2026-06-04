# 3 Commands and Configuration

<p><strong><a href="3-Commands">中文版本</a></strong> <span style="opacity:.55">|</span> <span style="opacity:.65">English version</span></p>

This page is mainly for quick command lookup. Players mostly use teleport and personal-management commands. Administrators can additionally use `/tpc` for module and config control.

## Player Teleport Commands

```bash
/back
/back <disableSafetyCheck>
/back death
/back death <disableSafetyCheck>
/back tp
/back tp <disableSafetyCheck>
/home
/home <name>
/warp <name>
/worldspawn
/worldspawn <disableSafetyCheck>
/rtp
/wild
```

`/back` defaults to the latest death location and can also be written explicitly as `/back death`. `/back tp` returns to the location recorded before the most recent TeleportCommands-driven teleport. With `true`, safety checks are skipped; this is usually only needed when no safe nearby landing point is found.

`/home` teleports to the player’s home. Without a name, it tries the default home first. With a name, it goes to that specific home.

`/warp` teleports to a global warp point, assuming admins have created that warp.

`/worldspawn` teleports to the configured world spawn target. Similar to `/back`, it supports a parameter to skip safety checks.

`/rtp` and `/wild` are two entry points for the same feature: search for a safe random location within allowed range.

Examples:

```bash
/back               # return to death location
/home base          # teleport to home "base"
/warp market        # teleport to public warp "market"
/worldspawn true    # force teleport to worldspawn, skip safety check
/rtp                # random teleport once
```

## Player Management Commands

```bash
/sethome <name>
/tmphome <name>
/delhome <name>
/renamehome <name> <newName>
/updatehome <name>
/defaulthome <name>
/homes
/homes <page>
/homes <dimension>
/homes <page> <dimension>
/warps
/warps <page>
/warps <dimension>
/warps <page> <dimension>
```

These commands are mainly for personal home management and listing available server warps.

`/sethome` creates a new home at current location.  
`/tmphome` creates a temporary home that is automatically removed after a set time (default 7 days).  
`/delhome`, `/renamehome`, and `/updatehome` delete, rename, or move an existing home to the current position.  
`/defaulthome` sets which home `/home` should use by default when no argument is provided.  
`/homes` lists current player homes and supports both page selection and dimension filtering.  
`/warps` lists currently available global warps and also supports page selection and dimension filtering.
For the dimension argument, you can use a raw world id such as `minecraft:overworld`, or the short aliases `overworld`, `nether`, and `end`.

Examples:

```bash
/sethome base
/sethome mine
/tmphome temp
/updatehome base
/defaulthome base
/renamehome mine cave
/homes 2
/warps 2 filter prefix a
```

## TPA Commands

```bash
/tpa <player>
/tpahere <player>
/tpaaccept <player>
/tpaaccept <player> <requestId>
/tpadeny <player>
/tpadeny <player> <requestId>
```

These commands handle request/response teleport flow between players.

`/tpa <player>` means you want to teleport to them.  
`/tpahere <player>` means you request them to teleport to you.  
`/tpaaccept` and `/tpadeny` always target a player first, and can optionally include a `requestId` to disambiguate multiple pending requests from the same player.

Examples:

```bash
/tpa Steve
/tpahere Alex
/tpaaccept Steve
/tpadeny Alex
```

## Administrator Commands

```bash
/tpc help
/tpc reload
/tpc enable <module>
/tpc disable <module>
```

This group is for help, reload, and module toggling. These operate at server scope, not per-player data.

`/tpc help` shows administrator command help.
`/tpc reload` reloads the config file.
`/tpc enable` and `/tpc disable` control whether individual modules are available.

Examples:

```bash
/tpc disable tpa
/tpc enable xaero
/tpc reload
```

## Runtime Configuration Commands

```bash
/tpc config teleporting delay <seconds>
/tpc config teleporting cooldown <seconds>
/tpc config back deleteAfterTeleport <true|false>
/tpc config home max <count>
/tpc config home deleteInvalid <true|false>
/tpc config tpa expireTime <seconds>
/tpc config warp max <count>
/tpc config warp deleteInvalid <true|false>
/tpc config worldspawn world <worldId>
/tpc config rtp minRadius <blocks>
/tpc config rtp maxRadius <blocks>
/tpc config xaero syncIntervalSeconds <seconds>
```

These commands update runtime values and write back to config file. For most daily adjustments, they are more convenient than manual JSON edits.

`teleporting` covers global delay and cooldown.
`back`, `home`, `tpa`, `warp`, `worldspawn`, `rtp`, and `xaero` each cover the most commonly used parameters for their respective modules.

Examples:

```bash
/tpc config teleporting delay 3
/tpc config teleporting cooldown 10
/tpc config home max 5
/tpc config rtp maxRadius 100
/tpc config rtp minRadius 10
/tpc config xaero syncIntervalSeconds 10
```

## Warp Management Commands

```bash
/setwarp <name>
/delwarp <name>
/renamewarp <name> <newName>
/updatewarp <name>
```

These are admin-facing content management commands for global warp entries. They are not under the `/tpc` sub-tree — they are content management commands, not system configuration commands.

`/setwarp` saves the current location as a new public warp.
`/delwarp` deletes an existing public warp.
`/renamewarp` renames an existing warp.
`/updatewarp` keeps the name and moves the warp to the current position.

Examples:

```bash
/setwarp market
/updatewarp market
/renamewarp market shop
/delwarp shop
```

## Xaero Map Visibility Commands

```bash
/maphome <name> <true|false>
/mapwarp <name> <true|false>
/gwarpmap
/gwarpmap <name> <true|false>
```

`/maphome` controls whether a synced home remains visible on the current player's Xaero map.  
`/mapwarp` does the same for a synced warp on the current player's map.  
`/gwarpmap` lists and changes global map visibility for warps, which controls whether a warp should continue to sync as a public waypoint.

Examples:

```bash
/maphome base false
/mapwarp market false
/gwarpmap
/gwarpmap market true
```

## Notes

If a command exists but is unavailable at runtime, check whether its module is disabled.  
If command appears to execute but teleport does not happen immediately, check global `delay` and `cooldown`.  
For deeper behavior (default home logic, death record lifetime, random teleport failure causes), continue to [5 Module Details](EN-5-Module-Details).

