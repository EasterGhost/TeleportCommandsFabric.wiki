# 4 Configuration

配置文件路径：`config/teleport_commands.json`

## 当前结构

```json
{
  "version": 1,
  "teleporting": {
    "delay": 5,
    "cooldown": 5
  },
  "back": {
    "enabled": true,
    "deleteAfterTeleport": false
  },
  "home": {
    "enabled": true,
    "playerMaximum": 20,
    "deleteInvalid": false
  },
  "tpa": {
    "enabled": true,
    "requestExpireTime": 300
  },
  "warp": {
    "enabled": true,
    "maximum": 0,
    "deleteInvalid": false
  },
  "worldSpawn": {
    "enabled": true,
    "world_id": "minecraft:overworld"
  },
  "wild": {
    "enabled": true,
    "radius": 500
  },
  "xaero": {
    "enabled": true,
    "syncIntervalSeconds": 60,
    "persistWaypointSets": true,
    "warpSetName": "TeleportCommands Warps",
    "homeSetName": "TeleportCommands Homes"
  }
}
```

## 字段说明

- `teleporting.delay`：所有传送命令共用的延迟秒数
- `teleporting.cooldown`：所有传送命令共用的冷却秒数
- `back.enabled`：是否启用 `/back`
- `back.deleteAfterTeleport`：成功使用 `/back` 后是否删除死亡记录
- `home.enabled`：是否启用 home 系统
- `home.playerMaximum`：每位玩家最多 home 数量
- `home.deleteInvalid`：加载存储时是否自动清理无效 home
- `tpa.enabled`：是否启用 TPA 系统
- `tpa.requestExpireTime`：TPA 请求过期时间，单位秒
- `warp.enabled`：是否启用 warp 系统
- `warp.maximum`：全局 warp 上限，`0` 表示不限
- `warp.deleteInvalid`：加载存储时是否自动清理无效 warp
- `worldSpawn.enabled`：是否启用 `/worldspawn`
- `worldSpawn.world_id`：`/worldspawn` 目标维度
- `wild.enabled`：是否启用 `/rtp` 和 `/wild`
- `wild.radius`：随机传送半径，最小值为 `1`
- `xaero.enabled`：是否启用 Xaero 同步
- `xaero.syncIntervalSeconds`：Xaero 请求节流与周期同步间隔，`0` 会关闭周期同步
- `xaero.persistWaypointSets`：是否把同步结果保留到 Xaero 航点集
- `xaero.warpSetName`：warp 航点集名称
- `xaero.homeSetName`：home 航点集名称

## 生效方式

- 通过管理员命令修改时，会立即保存到配置文件
- 手动改配置文件后，需要执行 `/teleportcommands reload`
