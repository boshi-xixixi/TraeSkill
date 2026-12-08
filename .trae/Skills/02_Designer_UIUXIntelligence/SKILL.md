---
name: UI/UX Intelligence Expert
description: 当用户需要设计系统推荐、配色方案、字体搭配、UX 规范或跨技术栈的设计指南时使用。数据已迁移到完整版资料库（80 种风格、194 套产品配色、74 组字体搭配、141 条 UX 指南）。触发词：配色方案、字体搭配、用什么风格、界面没感觉、设计系统推荐。
---

# UI/UX Intelligence Expert

本技能不再维护本地数据副本，统一使用完整版资料库。

## 数据位置

```
/Users/lishibo/Documents/SkillSources/ui-ux-pro-max-skill/.claude/skills/ui-ux-pro-max/SKILL.md
```

完整版包含：80 种可搜索风格（51 个启用）、194 套产品配色与推理档案、74 组字体搭配、141 条 UX 指南。

## 使用方式

1. 需要找风格、配色、字体方向时，先读上面的完整版 `SKILL.md`
2. 需要按关键词检索时，使用该库自带的 `scripts/` 查询脚本，不要全量加载数据
3. 设计评审、四层验收、平台规范分流，走 `13_UIUX_Router`
4. 设计系统与 token 规范，走 `02_Designer_DesignSystem` 或 `stark:design-tokens`

## 版本说明

旧版（67 种风格、96 套配色、57 组字体、99 条 UX 指南）的 548K 数据文件已删除，备份在：

```
~/.trae-cn/skills.bak-20261204/02_Designer_UIUXIntelligence
```

不再从这里读取旧数据，避免与新库产生版本冲突。
