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

## 备份建议

升级或大规模调整配置前，建议先正常停服，再备份以下内容：

- `config/teleport_commands.json`
- 世界存档目录下的 `TeleportCommands/`
- 如果旧版文件仍存在：世界存档目录下的 `TeleportCommands/storage.json`

`global.dat` 和 `player/<UUID>.dat` 是新版 tpc 的 home/warp 数据的主体，优先级最高。`recorded_locations.dat` 保存死亡点和上次传送位置，也属于当前运行数据，但重要性通常低于 home/warp。

如果升级后看到 `storage.json.bak`，通常说明旧版 `storage.json` 已经迁移并归档。迁移失败时不要直接删除旧文件或 `.bak` 文件，应先保留备份并查看服务端日志。

## 非持久化数据

- 传送冷却和待执行传送在服务器启动时清空
- 共享 home 的发布、订阅和个人地图可见性都是运行时状态，服务器重启后清空；源 home 本身仍按正常 home 数据持久化
- 死亡点和上次传送位置虽持久化到 `recorded_locations.dat`，但仅在正常关服时写入，服务端崩溃可能丢失

## 清理行为

- `home.deleteInvalid=true` 时，执行 home 传送发现目标世界不可用才会删除对应无效 home
- `warp.deleteInvalid=true` 时，执行 warp 传送发现目标世界不可用才会删除对应无效 warp
- 过期的临时 home 会在刷新时自动清理
- 存储结构版本高于当前模组支持版本时，启动会直接报错
