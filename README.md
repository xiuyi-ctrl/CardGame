# 驯牌远征 · PetCard Rogue

[![GitHub Release](https://img.shields.io/github/v/release/xiuyi-ctrl/CardGame?label=Release)](https://github.com/xiuyi-ctrl/CardGame/releases)
[![Quality](https://github.com/xiuyi-ctrl/CardGame/actions/workflows/quality.yml/badge.svg?branch=main)](https://github.com/xiuyi-ctrl/CardGame/actions/workflows/quality.yml)
[![Windows](https://img.shields.io/badge/Windows-%E4%BE%BF%E6%90%BA%E7%89%88-0078D4)](https://github.com/xiuyi-ctrl/CardGame/releases)
[![Android](https://img.shields.io/badge/Android-%E6%B5%8B%E8%AF%95%E5%8C%85-3DDC84)](游戏文件/Android手机适配与打包说明.md)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6)
![React](https://img.shields.io/badge/React-18-087EA4)

一款以**驯服、融合和队伍构筑**为核心的像素风回合制 Roguelike。带着初始伙伴进入随机地图，驯服残血敌人，逐步组建队伍，挑战三幕首领。

**玩法标签**　回合制 · 生物收集 · 队伍构筑 · 像素美术 · Roguelike

[下载游戏](#下载游戏) · [游戏模式](#游戏模式) · [本地开发](#本地开发) · [文档导航](#文档导航)

![驯牌远征战斗界面设计预览](design/previews/battle-ui-v3.png)

*战斗界面设计预览。实际画面与数值以游戏为准。*

## 下载游戏

| 平台 | 获取方式 |
| --- | --- |
| Windows | 在 [GitHub Releases](https://github.com/xiuyi-ctrl/CardGame/releases) 选择版本，下载并运行便携版 `pet-card-rogue-<version>-windows.exe`。 |
| Android | 优先查看 [GitHub Releases](https://github.com/xiuyi-ctrl/CardGame/releases) 的附件。需要测试包可查看 [Android 构建记录](https://github.com/xiuyi-ctrl/CardGame/actions/workflows/android.yml) 中仍可下载的 Artifacts，或按[打包说明](游戏文件/Android手机适配与打包说明.md)从源码生成。推荐横屏游玩。 |

游戏提供 6 个本地存档槽位，每个槽位可保存主模式和熟练度远征的进度。可在标题页的「存档管理」中导入或导出备份。

## 游戏模式

### 主模式

1. **准备远征**　选择混合地区或翠影林地，再选择难度、遗物和初始伙伴。不同地区拥有各自的生物池与首领安排。
2. **探索与战斗**　在三幕随机地图上选择路线，经过战斗、商店、奇遇等关卡。战前配置前后排，战斗中为伙伴下达技能指令，按出手顺序结算。
3. **扩充与进化**　用食物驯服残血敌人，或通过招募、孵化等方式获得新伙伴。融合相同物种与形态的生物可进化，部分生物可选择进化方向。

每只生物每回合有一次基础行动，特定被动可提供额外行动。灼烧、中毒、护盾和速度会影响阵容配合与出手节奏。战斗拖长后，战场崩解会逐步提高双方承受的伤害。

### 熟练度远征

击败主模式第一幕首领后解锁。选择两只初始伙伴，向 50 层终点推进。利用成长点提升属性、解锁或替换技能、强化已有技能，并在铁匠铺、营火、竞技场及专属事件中持续调整构筑。

标题页还提供生物图鉴、成就和测试关卡。测试关卡支持自选关卡、事件和参战生物，适合复现问题和试验技能。详见[自主关卡测试](游戏文件/自主关卡测试使用说明.md)。

## 本地开发

技术栈为 TypeScript、React 18 和 Vite。桌面端使用 Electron，Android 端使用 Capacitor。

推荐使用与 CI 一致的 **Node.js 22**。在仓库根目录执行：

```powershell
npm ci
npm run dev
```

| 命令 | 用途 |
| --- | --- |
| `npm test` | 运行 Vitest 回归测试与整局模拟 |
| `npm run typecheck` | 检查游戏及 Electron 主进程的 TypeScript 类型 |
| `npm run balance:check` | 对照固定基线检查流程稳定性、确定性与数值差异 |
| `npm run build` | 构建前端和 Electron 主进程 |
| `npm run dist` | 生成 Windows 便携版，产物位于 `release/` |
| `npm run android:debug` | 构建并同步前端资源，生成 Android 测试 APK |

Android 打包需要 JDK 21 和 Android SDK Platform 36。测试包输出至 `android/app/build/outputs/apk/debug/app-debug.apk`。安装步骤与签名要求见[打包说明](游戏文件/Android手机适配与打包说明.md)。

### 仓库结构

```text
src/game/     战斗、地图、存档状态、数据表及自动模拟
src/ui/       游戏界面、战斗动画与界面音效
electron/     Windows 应用主进程与预加载
android/      Capacitor Android 工程
tests/        游戏逻辑、界面与整局模拟测试
游戏文件/      玩法、关卡、数值和开发文档
```

推送 `vX.Y.Z` 格式的 Git 标签会触发 [Windows 发布流程](https://github.com/xiuyi-ctrl/CardGame/actions/workflows/release.yml)。发布时标签版本应与 `package.json` 一致。Android 测试包通过独立的手动工作流生成。

## 文档导航

| 文档 | 内容 |
| --- | --- |
| [游戏文档总览](游戏文件/README.md) | 全部玩法与开发文档的入口 |
| [游戏玩法说明](游戏文件/游戏玩法说明.md) | 主模式流程、难度、遗物和奖励 |
| [战斗文档](游戏文件/战斗文档.md) | 行动顺序、目标选择、状态与战场崩解 |
| [生物图鉴](游戏文件/生物图鉴.md) · [技能图鉴](游戏文件/技能图鉴.md) | 生物属性、被动、进化与技能 |
| [关卡图鉴](游戏文件/关卡图鉴.md) · [地图与敌人投放](游戏文件/主模式地图与敌人投放.md) | 节点、事件、各幕敌人和地区差异 |
| [熟练度远征](游戏文件/熟练度远征模式/熟练度肉鸽模式.md) · [技能强化表](游戏文件/熟练度远征模式/技能强化表.md) | 远征流程、成长及强化规则 |
| [数值平衡工具](游戏文件/数值平衡工具.md) | 自动模拟、平衡报告及基线维护 |
| [美术素材](美术素材/README.md) · [界面音效](游戏文件/界面音效说明.md) | 资源目录及使用说明 |

欢迎通过 [Issues](https://github.com/xiuyi-ctrl/CardGame/issues) 反馈问题。报告游戏故障时，请附上版本、运行平台和复现步骤。

游戏使用 [Fusion Pixel Font](https://github.com/TakWolf/fusion-pixel-font)。字体授权说明随字体文件保存在 [fusion-pixel 目录](src/ui/fonts/fusion-pixel/)。
