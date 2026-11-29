<p align="center">
  <img src="src/assets/coolapk-logo-rounded.png" width="96" alt="coolapk">
</p>

<h1 align="center">coolapk</h1>

<p align="center">基于 Tauri 2 + Vue 3 + Rust 的第三方酷安桌面客户端</p>

<p align="center">
  <a href="https://github.com/aming1029/coolapk-desktop/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/aming1029/coolapk-desktop?label=release&color=16b8a6"></a>
  <a href="LICENSE"><img alt="许可证" src="https://img.shields.io/github/license/aming1029/coolapk-desktop?color=16b8a6"></a>
  <img alt="平台" src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6">
  <img alt="技术栈" src="https://img.shields.io/badge/Tauri%202-Vue%203%20%C2%B7%20Rust-24C8DB">
</p>

> [!IMPORTANT]
> 本项目是社区维护的非官方客户端，与酷安官方及深圳酷安网络科技有限公司无隶属、授权或合作关系。
> 酷安名称、Logo 及相关商标归其权利人所有。

## 简介

把酷安的核心浏览体验搬到桌面：原生窗口、托盘常驻、深链接、本地缓存与多标签阅读，
外加一套自研的玻璃质感与果冻侧边栏动效。

## 功能

### 内容浏览

- 首页信息流（关注 / 头条 / 热榜 / 快讯 / 新机 等），支持单列、双列与自适应排列
- 数码、发现、话题、酷图、应用市场、二手、装机单、商品与排行榜
- 动态详情、评论与楼中楼、话题讨论、投票、问答
- 图片查看器、Live Photo、GIF 自动播放、原图加载

### 账号与互动

- 账号切换、Cookie 管理、收藏、历史、消息、通知
- 动态发布、评论回复、转发、点赞、收藏单管理（写操作按需授权）
- 桌面通知、托盘常驻、开机自启

### 外观

| 能力 | 说明 |
| --- | --- |
| 玻璃质感 | 关闭 / 柔和 / 通透 三档，覆盖顶部导航、侧边栏、页面标签栏与移动底栏；玻璃表面垫有底色纱，保证文字对比度 |
| 果冻动效 | 侧边栏高亮块弹性回弹滑动，可单独关闭 |
| 主题 | 浅色 / 深色 / 跟随系统，品牌强调色，自定义浅色底色 |
| 排版 | 界面缩放、字号、列表密度、减少动态效果、无图模式 |

### 本地 Agent 接口

设置 → Agent 接口可开启仅监听回环地址的 REST 与 MCP 服务，供本机脚本或 AI agent
读取内容、执行受控写操作。默认关闭，调用需携带应用内生成的 token。

## 下载与安装

