# 10 FAQ

## 这是纯服务端模组吗？

核心传送命令是服务端逻辑。Xaero 同步是可选增强，需要客户端装 Xaero 才能看到结果。

## 如何关闭某个模块？

```mcfunction
/teleportcommands disable <module>
```

当前模块名：

- `back`
- `home`
- `tpa`
- `warp`
- `worldspawn`
- `rtp`
- `xaero`

## 如何重新启用模块？

```mcfunction
/teleportcommands enable <module>
```

## `warp.maximum=0` 是什么意思？

表示不限制全局 warp 数量。

## `xaero.syncIntervalSeconds=0` 是什么意思？

会关闭服务端的周期同步。当前实现下，请求节流会退回到内部默认最小间隔。
