# Back 模块

<p><span style="opacity:.65">中文版本</span> <span style="opacity:.55">|</span> <strong><a href="EN-5-1-Back">English version</a></strong></p>

## 功能

`/back` 用于把玩家传送到最近一次死亡点，适合在死亡后快速返回原位置。

## 适用场景

如果玩家需要尽快回到掉落物所在位置、继续战斗，或者只是确认自己的死亡地点，这个模块都会比较有用。

## 命令

```bash
/back
/back <disableSafetyCheck>
```

## 配置

这个模块主要受 `back.enabled`、`back.deleteAfterTeleport`、`teleporting.delay` 和 `teleporting.cooldown` 影响。

## 行为说明

它只会记录最近一次死亡点，而且记录保存在内存中，服务器重启后会清空。若 `deleteAfterTeleport=true`，玩家成功返回后，这条记录也会随之删除。

默认情况下，系统会先尝试在目标点附近寻找更安全的落点。如果附近没有合适位置，玩家可以再决定是否强制传送。这个命令也会受到全局 `delay` 和 `cooldown` 的影响。

## 使用时要注意

最容易忽略的一点，是 `/back` 的记录不会跨重启保留。服务器重启之后，即使玩家之前确实死亡过，这条记录也会消失。另外，如果玩家已经站在同一位置，再次执行 `/back` 也不会重复触发一次传送。
