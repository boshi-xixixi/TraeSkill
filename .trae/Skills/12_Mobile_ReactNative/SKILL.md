---
name: mobile-react-native-router
description: React Native 与 Expo 开发总路由。做 RN/Expo 项目搭建、原生 UI、Expo Router、EAS 构建与热更新、新架构 Nitro 模块、RN 升级与测试时使用。触发词：React Native、RN、Expo、Expo Router、EAS、eas build、eas update、Expo 打包、RN 升级、新架构、TurboModule、Nitro、React Native 原生模块、Metro。
---

# React Native / Expo 路由

只做分流，正文在本地技能库中按需读取。

## 先判断形态

| 特征 | 形态 |
|---|---|
| `app.json` / `app.config.ts` 含 `expo` 字段 | Expo 托管或预构建项目 |
| 只有 `package.json` + `react-native.config.js` | 纯 RN CLI 项目 |
| 有 `ios/` 与 `android/` 原生目录 | 已预构建，注意原生改动 |
| 需要上架 | 用 Expo 转 `eas-app-stores`，纯 RN 转 `12_App_ASO_Launch` |

## Expo 技能库

```
/Users/lishibo/Documents/SkillSources/expo-skills/plugins/expo/skills/<技能名>/SKILL.md
```

共 23 个，来自 Expo 官方。

| 场景 | 技能 |
|---|---|
| 项目总览与选型 | `expo-overview`、`expo-project-structure` |
| 路由 | `expo-router` |
| 原生质感 UI | `expo-native-ui`、`expo-ui`、`expo-design-system` |
| 动画 | `expo-animation` |
| 数据请求 | `expo-data-fetching` |
| 开发客户端 | `expo-dev-client`、`eas-simulator` |
| 构建与上架 | `eas-app-stores`、`eas-workflows` |
| 热更新 | `eas-update`、`eas-update-insights` |
| 托管 | `eas-hosting` |
| 监控 | `eas-observe` |
| 原生模块 | `expo-module` |
| 现有原生 App 嵌入 | `expo-brownfield` |
| Web 转原生 | `expo-web-to-native`、`expo-dom` |
| App Clip | `expo-app-clip` |
| 升级 | `expo-upgrade` |

## Margelo 技能库（新架构底层）

```
/Users/lishibo/Documents/SkillSources/margelo-react-native-skills/skills/<技能名>/SKILL.md
```

| 场景 | 技能 |
|---|---|
| 新架构接口设计 | `api-design` |
| Nitro 模块 | `build-nitro-modules`、`cpp`、`kotlin`、`swift` |
| 本地存储 | `react-native-mmkv`、`react-native-nitro-sqlite` |
| 网络 | `react-native-nitro-fetch` |
| 相机 | `react-native-vision-camera`、`react-native-vision-camera-realtime` |

## Callstack 技能（可选，未本地化）

网络原因未下载成功。需要 RN 升级、最佳实践、测试或迁移评估时，执行：

```bash
npx skills add callstackincubator/agent-skills -g --skill react-native-best-practices
```

重点插件为 `building-react-native-apps` 与 `migrating-to-react-native`，来源 https://github.com/callstackincubator/agent-skills

## 工作方式

1. 读对应 `SKILL.md` 后再给方案
2. 涉及构建失败，先确认是 Expo 托管、预构建还是纯 RN
3. 修改 `ios/`、`android/` 原生目录前，先说明是否会破坏预构建
4. EAS 相关命令给出可直接复制执行的完整命令

## 边界

- Flutter 项目转 `03_Mobile_Flutter`
- 原生 Android/iOS 知识转 `12_Mobile_Native`
- 商店文案、关键词、审核申诉转 `12_App_ASO_Launch`
