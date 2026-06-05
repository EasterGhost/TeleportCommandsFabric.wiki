# RTP 模块

<p><span style="opacity:.65">中文版本</span> <span style="opacity:.55">|</span> <strong><a href="EN-5-6-RTP">English version</a></strong></p>

## 功能

这个模块会在配置半径内查找随机目标点，并尝试进行安全传送。

它常用于探索型、生存型或活动型服务器，用来打散玩家位置，或者提供一种不依赖固定点位的移动方式。

## 适用场景

当服务器希望玩家离开主城后自行探索地图，或者希望提供一种相对受控的随机移动方式时，`rtp` 会很合适。

## 命令

```bash
/rtp
/wild
```

## 配置

主要相关的配置有 `rtp.enabled`、`rtp.maxRadius`、`rtp.minRadius`、`teleporting.delay` 和 `teleporting.cooldown`。

## 行为说明

`/wild` 是 `/rtp` 的别名。`rtp.maxRadius` 和 `rtp.minRadius` 共同决定随机范围，两者的最小值都是 `1`。如果系统始终找不到可用的目标点，命令就会失败。

随机传送并不是”随便找个点就过去”，而是会先尝试在给定半径里找到可站立、可落地的位置。因此地形越复杂、限制越多，失败概率通常也会更高。真正执行传送时，这个模块同样会遵守全局 `delay` 和 `cooldown` 配置。RTP 使用独立的随机落点安全检查，不受 `teleporting.defaultSafetyCheck` 或目标传送预加载开关影响。

## 使用时要注意

如果玩家经常反馈 `/rtp` 失败，优先检查 `rtp.maxRadius` 和 `rtp.minRadius` 是否设置得过小，或者当前世界环境是否让可用落点太少。对于极端地形或高限制区域，这个命令本来就更难找到合适的位置。
