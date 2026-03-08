# 10 开发者说明

## 代码入口

主要入口分布如下：

- 服务端初始化：`TeleportCommands.java`
- 命令注册：`commands/` 与 `commands/admin/`
- 配置管理：`storage/ConfigManager.java`
- 持久化存储：`storage/StorageManager.java`
- Xaero 服务端逻辑：`xaero/XaeroSyncServer.java`
- Xaero 客户端逻辑：`client/XaeroSyncClient.java`

## 管理命令现状

当前仓库中存在一套重构版管理命令，位于 `commands/admin/`。同时也保留了旧版 `commands/Admin.java`。Wiki 默认以当前主线实现和对外命令表面为准，不展开旧实现的内部细节。

## 文档维护建议

新增命令时，应同步更新 [3 命令与配置](3-Commands)；新增配置字段时，应同步更新 [4 配置文件](4-Configuration)。如果引入新模块，除了补上独立页面，也应同时更新 [5 模块说明](5-Module-Details) 和侧边栏。