从 [Releases](https://github.com/aming1029/coolapk-desktop/releases/latest) 下载最新稳定版。

| 形式 | 文件名 | 说明 |
| --- | --- | --- |
| 安装版 | `coolapk-desktop_<版本>_x64-setup.exe` | NSIS 安装包，带开始菜单快捷方式与卸载入口 |
| 便携版 | `coolapk-desktop-<版本>-portable-x64.zip` | 解压即用，需保留同目录的 `WebView2Loader.dll` |
| 单文件便携版 | `coolapk-desktop_<版本>_x64-portable.exe` | 自动更新下载的附件，也可单独运行 |

- 平台：Windows 10 / 11 x64
- 依赖：Microsoft Edge WebView2 Runtime，Win10 / 11 通常已自带
- 安装包未做代码签名，首次运行出现 SmartScreen 提示属正常现象，可点「更多信息 → 仍要运行」
- 每个 Release 附件都带 `SHA256SUMS.txt`，可用于校验下载完整性

### 自动更新说明

- 安装版与单文件便携版内置更新检查：在「设置 → 关于酷安」或点侧栏底部的更新按钮，即可检测并下载最新版；安装版更新下载 `*_x64-setup.exe`，便携版下载 `*_x64-portable.exe`，下载后按提示重启完成替换
- 更新渠道分「稳定版 / 测试版」，在「设置 → 启动」中切换；稳定渠道只接收正式版，测试渠道可同时接收正式版与测试版
- 版本比较只认 GitHub 上「最新正式发布」：只要新版本高于当前版本且带对应产物，就会被识别并提示更新
- zip 便携包不含自动更新，更新时直接下载新包解压替换即可，务必保留同目录的 `WebView2Loader.dll`

## 界面截图

![首页](docs/screenshots/%E9%A6%96%E9%A1%B5.png)

更多截图与布局对比图放在 `docs/screenshots/`。

## 常见问题

**启动后白屏，或一直停在启动页**

先确认 WebView2 Runtime 已安装且不是过旧版本，仍不行就看日志
`%LOCALAPPDATA%\com.kean.desktop\logs\coolapk-diagnostics.log` 的最后几十行。
2.0.1 起已补齐旧版 WebView2 缺失的 `findLastIndex`，启动流程也加了超时保护与内置启动页，失败时会直接显示原因。

**首页加载不出数据，一片空白**

2.0.1 起首页接口异常会自动降级显示热榜，并在列表上方提示，可先点「重试」。
若依然为空，通常是接口风控或网络问题，附上日志中的 `feed_load_failed` 记录更容易定位。

**提示有新版本，但下载或安装没反应**

安装版会直接下载安装包；便携版从 2.0.2 起支持应用内自动更新，
2.0.1 及更早的便携版需要手动下载一次新包，之后即可自动更新。

**便携版更新后打不开**

确认 `WebView2Loader.dll` 与 exe 在同一目录，缺失会导致程序无法启动。

**登录状态丢了**

登录态保存在 Cookie 中，「设置 → 账号与安全」可重新登录；更换机器或清理数据目录后需要重新登录。

**怎么备份数据**

账号、设置、草稿都在系统数据目录，见下方[数据目录](#数据目录)。

## 更新报错排查

遇到更新相关问题时，可对照下表按报错/现象定位；表里没覆盖的，按下面[问题反馈](#问题反馈)提交。

| 现象 / 报错 | 可能原因 | 处理方式 |
| --- | --- | --- |
| 点检查更新后提示「检查更新失败，请检查网络连接后重试」 | 客户端直接请求 GitHub API，网络不通或被拦截 | 换网络或开代理后重试；仍不行就去 [Releases](https://github.com/aming1029/coolapk-desktop/releases/latest) 手动下载最新包 |
| 点了更新没反应，或下载完成却不弹出安装 | 2.0.1 及更早的便携版更新目录缺 `WebView2Loader.dll`（该问题 2.0.2 起已修复） | 手动下载一次最新便携包覆盖，之后即可在应用内自动更新 |
| 更新后打不开 / 一启动就闪退 | 便携目录缺 `WebView2Loader.dll`，或系统缺 WebView2 Runtime | 确认 `WebView2Loader.dll` 与 exe 同目录；安装 Microsoft Edge WebView2 Runtime |
| 下载中途失败，或提示文件校验不通过 | 网络中断导致包损坏 | 重新检查更新下载；用 Release 附件里的 `SHA256SUMS.txt` 比对哈希，不一致就重下 |
| 提示「更新包版本或架构不适用于当前程序」/「更新包与当前安装方式不匹配」 | 安装版与便携版产物用混了，或不是 x64 | 安装版用 `*_x64-setup.exe`，便携版用 `*_x64-portable.exe`；本客户端仅支持 Windows x64 |
| 提示「安装目录不可写，请将应用移到可写目录或手动更新」 | 程序放在受保护目录（如手动拷进 `Program Files`） | 移到用户目录运行，或改用安装版装到默认用户目录；也可临时以管理员身份运行 |
| 安装时 SmartScreen 提示「Windows 已保护你的电脑」 | 安装包未做代码签名 | 点「更多信息 → 仍要运行」即可 |
| 更新完版本号没变 / 仍提示更新 | 运行的不是新程序，或旧进程未完全退出 | 托盘图标右键「退出」彻底关闭后再启动，确认运行的是新解压/新安装目录下的 exe |

## 问题反馈

按下面三步提交，能大幅提高定位效率：

**1. 先自查**

- 确认已是最新版：「设置 → 关于酷安 → 检查更新」；更早的 2.0.0 / 2.0.1 已从 Releases 下线，请升级到最新版再复现
- 更新类问题先看上方的[更新报错排查](#更新报错排查)
- 完全退出（含托盘）后重开一次，排除偶发

**2. 收集信息**

- 应用版本号（设置 → 关于酷安）
- 系统版本（如 Windows 11 23H2）与是否 64 位
- 具体现象 + 复现步骤（点了哪个按钮、做了什么操作、第几步出错）
- 诊断日志：`%LOCALAPPDATA%\com.kean.desktop\logs\coolapk-diagnostics.log`，取最后 30~50 行
- 能截图就附截图

**3. 到 Issues 提交**

打开 [GitHub Issues](https://github.com/aming1029/coolapk-desktop/issues) 新建 issue，标题写清问题类型（如「更新：检查更新一直失败」），正文套用下面模板：

```text
【版本】例如 2.0.3
【系统】例如 Windows 11 23H2 x64
【问题类型】更新 / 启动 / 加载 / 界面 / 其他
【现象】……
【复现步骤】
1. ……
2. ……
【期望结果】……
【诊断日志】粘贴 coolapk-diagnostics.log 最后 30~50 行（务必先脱敏）
【截图】可选
```

> 日志可能含 Cookie、token 等敏感信息，提交前请自行打码。涉及安全漏洞请按 [SECURITY.md](SECURITY.md) 的流程私下报告，不要在公开 issue 里贴敏感细节。

## 版本与更新

当前稳定版：**2.0.3**

| 版本 | 主要内容 |
| --- | --- |
| 2.0.3 | 修复切换深色主题时整页黑屏/灰屏：`:global` 选择器被截断导致 `filter` 命中 `<html>`，现已收回括号内修正 |
| 2.0.2 | 修复便携版自动更新缺少 `WebView2Loader.dll` 导致的静默失败；打包脚本额外产出单文件便携版 |

- 完整更新说明见 [Releases](https://github.com/aming1029/coolapk-desktop/releases)
- 更早的 2.0.0 / 2.0.1 已从 Releases 下线，历史说明见 Git 提交记录
- 应用内「设置 → 关于酷安」以及侧边栏底部的更新按钮都可以检查更新

## 技术栈

| 层 | 选型 |
| --- | --- |
| 桌面壳 | Tauri 2 |
| 前端 | Vue 3 + TypeScript + Pinia + Vue Router |
| 后端 | Rust（reqwest / tokio / axum） |
| 构建 | Vite 8 + NSIS |

## 项目结构

```text
src/                  前端（Vue 3 + TypeScript）
  pages/              页面级组件
  components/         通用 UI 组件
  features/           领域功能模块
  stores/             Pinia 状态
  api/                调用 Rust 命令的 API 封装
  utils/              工具函数与诊断
  styles/             全局样式与主题变量
src-tauri/            Rust 桌面端
  src/coolapk/        酷安接口、请求构造与业务命令
  src/agent_bridge/   本地 REST / MCP Agent 接口
scripts/              构建、发布与 UI 回归脚本
docs/                 接口文档、诊断说明与截图
```

## 开发

```bash
npm ci

npm run dev        # 前端热更新
npm run tauri dev  # 完整桌面应用

npm run typecheck  # vue-tsc 类型检查
npm test           # vitest 单元测试
npm run build      # 前端生产构建
```

环境要求：Node.js >= 22、Rust stable、WebView2 Runtime（Windows）。

## 构建安装包

Windows 下一键构建 NSIS 安装包与便携包：

```powershell
.\scripts\build-windows.ps1
```

脚本会准备工具链环境、构建前端与 Rust release 产物、生成安装包和便携 zip，
并把结果与 SHA256 校验清单写入仓库同级的 `dist/` 目录（`D:\project\kean-desktop\dist`）。

> 仓库内的 `dist/` 是 Vite 前端构建产物，会被下次构建清空；发布用的安装包不要放那里。

可选参数：`-Version 2.1.0` 同步版本号，`-SkipTests` 跳过类型检查与测试。

## 数据目录

| 平台 | 账号 / 设置 / 草稿 | 缓存与日志 |
| --- | --- | --- |
| Windows | `%APPDATA%\com.kean.desktop` | `%LOCALAPPDATA%\com.kean.desktop` |
| macOS | `~/Library/Application Support/com.kean.desktop` | `~/Library/Caches/com.kean.desktop` |
| Linux | `~/.local/share/com.kean.desktop` | `~/.cache/com.kean.desktop` |

## 许可

MIT，详见 [LICENSE](LICENSE)。第三方组件与商标声明见 [NOTICE.md](NOTICE.md)。
