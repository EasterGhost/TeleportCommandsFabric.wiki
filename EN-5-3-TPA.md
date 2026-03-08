# TPA Module

## Function

This module handles player-to-player teleport request and response flow.

It is suitable for temporary group-up actions, such as meeting, helping new players, or fast movement during multiplayer activities.

## Typical Usage

TPA is designed for immediate needs like "I want to go to someone" or "ask someone to come here".

## Commands

```bash
/tpa <player>
/tpahere <player>
/tpaaccept <player>
/tpadeny <player>
```

## Related Config

Mainly related: `tpa.enabled`, `tpa.requestExpireTime`, `teleporting.delay`, `teleporting.cooldown`.

## Behavior Notes

Requests expire automatically after timeout. Actual teleport execution still follows global delay/cooldown.

This module separates "request accepted" and "teleport executed" into different steps. Accepting a request does not guarantee immediate teleport.

## Important Caveats

If players report "request accepted but no immediate teleport", this is usually expected behavior (global delay/cooldown), not an error. Check `tpa.requestExpireTime` together with global `teleporting` config.

Chinese version: [5-3-TPA](5-3-TPA)
