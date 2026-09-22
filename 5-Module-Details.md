# 5 模块说明

<p><span style="opacity:.65">中文版本</span> <span style="opacity:.55">|</span> <strong><a href="EN-5-Module-Details">English version</a></strong></p>

这一章将主要功能分别展开说明。在大致了解模组整体结构之后，再回头查看某个模块的命令、配置和实际表现，通常会更容易定位问题。

其中，`back` 主要处理死亡点返回，`home` 和 `warp` 分别对应个人传送点与全局传送点，`tpa` 用于玩家之间的互传请求，`worldspawn` 负责出生点传送，`rtp` 与 `wild` 分别覆盖近距离随机传送和长距离探索。地图联动单独放在一页中说明，因为它与前面的传送数据有关，同时又依赖客户端地图模组。

**如果只想先抓重点，可以这样看：**

- 日常最常用的是 `home`、`warp` 和 `tpa`。
- 特殊场景常会用到 `back`、`worldspawn`、`rtp` 和 `wild`。
- 需要地图联动时，看 `integration` / 地图联动页面。

你可以按顺序阅读，也可以直接进入当前正在使用的模块页面：

- [5.1 Back 模块](5-1-Back)
- [5.2 Home 模块](5-2-Home-Module)
- [5.3 TPA 模块](5-3-TPA)
- [5.4 Warp 模块](5-4-Warp)
- [5.5 WorldSpawn 模块](5-5-WorldSpawn)
- [5.6 RTP 模块](5-6-RTP)
- [5.7 地图联动模块](5-7-Xaero)
- [5.8 Wild 模块](5-8-Wild)
