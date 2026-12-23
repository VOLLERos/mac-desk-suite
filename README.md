# Mac Desk Suite · 10 款原生 macOS 常用软件开源平替

一套面向日常办公与开发场景的 10 款原生 macOS 工具开源合集，覆盖电池管理、剪贴板历史、截图与自动打码、Finder 右键增强、本地 Markdown 写作、菜单栏系统监控、刘海屏菜单栏整理、思维导图、磁盘空间清理与本机抓包调试。

所有项目均以**纯本地运行、无追踪、无强制联网、源码可自行构建**为前提，其中一部分从零自建，另一部分基于优秀的上游开源项目进行深度本地化与交互改造，并严格保留原作者版权、许可证与修改清单。

## 10 款软件总览

| # | 软件 | 仓库 | 用于替代 | 实现方式与上游来源 | 许可证 |
|---|---|---|---|---|---|
| 1 | **电池管家** | [VOLLERos/desk-battery](https://github.com/VOLLERos/desk-battery) | AlDente Pro | **自建**（可选特权硬件后端按需下载 `charlie0129/batt` v0.10.0，GPL-2.0，仓内不含二进制） | MIT |
| 2 | **剪贴簿** | [VOLLERos/desk-clipshelf](https://github.com/VOLLERos/desk-clipshelf) | Paste | **自建**（Swift / AppKit / SQLite / App Intents，支持从 Paste 7 迁移） | MIT |
| 3 | **截图工具** | [VOLLERos/desk-capture](https://github.com/VOLLERos/desk-capture) | CleanShot X | **基于上游二开**：[Snapzy v2.2.0](https://github.com/duongductrong/Snapzy)（子模块 + 本地补丁，补齐中文化、实心遮挡、本机自动打码、移除 Sparkle） | BSD-3-Clause |
| 4 | **共享右键** | [VOLLERos/desk-finder-actions](https://github.com/VOLLERos/desk-finder-actions) | 超级右键 (iRightMouse) | **混合自建 + 上游扩展**：主应用与服务自建，Finder Sync 扩展改编自 [OpenInTerminal](https://github.com/Ji4n1ng/OpenInTerminal)（`537ac2a`） | MIT |
| 5 | **稿页** | [VOLLERos/desk-manuscript](https://github.com/VOLLERos/desk-manuscript) | Ulysses | **自建**（三栏本地文库、`.ulysses` 副本导入、六格式导出；复杂导出按需调用本机 Pandoc/Chrome） | MIT |
| 6 | **系统仪表** | [VOLLERos/desk-system-meters](https://github.com/VOLLERos/desk-system-meters) | iStat Menus | **混合自建 + 上游组件**：界面与采集器自建，SMC 传感器读取复用 [exelban/stats](https://github.com/exelban/stats) v3.1.2 并打只读补丁 | MIT |
| 7 | **菜单栏工具** | [VOLLERos/desk-menu-layout](https://github.com/VOLLERos/desk-menu-layout) | Bartender | **基于上游二开**：[Thaw 3.0.0-beta.7](https://github.com/thaw-app/Thaw)（Ice 分支），9 组补丁补齐中文、刘海左侧替身排布、间距与点击转发、全屏隐藏。**仅发布源码，不分发预编译安装包** | GPL-3.0 (+ Exception) |
| 8 | **枝图** | [VOLLERos/desk-branch-map](https://github.com/VOLLERos/desk-branch-map) | MindNode Classic | **混合自建 + 上游画布**：原生壳与 `.mindnode` 双向读写自建，画布封装 [Mind Elixir Core 6.0.3](https://github.com/SSShooter/mind-elixir-core) | MIT |
| 9 | **磁盘管家** | [VOLLERos/desk-disk-care](https://github.com/VOLLERos/desk-disk-care) | CleanMyMac | **混合自建 + 上游模块**：主程序与恢复记录自建，复用 [PureMac 3.4.0](https://github.com/momenbasel/PureMac) 五份扫描源码；清理一律仅移入系统废纸篓 | MIT |
| 10 | **本机请求台** | [VOLLERos/desk-local-trace](https://github.com/VOLLERos/desk-local-trace) | Proxyman | **混合自建 + 上游引擎**：原生界面与脱敏 HAR 导出自建，底层代理基于 [mitmproxy 12.3.1](https://github.com/mitmproxy/mitmproxy)，仅限本机回环调试 | MIT |

## 统一原则

1. **一条命令本地构建**：每个仓库均提供 `./build.sh`，默认使用 ad-hoc 签名（`-`）即可离线或拉取公开锁定依赖完成构建；如需固定系统权限，复制 `config.local.sh.example` 填入自己的签名配置即可。
2. **明确区分自建与上游二开**：所有复用或派生的开源项目均在各自仓库的 `THIRD_PARTY_NOTICES.md`、`LICENSE` 及构建产物 `Contents/Resources/` 中完整保留上游版权、许可证原文与补丁清单。
3. **仅源码分发说明**：`desk-menu-layout` 构建时会按需拉取上游的 `PlatformRuntimeKit 1.2.17`，遵循其许可条款，本组织仅公开源码与构建脚本供个人自用编译，不提供预编译 `.app` 安装包。
4. **独立维护声明**：上述项目均独立维护，与所提及的任何商业软件或上游项目官方无隶属或背书关系。

## 许可证

本导航仓库文档采用 [MIT License](LICENSE)（`Copyright (c) 2026 LD`）。各子项目许可证以对应仓库根目录 `LICENSE` 与 `THIRD_PARTY_NOTICES.md` 为准。
