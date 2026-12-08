---
name: app-aso-launch
description: APP 上架与商店增长总路由。做 App Store / Google Play 的元数据、关键词、截图、图标、被拒申诉、订阅与留存优化时使用。触发词：APP 上架、App Store 审核、Google Play、审核被拒、ASO、应用商店优化、关键词排名、应用截图、应用图标、商店页文案、订阅转化、评分引导、应用被下架。
---

# APP 上架与 ASO 路由

本技能不重复造内容，只负责判断场景并指向本地已下载的权威技能文件。

## 技能库位置

```
/Users/lishibo/Documents/SkillSources/aso-skills/plugin/skills/<技能名>/SKILL.md
```

共 40 个技能。需要时用 Read 读取对应文件，不要一次全读。

## 第一步：判断阶段

| 用户状态 | 先读 |
|---|---|
| 不确定要做什么 | `aso-router` |
| 还没上架，要准备素材 | `app-launch` → `metadata-optimization` |
| 已上架，要提升曝光 | `keyword-research` → `aso-audit` |
| 审核被拒 / 被下架 | `app-rejection-recovery` |
| 要投广告 | `apple-search-ads` / `ua-campaign` |
| 要提升付费 | `monetization-strategy` / `paywall-optimization` / `subscription-lifecycle` |
| 要提升留存 | `retention-optimization` / `onboarding-optimization` |
| 要提升评分 | `rating-prompt-strategy` / `review-management` |

## 第二步：按场景查技能

### 商店页素材
- `metadata-optimization`：标题、副标题、关键词字段、描述
- `screenshot-optimization`：截图顺序与文案
- `app-preview-video`：预览视频脚本
- `app-icon-optimization`：图标测试
- `custom-product-pages`：自定义产品页
- `ab-test-store-listing`：A/B 测试

### 关键词与竞品
- `keyword-research`：选词与搜索量
- `competitor-analysis` / `competitor-tracking`：竞品拆解与跟踪
- `category-positioning`：类目选择
- `seasonal-aso` / `market-pulse` / `market-movers`：季节性、市场动态

### 审核与合规
- `app-rejection-recovery`：被拒后的申诉信与整改清单
- `android-aso`：Google Play 侧规则与优化

### 增长与商业化
- `app-analytics` / `asc-metrics` / `crash-analytics`：数据与崩溃
- `attribution-setup`：归因（Appsflyer / Adjust）
- `creator-ugc-marketing` / `press-and-pr` / `referral-program`
- `app-clips` / `in-app-events` / `app-store-featured`

### 多语言
- `localization`：商店页本地化，中文区与英文区分别处理

完整名单可执行：`ls /Users/lishibo/Documents/SkillSources/aso-skills/plugin/skills`

## 国内安卓渠道说明

这套技能主要面向 App Store 与 Google Play。华为、小米、OPPO、vivo、应用宝没有统一上架 API，需要分别走各自开放平台，本路由只提供文案与素材层面的复用建议，不提供自动提交。

## 输出要求

1. 先给结论，再给依据
2. 关键词与文案要给出中英文两版
3. 涉及审核规则时，注明规则来源时间，避免过期结论
4. 不承诺排名结果，只给可执行动作

## 边界

- 不处理 iOS / Android 代码问题，转 `12_Mobile_Native`
- 不处理 Flutter 架构问题，转 `03_Mobile_Flutter`
- 不处理 React Native 问题，转 `12_Mobile_ReactNative`
