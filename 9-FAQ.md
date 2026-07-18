# 9 常见问题

<p><span style="opacity:.65">中文版本</span> <span style="opacity:.55">|</span> <strong><a href="EN-9-FAQ">English version</a></strong></p>

## 这是纯服务端模组吗？

核心功能可以仅在服务端运行。若客户端也安装了本模组，使用体验会更完整，并且可以与支持的地图模组做进一步联动。

## 客户端必须安装本模组吗？

不必须。`home`、共享 home、`warp`、`back`、`tpa`、`worldspawn`、`rtp`、`wild` 等基础命令都可以纯服务端使用。

客户端安装本模组主要用于改善命令发送体验，并在同时安装支持的地图模组时启用地图联动。

## 这个模组会大范围修改游戏行为吗？

不会。服务端侧 mixin 很克制，主要用于记录玩家死亡位置。命令注册、配置、存储和传送服务是模组自己的逻辑。

客户端侧 mixin 主要服务于地图联动和命令发送体验。没有安装客户端模组时，基础服务端命令不受影响。

## 如何开启/关闭某个模块？

```bash
/tpc enable/disable <module>
```

当前可用的模块名如下：

- `back`
- `home`
- `tpa`
- `warp`
- `worldspawn`
- `rtp`
- `wild`
- `integration`

## `warp.maximum=0` 是什么意思？

表示不限制全局 warp 数量。

## 调试日志默认开启吗？

不是。额外调试日志默认关闭。需要排查问题时，可以临时执行：

```bash
/tpc debug true
```

排查结束后建议关闭：

```bash
/tpc debug false
```

## 为什么开启 `defaultSafetyCheck` 后仍然没有目标安全检查？

已知目标传送的安全检查需要同时满足两个条件：

- `teleporting.preloadEnabled=true`
- `teleporting.defaultSafetyCheck=true`，或本次命令显式传入 `<disableSafetyCheck>=false`

如果目标预加载关闭，`home`、`sharedhome`、`warp`、`back`、`worldspawn` 这类已知目标传送会直接使用原目标点。RTP 与 Wild 不受这个规则影响，它们使用各自独立的落点安全逻辑。

## 为什么重启后共享 home 不见了？

共享 home 的发布和订阅是有意设计成运行时状态，不写入存储。服务器重启后需要发布方重新执行 `/sharehome`，其他玩家再从广播中订阅。源 home 本身不会因此丢失。

## 地图联动同步间隔可以设为 `0` 吗？

不可以作为有效值生效。当前最小值规范为 `1` 秒，配置加载和管理员命令都会把过低的值钳制到最小值。配置文件字段名仍然是 `xaero.syncIntervalSeconds`，管理员命令使用 `/tpc config integration syncIntervalSeconds <seconds>`。客户端请求节流仍会继续按客户端侧的独立逻辑工作。
