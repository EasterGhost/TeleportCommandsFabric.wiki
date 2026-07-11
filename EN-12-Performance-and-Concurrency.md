# 12 Performance and Concurrency

<p><strong><a href="12-Performance-and-Concurrency">中文版本</a></strong> <span style="opacity:.55">|</span> <span style="opacity:.65">English version</span></p>

This page explains how the current version behaves under high teleport load. It is not a tuning manual, but it helps administrators understand which settings affect server cost.

## Basic Principle

Minecraft server world logic is centered around the main thread. This mod moves suitable work off the main thread where practical, but actual teleport execution, key world-state access, and player-facing result delivery still need to respect Minecraft threading rules.

The performance goal is not “make everything async”. It is:

- Smooth out bursty teleport load.
- Avoid unnecessary chunk loading.
- Handle high-concurrency RTP separately.
- Keep extra logs disabled by default.

## Known-Target Teleports

`home`, `warp`, `back`, and `worldspawn` are known-target teleports.

They share delay, cooldown, pending-operation management, and batching. When many players trigger teleports at once, work is batched instead of being fully processed in one tick.

If target safety checks are enabled, they read blocks around the target area, so they only run when target preloading is enabled. By default, both target preloading and default target safety checks are disabled.

## RTP

RTP has different performance characteristics from known-target teleports. It needs to search for a random safe destination, so most cost comes from candidate generation and safety checks.

Current RTP handling chooses a suitable path based on request volume:

- Normal load is processed in controlled batches.
- Large ready backlogs use parallel workers for safe-position search.

RTP uses its own safety logic and is not affected by known-target `defaultSafetyCheck` or target preloading.

## TPA

TPA requests are relatively lightweight. Once accepted, execution follows accepted-request order and still respects shared delay/cooldown rules where applicable.

Expired TPA requests do not require manual cleanup; they are cleaned automatically.

## Preload Radius

`teleporting.preloadRadiusChunks` controls target preload radius and is limited to `0` through `3`. A larger radius means more target chunks may be held for one teleport.

Recommendations:

- Small servers can usually keep the default.
- Enable preloading only when smoother landing around destinations is needed.
- Avoid unnecessarily large preload radius values.

## Debug Logs

`debugEnabled=false` is the default. Extra debug logs are intended for troubleshooting and should not be left on permanently.

Enable while debugging:

```bash
/tpc debug true
```

Disable after debugging:

```bash
/tpc debug false
```

## Admin Checklist

If teleport spikes create server pressure, check:

1. Whether target preloading is enabled.
2. Whether `preloadRadiusChunks` is too large.
3. Whether default target safety checks are enabled.
4. Whether RTP radius is too small, making valid destinations rare.
5. Whether debug logs were left enabled.
