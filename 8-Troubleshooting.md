# 8 故障排查

<p><span style="opacity:.65">中文版本</span> <span style="opacity:.55">|</span> <strong><a href="EN-8-Troubleshooting">English version</a></strong></p>

## 命令不可用

先检查模块是否被禁用，例如使用 `/tpc enable <module>` 重新启用；再确认自己是否有对应权限，并检查命令拼写是否正确，例如 `worldspawn` 和 `rtp`。

## 配置改了没效果

如果是手动修改配置文件，需要执行 `/tpc reload`；如果是使用管理员命令修改，配置通常会直接保存，不需要额外重载。同时也要确认 JSON 内容本身没有损坏。

## 需要更多日志

排查偶发问题时，可以临时执行 `/tpc debug true` 开启额外调试日志。问题复现并收集完日志后，建议执行 `/tpc debug false` 关闭，避免长期输出不必要的诊断信息。

## `/back` 失败

`/back` 默认查的是死亡点，服务器重启后这条记录会清空。如果目标点不安全，而且没有关闭安全检查，也可能导致传送失败。如果你刚刚使用过 `home`、`warp`、`worldspawn` 或 `rtp` 之类的传送命令，也可以进一步尝试 `/back tp`。

## `/rtp` 失败

这类问题通常先看 `rtp.maxRadius` 和 `rtp.minRadius` 是否设置得过小。另外，在某些地形或受限区域中，系统也可能一直找不到安全位置。

## `/wild` 失败

先确认 `wild` 模块已启用，并检查 `wild.minRadius` 不高于 `wild.maxRadius`。Wild 不支持带天然顶层天花板的维度，例如下界；远处区块加载失败、世界边界限制或四批候选都没有安全地表位置时，本次操作也会失败。玩家切换维度或执行 `/tpcancel` 会取消当前搜索。

## 地图航点不刷新

先确认使用的是标准版，并确认 `integration` 模块已启用（配置文件中对应 `xaero.enabled=true`）。若 `syncIntervalSeconds` 设置较大，可能需要等待一段时间才会看到更新；如果刚手动修改过配置文件，请先执行 `/tpc reload`。

对于 Xaero 或 JourneyMap，检查客户端是否安装标准版 TeleportCommandsFabric 和对应地图模组。如果只有个别 `home`、共享 home 或 `warp` 没显示，不一定是同步失败，也可能是它已经在对应列表中被隐藏。共享 home 还必须处于已订阅状态。重新连接服务器会重新建立同步状态并整理本地同步航点。

对于 BlueMap，检查服务端是否安装并成功启用了 BlueMap，以及 warp 所在维度是否存在对应的 BlueMap world/map。BlueMap 只展示 warp，不展示个人 home，也不受 `/mapwarp` 或 `/gwarpmap` 的客户端地图可见性设置影响。

如果检查了上述内容仍然不同步，则使用 `/tpc debug true` 开启调试日志，观察服务端是否有发送航点快照的记录。客户端未安装地图模组，或没有安装标准版 mod 时，服务端不会发送航点快照。
