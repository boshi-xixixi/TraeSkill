# AGENTS.md

面向接手本仓库的 AI 代理。人类介绍见 `README.md`。

| 需要什么 | 看哪里 |
|---|---|
| 详细操作命令 | `docs/operations.md` |
| 历史决策与取舍 | `DECISIONS.md` |
| 上次改了什么、还有什么没做 | `SESSION_LOG.md` |

## 这是什么

个人 Agent Skill 的**单一真源**，59 个技能，通过软链分发到多个 AI 客户端。

- 不是应用代码仓库，没有构建、测试与依赖安装
- 改完需重启客户端才会重新扫描
- 同步 GitHub（`boshi-xixixi/TraeSkill`）与 Gitee

## 目录

```
.trae/Skills/      技能，一个目录一个
  00_Meta_*        调度与总入口
  01–10_*          产品、设计、移动端、测试、后端、办公、安全、AI、运营、图表
  11–15_*          游戏、移动端平台、UI/UX、资讯雷达、创意素材
  99_Meta_*        自定义、技能创建、项目初始化
sources.json       第三方库清单（只记来源与 commit）
```

`scripts/` 与 `SKILL_DEPENDENCIES.md` 是辅助文件，不是技能。

## 硬性约定

1. **唯一真源是 `.trae/Skills`**，不要直接编辑 `~/.trae-cn/skills` 里的内容
2. **第三方技能不进仓**，下载到 `~/Documents/SkillSources`，只登记 `sources.json`
3. **软链不提交**，由本地创建，换机器后重新生成
4. **每个技能必须有 `SKILL.md`**，frontmatter 含 `name` 与 `description`（带触发词）
5. **`name` 全局唯一**，新增前先查重
6. **大能力用路由**，不批量软链

## 分发关系

| 路径 | 指向 |
|---|---|
| `~/.trae-cn/skills` | 中心目录，混合软链与本地真实目录 |
| `~/.claude/skills` | → `~/.trae-cn/skills` |
| `~/.qwen/skills` | → `~/.trae-cn/skills` |
| `~/.qoder/skills` | → `~/.trae-cn/skills` |
| `~/.config/opencode/skills` | → `~/.trae-cn/skills` |
| `~/.agents/skills` | 独立目录，skills CLI 管理，**不要改成软链** |

## 给 AI 的规则

1. 动手前先读本文件与相关 `SKILL.md`，不凭目录名猜内容
2. 用户说“找工具/资源”，先查 `00_Meta_InfoSources`，再查 `01_Discovery_GitHubSearch`，不要编造链接
3. 修改技能后跑一次体检（断链 + 重名），并在回复中说明结果
4. 删除前备份到 `~/.trae-cn/skills.bak-<日期>`，并告知备份位置
5. 不自动执行 `git commit` / `git push`，除非用户明确要求
6. **小任务不走多角色流程**，只有跨 3 个以上领域才启用 `00_Meta_Dispatcher`
7. **上下文到 60% 时**，把当前状态写进 `SESSION_LOG.md` 再换窗，不要硬撑

## 已知坑

- **`trae-cn --add-mcp` 在 3.4.30 会清空现有 MCP 配置**：它把 `~/Library/Application Support/Trae CN/User/mcp.json` 从 `mcpServers` 格式整体重写为只含新条目的 `servers` 格式。新增 MCP 前先备份该文件，用 Python 读取原 `mcpServers` 字典、追加条目后整体写回，不要用此 CLI
- GitHub 直连不稳：`codeload` 大文件易断，优先 `git clone --depth 1`；Release 大文件可用 `curl -x socks5h://127.0.0.1:7897` 多连接分块下载，**断点续传后必须核对官方 SHA256**（追加写曾导致文件损坏）
- 大仓库多次失败后不要死等，登记为可选并给出安装命令
- 部分 RSS 源返回 HTML，使用前先 `curl | head -c 100` 验证
- 旧 UI/UX 数据已删除，备份在 `~/.trae-cn/skills.bak-20261204`，不要恢复
