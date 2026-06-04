# 7 数据与存储

<p><span style="opacity:.65">中文版本</span> <span style="opacity:.55">|</span> <strong><a href="EN-7-Data-and-Storage">English version</a></strong></p>

## 配置文件

- 路径：`config/teleport_commands.json`
- 首次启动自动创建
- 带 `version` 字段，启动时自动迁移旧格式

## 持久化数据

v2.0 起采用 NBT 格式存储，位于世界存档目录下 `TeleportCommands/`：

| 文件 | 内容 |
|------|------|
| `global.dat` | 全局 warp 数据 |
| `player/<UUID>.dat` | 单个玩家的 home 数据（按需加载） |
| `recorded_locations.dat` | 全局死亡点和上次传送位置记录 |

首次从旧版本升级时，`storage.json` 会自动迁移到上述新格式，迁移完成后旧文件重命名为 `storage.json.bak`。

## 非持久化数据

- 传送冷却和待执行传送在服务器启动时清空
- 死亡点和上次传送位置虽持久化到 `recorded_locations.dat`，但仅在正常关服时写入，服务端崩溃可能丢失

## 清理行为

- `home.deleteInvalid=true` 时，加载会清理无效 home（维度已不存在）
- `warp.deleteInvalid=true` 时，加载会清理无效 warp
- 过期的临时 home 会在刷新时自动清理
- 存储结构版本高于当前模组支持版本时，启动会直接报错
