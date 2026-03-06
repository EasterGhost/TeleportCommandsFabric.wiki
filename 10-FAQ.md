# 10 常见问题

## 这是纯服务端模组吗？

仅服务端可以运行，本地安装了本模组后会改善使用体验，并与Xaero联动提供革新式的传送功能。

## 如何开启/关闭某个模块？

```mcfunction
/teleportcommands enable/disable <module>
```

当前模块名：

- `back`
- `home`
- `tpa`
- `warp`
- `worldspawn`
- `rtp`
- `xaero`

## `warp.maximum=0` 是什么意思？

表示不限制全局 warp 数量。

## `xaero.syncIntervalSeconds=0` 是什么意思？

会关闭服务端的周期同步。当前实现下，请求节流会退回到内部默认最小间隔。
