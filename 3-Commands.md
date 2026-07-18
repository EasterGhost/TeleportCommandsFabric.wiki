# 3 命令与配置

<p><span style="opacity:.65">中文版本</span> <span style="opacity:.55">|</span> <strong><a href="EN-3-Commands">English version</a></strong></p>

这一页主要用于快速查命令。玩家平时最常接触的是传送命令和个人管理命令；管理员除了这些之外，还可以使用 `/tpc` 来控制模块和配置。

## 玩家传送命令

```bash
/back
/back <disableSafetyCheck>
/back death
/back death <disableSafetyCheck>
/back preview
/back tp
/back tp <disableSafetyCheck>
/home
/home <name>
/home <name> <disableSafetyCheck>
/sharedhome <name>
/sharedhome <name> <disableSafetyCheck>
/warp <name>
/warp <name> <disableSafetyCheck>
/worldspawn
/worldspawn <disableSafetyCheck>
/rtp
/wild
/tpcancel
```

`/back` 默认用于回到最近一次死亡点，也可以显式写成 `/back death`。`/back tp` 则用于回到最近一次由 TeleportCommands 触发传送之前的位置。`/back preview` 会同时展示当前记录的死亡点和上一传送前位置，但不会触发传送、冷却或延迟。带上 `true` 时会跳过安全检查，通常只在系统提示附近没有安全落点时才需要使用。目标传送的默认安全检查由 `teleporting.defaultSafetyCheck` 控制；实际执行安全检查还要求 `teleporting.preloadEnabled=true`。

`/home` 用于回到自己的 home。不带名称时，会优先尝试使用默认 home；带名称时，则直接前往指定 home。`/sharedhome` 用于前往自己已经订阅的共享 home；如果多个订阅使用相同名称，应从 `/sharedhomes` 页面选择具体目标。

`/warp` 用于前往全服共享的传送点，前提是管理员已经创建了对应的 warp。

`/worldspawn` 用于回到配置指定的世界出生点。和 `/back` 类似，它也支持通过参数决定是否跳过安全检查。

`/rtp` 在玩家附近的有限范围内快速寻找安全随机落点。`/wild` 是独立的长距离探索传送：它会分批加载更远的候选区块，并只在地表寻找安全落点。

`/tpcancel` 用于取消自己当前正在等待执行的传送，例如延迟中的 home、shared home、warp、back、worldspawn、RTP、Wild，或已经接受后进入等待阶段的 TPA/TPAHere。它不会取消尚未被接受的 TPA 请求。

**示例：**

```bash
/back               # 回到死亡点
/back preview       # 查看当前可用的 back 记录
/home base          # 回到名为“base”的 home
/sharedhome camp    # 前往已订阅的共享 home“camp”
/warp market        # 前往公共 warp“market”
/worldspawn true    # 强制回到 worldspawn，跳过安全检查
/rtp                # 进行一次随机传送
/tpcancel           # 取消自己正在等待的传送
```

## 玩家管理命令

```bash
/sethome <name>
/tmphome <name>
/delhome <name>
/renamehome <name> <newName>
/updatehome <name>
/defaulthome <name>
/sharehome <name>
/homes
/homes <page>
/homes filter prefix <letter>
/homes filter dimension <dimension>
/homes sort <name|sequence> [asc|desc]
/homes <page> filter prefix <letter>
/homes <page> filter dimension <dimension>
/homes <page> sort <name|sequence> [asc|desc]
/sharedhomes
/sharedhomes <page>
/sharedhomes filter prefix <letter>
/sharedhomes filter dimension <dimension>
/sharedhomes sort <name|sequence> [asc|desc]
/sharedhomes <page> filter prefix <letter>
/sharedhomes <page> filter dimension <dimension>
/sharedhomes <page> sort <name|sequence> [asc|desc]
/warps
/warps <page>
/warps filter prefix <letter>
/warps filter dimension <dimension>
/warps sort <name|sequence> [asc|desc]
/warps <page> filter prefix <letter>
/warps <page> filter dimension <dimension>
/warps <page> sort <name|sequence> [asc|desc]
```

这一组命令主要用于管理自己的 home，或者查看服务器上已经存在的 warp。

