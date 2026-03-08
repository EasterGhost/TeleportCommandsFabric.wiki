# Warp 模块

## 功能

这个模块提供全服共享的 `warp` 点，由管理员维护，玩家可以直接使用。

## 命令

```mcfunction
/warp <name>
/warps
/setwarp <name>
/delwarp <name>
/renamewarp <name> <newName>
```

## 配置

主要相关的配置有 `warp.enabled`、`warp.maximum`、`warp.deleteInvalid`、`teleporting.delay` 和 `teleporting.cooldown`。

## 行为说明

`warp.maximum=0` 表示不限制数量。`/setwarp`、`/delwarp` 和 `/renamewarp` 由管理员维护；当 `warp.deleteInvalid=true` 时，加载存储时会自动清理无效的 warp。
