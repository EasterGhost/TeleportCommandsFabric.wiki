# 1 快速开始

<p><span style="opacity:.65">中文版本</span> <span style="opacity:.55">|</span> <strong><a href="EN-1-Quick-Start">English version</a></strong></p>

这一页适合在第一次安装 TeleportCommandsFabric 时快速对照使用。可以先完成最基本的启动和检查，再确认常用命令是否正常，最后根据服务器的实际需要做一轮初始调整。

如果你已经熟悉这类服务端模组，可以直接看下面的命令和配置示例；如果你还不确定各模块分别做什么，建议继续阅读 [2 功能概览](2-Features-Overview)。

## 安装与首次启动

下载时可以选择两种构建：

- **标准版**包含完整传送功能，以及 Xaero、JourneyMap 和 BlueMap 联动。大多数用户应选择这一版本。
- **核心版**包含相同的核心传送命令和存储功能，但不包含内嵌地图联动。只需要纯服务端传送功能，或暂时不需要地图联动时可以选择这一版本。

两种构建的基础命令和存储行为一致。BlueMap 联动运行在服务端；Xaero 与 JourneyMap 航点联动还需要客户端安装标准版和对应地图模组。

先将模组放入服务端的 `mods/` 目录，然后启动一次服务器。第一次启动主要是为了生成默认配置和相关存储文件。完成后，至少应当确认下面这个配置文件已经出现：

- `config/teleport_commands.json`

如果服务端能够正常进入运行状态，并且配置文件已经生成，说明模组已经正常加载，接下来就可以开始最基本的检查。

## 先做一轮基础检查

建议由管理员先执行下面几条命令：

```bash
/tpc help
/tpc reload
/tpc config teleporting delay 0
/tpc config teleporting cooldown 0
```

这一步主要是为了确认两件事：管理员命令是否已经注册成功，以及全局传送延迟和冷却是否可以正常调整。先把它们设为 `0`，测试时会更容易判断各模块本身是否可用。

接下来可以让普通玩家或测试账号再执行下面几条命令：

```bash
/sethome base
/home base
/worldspawn
/rtp
/wild
```

如果这些命令都能正常返回，并且传送行为符合预期，说明模组的基础功能已经可以使用。若某条命令无法使用，通常可以先检查对应模块是否被禁用，再回头查看配置文件和管理员命令输出。

## 建议先了解的内容

在正式投入使用之前，最好先对下面几件事有一个大致印象：

- `delay` 和 `cooldown` 会影响多种传送命令的实际表现。
- `home`、`warp`、`tpa`、`worldspawn`、`rtp`、`wild` 等功能都可以单独启用或禁用。
- 大多数常用参数可以通过 `/tpc config ...` 在线修改，不必每次都手动编辑 JSON。

如果你只是想在本地或小型服务器中尽快启用功能，那么先把命令跑通，通常比一开始就细调所有配置更重要。

## 一份适合作为起点的配置

下面这份配置与当前默认生成结果一致，也可以作为一个比较稳妥的起点，同时启用了地图联动同步能力。为了兼容旧配置文件，对应配置字段名仍然是 `xaero`。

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

这份配置并不是唯一合适的选择，但用来起步已经足够。若你的服务器更强调限制和节奏，可以把 `delay` 和 `cooldown` 调高；若希望目标点附近更平滑，也可以启用 `preloadEnabled` 并进一步调整 `preloadRadiusChunks`。目标传送的默认安全检查由 `defaultSafetyCheck` 控制，并且只会在目标预加载开启时执行；RTP 与 Wild 使用各自独立的随机落点逻辑。

## 接下来可以看什么

完成这一步之后，通常可以按下面的顺序继续：

1. 查看 [2 功能概览](2-Features-Overview)，先理解各模块之间的大致关系。
2. 查看 [3 命令与配置](3-Commands)，确认玩家和管理员实际会用到哪些命令。
3. 查看 [4 配置文件](4-Configuration)，再针对服务器需求细调参数。
