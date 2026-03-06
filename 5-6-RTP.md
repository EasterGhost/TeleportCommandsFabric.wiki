# RTP 模块

## 功能

在配置半径内查找随机目标点并尝试安全传送。

## 命令

```mcfunction
/rtp
/wild
/teleportcommands config rtp radius <blocks>
```

## 配置

- `wild.enabled`
- `wild.radius`
- `teleporting.delay`
- `teleporting.cooldown`

## 行为说明

- `/wild` 是 `/rtp` 的别名
- `wild.radius` 最小值为 `1`
- 如果找不到可用目标点，命令会失败
