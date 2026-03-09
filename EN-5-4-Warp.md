# Warp Module

<p><strong><a href="5-4-Warp">中文版本</a></strong> <span style="opacity:.55">|</span> <span style="opacity:.65">English version</span></p>

## Function

This module provides server-wide shared `warp` points, maintained by admins and used directly by players.

It fits repeated-access public destinations such as cities, market areas, event zones, or shared infrastructure. Compared to `home`, `warp` is public infrastructure rather than private points.

## Typical Usage

When a server wants a stable public teleport network, `warp` is usually the best fit.

## Commands

```bash
/warp <name>
/warps
/setwarp <name>
/delwarp <name>
/renamewarp <name> <newName>
```

## Related Config

Mainly related: `warp.enabled`, `warp.maximum`, `warp.deleteInvalid`, `teleporting.delay`, `teleporting.cooldown`.

## Behavior Notes

`warp.maximum=0` means unlimited warps. `/setwarp`, `/delwarp`, and `/renamewarp` are admin maintenance commands. With `warp.deleteInvalid=true`, invalid warps are auto-cleaned during storage load.

When players run `/warp`, global delay/cooldown still applies. This module includes teleport behavior and content lifecycle (naming, rename, delete, invalid cleanup).

## Important Caveats

If players report a warp "not found", distinguish between name mismatch and invalid dimension target. With `warp.deleteInvalid` enabled, invalid entries are usually removed on load.

