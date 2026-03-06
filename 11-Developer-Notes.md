# 11 Developer Notes

## 代码入口

- 服务端初始化：`TeleportCommands.java`
- 命令注册：`commands/` 与 `commands/admin/`
- 配置管理：`storage/ConfigManager.java`
- 持久化存储：`storage/StorageManager.java`
- Xaero 服务端逻辑：`xaero/XaeroSyncServer.java`
- Xaero 客户端逻辑：`client/XaeroSyncClient.java`

## 管理命令现状

- 当前存在一套重构版管理命令：`commands/admin/`
- 仓库中还保留旧版 `commands/Admin.java`
- Wiki 以当前主线实现和命令表面为准，不以旧实现的内部细节为主

## 文档维护建议

- 新增命令时同步更新 [3 Commands](3-Commands)
- 新增配置字段时同步更新 [4 Configuration](4-Configuration)
- 新增模块时，同时更新 [5 Module Details](5-Module-Details)
- 新增模块时，同时更新侧边栏
- 新增模块时，补一个对应独立模块页
