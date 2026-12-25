<div align="center">
  <img src="docs/logo.png" width="96" alt="游匣 YouXia Logo" />
  <h1>游匣 YouXia</h1>
  <p><strong>游戏 · 模组 · 修改器 一站式聚合桌面客户端</strong></p>
  <p>纯原生 PySide6 桌面应用 · 非网页套壳 · 深色 / 浅色主题 · 高 DPI 抗锯齿自绘界面</p>

  [![Latest Release](https://img.shields.io/github/v/release/3331616564/YouXia?color=6D7CFF&label=Release&style=for-the-badge)](https://github.com/3331616564/YouXia/releases/latest)
  [![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/3331616564/YouXia/releases/latest)
  [![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
  [![PySide6](https://img.shields.io/badge/UI-PySide6-41CD52?style=for-the-badge&logo=qt&logoColor=white)](https://doc.qt.io/qtforpython-6/)

  [立即下载](#-下载与安装) · [界面预览](#-界面预览) · [功能特性](#-功能特性) · [快捷键](#-快捷键) · [常见问题](#-常见问题)
</div>

---

## 简介

**游匣 YouXia** 是一款面向 Windows 的第三方游戏资源聚合桌面客户端。它把 **游戏浏览、Nexus Mods 模组库、风灵月影修改器、内置下载管理、收藏与最近浏览** 整合在一个原生桌面应用里，无需在多个网站和浏览器标签页之间来回切换。

界面使用 **PySide6** 全原生开发，所有卡片、按钮、输入框、菜单、标签、进度条、确认弹窗与提示气泡均使用 `QPainter` 抗锯齿自绘，支持深色 / 浅色主题、自定义主色、自定义图片背景与高 DPI 缩放。

> **v5.4 大更新**：新增跨分区卡片网格键盘导航（方向键 / PageUp / PageDown / Ctrl+Home / Ctrl+End / Enter / 空格 / 直接打字搜索）、下载管理排序（默认 / 名称自然排序 / 大小 / 时间，支持跨启动记忆与配置备份）、收藏「仅看有备注」筛选；设置页改为全宽分段布局，分段标签支持键盘 ← / → 切换并记住上次停留的分区，命令面板可直达 5 个设置分区及快捷切换下载排序 / 备注筛选；全部列表与详情页刷新按钮统一忙碌态；同时汇总 5.3 维护线的布局对齐、加载骨架隐藏旧计数、启动恢复上次分区与多项问题修复。

> **免责声明**：本软件仅为第三方内容聚合与下载管理工具，不提供、不存储、不分发任何游戏、模组或修改器文件。所有内容版权归原作者及原平台所有，请遵守当地法律法规与相关平台条款。机器翻译内容仅供参考。

## 界面预览

### 全部游戏（深色 / 浅色）

| 深色主题 | 浅色主题 |
| :---: | :---: |
| ![全部游戏 · 深色](docs/screenshots/01_home_dark.png) | ![全部游戏 · 浅色](docs/screenshots/06_home_light.png) |

### 在线模组库：游戏目录 / 模组列表（一键汉化）

| Nexus Mods 游戏目录 | 游戏内模组列表 |
| :---: | :---: |
| ![模组库游戏目录](docs/screenshots/02_mods_catalog_dark.png) | ![模组列表](docs/screenshots/07_mod_list_light.png) |

### 模组详情与内置下载

![模组详情页](docs/screenshots/04_mod_detail_dark.png)

### 下载管理：分段并发、排队、缺失文件检测与一键重下

![下载管理](docs/screenshots/05_downloads_dark.png)

### 风灵月影修改器与系统设置

| FLiNG 官方修改器 | 系统设置 |
| :---: | :---: |
| ![修改器](docs/screenshots/08_trainers_light.png) | ![系统设置](docs/screenshots/09_settings_light.png) |

### 托盘与通知：开机自启动 / 图片预览复制与保存

| 开机自动启动 · 浅色 | 开机自动启动 · 深色 |
| :---: | :---: |
| ![开机自动启动 · 浅色](docs/screenshots/10_autostart_settings_light.png) | ![开机自动启动 · 深色](docs/screenshots/11_autostart_settings_dark.png) |

| 图片预览复制 / 保存 · 浅色 | 图片预览复制 / 保存 · 深色（译文版） |
| :---: | :---: |
| ![图片预览复制保存 · 浅色](docs/screenshots/12_preview_copy_save_light.png) | ![图片预览复制保存 · 深色](docs/screenshots/13_preview_copy_save_dark.png) |

### 链接直达、诊断信息与详情页顶栏统一（v5.0 起小更新）

| 拖入链接直达 · 浅色 | 拖入链接直达 · 深色 |
| :---: | :---: |
| ![拖入链接直达 · 浅色](docs/screenshots/14_link_direct_light.png) | ![拖入链接直达 · 深色](docs/screenshots/15_link_direct_dark.png) |

| 设置 → 复制诊断信息 · 浅色 | 修改器详情顶栏（刷新 / 下载）· 浅色 |
| :---: | :---: |
| ![复制诊断信息](docs/screenshots/16_settings_diagnostics_light.png) | ![修改器详情顶栏](docs/screenshots/17_trainer_topbar_light.png) |

### 详情页顶栏统一（v5.3）

| 游戏详情顶栏（返回 / 收藏 / 刷新）· 浅色 | 游戏详情顶栏（返回 / 收藏 / 刷新）· 深色 |
| :---: | :---: |
| ![游戏详情顶栏统一 · 浅色](docs/screenshots/32_detail_topbar_light.png) | ![游戏详情顶栏统一 · 深色](docs/screenshots/33_detail_topbar_dark.png) |

### 收藏排序与清单导出（v5.1 新增）

| 收藏排序与导出清单 · 浅色 | 收藏排序与导出清单 · 深色 |
| :---: | :---: |
| ![收藏排序与导出清单 · 浅色](docs/screenshots/22_library_sort_export_light.png) | ![收藏排序与导出清单 · 深色](docs/screenshots/23_library_sort_export_dark.png) |

### 收藏备注、备注弹窗与 Alt+1–8 分区快捷键（v5.2 新增）

| 收藏备注 · 浅色 | 收藏备注 · 深色 |
| :---: | :---: |
| ![收藏备注 · 浅色](docs/screenshots/26_library_notes_light.png) | ![收藏备注 · 深色](docs/screenshots/27_library_notes_dark.png) |

| 备注编辑弹窗 · 浅色 | 备注编辑弹窗 · 深色 |
| :---: | :---: |
| ![备注编辑弹窗 · 浅色](docs/screenshots/28_note_dialog_light.png) | ![备注编辑弹窗 · 深色](docs/screenshots/29_note_dialog_dark.png) |

| 快捷键指南 Alt 1–8（v5.3 更新）· 浅色 | 快捷键指南 Alt 1–8（v5.3 更新）· 深色 |
| :---: | :---: |
| ![快捷键指南 · 浅色](docs/screenshots/34_shortcuts_light.png) | ![快捷键指南 · 深色](docs/screenshots/35_shortcuts_dark.png) |

### 设置 → 关于与更新：内置更新（v5.3）

| 关于与更新 · 浅色 | 关于与更新 · 深色 |
| :---: | :---: |
| ![关于与更新 · 浅色](docs/screenshots/36_settings_update_light.png) | ![关于与更新 · 深色](docs/screenshots/37_settings_update_dark.png) |

### 交互打磨与启动分区恢复（v5.3 维护更新）

| 模组库游戏目录对齐 · 浅色 | 启动时恢复上次所在分区 · 浅色 |
| :---: | :---: |
| ![模组库游戏目录对齐](docs/screenshots/38_mods_aligned_light.png) | ![启动时恢复上次所在分区 · 浅色](docs/screenshots/39_restore_section_light.png) |

![启动时恢复上次所在分区 · 深色](docs/screenshots/40_restore_section_dark.png)

### v5.4 效率升级：键盘导航、下载排序、备注筛选与统一设置页

| 全宽分段设置页 · 浅色 | 全宽分段设置页 · 深色 |
| :---: | :---: |
| ![全宽分段设置页 · 浅色](docs/screenshots/41_settings_unified_light.png) | ![全宽分段设置页 · 深色](docs/screenshots/42_settings_unified_dark.png) |

| 下载管理排序（按名称 A-Z）· 浅色 | 下载管理排序（按名称 A-Z）· 深色 |
| :---: | :---: |
| ![下载管理排序 · 浅色](docs/screenshots/43_downloads_sort_light.png) | ![下载管理排序 · 深色](docs/screenshots/44_downloads_sort_dark.png) |

| 收藏「仅看有备注」· 浅色 | 收藏「仅看有备注」· 深色 |
| :---: | :---: |
| ![收藏仅看有备注 · 浅色](docs/screenshots/45_library_notes_filter_light.png) | ![收藏仅看有备注 · 深色](docs/screenshots/46_library_notes_filter_dark.png) |

| 卡片网格键盘焦点环 · 浅色 | 卡片网格键盘焦点环 · 深色 |
| :---: | :---: |
| ![卡片网格键盘焦点环 · 浅色](docs/screenshots/47_keyboard_focus_light.png) | ![卡片网格键盘焦点环 · 深色](docs/screenshots/48_keyboard_focus_dark.png) |

| 快捷键指南（v5.4 更新）· 浅色 | 快捷键指南（v5.4 更新）· 深色 |
| :---: | :---: |
| ![快捷键指南 · 浅色](docs/screenshots/49_shortcuts_v54_light.png) | ![快捷键指南 · 深色](docs/screenshots/50_shortcuts_v54_dark.png) |

## 功能特性

### 游戏专区
- **全部游戏**：2 万+ 游戏数据，支持「最近更新 / 最近发行 / 本周最热 / 本月最热 / 历史最热」五种排序、防抖搜索与滚动自动加载更多；停留在列表页每 1–3 分钟自动静默同步。
- **PC 移植专区 / 手游移植专区**：独立入口、标签筛选、多种排序与分页加载。
- **游戏详情页**：模糊封面 Hero、评分与配置要求、富文本简介、截图画廊与全屏预览（支持译图汉化、缩放平移、复制图片与另存 PNG / JPG）；支持拖入站内资源帖链接或 `Ctrl+Shift+V` 直达；顶栏只保留返回 / 收藏 / 刷新，资源帖正文与配图直接展示。
- **正文净化**：自动过滤引流广告行与夹带站内链接，保留分享说明文字、解压步骤和配置说明。

### 在线模组库（Nexus Mods）
- **6,000+ 游戏目录 / 12 万+ 模组**：热门、名称、最新收录排序，游戏内模组搜索，粘贴 N 网模组链接直达详情。
- **模组详情**：简介、预览图、文件列表、更新日志、评论、前置需求 / 依赖模组 / DLC 关联面板；支持连续多级返回并恢复状态。
- **一键汉化**：标题、分类、摘要、简介、更新日志、文件名、前置依赖与图片预览均可翻译为中文，保留英文原名，可随时切回原文。
- **内置下载**：支持 NXM 深链接管、aria2c 多线程加速、2 / 4 / 8 线程 Range 分段并发、断点续传、全局限速与三级下载授权回退。

### 风灵月影修改器
- 内置 **FLiNG 官方约 773 款游戏修改器目录**，支持搜索、排序、分页与收藏筛选。
- 详情页展示快捷键功能列表、多版本下载、已删除文件检测与汉化开关；顶栏统一提供「返回 / 收藏 / 刷新 / 下载 / 汉化」，并支持拖入修改器链接或 `Ctrl+Shift+V` 直达。

### 下载管理
- 下载队列：暂停 / 继续 / 取消 / 重试 / 置顶 / 拖拽排序 / 批量管理 / 批量删除。
- **列表排序**：默认排序（保留排队任务拖拽）/ 按名称 A-Z（自然数字顺序，2 排在 10 之前）/ 按大小（大到小）/ 按时间（新到旧）；选择写入本机设置并纳入配置备份，自定义排序下暂时关闭拖拽。
- 状态筛选：全部 / 进行中 / 已暂停 / 已完成 / 失败 / **缺失**，支持搜索、实时速度与剩余时间。
- **缺失文件一键重下**：检测被移动或删除的已完成文件，支持单个或批量重新下载。
- **ZIP 工具链**：下载完成自动校验 CRC、自动解压、清理原压缩包与残留临时文件；内置解压助手支持选择性解压与拖入 ZIP。
- **自动归档**：可选按「游戏名 / 模组名」归档下载目录，不写入游戏安装目录。
- 下载完成后可一键打开文件 / 文件夹，支持系统托盘通知与后台下载。
- **开机自动启动**：可在「设置 → 托盘与通知」开启，登录 Windows 后静默启动到系统托盘并在后台继续下载与检查更新，无需管理员权限。

### 收藏、搜索与效率
- 游戏 / 模组 / 修改器详情页 `Ctrl+D` 一键收藏，自动记录最近浏览并离线保留快照。支持按「最近 / 最早 / 名称 A-Z」排序，并可把当前筛选与搜索导出为 Markdown / 文本清单（分类统计、来源信息与时间）。
- **收藏备注**：每条收藏可写 / 改 / 清除最多 120 字备注，卡片底部「备注 / 改备注」按钮与右键菜单均可编辑，备注参与搜索、随清单与备份导出 / 导入，并在三个详情页收藏按钮气泡中实时显示预览。
- **仅看有备注**：收藏页可一键只显示写过备注的收藏，与类型筛选、搜索和排序叠加，统计栏同步显示「仅看有备注」；最近浏览视图自动隐藏。
- **分区快捷键**：`Alt + 1–8` 按顶栏顺序一键切换 全部游戏 / PC 移植专区 / 手游移植专区 / 模组库 / 修改器 / 收藏与浏览 / 下载管理 / 系统设置；顶栏气泡、命令面板与 F1 指南均有提示。
- **命令面板（Ctrl+K）**：快速跳转页面、直达 5 个系统设置分区、搜索游戏或修改器、打开下载目录、查看缺失文件、重新下载缺失文件、打开剪贴板里的受支持链接、切换收藏排序方式与「仅看有备注」筛选、切换下载管理排序、导出收藏 / 浏览清单、复制诊断信息。
- **链接直达**：把 N 网模组 / 风灵月影修改器 / 站内资源帖链接从浏览器拖入主窗口，浮层提示松开即打开；或按 `Ctrl+Shift+V` 打开剪贴板里的同类链接（输入框内仍是普通粘贴）。剪贴板出现可直达链接时顶栏也会自动出现「链接」快捷按钮（点击直达、右键可打开或忽略本次，窄窗口自动收起；可在「设置 → 托盘与通知」关闭，只在内存读取剪贴板文本、不上传不保存）。仅识别受支持的链接，其它文本不会触发跳转。
- **卡片右键菜单**：支持打开详情 / 收藏 / 复制标题，收藏卡片另有编辑备注 / 复制备注，下载任务可打开文件夹 / 复制保存路径 / 移除记录。
- **复制诊断信息**：设置 → 关于与更新可一键复制版本、系统、配置 / 下载目录、下载任务与收藏统计，不包含账号与自定义更新源地址。
- 搜索历史、全局快捷键、开机自动启动（静默到托盘）、单实例唤醒、窗口大小与位置记忆、启动时恢复上次所在分区、配置备份导入、缓存与存储统计。
- **v5.3 交互打磨与稳定性**：模组库游戏目录筛选栏与其它分区对齐，全部游戏 / 收藏 / 下载管理 / 模组库 / 修改器内容起始间距统一；骨架屏加载时隐藏旧计数；新增「启动时恢复上次所在分区」并纳入配置备份；收藏与最近浏览页刷新或移除条目时保持滚动位置。
- **v5.4 效率升级**：全部游戏 / 专区 / 模组库目录与模组列表 / 修改器 / 收藏页统一卡片网格键盘导航（方向键 / PageUp / PageDown / Ctrl+Home / Ctrl+End / Enter / 空格 / 直接打字搜索 / 主色焦点环）；设置页改为与其他分区对齐的全宽分段布局，支持键盘 `←` / `→` 切换并记住上次停留的分区；全部列表与三类详情页刷新按钮加载时统一禁用并显示旋转图标；命令面板可直接跳到设置分区或切换收藏备注筛选 / 下载排序。

### 外观与交互
- 深色 / 浅色主题、多套主色、自定义主色、自定义图片背景与透明度调节。
- 自绘抗锯齿卡片、按钮、胶囊标签、输入框、菜单、状态面板、确认弹窗与提示气泡。
- 列表首屏与详情页统一骨架屏（含模组详情的前置依赖面板）；加载更多在尾部补齐同尺寸骨架卡；空状态 / 错误状态统一组件。
- 按钮涟漪与弹性反馈、卡片流光、惯性滚动、平滑页面切换、阅读进度线与 Toast 轻提示。
- 高 DPI 适配、字体抗锯齿、文字溢出省略与完整提示。

### 内置更新
- 默认更新源指向 GitHub Releases 的 `update.json`，其他电脑开箱即可检查更新。
- 自动下载安装包、校验 SHA256 与文件大小、独立更新器替换并重启，失败自动回滚保留旧版。
- 支持在设置中填写共享文件夹、同步盘、局域网地址、`file://` 或程序同目录 `update\update.json` 作为更新源。

## 下载与安装

前往 **[GitHub Releases](https://github.com/3331616564/YouXia/releases/latest)** 下载最新版本：

| 文件 | 说明 |
| --- | --- |
| `YouXia-x.y-green.zip` | **绿色版（推荐）**：解压后运行 `YouXia.exe`，启动更快 |
| `YouXia.exe` | **单文件版**：下载后直接运行，首次启动需解压运行库 |
| `update.json` | 内置更新清单，供客户端自动检查更新 |

**系统要求**：Windows 10 / 11 64 位，无需安装 Python 或任何运行库。  
**绿色版使用**：解压到任意可写目录，双击 `YouXia.exe` 即可；请勿单独移走 `_internal` 目录。  
**数据位置**：设置、收藏、缓存、任务记录保存在 `%LOCALAPPDATA%\YouXia\`，默认下载目录为 `下载\游匣模组`，可在设置中修改。

> Windows SmartScreen 可能提示未知发布者，这是未签名 PyInstaller 程序的常见提示，选择「更多信息 → 仍要运行」即可；所有代码与构建流程公开在本仓库中。

## 快捷键

| 快捷键 | 功能 |
| --- | --- |
| `Alt + 1–8` | 按顶栏顺序切换分区：全部游戏 / PC 移植专区 / 手游移植专区 / 模组库 / 修改器 / 收藏与浏览 / 下载管理 / 系统设置 |
| `←` / `→` | 聚焦系统设置的分段标签后，在 5 个设置分区之间循环切换并平滑定位 |
| 卡片网格 `方向键` / `PageUp` `PageDown` / `Ctrl+Home` `Ctrl+End` / `Enter` | 在卡片网格中移动焦点 / 快速翻页 / 直达首尾 / 打开当前卡片；聚焦后直接打字会跳转到当前页搜索框并追加关键词 |
| `Ctrl + K` | 打开命令面板 |
| `Ctrl + J` | 直达下载管理 |
| `Ctrl + D` | 收藏 / 取消收藏当前详情 |
| `Ctrl + F` | 聚焦当前页面搜索框 |
| `F5` | 刷新当前页面 |
| `F1` | 打开快捷键与操作指南 |
| `Esc` / `Alt + ←` | 返回上一级 / 关闭弹窗；鼠标侧键同样支持返回 |
| `Ctrl + Shift + Space` | 全局显示 / 隐藏主窗口（需在「设置 → 托盘与通知」开启） |
| 预览图 `←` / `→` / `Home` / `End` | 切换上一张 / 下一张 / 首尾 |
| 预览图 `T` / `Ctrl + 滚轮` / `0` | 切换汉化 / 以指针为中心缩放 / 复位 |
| 预览图 `Ctrl + C` / `Ctrl + S` | 复制当前显示的图片到剪贴板 / 另存为 PNG 或 JPG（开启译图汉化时保存译文版） |

## 内置更新配置

默认配置（无需手动修改）：

```text
https://github.com/3331616564/YouXia/releases/latest/download/update.json
```

更新清单格式兼容新旧字段：

```json
{
  "version": "5.4",
  "notes": ["更新说明"],
  "download_url": "https://github.com/3331616564/YouXia/releases/latest/download/YouXia.exe",
  "sha256": "ebcc87f2a7c5f451d4c5541419c0bb936742ec5eb6ead04e51564af8aacb1638",
  "size": 49327432,
  "page_url": "https://github.com/3331616564/YouXia/releases/latest"
}
```

也可以在「系统设置 → 关于与更新」中填写自定义更新源；如果放在共享目录 / 局域网，可把 `update.json` 和安装包放到同一目录，由客户端自动发现。

## 从源码运行

```powershell
# 建议使用 Python 3.10+（开发环境为 Python 3.13）
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py
```

打包绿色版 / 单文件版可使用 `tools\` 与 `PyInstaller`，更新清单由 `tools\build_update_manifest.py` 生成。

## 项目结构

```text
app/
  pages/             页面：全部游戏、PC / 手游专区、模组库、模组详情、修改器、下载管理、收藏、系统设置
  widgets/           自绘组件：按钮、标签、输入框、菜单、骨架屏、弹窗、提示气泡、命令面板、图片预览
  downloader.py      下载引擎：队列、断点续传、分段并发、aria2、自动校验 / 解压 / 归档
  updates.py         更新检查与更新清单解析
  updater.py         独立更新器：校验、替换、回滚与重启
  theme.py           主题 tokens 与全局 QSS
  data/              更新源、更新日志等内置数据
assets/              应用图标、内置 aria2、主题背景资源
tools/               打包、更新清单生成与自测脚本
```

## 常见问题

**Q：为什么首次打开模组库 / 修改器加载较慢？**  
A：首次需要从外部接口拉取数据并缓存，之后会直接读取本地 JSON 缓存；封面与截图会异步加载并写入本地图片缓存。

**Q：下载失败或没有速度怎么办？**  
A：先点击下载卡片重试；N 网任务会在 Personal API Key、共享会员通道和内置网页登录之间自动回退。也可以在「设置 → 网络与下载」调整并发数、分段线程和限速，或切换到 aria2 加速。

**Q：已完成文件被移动或删除后还能找回吗？**  
A：打开下载管理切到「缺失」筛选，可单个或一键「重新下载缺失」；如果是本地扫描文件被移走，请回到原目录或重新放入下载目录。

**Q：更新失败会破坏当前版本吗？**  
A：不会。更新器在替换前会校验安装包大小与 SHA256，替换失败会自动回滚为旧版本，并可在 `%LOCALAPPDATA%\YouXia\update.log` 查看日志。

**Q：软件是否会上传我的账号或下载记录？**  
A：不会。设置、收藏、历史、任务与缓存均保存在本机 `%LOCALAPPDATA%\YouXia\`；账号信息仅用于你主动触发的 N 网 / 共享通道授权，不随配置备份导出。

## 反馈与贡献

- 发现问题或有功能建议，欢迎提交 [GitHub Issues](https://github.com/3331616564/YouXia/issues)。
- 发布新版本前可在本地完成自测与冒烟测试，再通过 Releases 上传安装包与 `update.json`。

---

<div align="center">
  <sub>游匣 YouXia · 让游戏资源浏览与下载管理更顺手</sub>
</div>