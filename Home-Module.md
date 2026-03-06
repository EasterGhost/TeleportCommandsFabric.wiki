# Home Module

## 功能

为每位玩家提供个人 home 列表，并支持默认 home。

## 命令

```mcfunction
/sethome <name>
/home [name]
/delhome <name>
/renamehome <name> <newName>
/defaulthome <name>
/homes
```

## 配置

- `home.enabled`
- `home.playerMaximum`
- `home.deleteInvalid`
- `teleporting.delay`
- `teleporting.cooldown`

## 行为说明

- `/home` 不带名称时，会优先使用默认 home
- `home.playerMaximum` 控制每位玩家能保存的数量
- `home.deleteInvalid=true` 时，加载存储会自动清理失效 home