`/sethome` 用来在当前位置创建一个新的 home。
`/tmphome` 则是一个临时 home，一定时间后会自动删除（默认是7天）。
`/delhome`、`/renamehome` 和 `/updatehome` 分别用于删除、重命名和更新已有的 home 位置。
`/defaulthome` 用来指定 `/home` 在不带参数时应该优先使用哪一个 home。
`/sharehome` 用于发布一个非临时 home，向在线玩家发送可订阅的共享信息；再次执行会重新广播同一个发布。
`/homes` 用于查看自己当前保存的 home 列表，并可进入管理页更新、设置默认、确认删除、发布或撤回共享。
`/sharedhomes` 用于查看已经订阅的共享 home，并支持取消订阅和控制个人地图可见性。
三个列表都支持页码、按首字母过滤、按维度过滤，以及按名称或添加顺序排序。
`/warps` 则用于查看服务器上可用的公共 warp，同样支持页码、过滤和排序。
维度参数既可以直接使用原始世界 ID，例如 `minecraft:overworld`，也可以使用 `overworld`、`nether`、`end` 这类简写别名。

**示例：**

```bash
/sethome base            # 设置名为“base”的家
/sethome mine            # 设置名为“mine”的家
/tmphome temp            # 设置一个名为“temp”的临时家
/updatehome base         # 把“base”更新到当前位置
/defaulthome base        # 设置默认的家为“base”
/sharehome base          # 发布“base”并向在线玩家广播
/sharedhomes             # 查看自己订阅的共享 home
/renamehome mine cave    # 将名为“mine”的家重命名为“cave”
/homes 2                 # 查看 home 列表第 2 页
/warps 2 filter prefix a # 查看 warp 列表名称以 "a" 开头的 warp 的第 2 页
```

## TPA 相关命令

```bash
/tpa <player>
/tpahere <player>
/tpaaccept <player>
/tpaaccept <player> <requestId>
/tpadeny <player>
/tpadeny <player> <requestId>
/trust all
/trust all tpa <accept|default|deny>
/trust all tpa <accept|default|deny> tpahere <accept|default|deny>
/trust all tpahere <accept|default|deny>
/trust all tpahere <accept|default|deny> tpa <accept|default|deny>
/trust player <player>
/trust player <player> tpa <accept|default|deny>
/trust player <player> tpa <accept|default|deny> tpahere <accept|default|deny>
/trust player <player> tpahere <accept|default|deny>
/trust player <player> tpahere <accept|default|deny> tpa <accept|default|deny>
/trust <player>
/trust <player> tpa <accept|default|deny>
/trust <player> tpa <accept|default|deny> tpahere <accept|default|deny>
/trust <player> tpahere <accept|default|deny>
/trust <player> tpahere <accept|default|deny> tpa <accept|default|deny>
```

这组命令用于处理玩家之间的传送请求。

`/tpa <player>` 表示你要传送到对方那里。
`/tpahere <player>` 表示请求对方传送到你这里。
`/tpaaccept` 和 `/tpadeny` 用于接受或拒绝请求，既可以按玩家名处理，也可以按请求 ID 处理。
`/trust` 用于管理信任规则。你可以为所有玩家或特定玩家设置默认行为：`accept` 表示自动接受请求，`deny` 表示自动拒绝请求，`default` 表示走标准的手动请求流程。单个玩家的覆盖规则优先于全局默认规则。

**示例：**

```bash
/tpa Steve          # 请求传送到 Steve 身边
/tpahere Alex       # 请求 Alex 传送到自己这里
/tpaaccept Steve    # 接受来自 Steve 的请求
/tpadeny Alex       # 拒绝来自 Alex 的请求
/trust all tpa accept tpahere deny  # 自动接受所有 TPA，自动拒绝所有 TPAHere
/trust Steve tpa accept             # 自动接受来自 Steve 的 TPA 请求
/trust Steve                        # 查看对 Steve 的信任规则
/trust all                          # 查看全局信任规则
```

## 管理员命令

```bash
/tpc help
/tpc reload
/tpc status
/tpc debug <true|false>
/tpc enable <module>
/tpc disable <module>
```

这一组命令主要用于查看帮助、重载配置，以及启用或禁用模块。它们作用在整个服务器层面，而不是某一个玩家自己的数据。

`/tpc help` 用于查看管理员命令帮助。
`/tpc reload` 用于重新加载配置文件。
`/tpc status` 用于查看模块状态，并可以快速开关模块。
`/tpc debug` 用于开启或关闭额外调试日志。
`/tpc enable` 和 `/tpc disable` 用于控制各个模块的启用状态。

**示例：**

```bash
/tpc disable tpa   # 关闭 TPA 模块
/tpc enable integration # 启用地图联动模块
/tpc reload        # 重新加载配置文件
/tpc debug true    # 临时开启调试日志
```

## 运行时配置命令

