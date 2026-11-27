# Minecraft 服务器玩法系统 & LuokixiVisuals 配套模组

> 基于 **Minecraft 1.20.1 · Forge 47.4.22 · KubeJS** 构建的服务端 RPG 玩法脚本体系与 Java 17 配套视觉模组：涵盖世界周期事件、品质保底抽奖、背包溢出防丢缓存、遗物共鸣、宠物契约、Boss 阶段机制与领地安全保护。

[![Interactive Demo](https://img.shields.io/badge/Interactive%20Demo-玩法规则浏览器模拟器-16A34A?style=flat-square)](#在线简易演示)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1%20%7C%20Forge%2047.4.22-62B47A?style=flat-square)](#部署与编译)
[![Scripts](https://img.shields.io/badge/KubeJS-23%20Modules-F59E0B?style=flat-square)](#核心玩法模块)
[![Mod](https://img.shields.io/badge/Java%2017-LuokixiVisuals%201.5.1-ED8B00?style=flat-square)](#配套模组-luokixivisuals-151)

---

## 在线简易演示

无需搭建 Minecraft 服务器即可直观体验本工程的核心数值与保护规则，仓库内置纯浏览器交互模拟器 [`demo/index.html`](demo/index.html)：

- 🌐 **在线体验（开启 GitHub Pages 后直达）**：[`https://luok1xi.github.io/minecraft-server-systems/demo/`](https://luok1xi.github.io/minecraft-server-systems/demo/)
- 💻 **本地直接打开**：双击 `demo/index.html`，可交互测试：
  - **品质抽奖保底计数**与**背包已满时的奖励溢出防丢缓存**（腾出背包后一键补领）；
  - **血月 / 洞穴之夜事件调度**、**回城罗盘安全落点复查**与 `TerrainSafetyHandler` 地形破坏拦截流程。

---

## 核心玩法模块

服务端玩法按领域拆分为 **20 个服务端脚本 + 3 个启动脚本**，边界清晰、便于独立维护与热排查：

| 玩法领域 | 关键脚本 | 核心机制 |
| :--- | :--- | :--- |
| **世界周期与动态事件** | `world_events.js`、`blood_moon.js`、`cave_night.js`、`harvest_day.js` | 日期与周期驱动的血月、洞穴之夜、丰收日等全服事件调度 |
| **Boss 阶段与挑战** | `challenge_events.js`、`divine_stations.js` | 多阶段 Boss 战斗流程、挑战条件触发与神谕站点交互 |
| **保底抽奖与防丢缓存** | `divine_lottery.js`、`event_rewards.js` | 品质分级抽奖与**玩家保底计数**；背包满格时自动写入**奖励溢出缓存**，杜绝掉落丢失 |
| **遗物、宠物与成长** | `oracle_relics.js`、`oracle_pets.js`、`divine_blessings.js`、`title_system.js`、`skin_system.js` | 遗物共鸣（141 KB 核心系统）、宠物契约、神谕祝福、称号成就与衣柜换装 |
| **探索与联机保护** | `home_compass.js`、`ftb_claim_safezone.js`、`divine_history.js`、`guide_book.js`、`dev_tools.js` | **回城罗盘安全落点复查**、FTB 领地怪物生成保护、世界纪事与调试指令 |

---

## 配套模组：LuokixiVisuals 1.5.1（NO-LOBBY）

位于 `luokixi-visuals/` 的 Java 17 / Gradle Forge 模组，负责 KubeJS 无法直接实现的底层网络同步、渲染演出与实体事件拦截：

- **职责解耦精简**：在 `1.5.1 NO-LOBBY` 中主动剥离旧大厅投影桥与展示逻辑，使模组专注高可靠底层能力。
- **核心能力**：遗物专属视听特效、神火/黑火（Divine / Black Fire）状态同步、处决视觉网络包、Boss 外观/缩放 Mixin、`TerrainSafetyHandler`（防止事件怪物破坏地形）以及 `GodslayerTotemHandler`（专属图腾复活机制）。

---

## 目录结构与部署编译

```text
minecraft-server-systems/
├── demo/index.html              # 玩法规则与防丢缓存纯浏览器交互模拟器
├── kubejs/
│   ├── server_scripts/          # 20 个服务端核心玩法与安全保护脚本
│   ├── startup_scripts/         # 3 个启动期注册脚本
│   └── assets/ data/ config/    # 配套音效、数据包与配置
├── luokixi-visuals/             # Java 17 / Gradle Forge 47.4.22 模组源码工程
└── UPLOAD_CHECKS.md             # 23 个 JS 脚本语法与脱敏核查记录
```

### 部署与编译
1. **脚本部署**：在已安装 KubeJS 及对应前置模组的 **Minecraft 1.20.1 / Forge 47.4.22** 测试实例中备份世界，将 `kubejs/` 放入实例根目录（修改 `startup_scripts/` 需完整重启）。
2. **编译模组（需 JDK 17）**：
   ```bash
   cd luokixi-visuals
   gradlew.bat build    # Windows（Linux/macOS 执行 ./gradlew build）
   ```
   客户端与服务端必须使用一致的编译 JAR 产物。

---

## 边界与许可说明

- 本仓库为干净源码工程快照，**不是**可直接启动的完整第三方整合包，不包含服务器存档、凭据或受版权保护的外部模组。
- 全部 23 个 JavaScript 文件在归档前均通过基础语法检查（见 [`UPLOAD_CHECKS.md`](UPLOAD_CHECKS.md)），上线前请在对应 Mod 环境中完成联机实测。
- 模组配置与源码保留原始署名与 `All Rights Reserved` 标注，第三方素材遵循各自原许可。
