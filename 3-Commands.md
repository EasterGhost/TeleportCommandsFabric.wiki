# 3 命令与配置

这一页主要用于快速查命令。玩家命令、管理员命令和运行时配置命令分别列在下面；其中 `setwarp`、`delwarp` 和 `renamewarp` 也是管理员使用，但它们本身不在 `/teleportcommands` 子命令树下。

## 玩家命令

```mcfunction
/back <disableSafetyCheck>
/sethome <name>
/home <name>
/delhome <name>
/renamehome <name> <newName>
/defaulthome <name>
/homes
/tpa <player>
/tpahere <player>
/tpaaccept <player>
/tpadeny <player>
/warp <name>
/warps
/worldspawn <disableSafetyCheck>
/rtp
/wild
```

这一组命令面向普通玩家使用，是否实际可用还要看当前模块是否启用。

## 管理员命令

```mcfunction
/teleportcommands help
/teleportcommands reload
/teleportcommands enable <back|home|tpa|warp|worldspawn|rtp|xaero>
/teleportcommands disable <back|home|tpa|warp|worldspawn|rtp|xaero>
```

这一组命令主要用于查看帮助、重载配置，以及启用或禁用模块。

## 运行时配置命令

```mcfunction
/teleportcommands config teleporting delay <seconds>
/teleportcommands config teleporting cooldown <seconds>
/teleportcommands config back deleteAfterTeleport <true|false>
/teleportcommands config home max <count>
/teleportcommands config home deleteInvalid <true|false>
/teleportcommands config tpa expireTime <seconds>
/teleportcommands config warp max <count>
/teleportcommands config warp deleteInvalid <true|false>
/teleportcommands config worldspawn world <worldId>
/teleportcommands config rtp radius <blocks>
/teleportcommands config xaero syncIntervalSeconds <seconds>
```

这些配置命令会直接修改当前配置，并把结果写回配置文件。

## 管理型玩家命令

```mcfunction
/setwarp <name>
/delwarp <name>
/renamewarp <name> <newName>
```

这些命令专门用于维护全局 `warp`，与 `/teleportcommands` 的配置子命令是两条不同的入口。
