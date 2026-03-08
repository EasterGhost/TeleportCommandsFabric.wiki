# 4 配置文件

配置文件路径：`config/teleport_commands.json`

这一页主要说明配置文件的结构，以及几个常用字段分别控制什么。平时如果只是在线调整参数，可以直接使用管理员命令；需要批量修改、核对生成结果，或者排查配置内容时，再回来看这个文件会更合适。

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

`teleporting.delay` 和 `teleporting.cooldown` 是全局传送的基础设置，分别控制延迟和冷却。`back.enabled`、`home.enabled`、`tpa.enabled`、`warp.enabled`、`worldSpawn.enabled` 和 `wild.enabled` 则对应各个模块的总开关。

进一步看每个模块内部，`back.deleteAfterTeleport` 用来决定 `/back` 成功后是否删除记录；`home.playerMaximum` 和 `home.deleteInvalid` 分别控制 home 数量上限与无效 home 的清理；`tpa.requestExpireTime` 用于设置请求过期时间；`warp.maximum` 与 `warp.deleteInvalid` 分别控制全局 warp 上限和无效 warp 的清理；`worldSpawn.world_id` 指定 `/worldspawn` 的目标维度；`wild.radius` 决定随机传送的半径。

Xaero 相关字段集中在 `xaero` 节点下。`enabled` 是总开关，`syncIntervalSeconds` 控制同步间隔，`persistWaypointSets` 决定是否保留航点集，`warpSetName` 和 `homeSetName` 则分别控制两类航点集的显示名称。

## 生效方式

通过管理员命令修改时，配置会立即保存到文件中。手动编辑配置文件后，则需要执行 `/teleportcommands reload` 才会重新加载。
