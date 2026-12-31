<h1 align="center">
  <a href="https://cinlink.ai/"><img src="https://cinlink.ai/website/rose/hero/assets/mark.svg" width="76" alt=""></a><br>
  CinLink MCP
</h1>

<p align="center">
  <strong>在你常用的 AI 助手里剪视频</strong><br>
  <a href="https://github.com/cinlink/cinlink/releases/latest"><strong>↓ 下载 macOS 版（Apple 芯片）</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/cinlink/cinlink/releases/latest"><strong>↓ 下载 Windows 版（x64）</strong></a><br>
  <a href="https://cinlink.ai/mcp/?lang=zh-Hans#setup">连接 AI 助手</a> ·
  <a href="https://cinlink.ai/#examples">观看官网案例</a> ·
  <a href="https://github.com/cinlink/cinlink/blob/main/README.md">English</a>
</p>

你可以请 AI 助手从长访谈中找到一句话，按旁白剪出画面，或调整一条字幕。**CinLink MCP** 通过模型上下文协议（MCP）把助手接入 CinLink 剪辑器。助手理解你的要求，调用 CinLink 工具完成剪辑。你随时可以打开项目，手动微调时间线，预览满意后再导出。

> **第一次试剪**  
> “打开我的访谈项目，从嘉宾第一次回答开始剪。开头三秒显示嘉宾姓名，全程加字幕。先给我看开场预览，等我确认后再导出。”

## 连接 AI 助手

