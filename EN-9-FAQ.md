# 9 FAQ

<p><strong><a href="9-FAQ">中文版本</a></strong> <span style="opacity:.55">|</span> <span style="opacity:.65">English version</span></p>

## Is this a pure server-side mod?

Core features can run server-side only. If clients also install the mod, user experience is more complete and can integrate further with Xaero.

## How do I enable/disable a module?

```bash
/teleportcommands enable/disable <module>
```

Currently available module names:

- `back`
- `home`
- `tpa`
- `warp`
- `worldspawn`
- `rtp`
- `xaero`

## What does `warp.maximum=0` mean?

It means no limit on total global warp count.

## What does `xaero.syncIntervalSeconds=0` mean?

It disables periodic server-side sync. Under current implementation, request throttling falls back to an internal minimal interval.

