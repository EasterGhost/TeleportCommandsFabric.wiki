# 8 Data and Storage

## 配置文件

- 路径：`config/teleport_commands.json`
- 首次启动自动创建
- 带 `version` 字段，启动时会检查并迁移

## 持久化数据

- 路径：世界存档目录下 `TeleportCommands/storage.json`
- 内容：全局 `warp` 和玩家 `home`
- 首次启动自动创建

## 非持久化数据

- 最近死亡点由内存中的 `DeathLocationStorage` 维护
- 服务器重启后，`/back` 死亡记录会被清空
- 传送冷却和待执行传送也会在服务器启动时清空

## 清理行为

- `home.deleteInvalid=true` 时，加载存储会清理无效 home
- `warp.deleteInvalid=true` 时，加载存储会清理无效 warp
- 存储结构版本高于当前模组支持版本时，启动会直接报错
