Welcome to the nonebot-adapter-minecraft wiki!

# 使用该适配器需要的某些前置能力

- 有能力查阅各服务端文档
- 使用过Rcon

# 各端能力

- 原版端
  - 仅支持 `Rcon` + `日志读取程序`
- Spigot
  - 支持 `WebSocket` 完整能力
  - 支持 `Rcon`
- Forge
  - 仅支持 `WebSocket` 纯文本消息，颜色等修饰无效，且仅支持 `send_msg` 接口
  - 支持 `Rcon`
- Fabric
  - 仅支持 `WebSocket` 纯文本消息，颜色等修饰无效，且仅支持 `send_msg` 接口
  - 支持 `Rcon`


# 其他支持

- 支持 [`ChatImage`](https://github.com/kitUIN/ChatImage)
  - 仅需客户端安装 `MOD` 即可