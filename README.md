# ACE Music · Ace Data Cloud for NoneBot 2

<img src="https://cdn.acedata.cloud/acemusic-icon-52deddfc87b9.png" height="64" width="64" alt="ACE Music" />

在 OneBot V11 的超级用户私聊中提交一次歌曲创作，并用原任务 ID 查询结果。创作会使用所选应用的 Credits。

从作者发行页安装独立插件：

```sh
python -m pip install https://github.com/AceDataCloud/NoneBotPluginAceMusicStandalone/releases/download/v0.1.0/nonebot_plugin_ace_music-0.1.0-py3-none-any.whl
```

在 NoneBot 项目中启用 OneBot V11 适配器并加载 `nonebot.load_plugin("nonebot_plugin_ace_music")`。在 [Ace 应用](https://platform.acedata.cloud/console/applications?utm_source=nonebot&utm_medium=referral&utm_campaign=evergreen) 中开通 ACE Music，再配置机器人环境：

```dotenv
SUPERUSERS='["12345"]'
ACE_MUSIC_API_TOKEN=your-application-key
```

如果应用密钥限制了 API，请允许 `/acemusic/audios` 和 `/acemusic/tasks`。未配置密钥时插件可以加载，相关私聊命令会返回配置提示。

- `/acemusic创作 提示词` 提交一次歌曲创作并返回任务 ID。
- `/acemusic任务 原任务ID` 查询该任务。机器人以私聊文本返回终态中已交付的 HTTPS 音频链接。

可与 `nonebot-plugin-acemusic` 套件同时使用。独立入口使用自己的命令与令牌，套件原有的 `/创作音乐` 和 `/媒体创作` 可继续使用。请在调用前确认服务价格与权限。

[产品图标来源](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.AceDataCloud%2Fmcp-acemusic/versions/latest) · [原套件](https://github.com/AceDataCloud/NoneBotPluginAceMusic)
