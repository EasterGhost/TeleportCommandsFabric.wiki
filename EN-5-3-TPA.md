# TPA Module

<p><strong><a href="5-3-TPA">中文版本</a></strong> <span style="opacity:.55">|</span> <span style="opacity:.65">English version</span></p>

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
/tpaaccept <player> <requestId>
/tpadeny <player>
/tpadeny <player> <requestId>
```

## Related Config

Mainly related: `tpa.enabled`, `tpa.requestExpireTime`, `teleporting.delay`, `teleporting.cooldown`.

## Behavior Notes

Requests expire automatically after timeout. Actual teleport execution still follows global delay/cooldown.

This module separates "request accepted" and "teleport executed" into different steps. Accepting a request does not guarantee immediate teleport.

## Important Caveats

If players report "request accepted but no immediate teleport", this is usually expected behavior (global delay/cooldown), not an error. Check `tpa.requestExpireTime` together with global `teleporting` config.

