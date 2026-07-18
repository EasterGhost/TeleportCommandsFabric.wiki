# 4 配置文件

<p><span style="opacity:.65">中文版本</span> <span style="opacity:.55">|</span> <strong><a href="EN-4-Configuration">English version</a></strong></p>

配置文件路径：`config/teleport_commands.json`

这一页主要说明配置文件的结构，以及几个常用字段分别控制什么。平时如果只是在线调整参数，可以直接使用管理员命令；需要批量修改、核对生成结果，或者排查配置内容时，再回来看这个文件会更合适。

## 当前结构

```json
{
  "version": 3,
  "debugEnabled": false,
  "teleporting": {
    "delay": 0,
    "cooldown": 3,
    "preloadEnabled": false,
    "preloadRadiusChunks": 1,
    "defaultSafetyCheck": false,
    "teleportEffects": true,
    "restoreRotation": true
  },
  "back": {
    "enabled": true,
    "deleteAfterTeleport": true
  },
  "home": {
    "enabled": true,
    "playerMaximum": 10,
    "deleteInvalid": false,
    "temporaryHomeTtlSeconds": 604800,
    "sharedHomeMaximum": 1,
    "sharedHomeBroadcastCooldownSeconds": 60
  },
  "tpa": {
    "enabled": true,
    "requestExpireTime": 120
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
  "rtp": {
    "enabled": true,
    "maxRadius": 32,
    "minRadius": 4
  },
  "wild": {
    "enabled": true,
    "minRadius": 512,
    "maxRadius": 4096
  },
  "xaero": {
    "enabled": true,
    "syncIntervalSeconds": 10,
    "persistWaypointSets": true,
    "warpSetName": "Default",
    "homeSetName": "Default"
  },
  "storage": {
    "autoSaveIntervalSeconds": 15
  }
}
```

## 字段说明

### 根配置

`debugEnabled` 控制是否输出额外调试日志。默认关闭；排查问题时可以通过 `/tpc debug true` 临时开启，结束后再用 `/tpc debug false` 关闭。

### `teleporting`

这一组配置会影响大多数真正执行传送的位置跳转，因此可以把它理解成全局传送规则。

`teleporting.delay` 表示玩家输入命令后，需要等待多少秒才会真正传送。这个值是全局共享的，所以 `/home`、`/sharedhome`、`/warp`、`/back`、`/worldspawn`、`/rtp` 和 `/wild` 都会受它影响。设为 `0` 时表示不等待，直接执行传送。

`teleporting.cooldown` 表示玩家完成一次传送后，需要等待多久才能再次发起下一次传送。它同样是全局共享的。设为 `0` 时表示不启用冷却；如果设置较大，玩家会明显感觉到传送节奏被限制。

`teleporting.preloadEnabled` 用来决定真正执行传送前，是否先短暂预加载目标区块。默认关闭更偏向轻量和稳定；开启后通常能改善目标点附近的落地体验。同时，已知目标传送的安全检查依赖此选项。为了避免并发安全检查读取未预加载区域并触发额外区块加载导致死锁，`preloadEnabled=false` 时，`home`、`sharedhome`、`warp`、`back`、`worldspawn` 的安全落点搜索不会执行。

`teleporting.preloadRadiusChunks` 表示开启预加载后，以目标点为中心额外预加载多少圈区块。有效范围为 `0` 到 `3`；设为 `0` 时只处理目标区块本身，超过上限的配置值会在加载时规范化为 `3`。

`teleporting.defaultSafetyCheck` 控制目标传送命令在没有显式传入 `<disableSafetyCheck>` 参数时，默认是否尝试寻找附近安全落点。需要注意的是，目标传送安全检查只会在 `teleporting.preloadEnabled=true` 时执行；如果关闭目标预加载，home、sharedhome、warp、back、worldspawn 这类已知目标传送会直接使用原目标点。RTP 与 Wild 使用各自独立的落点安全检查，不受这个选项影响。

`teleporting.teleportEffects` 控制传送时是否播放粒子效果和末影人音效。关闭后传送将完全静默。

`teleporting.restoreRotation` 控制传送到带有保存朝向的 home、warp 或 back 记录时，是否恢复对应的 yaw 和 pitch。默认开启。

### `back`

这一组配置控制 `/back` 的可用性和记录保留方式。

`back.enabled` 是 `/back` 的总开关。关闭后，玩家仍然可以使用其他传送命令，但无法再通过 `/back` 返回死亡点。

`back.deleteAfterTeleport` 用来决定玩家成功执行 `/back` 之后，是否立即删除这次死亡记录。设为 `true` 时，记录只会使用一次；设为 `false` 时，玩家在服务器重启前还可以继续回到同一位置。当前默认值为 `true`。

