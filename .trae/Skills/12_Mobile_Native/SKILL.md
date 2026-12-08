---
name: mobile-native-router
description: 原生移动端开发总路由，覆盖 Android(Kotlin/Jetpack Compose) 与 iOS(SwiftUI/SwiftData)。做原生 App、Compose 性能、权限、上架前检查、SwiftUI 界面、Swift 并发与测试时使用。触发词：Android 开发、Kotlin、Jetpack Compose、iOS 开发、SwiftUI、SwiftData、Swift 并发、Xcode、原生 App、ANR、R8、边到边、权限适配。
---

# 原生移动端路由（Android / iOS）

本技能只做分流，内容在本地技能库中按需读取。

## 第一步：识别平台

| 特征 | 平台 |
|---|---|
| `settings.gradle.kts`、`app/src/main/AndroidManifest.xml` | Android |
| `project.pbxproj`、`Package.swift`、`*.xcodeproj` | iOS |
| 两者都有 | 分别处理，不要混用建议 |

## Android 技能库

```
/Users/lishibo/Documents/SkillSources/android-skills/<分类>/<技能名>/SKILL.md
```

共 42 个，来自 Google 官方 `android/skills`。

### 高频场景表

| 场景 | 技能路径 |
|---|---|
| Compose 卡顿、重组过多 | `jetpack-compose/jetpack-compose-performance` |
| 老项目迁 Compose | `jetpack-compose/migration/migrate-xml-views-to-jetpack-compose` |
| 折叠屏 / 平板适配 | `jetpack-compose/adaptive` |
| 边到边、沉浸式 | `system/edge-to-edge` |
| 导航 | `navigation/navigation-3`、`navigation/navigation-event` |
| ANR 排查 | `performance/anr-audit-and-fix` |
| 包体积 / 混淆 | `performance/r8-analyzer` |
| 性能采样与 Perfetto 分析 | `profilers/android-profiler`（内含 perfetto-sql 与 trace 分析工作流） |
| 权限与安全 | `security/android-permissions-security`、`android-intent-security`、`android-jni-security` |
| 上架政策 | `play/play-policy-insights` |
| 内购版本升级 | `play/play-billing-library-version-upgrade` |
| Gradle 升级 | `build-system/agp/agp-9-upgrade` |
| 测试环境 | `testing/testing-setup` |
| 桌面小组件 | `system/glance-appwidget-updates-and-memory`、`system/glance-canonical-layouts` |
| 相机 | `camera/camerax` |
| 媒体投屏 | `media/media3-cast-integration` |
| 端侧 AI | `device-ai/litert/litert-runtime`、`device-ai/ml-kit-genai-prompt-api` |
| 登录与凭证 | `identity/verified-email`、`identity/restore-credentials` |
| 从 iOS 迁移 | `migration/ios-to-android` |
| Wear / TV / 车机 / XR | `wear/`、`tv/`、`cars/`、`xr/` 目录 |

完整列表：`find /Users/lishibo/Documents/SkillSources/android-skills -name SKILL.md`

## iOS 技能库

| 技能 | 路径 |
|---|---|
| SwiftUI 界面与状态 | `/Users/lishibo/Documents/SkillSources/swiftui-agent-skill/swiftui-pro/SKILL.md` |
| SwiftData 持久化 | `/Users/lishibo/Documents/SkillSources/swiftdata-agent-skill/swiftdata-pro/SKILL.md` |
| Swift 并发（async/await、actor） | `/Users/lishibo/Documents/SkillSources/swift-concurrency-agent-skill/swift-concurrency-pro/SKILL.md` |
| Swift Testing | `/Users/lishibo/Documents/SkillSources/swift-testing-agent-skill/swift-testing-pro/SKILL.md` |

技能来源为 Paul Hudson（Hacking with Swift），内容是 Swift 6 时代写法，遇到老项目要提示迁移成本。

## 工作方式

1. 先读对应技能的 `SKILL.md`
2. 需要细节时再读同目录下的 `references/`
3. 给建议时标注适用的最低版本（Compose BOM / iOS 版本）
4. 涉及构建报错，先要完整报错栈，不要猜

## 边界

- Flutter 项目转 `03_Mobile_Flutter`
- React Native / Expo 转 `12_Mobile_ReactNative`
- 上架文案、ASO、审核申诉转 `12_App_ASO_Launch`
- 后端接口转 `05_Backend_*`
