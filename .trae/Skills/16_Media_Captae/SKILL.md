---
name: media-captae
description: 本机 Captae 媒体工具的中文入口。下载 YouTube、B站、X、抖音/TikTok 等视频或音频、提取字幕与转写、按说过的话搜片段、剪辑拼接与格式转换、查询本地素材库时使用。触发词：下载视频、下音频、视频转 MP3、提取字幕、视频转文字、搜素材、剪一段视频、拼接视频、视频格式转换、我之前下载的那个视频、Captae。
---

# Captae 本地媒体工具

Captae 已安装在本机，所有文件留在用户电脑。通过名为 `captae` 的 MCP server 调用；App 打开时任务在 App 里可见，未打开时由命令行进程执行。

## 先判断走哪条路

| 需求 | 动作 |
|---|---|
| 用户给链接，要保存 | 先 `library_query` 查是否已下载，没有再 `download` |
| 只想下一段（如 1:20–3:45） | `download` 带 `start` / `end`；已在库中的用 `trim` |
| 想知道视频讲了什么 | `share_video`（返回带时间戳文稿 + 关键帧截图），不要只下载后说"下好了" |
| 记得某句话，想找在第几秒 | `search_cues`，再用 `get_cues` 看完整上下文 |
| 要字幕文件 | `subtitle`（优先站点字幕，没有则本机转写） |
| 格式转换 / 剪辑 / 拼接 | `convert` / `trim` / `concat` |
| 找以前下过的东西 | `library_query`（搜标题、简介、标签、语音文稿） |
| 用户提到保存过的工作流（如"播客转文字"） | 先 `preset_list` 确认，再 `preset_run` |

## 必须遵守的边界

1. **先查后下**：下载前先查库，避免重复。
2. **不替用户决定删除或覆盖**：Captae 没有删除工具；普通模式不覆盖已有文件。遇 `OUTPUT_EXISTS` 换文件名，只有用户明确要覆盖且开启高级模式才加 `overwrite: true`。
3. **播放列表/多 P 不一次全下**：`download` 返回 `status: "choose"` 和 `entries` 时，先问用户选哪些，再带 `items` 重试；用户已明确说"全部"才用 `["all"]`。
4. **直播先问时长**：`record_live: true` 默认只录 10 分钟，上限 180 分钟；要长时间录制先问用户。
5. **失败不盲目重试**：按 `code` 处理。`ACCESS_OFF` / `TOOL_OFF` 告知用户去开启，不重试；`drm` 直接说明不能下；`need_login` 请用户在 Captae 或浏览器插件里登录；`need_verify` 请用户自己点验证；`CANCELLED` 不自行重试；只有 `network` 可重试一次。
6. **大下载用 `wait: false`**：拿到 job id 后先回复用户，进度在 App 里看。
7. **路径说人话**：例如"已保存到 影片 › Captae"，除非用户要完整路径。
8. **合规**：只下载用户有权下载的内容；不绕过 DRM；验证码由用户本人完成。

## 安装与排障

- App：`/Applications/Captae.app`（Apple Silicon，已公证）
- MCP 命令：`/Applications/Captae.app/Contents/MacOS/captae mcp --stdio`
- 语音转写首次使用需在 App 内下载约 60MB 组件 + 约 480MB 模型
- 若 MCP 工具未出现：先确认 App 已打开且「设置 › AI 访问」已开启，再检查 TRAE 的 `mcp.json` 中 `captae` 条目，重启客户端
- 每个工具可单独关闭；被关闭的工具不会出现在工具列表中

## 完整工具与错误码

官方 SKILL.md（随版本更新，含全部参数、直播/播放列表细节、错误码表）：

```
~/Documents/SkillSources/captae/SKILL.md
```

调用不熟悉的参数前先读它，不要凭记忆猜字段。项目主页：`github.com/sol1560/Captae`（AGPL-3.0）。

## 与其他能力的分工

- 只是**网页视频播放/页面操作**，不需要落地文件 → 浏览器自动化
- 要**生成**视频或做动效 → `15_Creative_Media_Router`
- 要**分析视频内容做笔记/总结** → 先用 `share_video` 拿文稿与关键帧，再走内容总结流程
- 要**下载 Telegram 文件** → tdl-next（未安装），与 Captae 无关
