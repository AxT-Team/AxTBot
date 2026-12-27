<p align="center">
  <img src="https://raw.githubusercontent.com/AxT-Team/AxTBot-Home/main/assets/mark.svg" width="72" height="72" alt="AxTBot">
</p>

<h1 align="center">AxTBot</h1>

<p align="center">用 Python 编写 QQ 机器人插件，处理群聊、私聊和按钮交互。</p>

<p align="center">
  <a href="https://docs.axtn.net/axtbot/">使用文档</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="plugins/axtbot_plugin_test/">示例插件</a> ·
  <a href="https://github.com/AxT-Team/AxTBot/issues">问题反馈</a>
</p>

AxTBot v2.2 基于 FastAPI，通过 QQ 开放平台的 Webhook 接收事件。框架负责验证请求、解析消息，再把事件交给匹配的插件。你可以从一条指令开始：

```python
from app import on_command
from app.classes import Message, PluginMetadata

__meta__ = PluginMetadata(name="ping", version="1.0.0")


@on_command("ping")
async def ping(event: Message):
    await event.reply("pong")
```

把这段代码保存为 `plugins/ping/__init__.py`。启动时，AxTBot 会自动加载这个插件。接入 QQ 后，在群里 @机器人 并发送 `/ping`，它就会回复 `pong`。

## 快速开始

准备好 **Python 3.11 或更高版本**、Git 和 [uv](https://docs.astral.sh/uv/getting-started/installation/)，并在 QQ 开放平台创建机器人，获取 AppID 和 Bot Secret。

### 1. 下载项目并安装依赖

```sh
git clone https://github.com/AxT-Team/AxTBot.git
cd AxTBot
uv sync
```

`uv sync` 会创建项目虚拟环境并安装依赖。后续命令都在仓库根目录执行。

### 2. 配置机器人

复制 [`.env.example`](.env.example) 并命名为 `.env.local`。用文本编辑器打开 `.env.local`，填入机器人的凭据：

```dotenv
FRAMEWORK_APPID="你的 AppID"
FRAMEWORK_BOT_SECRET="你的 Bot Secret"
```

模板使用端口 `8080`、指令前缀 `/` 和插件目录 `plugins/`。其他设置见[配置项说明](https://docs.axtn.net/axtbot/getting-started/configuration/)。

### 3. 启动并检查服务

如果要试用开头的 `/ping`，先创建 `plugins/ping/` 目录并保存示例代码，然后启动：

```sh
uv run axtbot run
```

按模板配置在本地启动后，用浏览器打开 `http://127.0.0.1:8080/api/heartbeat`。看到以下响应，说明本地服务已运行：

```json
{"code": 200, "message": "I'm online!"}
```

### 4. 接收 QQ 消息

1. 为服务配置公网可访问的 HTTPS 地址。可以用 Nginx 或 Caddy 转发请求，也可以让框架直接加载证书，详见 [Webhook 接入](https://docs.axtn.net/axtbot/getting-started/webhook/)。
2. 在 QQ 开放平台将回调地址设为 `https://你的域名/webhook`，订阅群聊 @ 消息事件 `GROUP_AT_MESSAGE_CREATE`。
3. 在已添加机器人的群里 @机器人 并发送 `/ping`。如果在服务启动后才添加插件，请先重启服务。

> **本地在线，群里却没有回复？** 先看启动日志里是否加载了 `ping`，再确认 QQ 平台的回调校验和事件订阅。`/webhook` 只接收 POST 推送，直接用浏览器打开返回 `405` 是正常的。

## 插件开发

| 想实现的功能 | 从这里开始 |
| --- | --- |
| 响应指令、匹配关键词 | 用 `@on_command("ping")` 注册指令，或用 `@on_message("天气")` 匹配包含关键词的消息。[事件与装饰器](https://docs.axtn.net/axtbot/guides/decorators/) |
| 区分群聊和私聊 | 将处理函数的 `event` 参数标注为 `GroupMessage` 或 `PrivateMessage`，两者都处理时使用 `Message`。[创建插件](https://docs.axtn.net/axtbot/guides/plugin-basics/) |
| 发送图片、Markdown 和按钮 | 通过 `event.reply()` 发送消息，用 `@on_interaction()` 接收交互事件。[消息与富媒体](https://docs.axtn.net/axtbot/guides/messaging/) |
| 等待用户继续回答 | 用 `SessionManager` 创建会话，等待下一条消息并设置超时。[多轮会话](https://docs.axtn.net/axtbot/guides/sessions/) |

仓库中的[测试插件](plugins/axtbot_plugin_test/__init__.py)展示了如何组合这些功能。插件既可以放在 `plugins/` 下，也可以通过 Python 包的 `axtbot.plugins` 入口点分发。详见[插件发布与商店](https://docs.axtn.net/axtbot/guides/plugin-store/)。

<details>
<summary>开发计划</summary>

- [x] 统一扩展模块规范
- [ ] 统一 API 响应格式
- [ ] 添加 WebUI 和交互式控制台
- [ ] 将框架核心组件打包发布
- [ ] 接入 AxT Dash OAuth 2.0，验证后台 API 事件
- [ ] 支持框架热重载
- [ ] 支持在 WebSocket 和 Webhook 之间切换
- [ ] 将 QQ 适配器与核心事件逻辑解耦

</details>

<details>
<summary>历史版本与致谢</summary>

- v2 系列：[AxTBot v2.1](https://github.com/AxT-Team/AxTBot/tree/AxTBot-v2.1) · [AxTBot v2](https://github.com/AxT-Team/AxTBot/tree/AxTBot-v2)
- 基于 `qq-botpy` 和 WebSocket 的旧版：[AxTBot v1](https://github.com/AxT-Team/AxTBot/tree/AxTBot-v1)
- 早期 Mirai 与 CQ 版本：[ATBot](https://github.com/XiaoXianHW/ATBot) · [Ebackup](https://github.com/AxT-Team/Ebackup)

Hypixel 查询模块基于 [Spelako](https://github.com/Spelako) 的项目修改，相关代码见 [HypixelAPI-Python](https://github.com/AxT-Team/HypixelAPI-Python)。

</details>

## 许可

本项目采用 [GNU AGPL v3.0](LICENSE)。

**项目方关于使用范围的声明：**

> 禁止任何企业直接将本代码用于商业产品或服务。若企业希望商业使用，请联系作者获取例外许可。
>
> 欢迎学习代码思路、独立实现类似功能（无论是否开源），以及在非商业场景下使用或修改本项目。
>
> 独立实现指未引用本项目任何源代码，且未侵犯著作权的新创作品。
