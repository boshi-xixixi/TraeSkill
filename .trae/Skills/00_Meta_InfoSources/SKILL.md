---
name: info-sources
description: 找工具、找资源、找项目、找信息源的统一入口。需要搜索开源库、开发工具、中文产品、技术资讯、学习内容或订阅源时使用。触发词：去哪找、找工具、找资源、找项目、找库、信息源、资源清单、awesome、GitHub 找、榜单、订阅源、中文独立开发、Product Hunt。
---

# 信息来源索引

当用户问“有没有 XX 工具”“去哪找 XX”“有什么类似的产品”时，按下面的顺序查，不要直接凭记忆回答。

## 查询顺序

```
1. 本地已有 → 2. 资源目录 → 3. 技能市场 → 4. 搜索引擎
```

本地已有的优先，避免重复推荐用户已经装过的技能或工具。

## 一、资源发现入口

| 入口 | 地址 | 适合 |
|---|---|---|
| Awesome 总目录 | `https://github.com/sindresorhus/awesome` | 27 个分类、700+ 清单，按领域找资源 |
| 免登录工具 | `https://github.com/aviaryan/awesome-no-login-web-apps` | 临时、单次的格式转换与生成 |
| 中国独立开发者 | `https://github.com/1c7/chinese-independent-developer` | 中文、国内可直接使用的网站/App/小程序 |
| 清单更新追踪 | `https://github.com/trackawesomelist/trackawesomelist` | 订阅 500+ 清单的每日/每周变化 |
| 技能市场 | `https://skills.sh` | 搜索 Agent Skill，按安装量排序 |
| Product Hunt | `https://www.producthunt.com` | 新产品与工具，需代理 |
| Hacker News | `https://news.ycombinator.com` | 技术圈讨论与开源项目 |

使用规则：
- Awesome 只回答“有哪些项目”，不回答“某个产品用什么技术栈”
- 中文产品优先查 chinese-independent-developer，国外产品查 Product Hunt
- 收录不等于免费或开源，涉及公司资料要先确认处理方式

## 二、技能来源

| 类型 | 位置 |
|---|---|
| 自建技能 | `~/Documents/TraeSkill/.trae/Skills`（私有 Git，双端同步） |
| 第三方技能 | `~/Documents/SkillSources`，清单见 `~/Documents/TraeSkill/sources.json` |
| 全局安装 | `~/.agents/skills`，由 `npx skills add` 管理 |
| 在线检索 | `npx skills find <关键词>` |

新增第三方库时，先确认来源和 license，再登记到 `sources.json`，不要直接复制进主仓。

## 三、资讯与订阅源

已验证可用的 RSS 清单（含地址、实测状态、失效判断方法）见 `14_Info_Radar` 的“已验证可用的信息源”一节，此处不重复。

常用补充：
- 技术博客聚合：`https://www.ruanyifeng.com/blog/atom.xml`
- 中文科技媒体：少数派 `https://sspai.com/feed`
- 开发者社区：V2EX `https://www.v2ex.com/index.xml`
- 视频频道：`https://www.youtube.com/feeds/videos.xml?channel_id=<ID>`

公众号没有稳定 RSS，需要 RSSHub，不建议作为主力源。

## 四、查某个产品的技术栈

| 对象 | 方法 |
|---|---|
| 网站 / Web 产品 | Wappalyzer 插件、BuiltWith |
| 开源项目 | 直接看 `package.json`、`pubspec.yaml`、`build.gradle`、`Podfile` |
| 闭源 App | App Store 描述、隐私标签、技术博客、招聘 JD、安装包字符串 |
| 产品对比 | StackShare（国外产品较全） |

国内 App 公开信息少，通常靠招聘 JD 反推。

## 五、输出要求

1. 先给结论，再给链接
2. 推荐时标注：是否免费、是否需要代理、是否还在维护
3. 同一需求给 2–3 个候选，不要只给一个
4. 不确定的信息直接说“未核实”，不要编造
