# WorldSpawn 模块

## 功能

将玩家传送到配置指定世界的出生点。

## 命令

```mcfunction
/worldspawn
/worldspawn <disableSafetyCheck>
/teleportcommands config worldspawn world <worldId>
```

## 配置

- `worldSpawn.enabled`
- `worldSpawn.world_id`
- `teleporting.delay`
- `teleporting.cooldown`

## 行为说明

- 目标维度不存在时会失败
- 可通过参数选择是否跳过安全检查
