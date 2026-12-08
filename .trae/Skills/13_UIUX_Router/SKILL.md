---
name: uiux-router
description: UI/UX 设计与评审总路由。做界面设计、设计规范、Design Token、配色字体、组件规范、设计评审、可访问性与对比度检查、动效决策时使用。触发词：UI 设计、UX、界面不好看、设计规范、Design Token、配色方案、字体搭配、间距、组件规范、设计评审、可访问性、对比度、动效、移动端设计、iOS 设计、Material 3、Material You、跨端设计。
---

# UI/UX 设计与评审路由

把设计拆成四层，每层先给验收标准，再动手。

## 第一步：判断平台与阶段

| 特征 | 走哪条线 |
|---|---|
| `*.xcodeproj` / SwiftUI 项目 | iOS 规范线 |
| `AndroidManifest.xml` / Compose 项目 | Android 规范线 |
| Flutter / RN 跨端项目 | 跨端设计线 |
| 还没开始，只有想法 | 需求与信息架构线 |
| 已有界面，要挑毛病 | 评审与可访问性线 |

## 第二步：规范层（平台优先）

优先级最高，先定平台规范，再谈风格。

| 平台 | 调用技能 |
|---|---|
| iOS | `stark:apple-design`（HIG、Liquid Glass、SF 字体、44pt 热区） |
| Android | `stark:android-design`（Material 3 Expressive、48dp 热区、动态取色） |
| 跨端统一 | `stark:cross-platform-design` |
| 设计 Token | `stark:design-tokens`，同时读本地库中的 `design-tokens` |

这些是插件技能，直接用 Skill 工具调用，不需要读文件。

## 第三步：按阶段查本地库

### 需求与结构
```
/Users/lishibo/Documents/SkillSources/designer-skills/design-brief/SKILL.md
/Users/lishibo/Documents/SkillSources/designer-skills/brief-to-tasks/SKILL.md
/Users/lishibo/Documents/SkillSources/designer-skills/information-architecture/SKILL.md
/Users/lishibo/Documents/SkillSources/designer-skills/design-flow/SKILL.md
```

### 视觉与组件
```
/Users/lishibo/Documents/SkillSources/designer-skills/design-tokens/SKILL.md
/Users/lishibo/Documents/SkillSources/designer-skills/frontend-design/SKILL.md
```

### 评审
```
/Users/lishibo/Documents/SkillSources/designer-skills/design-review/SKILL.md
```
评审前可先用 `grill-me` 追问需求，避免评错方向。

### 风格与配色灵感
用 `02_Designer_UIUXIntelligence`，它已指向完整版资料库（80 种风格、194 套产品配色、74 组字体、141 条 UX 指南），具体路径见该技能正文。
用本地 `02_Designer_DesignSystem` 建组件规范与样式指南。
用本地 `02_Designer_Motion` 判断某个地方该不该加动效。

### 可访问性
```
/Users/lishibo/Documents/SkillSources/accesslint-skills/plugins/accesslint/skills/accessibility-audit/SKILL.md
/Users/lishibo/Documents/SkillSources/accesslint-skills/plugins/accesslint/skills/accessibility-scan/SKILL.md
/Users/lishibo/Documents/SkillSources/accesslint-skills/plugins/accesslint/skills/accessibility-inspect/SKILL.md
/Users/lishibo/Documents/SkillSources/accesslint-skills/plugins/accesslint/skills/accessibility-fix/SKILL.md
/Users/lishibo/Documents/SkillSources/accesslint-skills/plugins/accesslint/skills/accessibility-diff/SKILL.md
```
`audit` 做全量审计，`scan` 快速扫，`inspect` 定位单个元素，`fix` 给修法，`diff` 对比改动前后。

### 综合资料库：ui-ux-pro-max
```
/Users/lishibo/Documents/SkillSources/ui-ux-pro-max-skill/.claude/skills/ui-ux-pro-max/SKILL.md
```
内含 80 种可搜索风格（51 个启用）、194 套产品配色与推理档案、74 组字体搭配、141 条 UX 指南，适合“给我几个方向”的探索阶段。

同仓库另有 6 个配套技能，按需读取：

| 技能 | 路径 |
|---|---|
| 设计总流程 | `/Users/lishibo/Documents/SkillSources/ui-ux-pro-max-skill/.claude/skills/design/SKILL.md` |
| 设计系统 | `/Users/lishibo/Documents/SkillSources/ui-ux-pro-max-skill/.claude/skills/design-system/SKILL.md` |
| UI 样式 | `/Users/lishibo/Documents/SkillSources/ui-ux-pro-max-skill/.claude/skills/ui-styling/SKILL.md` |
| 品牌 | `/Users/lishibo/Documents/SkillSources/ui-ux-pro-max-skill/.claude/skills/brand/SKILL.md` |
| Banner | `/Users/lishibo/Documents/SkillSources/ui-ux-pro-max-skill/.claude/skills/banner-design/SKILL.md` |
| 幻灯片 | `/Users/lishibo/Documents/SkillSources/ui-ux-pro-max-skill/.claude/skills/slides/SKILL.md` |

与本地 `02_Designer_UIUXIntelligence` 的分工：后者是中文知识库，适合快速给结论；ui-ux-pro-max 是可检索资料库，适合深挖和找参考。两者不重复加载。

## 四层验收清单

| 层 | 必须满足 |
|---|---|
| 规范层 | 颜色、字号、间距、圆角、阴影全部来自 token，页面里无硬编码 |
| 结构层 | 每个页面有 空 / 加载 / 错误 / 成功 四态；信息层级不超过 3 级 |
| 视觉层 | 间距 8pt 网格；正文对比度 ≥4.5:1；触控热区 iOS 44pt / Android 48dp |
| 交互层 | 动效 200–300ms 且表达因果关系；支持减少动态效果设置 |

## 工作方式

1. 先回答“这是什么平台、什么阶段”，再读对应技能
2. 评审时按四层顺序讲，不要直接跳到“颜色不好看”
3. 给修改建议时绑定具体数值（如“卡片内边距 16→20”），不说“再精致一点”
4. 移动端优先用真机截图验证，不靠文字想象

## 边界

- 写具体页面代码转 `02_Designer_FrontendImplementation` 或对应框架路由
- App 上架素材与商店页转 `12_App_ASO_Launch`
- Flutter 工程问题转 `03_Mobile_Flutter`
- 原生平台 API 转 `12_Mobile_Native`
