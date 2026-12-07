# splayer-next-plasma-lyrics

[![standard-readme compliant](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![KDE Plasma 6](https://img.shields.io/badge/KDE%20Plasma-6.0%2B-1D99F3.svg?style=flat-square&logo=kde&logoColor=white)](https://kde.org/plasma-desktop/)
[![Version](https://img.shields.io/badge/version-1.3.1-informational.svg?style=flat-square)](metadata.json)

> 适用于 SPlayer-Next 与 LX Music（洛雪音乐）的 KDE Plasma 6 任务栏歌词小组件，支持自动切换与双歌词同屏显示。

[English](README.md)

**Music Lyrics (SPlayer-Next / LX Music)** 是基于 [mhpsy/kde-splayer-lyrics](https://github.com/mhpsy/kde-splayer-lyrics) 适配的 KDE Plasma 6 面板小组件（组件 ID：`org.mhpsy.splayernext.lyrics`）。它在任务栏提供单行实时同步歌词，并支持展开查看多行滚动歌词与播放控制，可独立或同时接入 **SPlayer-Next** 与 **LX Music（洛雪音乐桌面版 2.7+）** 本地开放 API。

## 目录

- [隐私与安全](#隐私与安全)
- [背景与特性](#背景与特性)
- [安装](#安装)
- [使用说明](#使用说明)
- [开发与测试](#开发与测试)
- [更新日志](#更新日志)
- [维护者](#维护者)
- [贡献指南](#贡献指南)
- [许可证](#许可证)

## 隐私与安全

**严格本地化设计——绝不联网搜索歌词：**

- 所有网络请求仅限本地回环地址（`127.0.0.1`）。
- 小组件仅直接读取播放器已加载的歌词数据。
- **不调用** LRCLIB、网易云等任何在线歌词服务，也**不通过** MPRIS 曲目元数据向外部请求歌词。

## 背景与特性

SPlayer-Next 与 LX Music 桌面版都提供了包含翻译、音译以及逐字时间戳的本机 API，而标准 MPRIS 接口无法提供这些信息。本小组件直接对接两者的本机接口，将其自然融入 KDE Plasma 6 面板。

### 核心特性

- **自动双播放器监测**：默认自动检测正在播放的播放器；两个播放器同时播放时，任务栏并列显示 `SPlayer` 与 `LX` 两个独立歌词位。
- **逐字卡拉OK高亮**：支持 SPlayer-Next 逐字时间与 LX Music `lxlyric`（`<起点毫秒,时长毫秒>`）逐字标签，普通 LRC 自动保持逐行同步。
- **多语种展示**：面板支持原文、翻译优先、双语（原文 + 翻译）、音译优先四种模式，展开弹窗支持在原文下方显示罗马音/音译。
- **主题自适应**：自动继承当前 Plasma 面板的浅色/深色 Kirigami 主题色（含逐字富文本高亮色），同时支持用户自定义字体与颜色。
- **断线自动隐藏**：当所有已启用的播放器 API 均不可达时，小组件自动隐藏并将面板占用宽度折叠为 `0px`，服务恢复后自动重新显示。
- **平滑时间同步**：结合约 `900ms` 一次的 HTTP 状态校准与约 `65ms` 本地时钟插值；SPlayer-Next 另支持可选 WebSocket 实时事件推送。

### 支持的本地播放器

| 播放器 | 默认端口 | 歌词接口 | 状态接口 | 播放控制 | 传输方式 |
| --- | ---: | --- | --- | --- | --- |
| [SPlayer-Next](https://github.com/SPlayer-Dev/SPlayer-Next) | `14558` | `GET /api/lyrics` | `GET /api/now-playing` | `POST /api/{play,pause,prev,next,seek}` | HTTP + 可选 WebSocket（`/ws`） |
| [LX Music（洛雪音乐）](https://github.com/lyswhut/lx-music-desktop) 2.7+ | `23330` | `GET /lyric-all`（回退 `/lyric`） | `GET /status` | `GET /play`、`/pause`、`/skip-prev`、`/skip-next`、`/seek?offset=<秒>` | HTTP 轮询（无需 WebSocket） |

> **参考文档**：[洛雪音乐开放 API 文档](https://lxmusic.toside.cn/desktop/open-api) · [LX 逐字歌词格式说明](https://lxmusic.toside.cn/desktop/custom-source)

## 安装

### 系统要求

- **KDE Plasma 6.0+** 及 `kpackagetool6`
- **Qt 6 WebSockets QML 插件**（即使仅使用 LX Music，主 QML 桥接模块仍需加载）：
  - Kubuntu / Ubuntu / Debian：`qml6-module-qtwebsockets`
- **Python 3**（供 `install.sh` 在升级时自动修复旧版 `v1.1.0`/`v1.1.1` 缺失的元数据）
- 至少安装一个受支持的播放器：**SPlayer-Next** 或 **LX Music Desktop 2.7+**

### 全新安装

```bash
sudo apt install qml6-module-qtwebsockets
git clone https://github.com/qssn70/splayer-next-plasma-lyrics.git
cd splayer-next-plasma-lyrics
bash install.sh
```

### 原地升级

```bash
cd splayer-next-plasma-lyrics
git pull
bash install.sh
```

`install.sh` 会保持组件 ID（`org.mhpsy.splayernext.lyrics`）不变，直接原地升级并保留现有面板布局与用户配置；同时会自动修复 `v1.1.0`/`v1.1.1` 遗漏的 `KPackageStructure` 元数据。若升级后 Plasma 未立即重载，重新登录 KDE 会话即可。

### 卸载

```bash
kpackagetool6 -t Plasma/Applet -r org.mhpsy.splayernext.lyrics
```

## 使用说明

### 1. 添加至任务栏面板

1. 右键点击 KDE Plasma 任务栏面板，选择 **添加部件**。
2. 搜索 **Music Lyrics**（`Music Lyrics (SPlayer-Next / LX Music)`）并拖入面板。
3. 右键小组件 → **配置 Music Lyrics...**，按需调整端口、切换模式和外观样式。

### 2. 开启播放器本地 API

#### SPlayer-Next

打开 SPlayer-Next「设置 → 外部 API」，启用 HTTP API（默认端口 `14558`）。如需切歌与歌词实时推送，可同时启用 WebSocket。

验证接口连通性：

```bash
curl -s http://127.0.0.1:14558/api/now-playing | python3 -m json.tool
curl -s http://127.0.0.1:14558/api/lyrics | python3 -m json.tool
```

#### LX Music（洛雪音乐）

打开洛雪音乐桌面版「设置 → 开放 API → 启用开放 API 服务」（默认端口 `23330`），无需开启 WebSocket。

验证接口连通性：

```bash
curl -s http://127.0.0.1:23330/status | python3 -m json.tool
curl -s http://127.0.0.1:23330/lyric-all | python3 -m json.tool
curl -s http://127.0.0.1:23330/lyric
```

> 说明：`/lyric` 返回纯 LRC 文本而非 JSON。当歌曲暂无完整歌词时，小组件会回退显示 `/status` 返回的 `lyricLineText`。

### 3. 自动切换与双歌词行为

- **自动模式（默认）**：同时独立监测两个播放器的本地 API。
  - **仅一个播放中**：任务栏仅显示当前正在播放的播放器歌词。
  - **两个同时播放**：任务栏以分隔线并列展示 `SPlayer` 与 `LX` 两个独立歌词位，各自同步进度、逐字高亮、过渡动画及中键控制；展开弹窗后也会并列显示两套歌词列表与播放控制。
  - **均未播放**：优先保留最近活跃的已连接播放器；若无活跃记录，则优先选择已加载曲目的播放器，其次为 SPlayer-Next。
  - **全部断线**：自动隐藏整个小组件并释放任务栏空间，任意播放器恢复连接后自动显示。
- **手动模式**：在组件设置中将 `Selection mode` 改为 `Manual`，再选择 `SPlayer-Next` 或 `LX Music`。手动模式下不会轮询未选中的播放器。

### 4. 交互操作

| 位置 | 操作 | 效果 |
| --- | --- | --- |
| 面板歌词位 | 左键点击 | 展开 / 收起完整多行歌词弹窗 |
| 面板歌词位 | 中键点击 | 切换对应播放器的播放 / 暂停 |
| 面板歌词位 | 鼠标悬停 | 显示当前歌曲名称与歌手提示 |
| 展开弹窗 | 进度条与按钮 | 拖动跳转播放进度、上一曲、播放/暂停、下一曲 |

### 5. 配置项说明

| 设置项 | 配置键 | 默认值 | 说明 |
| --- | --- | --- | --- |
| 选择模式 | `selectionMode` | `auto` | `auto`（自动双监测）或 `manual`（手动单选） |
| 播放器 | `playerSource` | `splayer` | 手动模式下的目标播放器（`splayer` 或 `lx`） |
| SPlayer 端口 | `apiPort` | `14558` | SPlayer-Next 本地 HTTP/WS 端口（`1024`–`65535`） |
| LX Music 端口 | `lxApiPort` | `23330` | 洛雪音乐开放 API 本地端口（`1024`–`65535`） |
| WebSocket 事件 | `useWebSocket` | `true` | 为 SPlayer-Next 启用 WebSocket 即时推送 |
| 面板歌词模式 | `lyricMode` | `original` | `original`（原文）、`translation`（翻译优先）、`bilingual`（双语）、`romanization`（音译优先） |
| 弹窗显示音译 | `showRomanInPopup` | `false` | 在展开的多行歌词视图中显示罗马音/音译 |
| 字体大小 | `fontSize` | `13` | 面板歌词字号，单位 px（`8`–`48`） |
| 字体族 | `fontFamily` | *（系统默认）* | 自定义字体名称 |
| 粗体 / 斜体 | `fontBold`, `fontItalic` | `false` | 控制歌词加粗与斜体样式 |
| 自定义文字颜色 | `useCustomColor`, `fontColor` | `false`, `#ffffff` | 覆盖 Plasma 主题文字颜色（内置 6 种快捷预设色） |
| 切换动画 | `animationType` | `slide` | 换行动效：`none`、`fade`、`slide`、`slideFade` |
| 动画时长 | `animationDuration` | `300` | 换行动效持续时间，单位 ms（`50`–`1000`） |
| 宽度限制 | `minWidth`, `maxWidth` | `150`, `400` | 面板歌词位最小/最大宽度，单位 px（`50`–`600` / `100`–`1200`） |
| 空闲提示文本 | `idleText` | `♪ Music Lyrics` | 已连接播放器但无曲目播放时的占位文本 |

## 开发与测试

### 目录结构

```text
.
├── metadata.json                         # Plasma 6 小组件元数据
├── install.sh                            # 安装与原地升级脚本
├── contents/
│   ├── config/
│   │   ├── config.qml                    # 配置页入口
│   │   └── main.xml                      # KConfig 配置定义与默认值
│   └── ui/
│       ├── main.qml                      # 根 PlasmoidItem 与双桥接编排
│       ├── PlayerBridge.qml              # 单播放器 HTTP/WebSocket 桥接与时钟插值
│       ├── CompactRepresentation.qml     # 任务栏单行歌词与逐字高亮视图
│       ├── FullRepresentation.qml        # 展开多行歌词与播放控制弹窗
│       ├── Lyrics.js                     # 歌词模式选取与卡拉OK富文本生成
│       ├── LxLyrics.js                   # 标准 LRC 与 LX lxlyric 解析器
│       ├── PlayerSelection.js            # 自动/手动播放器选择逻辑
│       └── config/ConfigGeneral.qml      # 设置界面
└── tests/                                # Node.js 单元测试与 Python 静态检查
```

### 运行测试

无需运行完整的 Plasma 桌面环境即可验证全部 JavaScript 逻辑与包结构约束（需 Node.js 与 Python 3）：

```bash
node tests/lyrics.test.cjs
node tests/lx-lyrics.test.cjs
node tests/api.test.cjs
node tests/lx-api.test.cjs
node tests/http.test.cjs
node tests/selection.test.cjs
node tests/concurrent-api.test.cjs
node tests/theme-colors.test.cjs
python3 tests/check_structure.py
```

> 实际主题渲染样式与播放器本地联调仍建议在真实的 KDE Plasma 6 桌面环境中验证。

### 已知限制

- LX Music 状态目前采用 HTTP 轮询（约 `900ms`）而非 SSE 订阅，切歌检测可能存在约 1 秒以内延迟。
- 逐字高亮依赖 SPlayer-Next 逐字时间数据或 LX Music 的 `lxlyric`；纯 LRC 歌词仅支持逐行同步。
- 专辑封面仅支持 QML `Image` 可访问的地址（`http(s)://`、`file://` 或本地绝对路径）；私有 Electron 协议地址将回退显示音符占位图标。

## 更新日志

### v1.3.1

- 修复深色 Plasma 任务栏面板下逐字歌词（特别是 LX Music `lxlyric` 曲目）显示为黑字的问题。
- 将主题前景色与高亮色解析移至 `CompactRepresentation.qml`，统一编码为 `#RRGGBB` 富文本颜色；原文、翻译、音译及双歌词位均可正确跟随面板主题，同时保留自定义文字颜色优先级。

### v1.3.0

- 新增并默认启用自动双播放器切换模式，内部使用两个完全独立的 `PlayerBridge` 实例。
- 新增双播放器同时播放时的并列双歌词模式（任务栏 `SPlayer` | `LX` 分栏，展开弹窗并列展示两套歌词与控制）。
- 保留全部 API 离线时自动隐藏并释放面板空间的行为。

### v1.2.0

- 新增 LX Music Desktop（2.7+）开放 API 原生支持（`/status`、`/lyric-all`、`/lyric` 回退、`lxlyric` 逐字解析与 GET 播放/进度控制），与 SPlayer-Next 独立配置、互不干扰。

## 维护者

- [@qssn70](https://github.com/qssn70)

本项目改编自 [mhpsy/kde-splayer-lyrics](https://github.com/mhpsy/kde-splayer-lyrics)；SPlayer-Next 与 LX Music Desktop 为独立上游项目。

## 贡献指南

欢迎提交 Issue 与 Pull Request！提交前请确保：

1. 遵守严格本地化原则（仅访问 `127.0.0.1`），不引入任何在线歌词检索接口。
2. 运行 `tests/` 下全部单元测试及 `python3 tests/check_structure.py` 并全部通过。
3. 涉及 QML 界面或样式修改时，在真实的 KDE Plasma 6 浅色/深色主题下完成验证。

## 许可证

[MIT](LICENSE) © qssn70 及贡献者。完整保留原项目 [mhpsy/kde-splayer-lyrics](https://github.com/mhpsy/kde-splayer-lyrics) 的 MIT 许可证与版权声明。