### `home`

这一组配置控制玩家个人 home 系统。

`home.enabled` 是 home 模块的总开关，控制 `/sethome`、`/home`、`/delhome`、`/renamehome`、`/updatehome`、`/defaulthome`、`/homes`、共享 home 命令以及相关地图可见性操作是否可用。

`home.playerMaximum` 表示每位玩家最多能保存多少个 home。设为正整数时，会严格限制数量；达到上限后，玩家需要先删除旧 home 才能继续新增。

`home.temporaryHomeTtlSeconds` 控制临时 home（`/tmphome`）的有效时长，单位为秒。超过这个时间后，临时 home 会在下次刷新时自动清理。默认值为 `604800`（7 天）。

`home.sharedHomeMaximum` 表示每位玩家最多可同时发布多少个共享 home，默认值和最小值都是 `1`。它不限制玩家订阅共享 home 的数量。

`home.sharedHomeBroadcastCooldownSeconds` 表示同一玩家两次共享 home 广播之间的最小间隔，默认 `60` 秒，最小 `10` 秒。

`home.deleteInvalid` 用来决定执行 `/home` 等传送时，如果目标世界不可用，是否自动删除这个无效 home。加载存储时不会因为维度暂时不可用而清理 home。

### `tpa`

这一组配置控制玩家之间的传送请求系统。

`tpa.enabled` 是 TPA 模块的总开关。关闭后，`/tpa`、`/tpahere`、`/tpaaccept` 和 `/tpadeny` 都会失效。

`tpa.requestExpireTime` 表示一条传送请求可以保留多久，单位为秒。时间到了之后，如果对方还没有接受或拒绝，请求就会自动失效。这个值越小，TPA 更偏向即时交互；值越大，则更宽松。

### `warp`

这一组配置控制全服共享的 warp 系统。

`warp.enabled` 是 warp 模块的总开关。关闭后，玩家无法使用 `/warp`、`/warps` 和相关地图可见性命令，管理员也无法继续通过 `/setwarp`、`/delwarp`、`/renamewarp`、`/updatewarp` 和 `/gwarpmap` 管理公共传送点。

`warp.maximum` 表示全局最多允许存在多少个 warp。设为 `0` 时表示不限制数量；设为正整数时，达到上限后管理员必须先删除旧 warp，才能创建新的。

`warp.deleteInvalid` 用来决定执行 `/warp` 等传送时，如果目标世界不可用，是否自动删除这个无效 warp。加载存储时不会因为维度暂时不可用而清理 warp。

### `worldSpawn`

这一组配置控制 `/worldspawn` 的行为。

`worldSpawn.enabled` 是该模块的总开关。关闭后，玩家将无法再使用 `/worldspawn`。

`worldSpawn.world_id` 指定 `/worldspawn` 最终应当把玩家送往哪个维度。常见值包括 `minecraft:overworld`、`minecraft:the_nether` 和 `minecraft:the_end`。如果这里填错，或者目标维度根本不存在，就会导致传送结果不符合预期。

### rtp

这一组配置只控制近距离随机传送 `/rtp`。

`rtp.enabled` 是 RTP 模块开关。关闭后 `/rtp` 不可用，但不会影响独立的 `/wild`。

`rtp.maxRadius` 表示随机传送时的最大搜索半径。`rtp.minRadius` 表示最小搜索半径。两者的差值决定了实际搜索范围。两个值都至少为 `1`。

### `wild`

这一组配置控制独立的长距离随机传送 `/wild`。

`wild.enabled` 是 Wild 模块开关。

`wild.minRadius` 是最小搜索半径，默认 `512`，最小允许值为 `128`。`wild.maxRadius` 是最大搜索半径，默认 `4096`，最大允许值为 `30000000`。最小半径不会高于最大半径。

Wild 会自行分批加载远处候选区块并检查地表安全落点，不使用 RTP 的半径、候选算法或执行队列。

### `xaero`

这一组配置控制地图联动行为。为了兼容旧配置文件，配置文件字段名仍然是 `xaero`；运行时管理命令中对应的模块名称是 `integration`。

`xaero.enabled` 是地图联动的总开关。关闭后，服务端不会继续进行 Xaero/JourneyMap 航点同步，并会清理由本模组发布到 BlueMap 的 marker set。

`xaero.syncIntervalSeconds` 控制服务端的地图更新节奏，包括客户端航点快照和 BlueMap warp 标记。数值越大，变化显示得越慢；数值越小，检查和更新越频繁。当前最小值为 `1` 秒。客户端请求节流是另一套独立逻辑，不直接等同于这里的值。

