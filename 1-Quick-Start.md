# 1 Quick Start

## 适用范围

- Fabric 服务端
- 想快速启用常用传送能力
- 需要通过命令在线调整配置

## 安装

1. 将模组放入服务端 `mods/`。
2. 启动一次服务器，生成默认配置和存储文件。
3. 确认配置文件存在：`config/teleport_commands.json`。

## 首次检查

管理员执行：

```mcfunction
/teleportcommands help
/teleportcommands reload
/teleportcommands config teleporting delay 0
/teleportcommands config teleporting cooldown 0
```

普通玩家执行：

```mcfunction
/sethome base
/home base
/worldspawn
/rtp
```

如果这些命令能正常返回，基础功能已经可用。

## 推荐起步配置

```json
{
  "version": 1,
  "teleporting": {
    "delay": 3,
    "cooldown": 5
  },
  "back": {
    "enabled": true,
    "deleteAfterTeleport": false
  },
  "home": {
    "enabled": true,
    "playerMaximum": 5,
    "deleteInvalid": true
  },
  "tpa": {
    "enabled": true,
    "requestExpireTime": 120
  },
  "warp": {
    "enabled": true,
    "maximum": 0,
    "deleteInvalid": true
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
