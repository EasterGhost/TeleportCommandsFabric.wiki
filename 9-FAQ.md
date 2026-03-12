# 9 常见问题

<p><span style="opacity:.65">中文版本</span> <span style="opacity:.55">|</span> <strong><a href="EN-9-FAQ">English version</a></strong></p>

## 这是纯服务端模组吗？

核心功能可以仅在服务端运行。若客户端也安装了本模组，使用体验会更完整，并且可以与 Xaero 做进一步联动。

## 如何开启/关闭某个模块？

```bash
/tpc enable/disable <module>
```

`/teleportcommands enable/disable <module>` still works as a compatibility alias.

当前可用的模块名如下：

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

这会关闭服务端的周期同步。客户端请求节流仍会继续按客户端侧的独立逻辑工作。
