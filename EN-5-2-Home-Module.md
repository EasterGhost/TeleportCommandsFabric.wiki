# Home Module

<p><strong><a href="5-2-Home-Module">中文版本</a></strong> <span style="opacity:.55">|</span> <span style="opacity:.65">English version</span></p>

## Function

This module provides each player with a personal `home` list and supports a default home.

Unlike `warp`, `home` is fully per-player data. Each player only sees and manages their own homes.

## Typical Usage

If the server supports long-term fixed locations such as bases, farms, shops, or outposts, `home` is usually one of the highest-frequency features. Default home also makes return-to-base more convenient.

## Commands

```bash
/sethome <name>
/tmphome <name>
/home
/home <name>
/delhome <name>
/renamehome <name> <newName>
/updatehome <name>
/defaulthome <name>
/homes
/homes <page>
/homes <dimension>
/homes <page> <dimension>
/maphome <name> <true|false>
```

## Related Config

Mainly related: `home.enabled`, `home.playerMaximum`, `home.temporaryHomeTtlSeconds`, `home.deleteInvalid`, `teleporting.delay`, `teleporting.cooldown`, `teleporting.preloadEnabled`, `teleporting.defaultSafetyCheck`.

## Behavior Notes

When `/home` is called without a name, default home is used. `home.playerMaximum` limits how many homes one player can store. With `home.deleteInvalid=true`, an invalid home is deleted if a home teleport finds that its target world is unavailable. Storage loading preserves homes even if a dimension is not available yet.

Beyond teleport itself, this module includes complete management operations: rename, delete, default assignment, updating an existing home to the current location, and paginated list display with filtering and sorting. The dimension filter accepts raw world ids such as `minecraft:overworld`, plus the short aliases `overworld`, `nether`, and `end`. Actual teleport execution still follows global `delay` and `cooldown`. The default target safety behavior is controlled by `teleporting.defaultSafetyCheck`, but target safety checks only run when target preloading is enabled.

If map integration is enabled, `/maphome <name> <true|false>` can also control whether one specific home remains visible on the current player's own map. This does not delete the home and does not affect other players.

## Important Caveats

If default home is not set, `/home` without argument does not auto-pick one. Also, when a home dimension becomes invalid, whether it is auto-removed during a teleport attempt depends on `home.deleteInvalid`.

