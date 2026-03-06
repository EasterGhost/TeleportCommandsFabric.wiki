# TPA 模块

## 功能

提供玩家之间的传送请求与响应流程。

## 命令

```mcfunction
/tpa <player>
/tpahere <player>
/tpaaccept <player>
/tpadeny <player>
```

## 配置

- `tpa.enabled`
- `tpa.requestExpireTime`
- `teleporting.delay`
- `teleporting.cooldown`

## 行为说明

- 请求会在超时后失效
- 真正执行传送时，仍然受全局 delay 和 cooldown 约束
