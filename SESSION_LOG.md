# 会话日志

跨会话交接用。规则：

- 每次实质性改动后追加一条，只写「改了什么 + 当前状态 + 待办」
- 新会话先读最近 3 条，不用重新询问背景
- 超过 10 条后归档到 `docs/session-archive.md`

---

## 2026-12-04

**改动**

- 迁移 7 个自建技能进仓：`03_Mobile_Flutter_Enterprise`、`11_GameDev_Router`、`12_App_ASO_Launch`、`12_Mobile_Native`、`12_Mobile_ReactNative`、`13_UIUX_Router`、`14_Info_Radar`
- 新增 `00_Meta_InfoSources`、`sources.json`、`AGENTS.md`、`DECISIONS.md`、`docs/operations.md`
- 删除 `03_Mobile_Flutter_Enterprise`（与主干重复）、`frontend-design` 与 `web-design-guidelines` 两个重名目录
- 旧 `02_Designer_UIUXIntelligence` 从 548K 瘦身到 4K，改为指向新版资料库

**当前状态**

- 技能 55 个，中心目录 113 项，0 断链，0 重名
- 第三方库 12 个，全部在 `~/Documents/SkillSources`
- 未提交，等待用户执行 `git add -A && git commit`

**待办**

- 配置 Gitee remote 并双推
- 编写 `tools/bootstrap.sh` 与 `tools/sync-sources.sh`
- 补装 `callstackincubator/agent-skills`（网络问题）

---

## 2026-12-08

**改动**

- 新增 `15_Creative_Media_Router`，覆盖视频、GIF、交互动效、视频拆解四类
- 写入关键边界：只有“主体本身需要变化”才走素材流程，纯 CSS/JS/SVG/Lottie 的过渡直接写代码
- `DECISIONS.md` watchlist 新增 oil-motion、gif-factory、cinecode、rea-video 四条
- `AGENTS.md` 目录说明更新为 11–15

**当前状态**

- 技能 56 个，中心目录 119 项，0 断链、0 重名
- 四个创意工具均未本地化，仅记录来源与安装方式

**待办**

- 验证 oil-motion 在 Flutter 项目中的实际产出质量
- 验证 gif-factory 生成的中文表情包与海报可用性

---

## 2026-12-08（第 2 次）

**改动**

- 新增 `02_Designer_StyleSpec`、`08_AI_AgentReliability` 两个自建技能，均通过 `validate_skills.py`（0 错误 0 警告）
- `SKILL_DEPENDENCIES.md` 同步：依赖图谱加 SPEC/REL 节点与 6 条边、矩阵加 2 行、场景表加 2 条、层级计数 02 层 4→5、07-09 层 3→4、总计 35→37
- `VERSION` 1.3.0 → 1.4.0，`CHANGELOG.md` 新增 [1.4.0] 条目
- 两个技能目录从 `~/.trae-cn/skills/` 真实目录迁入仓库，原地改为符号链接，与其余技能保持一致

**当前状态**

- 技能 58 个（仓库 `.trae/Skills`），中心目录 121 项
- 本次提交只含 2 个新技能 + 依赖目录 + 版本文档

**待办**

- ~~2026-12-04 遗留的 44 处改动仍未提交~~ → 已在 1.5.0 单独补录提交（UIUXIntelligence 瘦身、00_Meta_InfoSources/11-15 层级、AGENTS.md、DECISIONS.md、sources.json、docs/）
- `12_App_ASO_Launch`、`15_Creative_Media_Router` 四段目录名与校验脚本不符，待评估是否调整校验规则或改名

---

## 2026-12-08（第 3 次）

**改动**

- 新增 `16_Media_Captae`（中文包装技能 + 典型任务 reference），并软链到 `~/.trae-cn/skills`
- `sources.json` 新增 captae：`sol1560/Captae`，commit `8da32cc`，官方 SKILL.md 单文件存于 `~/Documents/SkillSources/captae/`
- `08_AI_AgentReliability` 升到 1.1.0：错误分类与下一步、策略自由 vs 安全边界、长期记忆写入确认/回滚、工具级授权
- `DECISIONS.md` watchlist 补录本批 7 个项目：Captae 采用；Clipy 不采用；FreeHand/Girru 观察；Unlimited-SVG 候选；NitroUI 不切换

**当前状态**

- 仓库技能 59 个
- Captae App v0.5.0 已安装到 `/Applications`，DMG SHA256 与官方一致，签名/公证通过
- TRAE `mcp.json` 已注册 captae，MCP 握手成功，14 个工具可见，`library_categories` 只读调用成功
- **事故已恢复**：`trae-cn --add-mcp` 把原 14 个 MCP 清空并重写格式，已从 `/tmp/mcp.json.bak-20261208` 恢复为 15 个（含 captae），原有 token/配置均保留；该 CLI 用法已写入 AGENTS.md 已知坑

**待办**

- **重启 TRAE 客户端**后确认 captae 工具出现在当前会话（MCP 配置需重载）
- 首次转写需在 App 内下载约 480MB 模型
- 可把浏览器插件装上（用于带登录态的页面下载），非必需