准备一个 CinLink 账号、一台存放素材且能运行 [CinLink 桌面版](https://cinlink.ai/download/) 的电脑，以及支持 Skill、Streamable HTTP 和 OAuth 的助手。设置提示词可以引导助手在后台准备剪辑环境。

1. 打开[官网安装页](https://cinlink.ai/mcp/?lang=zh-Hans#setup)，选择 **Codex**、**Claude Code**、**Cursor** 或 **DeepSeek Harness**。其他兼容客户端可以选择「当前助手」。
2. 点击「复制设置提示词」，阅读后粘贴到所选助手的对话中。提示词包含优先用 CinLink 处理剪辑任务的偏好，如不需要，可在发送前删除这一句。
3. 按浏览器提示登录 CinLink，确认剪辑设备，核对项目访问、编辑和导出权限后授权。
4. 在同一助手、同一用户配置下**新建对话**，发送下面的检查指令。

```text
请调用 cinlink_status，告诉我当前在线的剪辑设备，并检查能否看到全部 19 个 CinLink Skill。
只检查连接，不修改项目，也不启动导出。
```

成功后，助手会返回设备状态。当前安装包包含 18 个剪辑 Skill 和 1 个共享 Skill，共用一个名为 `cinlink` 的 MCP 连接。检查连接不会启动剪辑任务。付费 AI 功能沿用 CinLink 账号的计费规则。

## 六个剪辑案例

[观看官网演示](https://cinlink.ai/#examples)。先在已授权的项目里准备好自己的素材，再把指令中的人物、时长和动作换成实际内容。

| 案例视频 | 可以这样说 |
| :---: | --- |
| <a href="https://cinlink.ai/website/rose/cases/media/demo-A.mp4"><img src="https://cinlink.ai/website/rose/cases/media/0-card.webp" alt="播客访谈" width="156"><br>▶ 观看演示</a> | **三位嘉宾聊同一个问题**<br>“找出三位嘉宾各自讲到赚得第一个 10 万美元的片段，剪成 40 秒。每人保留一句关键回答，切换嘉宾时标出姓名，并加上字幕。” |
| <a href="https://cinlink.ai/website/rose/cases/media/demo-B.mp4"><img src="https://cinlink.ai/website/rose/cases/media/1-card.webp" alt="迪拜旅行" width="156"><br>▶ 观看演示</a> | **按旅行脚本配画面**<br>“把迪拜的素材按地点分组，再按旁白顺序选镜头。最后一句旁白响起时切到沙漠照片，停留到片尾。” |
| <a href="https://cinlink.ai/website/rose/cases/media/demo-C.mp4"><img src="https://cinlink.ai/website/rose/cases/media/2-card.webp" alt="耳机测评" width="156"><br>▶ 观看演示</a> | **用声音演示降噪效果**<br>“每展示一个耳机功能就加一个短标题。手指轻触耳罩时，让车站的环境声逐渐淡出，保持我的人声音量不变。” |
| <a href="https://cinlink.ai/website/rose/cases/media/demo-D.mp4"><img src="https://cinlink.ai/website/rose/cases/media/3-card.webp" alt="倒牛奶教程" width="156"><br>▶ 观看演示</a> | **让教程画面跟上讲解**<br>“开始倒牛奶时切到特写。旁白说到要留一点空间时，加个箭头指向牛奶液面和杯口之间的空隙。” |
| <a href="https://cinlink.ai/website/rose/cases/media/demo-E-web.mp4"><img src="https://cinlink.ai/website/rose/cases/media/4-card.webp" alt="嘉宾反应" width="156"><br>▶ 观看演示</a> | **把笑点剪成独立短片**<br>“找出穿蓝衣服的嘉宾每次笑出声的地方，每次单独剪一条。开头保留逗笑她的那句话，让观众听懂笑点。” |
| <a href="https://cinlink.ai/website/rose/cases/media/demo-F.mp4"><img src="https://cinlink.ai/website/rose/cases/media/5-card.webp" alt="口播录制" width="156"><br>▶ 观看演示</a> | **从多次重录中选出流畅口播**<br>“逐句对比几次录制，保留表达最清楚的一遍，删掉说到一半又重来的部分。把每个接点前后放给我听，方便检查节奏。” |

## 手动安装

如需自行配置，请[下载官方 Skill 压缩包](https://app.cinlink.ai/integrations/cinlink-skill.zip)。安装脚本和配置指南都在压缩包里，无需克隆本仓库。

1. 解压后，将 19 个文件夹并列放入当前助手的个人 Skill 目录。保留 `audio-video-editing-cinlink` 里的 `scripts` 和 `references` 子目录。
2. 打开 `audio-video-editing-cinlink/references/setup.md`，按对应助手的章节操作。根据[桌面端版本清单](https://app.cinlink.ai/platform-api/v2/desktop/downloads.json)选择匹配操作系统和处理器的版本，按提示在浏览器中完成设备配对。
3. 已有匹配的 `cinlink` 连接时直接复用。手动添加时，选择 Streamable HTTP，使用准备步骤返回的 `mcpUrl`，并与[官方连接清单](https://app.cinlink.ai/integrations/connection.json)核对。JSON 清单链接仅供查询，连接时要填其中的服务地址。
4. 在同一个助手中完成 OAuth 授权，刷新工具列表，再执行上面的连接检查。

| 助手 | 默认 Skill 目录 | 连接方式 |
| --- | --- | --- |
| Codex | `~/.codex/skills` | 按共享 Skill 中的 `references/codex.md` 选择桌面版或 CLI。脚本会一并处理设备准备和授权。 |
| Claude Code | `~/.claude/skills` | 用 `claude mcp get cinlink` 检查已有连接。完成配置后，如需登录，使用 `/mcp` 授权。 |
| Cursor | `~/.cursor/skills` | 在 MCP 设置中添加服务，或在 `~/.cursor/mcp.json` 现有的 `mcpServers` 下添加条目。 |
| DeepSeek Harness | `~/.dsh/skills` | 打开「插件 → 连接器」并授权 CinLink。若当前版本不支持自定义 MCP 的 OAuth 授权，请先升级。 |

## 常见问题

- **配置后看不到工具？** 刷新工具列表或在同一账号下新建对话，确认配对的电脑在线，再调用 `cinlink_status`。
- **剪辑中途断线？** 先请助手查询原任务的进度和结果，再决定是否重试，避免同一段素材被重复剪辑。

[帮助中心](https://cinlink.ai/support) · [联系支持](mailto:support@cinlink.ai)
