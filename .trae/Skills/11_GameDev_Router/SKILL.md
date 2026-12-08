---
name: gamedev-router
description: 游戏开发总路由。做游戏、关卡、玩法、游戏 UI、数值、存档、AI、多人联机、着色器、发布，或不确定该用哪个游戏技能时使用。先识别引擎和任务类型，再按需读取本地技能正文，避免一次性加载全部 79 个技能。触发词：做个游戏、小游戏、关卡设计、游戏架构、游戏 UI、玩法原型、Godot、Unity、Phaser、three.js、Roblox。
---

# 游戏开发技能路由（本地适配版）

本技能只负责“选技能”，不重复教引擎 API。选中后直接读取对应 `SKILL.md` 的正文；`references/` 仅在需要时再读。

- 技能源目录：`/Users/lishibo/Documents/SkillSources/awesome-gamedev-agent-skills/skills`
- 上游仓库：https://github.com/gamedev-skills/awesome-gamedev-agent-skills
- 本地快照：2026-12-03（main 分支压缩包，79 个技能，Apache-2.0）
- 更新方式：重新下载上游 main 压缩包并覆盖源目录，本路由无需改动

## 使用规则

1. 先看项目特征，确定**唯一一个**引擎；新项目没有引擎偏好时，先问用户或按需求推荐。
2. 再按需求选：1 个引擎技能 + 不超过 2 个跨引擎概念技能 + 可选 1 个类型技能 + 可选 1 个流程技能。
3. 只读取选中的 `SKILL.md`，不要遍历整个技能库。
4. 任务没有切换到新引擎或新领域时，不重复路由。
5. 技能基于官方文档编写（基准版本校验于 2026-11-11）。若项目使用更旧或更新的版本，以项目锁定版本和官方文档为准，并明确说明差异。

## 一、引擎识别表

| 引擎 | 项目信号 | 技能路径（相对 skills 目录） |
|---|---|---|
| Godot | `project.godot` | `godot/`，先读 `godot/godot-gdscript` 或 `godot/godot-csharp`，再读 `godot/godot-nodes-scenes` |
| Unity | `Assets/` + `ProjectSettings/ProjectVersion.txt` | `unity/unity-csharp-scripting` 等 |
| Unreal | `*.uproject` | `unreal/unreal-cpp-gameplay` 或 `unreal/unreal-blueprints` |
| Phaser | `package.json` 依赖 `phaser` | `web-engines/phaser-core`、`web-engines/phaser-arcade-physics` |
| PixiJS | 游戏项目依赖 `pixi.js` | `web-engines/pixijs-rendering` |
| three.js | 依赖 `three`，且是 3D/游戏场景 | `web-engines/threejs-scene-setup`、`threejs-materials-lighting`、`threejs-gltf-loading` |
| Roblox | `*.rbxl(x)` 或 Rojo 的 `*.project.json` | `other-engines/roblox-*` |
| pygame | Python 文件 `import pygame` | `other-engines/pygame-core` |
| Bevy | `Cargo.toml` 含 `bevy` | `other-engines/bevy-ecs` |
| Defold | `game.project` | `other-engines/defold-core` |
| LÖVE | `conf.lua` / `main.lua` 调用 `love.*` | `other-engines/love2d-core` |
| Ebitengine | Go 依赖 `hajimehoshi/ebiten/v2` | `ebitengine/ebitengine-game` |

Godot 子任务：移动 `godot-2d-movement` / `godot-3d-essentials`，瓦片地图 `godot-tilemap`，UI `godot-ui-control`，动画 `godot-animation`，物理 `godot-physics`，着色器 `godot-shaders`，音频 `godot-audio`，存档数据 `godot-resources`，联机 `godot-multiplayer`，导出 `godot-export`，测试 `godot-gdscript-headless-testing`。

Unity 子任务：输入 `unity-input-system`，物理 `unity-physics`，瓦片地图 `unity-tilemap-2d`，ScriptableObject 数据 `unity-scriptableobjects`，导航 `unity-navmesh`，动画 `unity-animation`，构建 `unity-build-pipeline` / `unity-build-size`。

Unreal 子任务：行为树 `unreal-behavior-trees`，增强输入 `unreal-enhanced-input`，Niagara 特效 `unreal-niagara`，打包 `unreal-packaging`。

Roblox 子任务：Luau `roblox-luau`，角色 `roblox-characters`，网络 `roblox-networking`，数据存储 `roblox-datastores`，UI `roblox-ui`，模拟器经济数值 `roblox-simulator-economy`。

## 二、跨引擎概念技能（disciplines/）

| 需求关键词 | 读取 |
|---|---|
| 关卡结构、节奏、钥匙与门的解锁顺序、卡关 | `disciplines/level-design` |
| 程序化生成、随机地图、roguelike 房间生成 | `disciplines/procedural-gen` |
| 游戏手感、打击感、屏幕震动、顿帧、粒子反馈 | `disciplines/game-feel` |
| 游戏 HUD、菜单、新手引导、无障碍、界面交互 | `disciplines/game-ui-ux` |
| 数值平衡、经济曲线、敌人强度、掉落 | `other-engines/roblox-simulator-economy`（仅 Roblox 场景）+ 自行建立数值模型 |
| 存档、读档、槽位、版本迁移 | `disciplines/save-systems` |
| 游戏 AI、状态机、寻路、行为树、效用 AI | `disciplines/game-ai`、`disciplines/ai-behavior-trees-utility-ai` |
| 对话、剧情分支、Yarn/Ink | `disciplines/dialogue-systems` |
| 输入、手柄、按键映射 | `disciplines/input-systems` |
| 相机跟随、镜头切换、震屏 | `disciplines/camera-systems` |
| 物理参数、碰撞、跳跃手感 | `disciplines/physics-tuning` |
| 性能优化、帧率、卡顿、内存 | `disciplines/performance-optimization` |
| 着色器、后处理、溶解、描边 | `disciplines/shader-programming` |
| 音频、混音、动态音乐 | `disciplines/audio-design` |
| 素材生产、精灵图、美术风格统一 | `disciplines/create-game-assets` |

## 三、游戏类型技能（genres/）

`platformer`（平台跳跃）、`puzzle`（解谜）、`card-game`（卡牌）、`roguelike`、`rpg`、`fps-shooter`、`tower-defense`（塔防）、`visual-novel`（视觉小说）、`survival-crafting`（生存建造）。

做“单词闯关/答题游戏”时，优先参考 `puzzle`；若加入卡牌或肉鸽机制，再叠加对应类型，不要同时套用多个类型模板。

## 四、流程与发布技能（workflows/）

- 快速做出可玩原型：`workflows/prototype-fast`
- Game Jam 限时开发：`workflows/game-jam`
- 写 GDD、设计文档：`workflows/game-docs`
- 发布到 itch.io：`workflows/itch-publish`
- 发布到 Steam：`workflows/steam-publish`

## 五、与现有技能的边界

- 游戏内 UI 的视觉风格、配色、字体：可再参考 `02_Designer_UIUXIntelligence`、`02_Designer_Motion`。
- Flutter 普通 App 开发：不要使用本路由，走 `03_Mobile_Flutter`。
- 仅做学习类 App 的“游戏化机制”（积分、连击、进度），不做真正的游戏引擎项目时，只读 `game-ui-ux`、`game-feel`、`level-design` 的相关章节，无需加载引擎技能。
- 部署游戏服务端：配合 `05_DevOps_Deploy`；多人联机仍以所选引擎的联机技能为准。