```bash
/tpc config teleporting delay <seconds>                 # 全局传送延迟
/tpc config teleporting cooldown <seconds>              # 全局传送冷却
/tpc config teleporting preload <true|false>            # 是否预加载目标区块
/tpc config teleporting preloadRadius <chunks>          # 目标预加载半径
/tpc config teleporting defaultSafetyCheck <true|false> # 默认是否启用目标安全检查
/tpc config teleporting effects <true|false>            # 是否播放传送音效和粒子
/tpc config teleporting restoreRotation <true|false>     # 传送时是否恢复保存的朝向
/tpc config back deleteAfterTeleport <true|false>       # 传送后删除死亡记录
/tpc config home max <count>                            # 每位玩家最多 home 数量
/tpc config home deleteInvalid <true|false>             # 传送发现目标世界不可用时是否删除无效 home
/tpc config home sharedMax <count>                      # 每位玩家最多同时发布的共享 home 数量
/tpc config home sharedBroadcastCooldown <seconds>      # 同一玩家两次共享广播的最小间隔
/tpc config tpa expireTime <seconds>                    # TPA 请求过期时间
/tpc config warp max <count>                            # 全局 warp 数量上限
/tpc config warp deleteInvalid <true|false>             # 传送发现目标世界不可用时是否删除无效 warp
/tpc config worldspawn world <worldId>                  # worldspawn 所在世界
/tpc config rtp minRadius <blocks>                      # RTP 最小半径
/tpc config rtp maxRadius <blocks>                      # RTP 最大半径
/tpc config wild minRadius <blocks>                     # Wild 最小半径（至少 128）
/tpc config wild maxRadius <blocks>                     # Wild 最大半径
/tpc config integration syncIntervalSeconds <seconds>   # 地图联动同步间隔
```

这些命令会直接修改当前配置，并把结果写回配置文件。对于大多数日常调整来说，优先使用这里的命令会比手动修改 JSON 更方便。

`teleporting` 这一组主要控制全局传送延迟、冷却、目标预加载、目标安全检查默认值、传送朝向恢复和传送效果。
`back`、`home`、`tpa`、`warp`、`worldspawn`、`rtp`、`wild` 和 `integration` 这一组则分别对应各模块最常用的运行参数。

**示例：**

```bash
/tpc config teleporting delay 3            # 全局传送延迟设为 3 秒
/tpc config teleporting cooldown 10        # 全局传送冷却设为 10 秒
/tpc config teleporting preload true       # 开启目标区块预加载
/tpc config teleporting defaultSafetyCheck true # 默认启用目标安全检查
/tpc config home max 5                     # 每位玩家最多 5 个 home
/tpc config rtp maxRadius 100              # RTP 最大半径设为 100
/tpc config rtp minRadius 10               # RTP 最小半径设为 10
/tpc config integration syncIntervalSeconds 10 # 地图联动同步间隔设为 10 秒
```

## Warp 管理命令

```bash
/setwarp <name>
/delwarp <name>
/renamewarp <name> <newName>
/updatewarp <name>
```

这一组命令专门用于维护全局 `warp`，虽然也是管理员使用，但它们并不挂在 `/tpc` 子树下面，更接近内容管理命令，而不是系统配置命令。

`/setwarp` 用于把当前位置保存为新的公共 warp。
`/delwarp` 用于删除一个已有的公共 warp。
`/renamewarp` 用于修改已有 warp 的名称。
`/updatewarp` 用于保留名称不变、仅把现有 warp 更新到当前位置。

**示例：**

```bash
/setwarp market         # 创建名为“market”的公共 warp
/updatewarp market      # 把“market”更新到当前位置
/renamewarp market shop # 将“market”重命名为“shop”
/delwarp shop           # 删除名为“shop”的公共 warp
```

## 地图联动命令

```bash
/maphome <name> <true|false>
/mapwarp <name> <true|false>
/gwarpmap <name> <true|false>
```

`/maphome` 用于控制某个 home 是否在当前玩家自己的地图联动中显示。
`/mapwarp` 用于控制某个 warp 是否在当前玩家自己的地图联动中显示。
`/gwarpmap` 用于直接调整某个 warp 的全局地图可见性，这会影响它是否继续作为公共航点同步给玩家。全局可见性列表现在通过 `/warps` 页面中的管理员控制项查看和操作。

**示例：**

```bash
/maphome base false       # 在自己的地图上隐藏 home“base”
/mapwarp market false     # 在自己的地图上隐藏 warp“market”
/gwarpmap market true     # 让 warp“market”重新作为公共航点同步
```

## 使用时要注意

如果某条命令本身存在，但执行时提示不可用，先检查对应模块是否已经被禁用。
如果命令看起来已经执行，却没有立刻发生传送，还需要继续确认全局 `delay` 和 `cooldown` 是否正在生效。
如果你想看每个模块更具体的行为，例如默认 home、死亡点记录、随机传送失败原因，继续去 [5 模块说明](5-Module-Details) 会更合适。
