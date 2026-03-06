# Back 模块

## 功能

`/back` 将玩家传送到最近一次死亡点。

## 命令

```mcfunction
/back
/back <disableSafetyCheck>
```

## 配置

- `back.enabled`
- `back.deleteAfterTeleport`
- `teleporting.delay`
- `teleporting.cooldown`

## 行为说明

- 只记录最近一次死亡点
- 死亡点保存在内存中，服务器重启后会清空
- `deleteAfterTeleport=true` 时，成功返回后记录会被删除