`xaero.persistWaypointSets` 用来决定同步出来的航点集是否在支持该设置的客户端地图模组中持久化。它不影响 BlueMap。

`xaero.warpSetName` 和 `xaero.homeSetName` 分别控制 warp 航点集与 home 航点集的名称。它们不会改变服务器里的原始数据，只影响支持该设置的客户端地图分组。BlueMap 固定使用 `Warps` marker set，不受这两个值影响。当前默认值是 `Default`。

如果旧配置里仍然使用空白值、`default`、`current`，或者旧版本里的 `TeleportCommands Warps` / `TeleportCommands Homes`，加载配置时会自动规范化为 `Default`。这样做主要是为了兼容旧配置，并避免因为历史命名差异导致客户端分组行为不一致。

### `storage`

这一组配置控制存储文件的自动保存节奏。

`storage.autoSaveIntervalSeconds` 表示服务端在数据被标记为已修改后，最多隔多久执行一次自动保存。它不会改变命令本身的行为，但会影响运行时数据写回磁盘的频率。当前实现会把这个值限制在 `1` 到 `300` 秒之间。

## 命令行为与配置影响

这张表用于快速判断常见命令受哪些全局配置影响。具体权限仍以服务器权限系统和命令注册为准。

| 命令类型                                                                       | 使用者         | delay/cooldown       | 安全检查                                                 | 备注                                              |
| ------------------------------------------------------------------------------ | -------------- | -------------------- | -------------------------------------------------------- | ------------------------------------------------- |
| `/home`、`/sharedhome`、`/warp`、`/back`、`/worldspawn`               | 玩家           | 受影响               | 受 `defaultSafetyCheck` 和 `preloadEnabled` 共同控制 | `<disableSafetyCheck>` 只影响这一类已知目标传送 |
| `/rtp`                                                                       | 玩家           | 受影响               | 使用 RTP 独立安全检查                                    | 不受 `defaultSafetyCheck` 和目标预加载开关影响  |
| `/wild`                                                                      | 玩家           | 受影响               | 使用 Wild 独立的区块加载和地表安全检查                    | 不受目标预加载、RTP 半径和安全检查默认值影响    |
| `/tpa`、`/tpahere`、`/tpaaccept`                                         | 玩家           | 接受后执行阶段受影响 | 不走已知目标安全搜索                                     | 请求、接受、过期逻辑由 TPA 模块管理               |
| `/sethome`、`/delhome`、`/renamehome`、`/updatehome`、`/defaulthome` | 玩家           | 不适用               | 不适用                                                   | 数据管理命令，不直接执行传送                      |
| `/setwarp`、`/delwarp`、`/renamewarp`、`/updatewarp`、`/gwarpmap`    | 管理员         | 不适用               | 不适用                                                   | 公共 warp 管理命令                                |
| `/tpc ...`                                                                   | 管理员或控制台 | 不适用               | 不适用                                                   | 管理模块、配置和调试日志                          |

## 调参建议

通常可以放心调整：

- `teleporting.delay`
- `teleporting.cooldown`
- `home.playerMaximum`
- `home.temporaryHomeTtlSeconds`
- `home.sharedHomeMaximum`
- `home.sharedHomeBroadcastCooldownSeconds`
- `tpa.requestExpireTime`
- `warp.maximum`

需要谨慎调整：

- `teleporting.preloadEnabled`：开启后会让已知目标传送在执行前保留目标区块，可能改善落地体验，也会增加额外工作，并影响安全检查。
- `teleporting.preloadRadiusChunks`：半径越大，预加载区块越多。一般不建议大幅提高。
- `teleporting.defaultSafetyCheck`：只是默认值，玩家仍可以通过 `<disableSafetyCheck>` 参数覆盖本次传送行为。只有在 `preloadEnabled=true` 时才会触发已知目标安全搜索。
- `rtp.maxRadius`：上限硬编码为 `128`，不建议为了“更随机”盲目拉大随机范围。
- `wild.minRadius` / `wild.maxRadius`：决定长距离候选区块的选择范围。更大半径不会增加每次操作的候选区块数量，但会把探索目标推向更远、可能尚未生成的区域。
- `xaero.syncIntervalSeconds`：越小同步越频繁；当前最小值为 `1` 秒。不要在没有实际同步延迟问题时调得过低。
- `storage.autoSaveIntervalSeconds`：过小会增加保存频率，过大则会延后脏数据写回。

## 生效方式

通过管理员命令修改时，配置会立即保存到文件中。现在推荐使用 `/tpc ...` 作为管理员入口；手动编辑配置文件后，则需要执行 `/tpc reload` 才会重新加载。
