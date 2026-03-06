# 6 Xaero Integration

## 作用

当客户端安装 Xaero Minimap 或 Xaero World Map 时，服务端可以把：

- 全局 `warp`
- 玩家自己的 `home`

同步成 Xaero 航点。

## 实际行为

- 玩家加入后，客户端会请求一次同步
- 玩家首次打开 Xaero 世界地图时，也会触发请求
- 服务端会记录已接入 Xaero 的玩家，并按 `syncIntervalSeconds` 做周期同步
- 同步关闭后不会主动清理缓存或删除本地航点集

## 相关配置

```json
"xaero": {
  "enabled": true,
  "syncIntervalSeconds": 60,
  "persistWaypointSets": true,
  "warpSetName": "TeleportCommands Warps",
  "homeSetName": "TeleportCommands Homes"
}
```

## 配置说明

- `enabled`：总开关
- `syncIntervalSeconds`：请求节流和周期同步共用的间隔
- `persistWaypointSets`：是否将同步结果保留到 Xaero 航点集
- `warpSetName`：warp 航点集名称
- `homeSetName`：home 航点集名称

## 管理命令

```mcfunction
/teleportcommands enable xaero
/teleportcommands disable xaero
/teleportcommands config xaero syncIntervalSeconds <seconds>
```

## 注意

- 这是可选增强，不影响基础传送命令
- 服务端文档以当前实现为准，不承诺 Xaero 的所有客户端版本都完全一致
