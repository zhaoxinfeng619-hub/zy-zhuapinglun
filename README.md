# zy-zhuapinglun

把指定美团门店的最新评论整理成 Excel。人提供分店和采集范围，必要时完成登录。AI 核对门店、按「最新」采集、核对配图和导出。

## 安装与使用

| 环境 | 怎么使用 | 能完成的工作 |
| --- | --- | --- |
| Codex | 用 `$skill-installer` 安装本仓库中的 `skills/zy-zhuapinglun`，或把该文件夹放进项目的 `.agents/skills/`。 | 有本地 Computer Use 且电脑微信小程序可用时，可操作界面。也可根据截图整理。 |
| 启用了 Skills 上传的 ChatGPT 工作区 | 下载 [仓库 ZIP](https://github.com/zhaoxinfeng619-hub/zy-zhuapinglun/archive/refs/heads/main.zip) 并解压。将 `skills/zy-zhuapinglun` 文件夹单独压成 ZIP，在 Skills 中选择 Add → Upload from your computer。 | 可按工作区配置使用。没有本地微信操作能力时，用连续截图整理。 |
| 普通 ChatGPT 对话 | 下载 [SKILL.md](skills/zy-zhuapinglun/SKILL.md)，作为本次对话的操作说明上传，并附评价截图。 | 可读图转录和核对。Excel 文件生成取决于对话可用的工具。 |

Codex 安装提示词：

> 用 $skill-installer 安装 GitHub 仓库 https://github.com/zhaoxinfeng619-hub/zy-zhuapinglun 中的 skills/zy-zhuapinglun。

使用示例：

> 用 zy-zhuapinglun 整理美团「示例门店（城南分店）」最新 10 条评价，包含配图，输出 Excel。无法操作本地小程序时，使用我上传的连续截图。

Skill 封装操作流程。操作本地微信需要所用环境提供 Computer Use、能观察微信窗口，并且微信与美团小程序已登录。截图应显示「最新」排序并从首条开始。素材不全时，结果会标出可核验范围。

官方说明见 [Build skills](https://learn.chatgpt.com/docs/build-skills) 和 [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)。
