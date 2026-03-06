# 2 Features Overview

TeleportCommandsFabric 提供统一的服务端传送体系，而不是一组彼此独立的零散命令。

## 主要能力

- `back`：返回最近一次死亡点
- `home`：玩家个人家点，支持默认家
- `tpa` / `tpahere`：玩家间传送请求
- `warp`：全服共享传送点
- `worldspawn`：传送到指定世界出生点
- `rtp` / `wild`：随机传送
- `xaero`：将 `warp` 和 `home` 同步到 Xaero 客户端航点

## 共享机制

- 全局 `delay`：发起传送后等待多久才执行
- 全局 `cooldown`：本次传送完成后多久才能再次使用
- 模块开关：支持运行时启用或禁用功能模块
- 在线配置：大部分常用配置都可以通过 `/teleportcommands config ...` 修改

## 运行方式

- 核心命令是服务端逻辑
- Xaero 同步是可选增强，只有安装 Xaero 的客户端才会看到航点效果
