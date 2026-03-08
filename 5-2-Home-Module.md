# Home 模块

## 功能

这个模块为每位玩家提供个人 `home` 列表，并支持设置默认 home。

## 命令

```mcfunction
/sethome <name>
/home <name>
/delhome <name>
/renamehome <name> <newName>
/defaulthome <name>
/homes
```

## 配置

主要相关的配置有 `home.enabled`、`home.playerMaximum`、`home.deleteInvalid`、`teleporting.delay` 和 `teleporting.cooldown`。

## 行为说明

当 `/home` 不带名称时，系统会优先使用默认 home。`home.playerMaximum` 用来限制每位玩家可保存的数量，而 `home.deleteInvalid=true` 时，加载存储会自动清理失效的 home。
