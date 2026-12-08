# 决策记录

记录“为什么这么选”，避免以后重复讨论。只写结论和原因，不写过程。

## 架构

| 日期 | 决策 | 原因 |
|---|---|---|
| 2026-12-04 | 采用「单一真源 + 软链」结构 | 多个 Agent 目录各自扫描，只有单一真源能保证改一处全部生效 |
| 2026-12-04 | 第三方技能不进 Git，只登记 `sources.json` | 12 个库共约 46 MB，进仓会让每次改动膨胀 |
| 2026-12-04 | 不用 iCloud / 坚果云同步技能目录 | 软链同步不可靠，大量小文件易冲突，且无版本回滚 |
| 2026-12-04 | GitHub 主仓 + Gitee 镜像 | 国内拉取稳定，GitHub 保留完整历史 |
| 2026-12-04 | `~/.agents/skills` 保持独立 | skills CLI 的全局目录，改成软链会与中心目录形成循环 |

## 技能取舍

| 日期 | 决策 | 原因 |
|---|---|---|
| 2026-12-04 | 删除 `03_Mobile_Flutter_Enterprise` | 与 `03_Mobile_Flutter` 的 9 个 references 完全相同，正文仅标题不同 |
| 2026-12-04 | 删除独立目录 `frontend-design`、`web-design-guidelines` | 与 TraeSkill 内技能同名，导致加载歧义，保留中文版 |
| 2026-12-04 | 旧 `02_Designer_UIUXIntelligence` 改为薄引用 | 548K 旧数据与新版资料库重复，体积降到 4K |
| 2026-12-04 | 大能力统一用路由 skill | 79 个游戏技能、40 个 ASO 技能若全部软链，description 会挤占上下文 |

## 流程

| 日期 | 决策 | 原因 |
|---|---|---|
| 2026-12-04 | 小任务不启动多角色流程 | 个人项目规模撑不起重调度，只有跨 3 个以上领域才走 Meta Dispatcher |
| 2026-12-04 | 上下文用到 60% 就写 handoff | 深度 compact 会丢细节，主动交接更可控 |
| 2026-12-04 | AGENTS.md 控制在 100 行内 | 每次会话都会读，越短越省，红线也更突出 |

## 待评估（watchlist）

| 项目 | 状态 | 原因 |
|---|---|---|
| `DeadInternetStudios/100x-engineer-skill` | 待验证 | 未声明支持 Dart/Flutter，beta，单次运行耗时数小时 |
| `nexu-io/opengame` | 不采用 | 与 `11_GameDev_Router` 功能重叠，依赖 Git LFS，主业是 Flutter App |
| `tamnd/douyin-cli` | 工具候选 | 非 skill，是 Go CLI + MCP server，需要时单独配置 |
| `callstackincubator/agent-skills` | 待补 | 多次下载失败，RN 升级与最佳实践仍缺 |
| `oil-oil/oil-motion` | 待验证 | 交互动效，有标准 skill，与 02_Designer_Motion 互补 |
| `WoYun520/gif-factory` | 待验证 | 表情包、动态海报、片头，与内容运营相关 |
| `sarpstar/cinecode` | 待验证 | 代码生成视频，依赖较重，看是否需要产品演示片 |
| `JuneYaooo/rea-video` | 待核实 | 视频逆向拆解，README 未取到 |
| `sol1560/Captae` | 已采用 | 本地视频下载/字幕检索/剪辑，已建 `16_Media_Captae`，App + MCP 接入；AGPL-3.0，自用无碍，改后分发需开源 |
| `clipy-recorder/clipy` | 不采用 | 录屏+讲解转成 Agent 可读上下文，理念有价值但当前个人实用性不足；AREC 开放格式（CC0 规范）可留作未来排查 bug 的参考 |
| `microsoft/FreeHand` | 观察 | 极简 harness（200 词 + 单 bash），强模型有效、弱模型不如传统框架；无沙箱无审批，只借鉴"策略自由、执行侧硬边界"的分层思想，不替换现有工作流 |
| `Dpro-at/Girru` | 观察 | 共享项目记忆、写入确认与版本回滚值得借鉴；桌面 Agent 团队形态过重，暂不引入 |
| `baidu/Unlimited-SVG` | 候选 | 图片转可编辑 SVG，0.5B 激活参数；本地需 GPU，可先用 HuggingFace/ModelScope 在线 Demo |
| `margelo/nitro-ui` | 不切换 | React/TS 写原生控件，与 Flutter 主线重叠，不因新项目换技术栈；其"新建项目自带 SDK 文档 Skill"做法可参考 |

## 何时重新评估

出现以下情况时回看本文件：

- 开始做抖音/微信小游戏，重新评估 opengame
- 需要做抖音热点监控，配置 douyin-cli 的 MCP
- Flutter 项目出现金额计算或复杂状态机，重新评估 100x
