# Back 模块

## 功能

`/back` 用于把玩家传送到最近一次死亡点，适合在死亡后快速返回原位置。

## 命令

```mcfunction
/back
/back <disableSafetyCheck>
```

## 配置

这个模块主要受 `back.enabled`、`back.deleteAfterTeleport`、`teleporting.delay` 和 `teleporting.cooldown` 影响。

## 行为说明

它只会记录最近一次死亡点，而且记录保存在内存中，服务器重启后会清空。若 `deleteAfterTeleport=true`，玩家成功返回后，这条记录也会随之删除。
