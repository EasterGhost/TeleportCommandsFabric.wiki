# Xaero

## 功能

把服务器内的 `warp` 和玩家自己的 `home` 同步为 Xaero 航点。

## 管理命令

```mcfunction
/teleportcommands enable xaero
/teleportcommands disable xaero
/teleportcommands config xaero syncIntervalSeconds <seconds>
```

## 配置

- `xaero.enabled`
- `xaero.syncIntervalSeconds`
- `xaero.persistWaypointSets`
- `xaero.warpSetName`
- `xaero.homeSetName`

## 行为说明

- 这是附加集成，不影响基础传送命令
- 周期同步和请求节流都受 `syncIntervalSeconds` 影响
- 同步的是服务器视角的 warp 与 home 数据，不是客户端自定义航点
