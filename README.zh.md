# Antigravity Desktop Statusline

🌐 [🇬🇧 English](README.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | **🇨🇳 中文** | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.ua.md)

[![Version](https://img.shields.io/badge/version-v1.5.1-2f7de1.svg)](https://github.com/Biz2k/Antigravity-desktop-statusline/releases/tag/v1.5.1)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-0078D6.svg)](https://github.com/Biz2k/Antigravity-desktop-statusline)
[![Target](https://img.shields.io/badge/Google%20AntiGravity-2.0%2B-orange.svg)](https://antigravity.google)
[![Zero Dependencies](https://img.shields.io/badge/npm%20dependencies-0-10b981.svg)](package.json)

**专为 Google AntiGravity 2.0 Desktop 打造的零依赖紧凑状态栏，直接显示在聊天输入框上方** — 灵感来自 Claude Code 的 `desktop-statusline`。

![Antigravity Desktop Statusline — 中文界面](assets/preview-zh.png)

---

## ✨ 核心功能

1. **实时上下文窗口进度条（`上下文`）**
   - 通过增量解析与 `mtime` + `size` 缓存，实时读取当前会话的本地日志（`~/.gemini/antigravity/brain/<id>/.system_generated/logs/transcript.jsonl`）。
   - 精确显示已用令牌数与模型上下文窗口大小（Gemini 4 Neon 为 `512K`，Gemini 4 Carbon / Argon / Hydrogen / Gemini 3.x / Claude 5.5 为 `1M`，Claude 4.6 为 `200K`，GPT-OSS 为 `128K`）。
   - 显示自动**压缩次数统计**（遇到 `CHECKPOINT` 事件时立即重置进度条）、常驻可点击的 **`/compact` 按钮**（直接触发 AntiGravity 的 `/compact` 斜杠命令；若输入框已有未发送草稿则安全复制到剪贴板）、**提示词缓存命中率**（`缓存 99%`）、可选的**模型徽章**（默认隐藏）、**套餐徽章**（`Pro` / `Ultra` / `Free`，绝不读取或存储邮箱）以及活跃的**并行/子代理会话数**（`+N`）。
   - 两行中的所有元素均可在设置中单独显示或隐藏。

2. **5 小时与每周配额进度条（`5小时` / `每周`）**
   - 每 90 秒及点击 `↻` 时直接从 AntiGravity 本地守护进程（`~/.gemini/antigravity/daemon/hub_*.json`）同步配额 — **无需手动打开「设置 → 模型」** — 实时倒计时显示重置时间（`↻ 3时 42分 (04:08)`、`↻ 6天 22时`），并在 5 小时提示中显示**消耗速率（Burn Rate）与预计触达上限时间**。
   - **动态等宽进度条**：基于 `ResizeObserver` 的自适应布局确保 `5小时` 与 `每周` 进度条始终等宽，随窗口缩放平滑调整，仅在极窄窗口下自动换行。
   - 每个指标均可自定义 **黄色 / 红色阈值**（**上下文**、**缓存 (`<`)**、**5小时**、**每周**）。

3. **零依赖、独立注入、自动更新、SSE 与 Shadow DOM**
   - 纯 Node.js ESM/CJS（`>= 18`）— **零 `npm` 依赖，无需任何第三方 Mod**（内置零依赖 `app.asar` 补丁工具，自动备份、重新计算 SHA-256 完整性，并在 AntiGravity 更新后自动修复；若已安装 `antigravity-features-v2` 也可无缝共存）。
   - 以轻量 MCP stdio 服务器（`antigravity-statusline`，提供 `get_statusline_metrics` 和 `get_usage_summary` 工具）+ `127.0.0.1:39229` 本地 HTTP/SSE 服务运行，结合 `fs.watch` 实时推送更新。
   - 完全隔离在 **Shadow DOM** 内，外部界面翻译插件不会覆盖状态栏文本，同时自动继承 AntiGravity 深色/浅色主题变量。
   - 内置 **`EN | DE | FR | ZH | RU | UA`** 六语切换（默认英文）、内置 **GitHub 自动更新**（有新版本时 `⚙` 图标显示绿点提示）及即时生效设置。
   - 鼠标悬停在右上角时显示操作按钮：**刷新 (`↻`)**、**收起 (`▾`)** 和 **设置 (`⚙`)**。

---

## ⚙️ 设置面板（`⚙`）

悬停并点击状态栏右上角的 **`⚙`**，即可切换语言（`EN | DE | FR | ZH | RU | UA`）、在 **显示 / 隐藏** 区域控制全部 8 个元素的可见性（`上下文`、`压缩次数`、`/compact`、`缓存`、`模型`、`套餐`、`5小时`、`每周`）、自定义 **黄色 / 红色** 阈值（编辑即生效）、开关 **自动更新** 或手动检查更新，并查看配额同步状态：

![Antigravity Desktop Statusline — 设置面板 (ZH)](assets/settings-zh.png)

所有配置均自动保存在 `~/.antigravity-statusline/config.json`：

| 配置项 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `enabled` | `true` | 显示或隐藏状态栏 |
| `lang` | `"en"` | 界面语言：`"en"`、`"de"`、`"fr"`、`"zh"`、`"ru"` 或 `"uk"`（`EN \| DE \| FR \| ZH \| RU \| UA`） |
| `collapsed` | `false` | 紧凑单行摘要模式 |
| `showFirstRow` | `true` | 显示或隐藏第 1 行（`上下文` 进度条） |
| `showCompacts` | `true` | 显示或隐藏压缩次数统计 |
| `showCompactBtn` | `true` | 显示或隐藏可点击的 `/compact` 按钮 |
| `showCache` | `true` | 显示提示词缓存命中率（`缓存 XX%`） |
| `showModelBadge` | `false` | 显示或隐藏紧凑模型徽章（`Neon`、`Opus 4.6` 等） |
| `showPlanBadge` | `true` | 显示或隐藏套餐徽章（`Pro`、`Ultra`、`Free`） |
| `showFiveHour` | `true` | 显示或隐藏 `5小时` 配额条 |
| `showWeekly` | `true` | 显示或隐藏 `每周` 配额条 |
| `autoUpdate` | `true` | 自动在后台检查并安装 GitHub 新版本 |
| `thresholds` | `80/95`，缓存 `50/20` | `context`、`cache` (`<`)、`fiveHour` 和 `weekly` 的黄/红阈值（%） |

---

## ⚡ 快速安装

### 环境要求
- **Node.js 18+**（[nodejs.org](https://nodejs.org/)）
- **Google AntiGravity 2.0 Desktop**
- **无需第三方 Mod：** `install.cjs` 会以独立模式直接为 AntiGravity 的 `app.asar` 打补丁（自动保留 `app.asar.bak` 备份并重算 SHA-256 校验）。若系统已安装 [`antigravity-features-v2`](https://github.com/WiseYaroslav28/antigravity-features-v2)，则自动通过 `localization_injected.js` 无冲突挂载（传入 `--standalone` 可强制直接修补 `app.asar`）。

### Windows（PowerShell 一键安装）
```powershell
irm https://raw.githubusercontent.com/Biz2k/Antigravity-desktop-statusline/main/install.ps1 | iex
```

### macOS / Linux（Bash 一键安装）
```bash
curl -fsSL https://raw.githubusercontent.com/Biz2k/Antigravity-desktop-statusline/main/install.sh | bash
```

### 手动安装（`git clone`）
```bash
git clone https://github.com/Biz2k/Antigravity-desktop-statusline.git ~/.antigravity-statusline
node ~/.antigravity-statusline/install.cjs
```

安装完成后，请**完全重启 AntiGravity**（包括从系统托盘退出）。

---

## 🗂️ 项目结构

| 文件 | 作用 |
| :--- | :--- |
| [`server.mjs`](server.mjs) | 零依赖 MCP stdio 服务器（`get_statusline_metrics`、`get_usage_summary`）+ 本地 HTTP/SSE API（`http://127.0.0.1:39229`）+ 增量日志解析 + 自动修复与 GitHub 更新器 |
| [`widget.js`](widget.js) | 支持热重载的 Shadow DOM 状态栏组件 + SSE 实时推送 + `ResizeObserver` 自适应进度条 + 设置面板 |
| [`loader.js`](loader.js) | 轻量级主壳加载器，轮询 `/health`（`widgetHash`）并在设置面板打开时延迟热重载 |
| [`asar-patcher.cjs`](asar-patcher.cjs) | 零依赖精准 `app.asar` 注入与卸载工具（SHA-256 校验 + 备份 + macOS 签名） |
| [`install.cjs`](install.cjs) | 跨平台安装脚本（注册 MCP 配置 + 独立 `app.asar` 补丁或 `antigravity-features-v2` 挂载） |
| [`install.ps1`](install.ps1) / [`install.sh`](install.sh) | Windows 与 macOS/Linux 一键安装脚本 |
| [`uninstall.cjs`](uninstall.cjs) / [`uninstall.ps1`](uninstall.ps1) / [`uninstall.sh`](uninstall.sh) | 干净卸载（移除 MCP 配置、加载器与安装目录） |

---

## 🔒 隐私与本地优先设计

- **本地优先** — 所有指标计算均在 `127.0.0.1:39229` 本地完成，仅读取本地会话日志（`~/.gemini/antigravity/brain/*/.system_generated/logs/transcript.jsonl`）。外网请求仅用于可选的 GitHub 新版本检查与更新（可在设置中关闭）。
- **不读取邮箱、密码或密钥** — 配额与套餐等级仅从本地 AntiGravity 守护进程读取，不存储邮箱等个人信息。
- **仅作用于 AntiGravity 主界面** — 绝不注入到内置浏览器标签页或外部 Webview。

---

## 🗑️ 卸载

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/Biz2k/Antigravity-desktop-statusline/main/uninstall.ps1 | iex
```

**macOS / Linux (Bash):**
```bash
curl -fsSL https://raw.githubusercontent.com/Biz2k/Antigravity-desktop-statusline/main/uninstall.sh | bash
```

**跨平台 (Node.js):**
```bash
node ~/.antigravity-statusline/uninstall.cjs
```

---

## 📜 开源协议

MIT License — 详见 [`LICENSE`](LICENSE)。
