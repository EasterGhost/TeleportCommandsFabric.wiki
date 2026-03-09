# 3 命令与配置

<p><span style="opacity:.65">中文版本</span> <span style="opacity:.55">|</span> <strong><a href="EN-3-Commands">English version</a></strong></p>

这一页主要用于快速查命令。玩家平时最常接触的是传送命令和个人管理命令；管理员除了这些之外，还可以使用 `/teleportcommands` 来控制模块和配置。

## 玩家传送命令

```bash
/back
/back <disableSafetyCheck>
/home
/home <name>
/warp <name>
/worldspawn
/worldspawn <disableSafetyCheck>
/rtp
/wild
```

`/back` 用于回到最近一次死亡点。带上 `true` 时会跳过安全检查，通常只在系统提示附近没有安全落点时才需要使用。

`/home` 用于回到自己的 home。不带名称时，会优先尝试使用默认 home；带名称时，则直接前往指定 home。

`/warp` 用于前往全服共享的传送点，前提是管理员已经创建了对应的 warp。

`/worldspawn` 用于回到配置指定的世界出生点。和 `/back` 类似，它也支持通过参数决定是否跳过安全检查。

`/rtp` 和 `/wild` 是同一功能的两个入口，都会在允许的范围内尝试寻找一个安全的随机位置执行传送。

**示例：**

```bash
/back               # 回到死亡点
/home base          # 回到名为“base”的 home
/warp market        # 前往公共 warp“market”
/worldspawn true    # 强制回到 worldspawn，跳过安全检查
/rtp                # 进行一次随机传送
```

## 玩家管理命令

```bash
/sethome <name>
/delhome <name>
/renamehome <name> <newName>
/defaulthome <name>
/homes
/warps
```

这一组命令主要用于管理自己的 home，或者查看服务器上已经存在的 warp。

`/sethome` 用来在当前位置创建一个新的 home。
`/delhome` 和 `/renamehome` 分别用于删除和重命名已有的 home。
`/defaulthome` 用来指定 `/home` 在不带参数时应该优先使用哪一个 home。
`/homes` 用于查看自己当前保存的 home 列表。
`/warps` 则用于查看服务器上可用的公共 warp。

**示例：**

```bash
/sethome base           # 设置名为“base”的家
/sethome mine           # 设置名为“mine”的家
/defaulthome base       # 设置默认的家为“base”
/renamehome mine cave   # 将名为“mine”的家重命名为“cave”
```

## TPA 相关命令

```bash
/tpa <player>
/tpahere <player>
/tpaaccept <player>
/tpaaccept <requestId>
/tpadeny <player>
/tpadeny <requestId>
```

这组命令用于处理玩家之间的传送请求。

`/tpa <player>` 表示你要传送到对方那里。
`/tpahere <player>` 表示请求对方传送到你这里。
`/tpaaccept` 和 `/tpadeny` 用于接受或拒绝请求，既可以按玩家名处理，也可以按请求 ID 处理。

**示例：**

```bash
/tpa Steve          # 请求传送到 Steve 身边
/tpahere Alex       # 请求 Alex 传送到自己这里
/tpaaccept Steve    # 接受来自 Steve 的请求
/tpadeny Alex       # 拒绝来自 Alex 的请求
```

## 管理员命令

```bash
/teleportcommands help
/teleportcommands reload
/teleportcommands enable <module>
/teleportcommands disable <module>
```

这一组命令主要用于查看帮助、重载配置，以及启用或禁用模块。它们作用在整个服务器层面，而不是某一个玩家自己的数据。

`/teleportcommands help` 用于查看管理员命令帮助。
`/teleportcommands reload` 用于重新加载配置文件。
`/teleportcommands enable` 和 `/teleportcommands disable` 用于控制各个模块的启用状态。

**示例：**

```bash
/teleportcommands disable tpa   # 关闭 TPA 模块
/teleportcommands enable xaero  # 启用 Xaero 同步模块
/teleportcommands reload        # 重新加载配置文件
```

## 运行时配置命令

```bash
/teleportcommands config teleporting delay <seconds>                # 全局传送延迟
/teleportcommands config teleporting cooldown <seconds>             # 全局传送冷却
/teleportcommands config back deleteAfterTeleport <true|false>        # 传送后删除死亡记录
/teleportcommands config home max <count>                           # 每位玩家最多 home 数量
/teleportcommands config home deleteInvalid <true|false>              # 是否自动删除无效 home
/teleportcommands config tpa expireTime <seconds>                   # TPA 请求过期时间
/teleportcommands config warp max <count>                           # 全局 warp 数量上限
/teleportcommands config warp deleteInvalid <true|false>              # 是否自动删除无效 warp
/teleportcommands config worldspawn world <worldId>                 # worldspawn 所在世界
/teleportcommands config rtp radius <blocks>                        # RTP 半径
/teleportcommands config xaero syncIntervalSeconds <seconds>        # Xaero 同步间隔
```

这些命令会直接修改当前配置，并把结果写回配置文件。对于大多数日常调整来说，优先使用这里的命令会比手动修改 JSON 更方便。

`teleporting` 这一组主要控制全局传送延迟和冷却。
`back`、`home`、`tpa`、`warp`、`worldspawn`、`rtp` 和 `xaero` 这一组则分别对应各模块最常用的运行参数。

**示例：**

```bash
/teleportcommands config teleporting delay 3            # 全局传送延迟设为 3 秒
/teleportcommands config teleporting cooldown 10        # 全局传送冷却设为 10 秒
/teleportcommands config home max 5                     # 每位玩家最多 5 个 home
/teleportcommands config rtp radius 1000                # RTP 半径设为 1000
/teleportcommands config xaero syncIntervalSeconds 10   # Xaero 同步间隔设为 10 秒
```

## Warp 管理命令

```bash
/setwarp <name>
/delwarp <name>
/renamewarp <name> <newName>
```

这一组命令专门用于维护全局 `warp`，虽然也是管理员使用，但它们并不挂在 `/teleportcommands` 子树下面，更接近内容管理命令，而不是系统配置命令。

`/setwarp` 用于把当前位置保存为新的公共 warp。
`/delwarp` 用于删除一个已有的公共 warp。
`/renamewarp` 用于修改已有 warp 的名称。

**示例：**

```bash
/setwarp market         # 创建名为“market”的公共 warp
/renamewarp market shop # 将“market”重命名为“shop”
/delwarp shop           # 删除名为“shop”的公共 warp
```

## 使用时要注意

如果某条命令本身存在，但执行时提示不可用，先检查对应模块是否已经被禁用。
如果命令看起来已经执行，却没有立刻发生传送，还需要继续确认全局 `delay` 和 `cooldown` 是否正在生效。
如果你想看每个模块更具体的行为，例如默认 home、死亡点记录、随机传送失败原因，继续去 [5 模块说明](5-Module-Details) 会更合适。
