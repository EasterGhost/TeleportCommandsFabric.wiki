# WorldSpawn Module

<p><strong><a href="5-5-WorldSpawn">中文版本</a></strong> <span style="opacity:.55">|</span> <span style="opacity:.65">English version</span></p>

## Function

This module teleports players to the spawn point of the world configured in settings.

It is useful as a unified return point or default gathering point, especially on multi-dimension servers where `worldspawn` should always target a specific world.

## Typical Usage

Useful when the server does not want players to return to "current-dimension spawn", but to a fixed configured world.

## Commands

```bash
/worldspawn
/worldspawn <disableSafetyCheck>
/tpc config worldspawn world <worldId>
```

## Related Config

Mainly related: `worldSpawn.enabled`, `worldSpawn.world_id`, `teleporting.delay`, `teleporting.cooldown`, `teleporting.preloadEnabled`, and `teleporting.defaultSafetyCheck`.

## Behavior Notes

If target dimension does not exist, teleport fails. Command parameters can choose whether to skip safety checks.

Whether the system tries to find a safer landing point depends on `teleporting.defaultSafetyCheck` and `teleporting.preloadEnabled`. By default, both are disabled, so `/worldspawn` uses the target world spawn directly. If target preloading and default safety checks are enabled, the system first tries to find a nearby safe landing point. Actual teleport execution still follows global delay/cooldown.

## Important Caveats

This module depends on correct `worldSpawn.world_id`. If players are sent to an unexpected world, the problem is usually target dimension config, not command parsing itself.

