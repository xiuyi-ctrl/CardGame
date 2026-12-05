# 游戏美术素材

| 位置 | 用途 |
| --- | --- |
| `public/` | 游戏通过路径读取的立绘、背景、图标和地区生态图 |
| `src/ui/assets/` | 由界面代码及样式导入的图片、边框和音效 |
| 本目录 | 方便查看与交接的素材副本。此目录包含部分运行素材，修改时同步对应副本 |
| [legacy/](legacy/) | 已退出运行目录的历史版本 |
| `design/` | 概念图、试稿、透明原稿、64×64 导出及制作记录 |
| [momo-idle/](momo-idle/) | 迅迅待机动画原稿、逐帧图片、GIF 和质检信息，尚未接入 |

生物当前立绘以 [creature-art.ts](../src/game/data/creature-art.ts) 为准。保留 `/01.png` 等可能被旧存档使用的路径。素材的正式版本可能与设计预览不同。

灼烧烙印运行图标为 `public/buff-icons/burn-brand.png`，暗影印记继续使用 `shadow-mark.png`。第五批页面图标和第六批通用图标分别位于 `public/page-special-icons/` 与 `public/ui-symbol-icons/`，设计原稿在 `design/previews/`；通用图标组内包含预留的暂停图标。

## 本次整理

| 类别 | 去向 |
| --- | --- |
| 旧战场底图、奖励背景、难度底图和遗物图集 | 保留于 `legacy/`，从 `public/` 移除同内容副本。旧弹窗 HTML 预览改从归档读取战场底图 |
| 旧弹窗框、布阵空位底座和造物剪影 | 保留于 `legacy/`，从 `public/` 移除同内容副本 |
| 旧首页底图和徽记、刺刺独立立绘、旧宝箱／铁砧／望远镜 SVG | 保留于 `legacy/`，从 `src/ui/assets/` 移除同内容副本 |
| 第一版首页终端素材 | 整组移至 [legacy/home-terminal-kit/](legacy/home-terminal-kit/) |
| 首页终端第二版状态刻度 | 保留 [设计预览副本](../design/previews/home-terminal-kit-v2/status-bars.png) |
| 已撤回的深色界面、待机动画、曾被替换的生物原稿 | 保留为历史设计，分别存于 `design/previews/night-camp-v1/`、`momo-idle/` 与 `design/creatures/` |

归档前检查直接引用、预加载、动态图标路径及预览依赖。按 ID 拼接的资源与仍有兼容用途的文件保留在运行目录。
