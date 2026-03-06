# 3 Commands

## 玩家命令

```mcfunction
/back [disableSafetyCheck]
/sethome <name>
/home [name]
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
/worldspawn [disableSafetyCheck]
/rtp
/wild
```

## 管理员命令

```mcfunction
/teleportcommands help
/teleportcommands reload
/teleportcommands enable <back|home|tpa|warp|worldspawn|rtp|xaero>
/teleportcommands disable <back|home|tpa|warp|worldspawn|rtp|xaero>
```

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

## 管理型玩家命令

```mcfunction
/setwarp <name>
/delwarp <name>
/renamewarp <name> <newName>
```

这些命令由管理员控制全局 warp，不属于 `/teleportcommands` 子树。
