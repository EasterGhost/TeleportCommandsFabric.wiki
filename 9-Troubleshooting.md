# 9 Troubleshooting

## 命令不可用

- 检查模块是否被禁用：`/teleportcommands enable <module>`
- 检查自己是否有对应权限
- 检查命令是否拼写正确，例如 `worldspawn` 和 `rtp`

## 配置改了没效果

- 手动改文件后执行 `/teleportcommands reload`
- 用管理员命令修改时，配置会直接保存，不需要额外 reload
- 检查 JSON 是否损坏

## `/back` 失败

- 该命令只记录最近一次死亡点
- 服务器重启后死亡记录会清空
- 如果目标点不安全且没有禁用安全检查，可能无法落地

## `/rtp` 失败

- 检查 `wild.radius` 是否过小或不合理
- 某些地形或受限区域可能找不到安全位置

## Xaero 航点不刷新

- 确认 `xaero.enabled=true`
- 确认客户端安装了 Xaero
- 检查 `syncIntervalSeconds` 是否过大
- 如刚手动改配置文件，先执行 `/teleportcommands reload`
