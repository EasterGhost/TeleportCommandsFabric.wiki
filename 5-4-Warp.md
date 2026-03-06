# Warp 模块

## 功能

提供全服共享的 warp 点，由管理员维护，玩家可直接使用。

## 命令

```mcfunction
/warp <name>
/warps
/setwarp <name>
/delwarp <name>
/renamewarp <name> <newName>
```

## 配置

- `warp.enabled`
- `warp.maximum`
- `warp.deleteInvalid`
- `teleporting.delay`
- `teleporting.cooldown`

## 行为说明

- `warp.maximum=0` 表示不限数量
- `/setwarp`、`/delwarp`、`/renamewarp` 由管理员维护
- `warp.deleteInvalid=true` 时，加载存储会清理无效 warp
