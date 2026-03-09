# 8 故障排查

<p><span style="opacity:.65">中文版本</span> <span style="opacity:.55">|</span> <strong><a href="EN-8-Troubleshooting">English version</a></strong></p>

## 命令不可用

先检查模块是否被禁用，例如使用 `/teleportcommands enable <module>` 重新启用；再确认自己是否有对应权限，并检查命令拼写是否正确，例如 `worldspawn` 和 `rtp`。

## 配置改了没效果

如果是手动修改配置文件，需要执行 `/teleportcommands reload`；如果是使用管理员命令修改，配置通常会直接保存，不需要额外重载。同时也要确认 JSON 内容本身没有损坏。

## `/back` 失败

`/back` 只记录最近一次死亡点，服务器重启后这条记录会清空。如果目标点不安全，而且没有关闭安全检查，也可能导致传送失败。

## `/rtp` 失败

这类问题通常先看 `rtp.radius` 是否过小或设置得不合理。另外，在某些地形或受限区域中，系统也可能一直找不到安全位置。

## Xaero 航点不刷新

先确认 `xaero.enabled=true`，并检查客户端是否已经安装 Xaero。若 `syncIntervalSeconds` 设置较大，可能需要等待一段时间才会看到更新；如果是刚手动修改过配置文件，最好先执行 `/teleportcommands reload`。
