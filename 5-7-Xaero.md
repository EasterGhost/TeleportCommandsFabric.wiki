# Xaero 集成模块

## 功能

这一模块会把服务器中的 `warp` 和玩家自己的 `home` 同步为 Xaero 航点。原有的传送命令仍然照常使用，只是在地图中多了一层更直观的显示和使用方式。

## 管理命令

```mcfunction
/teleportcommands enable xaero
/teleportcommands disable xaero
/teleportcommands config xaero syncIntervalSeconds <seconds>
```

## 配置

这组配置主要控制总开关、同步间隔、航点集是否持久化，以及 home 和 warp 使用的显示名称。实际生成的配置结构大致如下：

```json
"xaero": {
  "enabled": true,
  "syncIntervalSeconds": 60,
  "persistWaypointSets": true,
  "warpSetName": "TeleportCommands Warps",
  "homeSetName": "TeleportCommands Homes"
}
```

## 行为说明

它的运行逻辑并不复杂。玩家进入服务器后，客户端会请求一次同步；第一次打开 Xaero 世界地图时，也会再次触发同步。服务端会记录哪些玩家已经接入 Xaero，然后按 `syncIntervalSeconds` 继续同步，因此这个值会直接影响实际看到的刷新节奏。

这里同步的是服务端已有的 `warp` 和 `home` 数据，目的是让这些点位能够直接显示在地图中。关闭同步后，服务端不会主动清理缓存或本地航点集，因此在排查显示问题时需要注意这一点。

**应当注意以下三点：**

- `syncIntervalSeconds` 会直接影响同步节奏。
- 同步内容来自服务端已有的 `warp` 和 `home`。
- 关闭同步后，本地已有的航点内容不一定会立刻消失。
