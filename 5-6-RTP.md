# RTP 模块

## 功能

这个模块会在配置半径内查找随机目标点，并尝试进行安全传送。

## 命令

```mcfunction
/rtp
/wild
/teleportcommands config rtp radius <blocks>
```

## 配置

主要相关的配置有 `wild.enabled`、`wild.radius`、`teleporting.delay` 和 `teleporting.cooldown`。

## 行为说明

`/wild` 是 `/rtp` 的别名，`wild.radius` 的最小值为 `1`。如果系统始终找不到可用的目标点，命令就会失败。
