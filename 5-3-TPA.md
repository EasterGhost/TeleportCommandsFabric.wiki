# TPA 模块

<p><span style="opacity:.65">中文版本</span> <span style="opacity:.55">|</span> <strong><a href="EN-5-3-TPA">English version</a></strong></p>

## 功能

这个模块用于处理玩家之间的传送请求与响应流程。

它适合处理临时性的玩家集合需求，例如会合、带新玩家回基地，或者在多人活动中快速移动。

## 适用场景

TPA 实现了“我要去某个人那边”或“让某个人来我这里”这种即时需求。

## 命令

```bash
/tpa <player>
/tpahere <player>
/tpaaccept <player>
/tpaaccept <player> <requestId>
/tpadeny <player>
/tpadeny <player> <requestId>
```

## 配置

主要相关的配置有 `tpa.enabled`、`tpa.requestExpireTime`、`teleporting.delay` 和 `teleporting.cooldown`。

## 行为说明

请求会在超时后失效，而真正执行传送时，仍然受全局 `delay` 和 `cooldown` 约束。

这个模块把“发起请求”和“真正传送”拆成了两步，所以接受请求并不等于会立刻完成传送，后面的延迟和冷却仍然会继续生效。

## 使用时要注意

如果玩家反馈“已经同意了但没有立刻传送”，多数情况下并不是出错，而是仍在等待全局延迟，或者正处于冷却中。排查时，最好同时查看 `tpa.requestExpireTime` 以及全局 `teleporting` 配置。
