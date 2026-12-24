<p align="center">
  <img src="Chameleon-icon.svg" alt="Chameleon" width="88" height="88" />
</p>

<div align="center">

# Chameleon · 变色龙

**龙蛇之蛰，俾也可忘；玟璇隐曜，美玉韬光** —— 上班摸鱼看文档的 Markdown 阅读器

[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?style=flat-square)](#系统要求)
[![Version](https://img.shields.io/badge/version-0.3.0-success?style=flat-square)](CHANGELOG.md)
[![Electron](https://img.shields.io/badge/Electron-33-47848F?style=flat-square&logo=electron&logoColor=white)](https://www.electronjs.org/)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

**简体中文** | [English](README.en.md)

</div>

> **Chameleon** /kəˈmiːliən/ —— 变色龙。背景透明，让文字得以融入下层画面，在需要时出现，不需要时消失。

<p align="center">
  <img src="docs/封面截图.png" alt="Chameleon 把一篇 Markdown 浮在页面上" width="820">
</p>

## 30 秒上手

**把一个笔记文件夹拖到 `Chameleon.exe`（或桌面快捷方式）上即可开始阅读。** 不需要先打开软件，也可以拖入单个 `.md` 文件。

| 你要做什么 | 怎么做 |
| --- | --- |
| 先看看效果 | 双击 `Chameleon.exe`，默认示例笔记会自动打开 |
| 阅读自己的笔记 | 把装有 `.md` / `.markdown` 文件的文件夹拖到 `Chameleon.exe` 上 |
| 只读一篇笔记 | 把 `.md` 文件直接拖到 `Chameleon.exe` 上 |
| 调整设置 | 双击 `Chameleon Settings.exe` |

发布包内也附有 `QUICKSTART.txt` 简短使用说明。程序只读取笔记，不会修改原文件。

## 目录

<table width="100%">
<tr>
<td valign="top">
<a href="#项目概述">项目概述</a><br>
<a href="#功能特性">功能特性</a><br>
<a href="#功能预览">界面预览</a><br>
<a href="#系统架构">系统架构</a><br>
<a href="#技术栈">技术栈</a><br>
<a href="#系统要求">系统要求</a>
</td>
<td valign="top">
<a href="#快速开始">快速开始</a><br>
<a href="#使用说明">使用说明</a><br>
<a href="#数据存储与隐私">数据存储与隐私</a><br>
<a href="#构建与打包">构建与打包</a><br>
<a href="#项目结构">项目结构</a><br>
<a href="#配置说明">配置说明</a>
</td>
<td valign="top">
<a href="#常见问题">常见问题</a><br>
<a href="#已知限制">已知限制</a><br>
<a href="#项目文档">项目文档</a><br>
<a href="#贡献指南">贡献指南</a><br>
<a href="#许可证">许可证</a><br>
<a href="#致谢">致谢</a>
</td>
</tr>
</table>

## 项目概述

上班工作有时想偷摸看一些资料文档或者文献。但打开阅读器，会在任务栏多一个图标，最重要的是，阅读器的窗口会很明显，一下子就会被发现。

Chameleon 是一款面向 Windows 的轻量桌面 Markdown 阅读器，用于离线复习文档、接口说明、命令备忘和个人笔记。阅读窗口无边框、无底色、不占任务栏，鼠标静止时淡入文字，移开时淡出并恢复点击穿透；窗口下方仍可正常操作原来的应用。

项目只读取本地 Markdown 文件，不会上传笔记或遥测信息。窗口位置、阅读进度、字号、字色和界面偏好保存在本机 `config.json`；笔记目录本身不会被程序复制、修改或写入。

## 功能特性

### 悬浮阅读

- 无边框、无底色、无窗口阴影，不占任务栏。
- 默认始终置顶，可随时切换为普通窗口层级。
- **鼠标在窗口范围内静止后淡入，移出后淡出并恢复点击穿透。**
- **鼠标在窗口范围内一直保持移动窗口依旧不会显示。**
- 支持四边和四角拖动调整大小，窗口最小尺寸为 120 × 80。
- 支持全局快捷键唤出或隐藏，默认为 `Alt + Shift + Q`。

### 文档浏览

- 递归扫描目录中的 `.md` 和 `.markdown` 文件，忽略隐藏目录及常见依赖、编辑器目录。
- 支持文件夹筛选、文件名筛选和单篇笔记切换。
- 支持标题、列表、引用、代码块、表格、分隔线等常规 Markdown 语法。
- 笔记内相对链接可在窗口内跳转，外部 `http(s)` 链接交给系统浏览器打开。
- 自动记忆每篇笔记的阅读位置和窗口字号；只读笔记文件本身。

### 界面与隐身

- 提供四档灰度字色，按顺序循环切换并自动记住选择。
- 顶栏可自定义按钮显示、隐藏和中间按钮排列顺序。
- `≡` 文件列表固定在左侧，`×` 退出固定在右侧，不能隐藏。
- 静止显现、淡入淡出、唤出亮起时长均可在配置中调整。
- 支持隐身模式：进入后不受鼠标停留影响，直到再次关闭或通过快捷键唤出。

### 操作与设置

- 通过独立设置窗口调整不透明度、静止门槛、顶栏按钮和文字灰度。
- 支持直接拖入文件夹或单个 Markdown 文件作为本次运行的输入。
- 支持正文字号放大、缩小和复位。
- 设置窗口可打开配置文件位置、恢复界面默认项或提交问题反馈。
- 配置文件解析失败时保留 `.bak` 原件，并在进程内继续使用安全默认值。

## 功能预览

#### 鼠标静止显现，移开淡出。鼠标运动则依旧隐藏。

![悬停显隐](docs/显隐设置.gif)

#### 四档灰度字色

![四档灰度字色](docs/四种颜色.gif)

## 系统架构

```mermaid
flowchart LR
    CLI[拖入路径 / 启动参数] --> MAIN[main.js 主进程]
    MAIN --> CONFIG[(config.json)]
    MAIN --> WINDOW[BrowserWindow 零底色悬浮窗]
    WINDOW --> PRELOAD[preload 白名单桥接]
    PRELOAD --> RENDER[renderer 阅读界面]
    MAIN --> NOTES[notes.js 扫描与读取]
    NOTES --> MD[(本地 .md / .markdown)]
    NOTES --> MARKDOWN[markdown-it 渲染]
    MARKDOWN --> RENDER
    MAIN --> HOTKEY[全局快捷键]
    MAIN --> HOVER[鼠标静止 / 离开检测]
    HOVER --> WINDOW
    CONFIG --> SETWIN[独立设置窗口]
    SETWIN --> CONFIG
```

| 模块                         | 职责                                                                   |
| ---------------------------- | ---------------------------------------------------------------------- |
| `src/main/main.js`           | 创建阅读窗口和设置窗口，管理置顶、隐身、鼠标显隐、点击穿透和全局快捷键 |
| `src/main/config.js`         | 读取、校验、规范化并原子写入本机配置，保存窗口和阅读状态               |
| `src/main/notes.js`          | 扫描 Markdown 文件，限制目录访问，读取内容并安全渲染                   |
| `src/preload/preload.js`     | 通过 Electron `contextBridge` 暴露受限 IPC API                         |
| `src/renderer/renderer.js`   | 管理文件列表、文档切换、字号、阅读位置和顶栏交互                       |
| `src/renderer/index.html`    | 零底色阅读窗口结构                                                     |
| `src/renderer/settings.html` | 独立设置窗口结构                                                       |
| `src/renderer/settings.js`   | 设置项、文字灰度、按钮排序和配置持久化交互                             |
| `build.ps1`                  | 使用已下载的 Electron 运行时离线组装便携目录                           |

## 技术栈

| 技术                    | 用途                           |
| ----------------------- | ------------------------------ |
| Electron 33             | Windows 桌面运行时与无边框窗口 |
| Node.js                 | 主进程、文件系统、配置和 IPC   |
| markdown-it 14          | 本地 Markdown 解析与渲染       |
| HTML / CSS / JavaScript | 阅读界面与设置界面             |
| Electron IPC            | 主进程与渲染进程之间的受限通信 |
| PowerShell 5.1+         | 离线便携版构建                 |

## 系统要求

- Windows 10 或 Windows 11（64 位）。
- 源码运行：Node.js 20 或更高版本，以及支持的 Electron 环境。
- 便携版：无需安装 Node.js 或 Python。
- 磁盘：至少保留约 300 MB 空间用于解压或构建运行时，笔记目录可另行选择。
- 网络：程序运行不依赖网络；首次安装依赖或下载 Electron 运行时时需要网络或国内镜像。

## 快速开始

### 使用便携版

1. 从 [GitHub Releases](https://github.com/McQueen979/chameleon/releases/latest) 下载发布包。
2. 解压到任意可写目录，例如 `D:\Tools\Chameleon`。
3. 把笔记文件夹或单个 `.md` 文件拖到 `Chameleon.exe` 上；双击则打开默认示例笔记。
4. 双击 `Chameleon Settings.exe` 打开设置窗口。

便携包通常包含：

| 文件                     | 用途                                     |
| ------------------------ | ---------------------------------------- |
| `Chameleon.exe`          | 阅读窗口，支持拖入文件或文件夹           |
| `Chameleon Settings.exe` | 独立设置窗口                             |
| `QUICKSTART.txt`         | 简短上手说明                             |
| `resources\app\`         | 应用源码与运行时依赖                     |
| 桌面快捷方式             | 构建脚本会尝试创建阅读器和设置器快捷方式 |

Windows 首次运行可能显示未签名应用警告。确认来源后可选择「更多信息」→「仍要运行」。

### 从源码运行

```powershell
git clone https://github.com/McQueen979/chameleon.git
cd chameleon

npm install

npm start
# 开发模式（打开开发者工具）
npm run dev
```

国内网络下载 Electron 失败时，可在安装前使用镜像：

```powershell
$env:ELECTRON_MIRROR='https://npmmirror.com/mirrors/electron/'
npm install
```

## 使用说明

### 阅读窗口

| 操作               | 结果                                               |
| ------------------ | -------------------------------------------------- |
| 鼠标在窗口内静止   | 默认停留 600 ms 后淡入，可滚动、选择文字和操作按钮 |
| 鼠标移出窗口       | 淡出并恢复点击穿透，下层窗口可直接操作             |
| 拖动窗口边缘或角落 | 调整窗口尺寸，最小为 120 × 80                      |
| 拖动窗口顶栏空白处 | 移动窗口                                           |
| 顶栏 `≡`           | 打开或关闭文件列表                                 |
| 顶栏 `>` / `<`     | 切换始终置顶状态                                   |
| 顶栏 `/` / `\`     | 切换常显或隐身状态                                 |
| 顶栏 `+`           | 四档灰度字色循环切换                               |
| 顶栏 `–`           | 隐藏阅读窗口                                       |
| 顶栏 `×`           | 保存阅读位置后退出程序                             |

### 文件列表

| 操作         | 结果                                   |
| ------------ | -------------------------------------- |
| `Ctrl + P`   | 打开或关闭文件列表                     |
| 输入筛选文字 | 按相对文件名过滤；清空即可查看全部     |
| 点击文件名   | 读取并切换到该笔记                     |
| `Esc`        | 列表打开时关闭列表；列表关闭时隐藏窗口 |

文件列表默认以当前笔记所在目录作为筛选起点。每次打开都会重新扫描，不会实时监听文件系统，也不提供全文搜索。

### 快捷键与字号

| 操作              | 结果                                 |
| ----------------- | ------------------------------------ |
| `Alt + Shift + Q` | 全局唤出或隐藏阅读窗口               |
| `Ctrl + P`        | 打开或关闭文件列表                   |
| `Ctrl + +`        | 放大正文                             |
| `Ctrl + -`        | 缩小正文                             |
| `Ctrl + 0`        | 字号复位为 100%                      |
| `Esc`             | 关闭文件列表；若列表已关闭则隐藏窗口 |

全局快捷键冲突时可在配置文件中修改；字号范围为 80% 至 160%，阅读位置按像素保存。

### 设置窗口

| 设置项       | 说明                                               |
| ------------ | -------------------------------------------------- |
| 不透明度     | 阅读窗口显现时的整体透明度，范围 0.15–1            |
| 静止显现门槛 | 鼠标需在窗口范围内静止多久才淡入，范围 250–2000 ms |
| 顶栏按钮     | 勾选显示或隐藏，中间四个按钮可拖动排序             |
| 文字灰度     | 四个灰度值可调，范围 0 黑至 255 白                 |
| 关于         | 查看版本、作者、仓库、反馈入口和许可证             |

设置窗口可通过双击 `Chameleon Settings.exe`、运行 `Chameleon.exe --settings` 或设置窗口中的入口打开。

## 数据存储与隐私

### 本地文件

| 内容                                         | 默认位置                          | 是否写入笔记文件 |
| -------------------------------------------- | --------------------------------- | ---------------- |
| 界面配置、窗口位置、阅读进度、字号、顶栏设置 | `%APPDATA%\chameleon\config.json` | 否               |
| 配置解析失败时保留的原文件                   | `config.json.bak`                 | 否               |
| 开发源码模式的默认笔记目录                   | 项目目录下的 `notes\`             | 否               |
| 源码模式之外的默认笔记目录                   | `%APPDATA%\chameleon\notes\`      | 否               |
| 用户拖入的笔记目录或单篇文件                 | 用户选择的位置                    | 否               |

### 数据库与表结构

本项目不使用 SQLite、账户数据库或远程数据库，也没有数据库表结构。笔记始终以原始 `.md` / `.markdown` 文件保存，所有程序状态只写入本机 JSON 配置。

### 隐私说明

- 不上传笔记、窗口位置、使用记录或遥测数据。
- 不保存用户笔记的副本；读取只发生在本地文件系统。
- Markdown 渲染关闭原始 HTML 与自动链接识别；外部资源请求受到限制。
- 相对笔记链接可在窗口内打开，只有 `http(s)` 链接会交给系统浏览器。
- `.gitignore` 排除 `notes/` 和本机私人文档，避免笔记与发布清单被意外提交。
- 配置中的绝对路径和阅读位置只保存在本机，不应将 `config.json` 提交到仓库。

## 构建与打包

便携版构建不依赖 electron-builder 或 NSIS，直接组装 `node_modules\electron\dist` 中已下载的运行时：

```powershell
npm install
npm run build
```

构建脚本会清理并生成：

| 内容           | 路径                                    |
| -------------- | --------------------------------------- |
| 阅读器便携目录 | `dist\Chameleon\`                       |
| 阅读器程序     | `dist\Chameleon\Chameleon.exe`          |
| 设置器程序     | `dist\Chameleon\Chameleon Settings.exe` |
| 桌面快捷方式   | 当前用户桌面上的两个 `.lnk`             |

发布前建议：

1. 运行 `npm run build`，在干净 Windows 环境中实际启动阅读器和设置器。
2. 用非本机笔记目录测试拖入文件夹、拖入单文件、全局快捷键和配置恢复。
3. 确认 `node_modules\`、`dist\`、`notes\` 与本机私人文档未进入 Git。
4. 检查版本号、[CHANGELOG.md](CHANGELOG.md) 和 README 下载链接。
5. 将便携目录压缩为发布包，并在发布说明中注明未经数字签名。

可选地使用 `npm run portable` 调用 electron-builder，但该路径不是离线默认构建方式。

## 项目结构

```text
chameleon/
├─ src/
│  ├─ main/
│  │  ├─ main.js       窗口、快捷键、悬停显隐、点击穿透
│  │  ├─ config.js     配置读写、校验、原子替换
│  │  └─ notes.js      Markdown 扫描、读取与安全渲染
│  ├─ preload/
│  │  └─ preload.js    contextBridge / IPC 白名单
│  └─ renderer/
│     ├─ index.html    阅读窗口
│     ├─ renderer.js   阅读交互与文件切换
│     ├─ styles.css    阅读窗口样式
│     ├─ settings.html 设置窗口
│     ├─ settings.js   设置窗口逻辑
│     └─ settings.css  设置窗口样式
├─ assets/              圆角应用图标（PNG / ICO）
├─ sample-notes/        首次启动展示的示例笔记
├─ docs/               截图与演示 GIF
├─ build.ps1           便携版离线构建
├─ QUICKSTART.txt      发布包内的简短使用说明
├─ package.json        项目配置与脚本
├─ CHANGELOG.md        版本变更记录
├─ LICENSE             MIT 许可证
└─ README.md           项目说明
```

`.gitignore` 会排除 `node_modules/`、构建产物、日志、编辑器配置和本地笔记目录。尤其不要删除 `notes/` 排除规则：默认笔记目录可能包含私人信息，一旦被提交即可能泄露到公开仓库历史中。

## 配置说明

配置文件位于 `%APPDATA%\chameleon\config.json`；可在设置窗口保存，也可手动编辑并立即生效。

```json
{
  "notesDir": null,
  "hotkey": "Alt+Shift+Q",
  "ink": 0,
  "inkTones": [244, 198, 86, 21],
  "hoverOpacity": 1,
  "bounds": null,
  "lastNote": null,
  "scroll": {},
  "zoom": 1,
  "stillMs": 600,
  "pollInterval": 100,
  "fadeMs": 180,
  "revealMs": 2000,
  "tools": ["files", "pin", "stealth", "ink", "hide", "quit"],
  "toolsOff": []
}
```

| 字段           | 类型             | 说明                                                     |
| -------------- | ---------------- | -------------------------------------------------------- |
| `notesDir`     | `string \| null` | 笔记目录绝对路径；拖入目录只作用于本次运行，不写入此字段 |
| `hotkey`       | `string`         | 全局唤出或隐藏快捷键                                     |
| `ink`          | `number`         | 当前使用的灰度档位，范围 0–3                             |
| `inkTones`     | `number[]`       | 四档文字灰度，范围 0 黑至 255 白，会按大到小排序         |
| `hoverOpacity` | `number`         | 鼠标悬停时不透明度，范围 0.15–1                          |
| `bounds`       | `object \| null` | 窗口位置和尺寸；无效或脱离可见区域的值会被忽略           |
| `lastNote`     | `string \| null` | 上次打开的笔记相对路径或绝对路径                         |
| `scroll`       | `object`         | 每篇笔记的阅读像素位置                                   |
| `zoom`         | `number`         | 正文字号倍率，范围 0.8–1.6                               |
| `stillMs`      | `number`         | 静止显现门槛，范围 250–2000 ms                           |
| `pollInterval` | `number`         | 鼠标位置轮询间隔；会根据静止门槛自动限制                 |
| `fadeMs`       | `number`         | 淡入淡出时长，范围 0–400 ms；0 表示硬切                  |
| `revealMs`     | `number`         | 快捷键唤出后的短暂亮起时长，范围 0–8000 ms               |
| `tools`        | `string[]`       | 顶栏完整按钮顺序                                         |
| `toolsOff`     | `string[]`       | 被隐藏的可选顶栏按钮                                     |

异常类型会回退到默认值，数值会被限制在合法范围；解析失败时会先生成 `.bak` 备份。

## 常见问题

### 为什么窗口一开始看不见？

窗口默认透明且需要鼠标静止才淡入。将鼠标移入窗口区域并停留约 600 ms；也可按 `Alt + Shift + Q`，或检查顶栏中的隐身和隐藏状态。

### 移开鼠标后文字消失，是不是卡住了？

这是正常的点击穿透行为。窗口移出鼠标后会淡出并恢复下层窗口的鼠标响应，文档并未关闭。

### 为什么文件列表里找不到某些文件？

只支持 `.md` 和 `.markdown`。文件列表会忽略隐藏目录及 `node_modules`、`.git`、`.obsidian`、`.trash` 等目录，且只在打开列表时重新扫描。

### 可以切换笔记目录吗？

可以把文件夹拖到 `Chameleon.exe` 上；该目录只在本次运行生效。持久切换需修改配置中的 `notesDir`，保存后程序会重新加载目录。

### 可以编辑 Markdown 吗？

当前成品定位是纯只读阅读器，不提供编辑入口，也不会在磁盘上写入笔记。若需要编辑，请使用其他 Markdown 编辑器。

### 字体看不清或选不到合适的文字颜色怎么办？

在设置窗口调整四档灰度，或使用顶栏 `+` 循环切换；深色下层可选较亮的灰度，浅色下层可选较深的灰度。

### Windows 首次运行提示应用没有签名？

发布包目前可能没有代码签名。这不影响本地功能；确认下载来源后选择「更多信息」→「仍要运行」。

### 全局快捷键没有反应？

检查是否被其他软件占用，修改配置中的 `hotkey`，然后重新注册。快捷键占用时可直接双击阅读器或拖入文件重新唤出。

## 已知限制

- 仅支持 Windows，不提供 macOS 或 Linux 版本。
- 当前为纯只读阅读器，不提供笔记编辑功能。
- 不采样下层画面，文字灰度需要由用户根据背景选择。
- 文件列表扫描可能需要在大量文件目录中等待，不会实时监听变化。
- 不提供全文搜索，只按文件名筛选。
- 不自动加载外部图片或脚本；原始 HTML 按文本显示。
- 阅读位置按像素保存，切换字号或窗口宽度后恢复位置可能有偏差。
- 最小窗口尺寸为 120 × 80；过小窗口可能影响部分交互。
- 程序和发布包可能没有数字签名，Windows 会出现首次运行拦截。
- 构建脚本创建桌面快捷方式时依赖本机 COM 与 C# 编译器环境。

## 项目文档

- [更新日志](CHANGELOG.md)
- [LICENSE](LICENSE)
- [GitHub 仓库](https://github.com/McQueen979/chameleon)
- [问题反馈与建议](https://github.com/McQueen979/chameleon/issues)
- [Release 下载](https://github.com/McQueen979/chameleon/releases)

## 贡献指南

欢迎提交文档修正、可复现的问题报告和小型改进。

提交 Issue 时请包含：

- Windows 版本、Node.js 或 Electron 版本。
- 闪退、渲染异常或快捷键冲突的具体复现步骤。
- 截图或日志；不要附带私人笔记、绝对路径或 `config.json` 中的敏感状态。
- 对于功能建议，请说明使用场景以及是否会影响低存在感或点击穿透行为。

提交 Pull Request 时：

- 保持改动小而完整，不把私人配置、构建产物或笔记目录带进提交。
- 新增或修改代码后运行 `npm start` 或 `npm run dev` 做至少一次实际窗口验证。
- 涉及配置字段时同步更新 README 和 [src/main/config.js](src/main/config.js)。
- 涉及构建脚本时同时验证 `npm run build` 与生成的两个可执行入口。
- 不提交 `node_modules/`、`dist/`、`notes/`、日志或本机快捷方式。

## 许可证

本项目采用 [MIT License](LICENSE)，Copyright © 2026 McQueen979。

## 致谢

- [Electron](https://www.electronjs.org/)：Windows 桌面运行时与窗口能力。
- [markdown-it](https://github.com/markdown-it/markdown-it)：Markdown 解析与渲染。
- [Node.js](https://nodejs.org/)：主进程与本地文件能力。
- 所有提出 Issue、帮助复现问题或改进文档的使用者。
