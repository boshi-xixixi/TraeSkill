# 更新日志

本文件记录 TraeSkill 的版本变更。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

**怎么用**：如果你是 fork 或本地拷贝的使用者，看「同步建议」一列就知道这次要不要跟进。

| 变更类型 | 版本位 | 你要做什么 |
|---|---|---|
| 新增技能、增强现有技能能力 | MINOR | 想用新能力就同步 |
| 修正错误、修正链接、改措辞 | PATCH | 建议同步，成本低 |
| 删除技能、改变触发范围、调整目录结构 | MAJOR | 必须看说明再同步 |

## [1.6.0] - 2026-12-08

新增 Captae 媒体技能，增强 Agent 可靠性方法论。**同步建议：需要下载/转写视频就同步**。

### 新增

- `16_Media_Captae` 1.0.0：本机 Captae 的中文入口，覆盖视频/音频下载、字幕转写、按台词搜片段、剪辑拼接、格式转换与素材库检索；官方完整 SKILL.md 登记在 `sources.json`，按需读取

### 增强

- `08_AI_AgentReliability` 1.1.0：新增原则 7「错误必须可分类并附带下一步」；新增「策略自由 vs 安全边界」（FreeHand 对照）与「记忆不是越多越好」（写入确认 + 版本回滚）；补充工具级授权与 3 条检查项

### 说明

- Captae App 与 MCP 需单独安装，技能本身不包含二进制；官方技能为 AGPL-3.0，仅登记来源不复制进仓
- `DECISIONS.md` watchlist 补录本批 7 个项目的采用/观察/不采用结论

## [1.5.0] - 2026-12-08

补录此前仅存于本地的技能与治理文档。**同步建议：想用新技能就同步**（新增目录，不影响已有技能）。

### 新增

- `00_Meta_InfoSources`：工具、资源、信息源查找入口
- `11_GameDev_Router`：游戏开发总路由（按引擎与任务分发）
- `12_App_ASO_Launch`、`12_Mobile_Native`、`12_Mobile_ReactNative`：应用上架、原生移动、React Native 路由
- `13_UIUX_Router`：UI/UX 设计与评审总路由
- `14_Info_Radar`：个人资讯雷达与晨报
- `15_Creative_Media_Router`：视频、GIF、交互动效、视频拆解路由
- 治理文档：`AGENTS.md`（给 AI 的仓库说明）、`DECISIONS.md`（决策记录与 watchlist）、`docs/operations.md`、`sources.json`（第三方技能来源与 commit 清单）

### 变更

- `02_Designer_UIUXIntelligence` 从 548K 本地数据改为指向 `ui-ux-pro-max` 外部资料库，正文瘦身到 4K。旧数据备份在 `~/.trae-cn/skills.bak-20261204`，不再从仓库读取

### 已知问题

- `12_App_ASO_Launch`、`15_Creative_Media_Router` 目录名为四段（`XX_Category_Sub_Name`），与校验脚本的三段命名规则不符；不影响加载，暂不改名以免破坏既有引用

## [1.4.0] - 2026-12-08

新增 2 个自建技能。**同步建议：想用新技能就同步**（新增目录，不影响已有技能）。

### 新增

- `02_Designer_StyleSpec` 1.0.0：把设计风格从形容词描述改写成 AI 可执行的数值规格。六段规格（一句话定义 / 规则清单 / 色板面积占比 / 字体 / 版式参数 / 边界清单），三份分用途提示词（画图 / 视频 / 代码），附可直接复制的模板
- `08_AI_AgentReliability` 1.0.0：让 agent 可靠操作真实界面。效果证据强弱分级、快照语义指纹与跨快照编号复用、敏感操作闸门放执行侧、并发会话隔离与长连接可靠性，附 14 条交付检查清单

### 说明

方法论提炼自 huashu-chrome（Apache 2.0）、guanmo-ai/design-style（无标准许可证，仅引用索引与方法论，未搬运其风格数据）、Lumine 2（Apache 2.0）。内容为提炼重写，非原文搬运。

## [1.3.0] - 2026-11-21

吸收外部开源方法论，增强 4 个技能的内容深度。**同步建议：建议同步**（内容增强，不改变调用方式）。

### 增强

- `03_Data_Analysis` 1.1.0：新增「对账与校验」8 条（Twyman 定律、合计行校验和、独立代码路径重算、份额池点名、派生列验证），新增「闸门能验什么 / 验不了什么」对照表
- `06_Writing_Technical` 1.1.0：新增报告原型选择（6 种）与五条硬规矩；去 AI 腔升级为四层模型，补充「减法天花板」与经验注入方法
- `02_Designer_WebGuidelines` 1.1.0：新增性能优化「先量再改」7 步，含可用性定义、护栏与棘轮、确定性代理指标、配对测量
- `02_Designer_FrontendImplementation` 1.1.0：新增界面八条范式、反向清单、「借一层不借一身」、「该是图的地方放真图」

### 说明

方法论来源为 huashu-excel、huashu-report、huashu-flash、tramstop-skill、huashu-design（均为 MIT 协议），已在各技能末尾标注出处。内容为提炼重写，非原文搬运。

## [1.2.0] - 2026-11-21

技能扩容与触发优化。**同步建议：想用新技能就同步**（新增目录，不影响已有技能）。

### 新增

- `01_PM_Research`：竞品分析、用户调研、RICE/KANO 优先级、指标体系与埋点
- `03_Data_Analysis`：数据清洗、EDA、图表选型、统计陷阱
- `05_DevOps_Deploy`：单机部署、Nginx、HTTPS、Docker Compose、线上排错
- `06_Writing_Technical`：论文与报告结构、引用规范、去 AI 腔
- `06_Writing_Presentation`：答辩与路演结构、时间控制、讲稿与问答

### 优化

- 39 个技能的 `description` 追加真实用户口语触发词，提升命中率
- `00_Meta_Dispatcher` 收紧触发范围，避免抢占单一领域任务的触发
- 补齐 28 个 `metadata.json` 与 13 个 `AGENTS.md`，45 个技能三件套齐备

### 修复

- 修正 README 与两份指南中缺失的目录条目，徽章数量更新为 45

## [1.1.0] - 2026-11-21

仓库瘦身与文档修复。**同步建议：已装过旧版的需要重新同步**（目录结构调整，旧路径会失效）。

### 变更

- 移除 342 个与仓库定位无关的第三方技能，体积从 16 MB 降至 3.8 MB
- 三个图表技能从 `.agents/skills/` 迁移到独立编号目录 `10_Diagram_*`，指南合并为 `10_Diagram_GUIDE.md`
- 删除未被任何文档引用的 `fireworks-tech-graph-main` 示例图残留

### 修复

- 全仓库 `.trae/skills` 大小写错误修正为 `.trae/Skills`（20 余处死链）
- 使用指南中指向不存在的 `universal-dev-team` 修正为 `00_Meta_UniversalDevTeam`
- 删除 README 中重复的 Cursor 支持章节
- 移除图表指南中的本机绝对路径
- `06_SEO_Technical` 的 Core Web Vitals 指标更新（FID 已退役，改用 INP）
- `scripts/validate_skills.py` 允许的编号范围补充 `10`

## [1.0.0] - 2026-01-22

首个版本。

### 新增

- 36 个角色化技能，覆盖产品、架构、设计、开发、测试、运维、办公、SEO、安全、AI、运营、元技能
- Cursor IDE 适配层 `cursor_adapter/`
- 技能依赖图谱 `SKILL_DEPENDENCIES.md`
- GitHub Actions 校验工作流
