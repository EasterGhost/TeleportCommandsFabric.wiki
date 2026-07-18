# 地图联动模块

<p><span style="opacity:.65">中文版本</span> <span style="opacity:.55">|</span> <strong><a href="EN-5-7-Xaero">English version</a></strong></p>

## 功能

这一模块把现有传送数据接入支持的地图。Xaero 与 JourneyMap 会显示服务器 `warp`、玩家自己的 `home` 和已订阅的共享 home 航点；BlueMap 会在服务端网页地图中发布 `warp` 标记。原有传送命令不依赖地图联动，仍然照常使用。

当前标准版包含 Xaero、JourneyMap 与 BlueMap 联动。核心版不包含内嵌地图联动。

## 相关命令

```bash
/tpc enable integration
/tpc disable integration
/tpc config integration syncIntervalSeconds <seconds>
/maphome <name> <true|false>
/mapwarp <name> <true|false>
/gwarpmap <name> <true|false>
```

## 客户端需要安装什么

基础传送命令不要求客户端安装任何东西。不同地图联动的安装要求并不相同：

- **Xaero**：客户端安装标准版 TeleportCommandsFabric，并安装 Xaero's Minimap / Xaero's World Map。
- **JourneyMap**：客户端安装标准版 TeleportCommandsFabric，并安装 JourneyMap。
- **BlueMap**：服务端安装标准版 TeleportCommandsFabric 和 BlueMap。玩家只需打开服务器提供的 BlueMap 网页，不需要额外安装客户端模组。

只安装服务端模组时，`home`、`warp` 等命令仍然可用。Xaero 与 JourneyMap 的航点显示、地图传送和同步航点删除映射需要对应客户端环境；BlueMap 的 warp 标记则完全由服务端和网页地图提供。地图模组自身要求的依赖请按启动器或日志提示安装。

## 配置

这组配置控制地图联动总开关和更新间隔，也包含客户端航点集的持久化与显示名称。为了兼容旧配置文件，配置字段名仍然是 `xaero`；运行时命令中使用的模块名是 `integration`。实际生成的配置结构大致如下：

```json
"xaero": {
  "enabled": true,
  "syncIntervalSeconds": 10,
  "persistWaypointSets": true,
  "warpSetName": "Default",
  "homeSetName": "Default"
}
```

## 行为说明

Xaero 与 JourneyMap 使用客户端同步路径。玩家进入服务器后，具备联动能力的客户端会请求一次同步；服务端随后最多按 `syncIntervalSeconds` 的节奏发送发生变化的航点快照。订阅或取消订阅共享 home，以及修改其个人地图可见性，也会把对应玩家标记为需要更新。

BlueMap 使用独立的服务端路径。它按同一个模块开关和更新间隔，把服务器已有的 `warp` 写入每个对应维度的 BlueMap 地图；不向客户端发送航点，也不发布个人 `home`。

关闭联动后，Xaero 或 JourneyMap 客户端已经保存的本地航点不一定立即消失，重新进入服务器时会重新整理；BlueMap 中由本模组创建的 marker set 会由服务端清理。

当前默认情况下，`warpSetName` 和 `homeSetName` 都会使用 `Default`。如果旧配置里还保留了 `TeleportCommands Warps`、`TeleportCommands Homes`、`default`、`current` 或空白值，加载时也会自动归一化为 `Default`。

在 Xaero 与 JourneyMap 的交互层面，对 TeleportCommands 标记过的航点，地图中的传送操作会优先路由回对应的 `home` / `warp` 命令；删除这些同步航点时，也会更倾向于解释成可见性切换，而不是直接删除服务端数据。匹配到记录位置的死亡航点也可以衔接到 `/back death`。BlueMap 只负责网页标记展示，不提供这些客户端命令路由。

三种地图的显示组织方式不同。Xaero 使用配置里的 set 名称；JourneyMap 把同步的 warp 和 home 放入独立的 TPC 分组；BlueMap 在每个可匹配的世界地图中创建名为 `Warps` 的标记集。`persistWaypointSets`、`warpSetName` 和 `homeSetName` 只影响支持这些概念的客户端地图，不改变 BlueMap 标记集。

如果你只想在自己的 Xaero 或 JourneyMap 中隐藏某个点位，可以使用 `/maphome` 或 `/mapwarp`。如果你是管理员，想决定某个 warp 是否作为客户端公共航点同步给所有玩家，则应使用 `/gwarpmap <name> <true|false>`，也可以在 `/warps` 页面中直接操作。BlueMap 面向服务器公共网页地图，会展示全部有效 warp，不受个人或全局客户端地图可见性设置影响。

**应当注意以下几点：**

- `syncIntervalSeconds` 会直接影响服务端周期同步节奏。
- `Default` 是默认分组名称，旧的同义值会在加载时自动归一化。
- Xaero 与 JourneyMap 同步服务端 `warp`、当前玩家自己的 `home` 和已订阅且地图可见的共享 home；BlueMap 只发布服务端 `warp`。
- `maphome` / `mapwarp` 处理的是玩家自己的地图可见性，`gwarpmap` 处理的是公共 warp 的全局地图可见性。
- 关闭联动后，客户端本地已有的航点不一定立即消失；BlueMap 标记会由服务端清理。

## 体验对比

这一节按你在客户端的安装组合来比较。先明确一点：无论客户端是否安装本模组或地图模组，服务端传送命令都可以正常使用。

| 场景 | 客户端不安装本模组 | 客户端仅安装本模组 | 客户端安装本模组 + 支持的地图模组 |
| --- | --- | --- | --- |
| 个人、共享与公共点位传送 | 通过 `/home`、`/sharedhome`、`/warp` 执行 | 与左侧一致 | 与左侧一致，可在地图看到对应航点 |
| 命令执行手感 | 标准原版流程 | 部分点击命令发送更顺滑 | 与中间一致 |
| 点位理解与记忆 | 依赖命令名称和聊天提示 | 依然以命令为主 | 可通过地图识别自己的 home、订阅的共享 home 与 warp |
| 日常跑图与回点 | 常需反复查询或记忆名称 | 命令操作更顺滑 | 地图定位更直接，往返效率更高 |
| 故障排查范围 | 只需关注服务端命令与配置 | 需额外确认客户端本模组是否加载 | 需同时检查客户端地图模组、`integration` 模块开关与 `syncIntervalSeconds` |

如果你希望维持纯命令体验，可以不安装客户端模组；如果你希望命令操作更顺手，安装客户端本模组会有明显改善；如果你还希望点位可视化和地图联动，就选择“本模组 + 支持的地图模组”这一组合。

BlueMap 不属于上表的客户端安装组合。只要服务端运行标准版并加载 BlueMap，玩家就可以从网页地图看到服务器 warp 标记。
