# 地图联动模块

<p><span style="opacity:.65">中文版本</span> <span style="opacity:.55">|</span> <strong><a href="EN-5-7-Xaero">English version</a></strong></p>

## 功能

这一模块会把服务器中的 `warp` 和玩家自己的 `home` 同步为支持的地图模组航点。原有的传送命令仍然照常使用，只是在地图中多了一层更直观的显示和使用方式。

当前标准版包含 Xaero 与 JourneyMap 联动。核心版不包含内嵌地图联动。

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

基础传送命令不要求客户端安装任何东西。地图联动只在客户端也具备对应地图环境时提供增强体验。

可用客户端组合：

- TeleportCommandsFabric 客户端模组。
- Xaero's Minimap / Xaero's World Map。
- JourneyMap。

只安装服务端模组时，`home`、`warp` 等命令仍然可用，但不会获得地图航点显示、地图交互传送或同步航点删除映射等客户端体验。地图模组相关依赖如果由对应地图模组要求，按启动器或日志提示安装即可。

## 配置

这组配置主要控制总开关、同步间隔、航点集是否持久化，以及 home 和 warp 使用的显示名称。为了兼容旧配置文件，配置字段名仍然是 `xaero`；运行时命令中使用的模块名是 `integration`。实际生成的配置结构大致如下：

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

它的运行逻辑并不复杂。玩家进入服务器后，客户端会请求一次同步。服务端会记录哪些玩家已经接入地图联动，然后按 `syncIntervalSeconds` 继续同步，因此这个值会直接影响服务端一侧的可见刷新节奏。

这里同步的是服务端已有的 `warp` 和 `home` 数据，目的是让这些点位能够直接显示在地图中。关闭同步后，服务端不会主动清理缓存或本地航点集，因此在排查显示问题时需要注意这一点。

当前默认情况下，`warpSetName` 和 `homeSetName` 都会使用 `Default`。如果旧配置里还保留了 `TeleportCommands Warps`、`TeleportCommands Homes`、`default`、`current` 或空白值，加载时也会自动归一化为 `Default`。

在交互层面，对 TeleportCommands 标记过的航点，地图中的传送操作会优先路由回对应的 `home` / `warp` 命令；删除这些同步航点时，也会更倾向于解释成可见性切换，而不是直接删除服务端数据。死亡航点在合适的路径下也可以直接衔接到 `/back death`。

Xaero 和 JourneyMap 的显示组织方式不完全相同。Xaero 默认会使用配置里的 set 名称；JourneyMap 会把同步出来的 warp 和 home 放入独立的 TPC 分组中，方便与玩家自己的普通航点区分。

如果你只想在自己地图里临时隐藏某个点位，可以使用 `/maphome` 或 `/mapwarp`。如果你是管理员，想决定某个 warp 是否还应该作为公共航点同步给所有玩家，则应使用 `/gwarpmap <name> <true|false>`，也可以在 `/warps` 页面中直接操作。

**应当注意以下三点：**

- `syncIntervalSeconds` 会直接影响服务端周期同步节奏。
- `Default` 是默认分组名称，旧的同义值会在加载时自动归一化。
- 同步内容来自服务端已有的 `warp` 和 `home`。
- `maphome` / `mapwarp` 处理的是玩家自己的地图可见性，`gwarpmap` 处理的是公共 warp 的全局地图可见性。
- 关闭同步后，本地已有的航点内容不一定会立刻消失。

## 体验对比

这一节按你在客户端的安装组合来比较。先明确一点：无论客户端是否安装本模组或地图模组，服务端传送命令都可以正常使用。

| 场景 | 客户端不安装本模组 | 客户端仅安装本模组 | 客户端安装本模组 + 支持的地图模组 |
| --- | --- | --- | --- |
| 回家和公共点位传送 | 通过 `/home`、`/warp` 执行，流程稳定 | 与左侧一致 | 与左侧一致，可在地图看到对应航点 |
| 命令执行手感 | 标准原版流程 | 部分点击命令发送更顺滑 | 与中间一致 |
| 点位理解与记忆 | 依赖命令名称和聊天提示 | 依然以命令为主 | 可通过地图快速识别点位关系 |
| 日常跑图与回点 | 常需反复查询或记忆名称 | 命令操作更顺滑 | 地图定位更直接，往返效率更高 |
| 故障排查范围 | 只需关注服务端命令与配置 | 需额外确认客户端本模组是否加载 | 需同时检查客户端地图模组、`integration` 模块开关与 `syncIntervalSeconds` |

如果你希望维持纯命令体验，可以不安装客户端模组；如果你希望命令操作更顺手，安装客户端本模组会有明显改善；如果你还希望点位可视化和地图联动，就选择“本模组 + 支持的地图模组”这一组合。
