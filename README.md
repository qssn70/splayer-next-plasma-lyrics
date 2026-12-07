# splayer-next-plasma-lyrics

[![standard-readme compliant](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![KDE Plasma 6](https://img.shields.io/badge/KDE%20Plasma-6.0%2B-1D99F3.svg?style=flat-square&logo=kde&logoColor=white)](https://kde.org/plasma-desktop/)
[![Version](https://img.shields.io/badge/version-1.3.1-informational.svg?style=flat-square)](metadata.json)

> KDE Plasma 6 panel lyrics widget for SPlayer-Next and LX Music Desktop with automatic switching and dual-lyrics mode.

[简体中文](README_CN.md)

**Music Lyrics (SPlayer-Next / LX Music)** is a KDE Plasma 6 panel applet (`org.mhpsy.splayernext.lyrics`) adapted from [mhpsy/kde-splayer-lyrics](https://github.com/mhpsy/kde-splayer-lyrics). It renders synchronized single-line lyrics directly on your Plasma panel and expands into a scrollable multi-line lyric view with playback controls—supporting both **SPlayer-Next** and **LX Music Desktop (2.7+)** independently or simultaneously.

## Table of Contents

- [Security](#security)
- [Background](#background)
- [Install](#install)
- [Usage](#usage)
- [Development](#development)
- [Changelog](#changelog)
- [Maintainers](#maintainers)
- [Contributing](#contributing)
- [License](#license)

## Security

**Strict local-only design — zero online lyric lookup:**

- All API requests are hardcoded to the local loopback address (`127.0.0.1`).
- The widget only reads lyric data already loaded by your local music player.
- It **never** queries LRCLIB, NetEase, or any external lyric service, and does **not** use MPRIS metadata to search for lyrics online.

## Background

Desktop players like SPlayer-Next and LX Music Desktop expose rich local APIs—including translations, romanization, and per-word timestamps—that standard MPRIS integrations do not provide. This widget bridges those local APIs cleanly into KDE Plasma 6 panels.

### Highlights

- **Automatic dual-player monitoring**: Detects whichever supported player is active, or shows both side-by-side (`SPlayer` | `LX`) when playing simultaneously.
- **Word-by-word karaoke highlighting**: Supports SPlayer-Next word timestamps and LX Music `lxlyric` tags, while keeping line-level sync for standard LRC.
- **Multi-language display**: Supports original, translation, bilingual (`original + translation`), and romanization modes, plus optional romanization in the expanded popup.
- **Theme-aware rendering**: Inherits the active Plasma panel's light/dark Kirigami palette (including karaoke rich-text colors) while respecting custom color overrides.
- **Zero wasted panel space**: Automatically hides and collapses to `0px` width when all enabled player APIs are unreachable, and reappears upon recovery.
- **Smooth sync**: Combines local HTTP polling (`~900 ms`) with client-side clock interpolation (`~65 ms`), plus optional WebSocket push updates for SPlayer-Next.

### Supported Local Players

| Player | Default Port | Lyric API | Status API | Playback Control | Realtime Transport |
| --- | ---: | --- | --- | --- | --- |
| [SPlayer-Next](https://github.com/SPlayer-Dev/SPlayer-Next) | `14558` | `GET /api/lyrics` | `GET /api/now-playing` | `POST /api/{play,pause,prev,next,seek}` | HTTP + optional WebSocket (`/ws`) |
| [LX Music Desktop](https://github.com/lyswhut/lx-music-desktop) 2.7+ | `23330` | `GET /lyric-all` (`/lyric` fallback) | `GET /status` | `GET /play`, `/pause`, `/skip-prev`, `/skip-next`, `/seek?offset=<s>` | HTTP polling (no WebSocket required) |

> **API References**: [LX Music Open API Specification](https://lxmusic.toside.cn/desktop/open-api) · [LX `lxlyric` Format](https://lxmusic.toside.cn/desktop/custom-source)

## Install

### Prerequisites

- **KDE Plasma 6.0+** with `kpackagetool6`
- **Qt 6 WebSockets QML module** (required by the main QML bridge even if you only use LX Music):
  - Kubuntu / Ubuntu / Debian: `qml6-module-qtwebsockets`
- **Python 3** (used by `install.sh` to safely repair legacy `v1.1.0`/`v1.1.1` package metadata during upgrades)
- At least one supported player: **SPlayer-Next** and/or **LX Music Desktop 2.7+**

### Fresh Install

```bash
sudo apt install qml6-module-qtwebsockets
git clone https://github.com/qssn70/splayer-next-plasma-lyrics.git
cd splayer-next-plasma-lyrics
bash install.sh
```

### Upgrade

```bash
cd splayer-next-plasma-lyrics
git pull
bash install.sh
```

`install.sh` upgrades the applet in place while preserving the widget ID (`org.mhpsy.splayernext.lyrics`), your panel layout, and all saved configuration values. It also automatically repairs missing `KPackageStructure` metadata from `v1.1.0`/`v1.1.1` installations. If Plasma does not reload the updated widget immediately, log out and back in.

### Uninstall

```bash
kpackagetool6 -t Plasma/Applet -r org.mhpsy.splayernext.lyrics
```

## Usage

### 1. Add the Widget to a Plasma Panel

1. Right-click your KDE Plasma panel and choose **Add Widgets**.
2. Search for **Music Lyrics** (`Music Lyrics (SPlayer-Next / LX Music)`) and drag it onto the panel.
3. Right-click the widget and open **Configure Music Lyrics...** to adjust ports, selection mode, and appearance.

### 2. Enable Local Player APIs

#### SPlayer-Next

Open **Settings → External API** in SPlayer-Next and enable the HTTP API (default port `14558`). Enable WebSocket as well if you want instant track/lyric push notifications.

Verify connectivity:

```bash
curl -s http://127.0.0.1:14558/api/now-playing | python3 -m json.tool
curl -s http://127.0.0.1:14558/api/lyrics | python3 -m json.tool
```

#### LX Music Desktop

Open **Settings → Open API → Enable Open API Service** in LX Music Desktop (default port `23330`). WebSocket is not needed.

Verify connectivity:

```bash
curl -s http://127.0.0.1:23330/status | python3 -m json.tool
curl -s http://127.0.0.1:23330/lyric-all | python3 -m json.tool
curl -s http://127.0.0.1:23330/lyric
```

> Note: `/lyric` returns raw LRC text rather than JSON. When full lyrics are unavailable for a track, the widget falls back to `lyricLineText` from `/status`.

### 3. Selection Modes & Simultaneous Playback

- **Automatic mode (default)**: Monitors both local APIs independently.
  - **One player playing**: Displays only the active player.
  - **Both playing**: Displays two independent lyric slots on the panel (`SPlayer` and `LX`) separated by a divider, each with its own sync, karaoke highlighting, animations, and middle-click toggle. Expanding the popup shows both lyric timelines and playback controls side by side.
  - **Neither playing**: Keeps the most recently active connected player (falling back to a connected player with a loaded track, then SPlayer-Next).
  - **Both unreachable**: Hides the widget and releases all panel space until either API recovers.
- **Manual mode**: Go to **Configure → Selection mode → Manual** and choose either **SPlayer-Next** or **LX Music**. The unselected player is not polled.

### 4. Interactions

| Area | Action | Behavior |
| --- | --- | --- |
| Panel slot | Left-click | Expand / collapse the full lyrics popup |
| Panel slot | Middle-click | Toggle play / pause for that player |
| Panel slot | Hover | Show tooltip with track title and artist |
| Expanded popup | Slider & buttons | Seek playback position, previous track, play/pause, next track |

### 5. Configuration Options

| Setting | Config Key | Default | Description |
| --- | --- | --- | --- |
| Selection mode | `selectionMode` | `auto` | `auto` (monitor both) or `manual` |
| Player | `playerSource` | `splayer` | Active player in manual mode (`splayer` or `lx`) |
| Local API port | `apiPort` | `14558` | SPlayer-Next HTTP/WS loopback port (`1024`–`65535`) |
| LX Music HTTP port | `lxApiPort` | `23330` | LX Music Open API loopback port (`1024`–`65535`) |
| WebSocket events | `useWebSocket` | `true` | Enable WebSocket push updates for SPlayer-Next |
| Panel lyrics | `lyricMode` | `original` | `original`, `translation`, `bilingual`, or `romanization` |
| Expanded view romanization | `showRomanInPopup` | `false` | Show romanization below original lines in popup |
| Font size | `fontSize` | `13` | Panel lyric font size in pixels (`8`–`48`) |
| Font family | `fontFamily` | *(system)* | Custom font family name |
| Bold / Italic | `fontBold`, `fontItalic` | `false` | Font weight and style toggles |
| Custom color | `useCustomColor`, `fontColor` | `false`, `#ffffff` | Override Plasma theme text color (includes presets) |
| Transition | `animationType` | `slide` | Line change animation: `none`, `fade`, `slide`, `slideFade` |
| Animation duration | `animationDuration` | `300` | Animation duration in ms (`50`–`1000`) |
| Width bounds | `minWidth`, `maxWidth` | `150`, `400` | Panel slot width limits in px (`50`–`600` / `100`–`1200`) |
| Idle text | `idleText` | `♪ Music Lyrics` | Placeholder text when connected with no active track |

## Development

### Project Structure

```text
.
├── metadata.json                         # Plasma 6 applet manifest
├── install.sh                            # Install / in-place upgrade script
├── contents/
│   ├── config/
│   │   ├── config.qml                    # Configuration page registration
│   │   └── main.xml                      # KConfig schema and defaults
│   └── ui/
│       ├── main.qml                      # Root PlasmoidItem & dual-bridge orchestration
│       ├── PlayerBridge.qml              # Per-player HTTP/WebSocket bridge & clock sync
│       ├── CompactRepresentation.qml     # Panel single-line view & karaoke rendering
│       ├── FullRepresentation.qml        # Expanded popup view & playback controls
│       ├── Lyrics.js                     # Normalized lyric selection & karaoke markup
│       ├── LxLyrics.js                   # LRC & LX lxlyric parser
│       ├── PlayerSelection.js            # Auto/manual player selection state machine
│       └── config/ConfigGeneral.qml      # Settings UI
└── tests/                                # Node.js unit tests & Python static checks
```

### Running Tests

All JavaScript logic and package structure invariants can be verified headless without a running Plasma desktop (requires Node.js and Python 3):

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

> Visual styling, theme palette inheritance, and real player connectivity should also be verified in a live KDE Plasma 6 session.

### Known Limitations

- LX Music status uses HTTP polling (`~900 ms`) rather than SSE, so track-change detection can lag by up to ~1 second.
- Word-by-word highlighting requires SPlayer-Next word timings or LX Music `lxlyric` data; plain LRC stays line-synchronized.
- Cover art only renders URLs loadable by QML `Image` (`http(s)://`, `file://`, or absolute paths); private Electron protocol URIs fall back to a music note placeholder.

## Changelog

### v1.3.1

- Fixed karaoke lyrics rendering as black text on dark Plasma panels (especially for LX Music `lxlyric` tracks).
- Moved theme foreground and highlight color resolution into `CompactRepresentation.qml` using `#RRGGBB` hex encoding so original text, translations, romanization, and dual-player slots all follow the active panel theme while preserving custom color overrides.

### v1.3.0

- Added automatic dual-player selection mode (now default) with two independent `PlayerBridge` instances.
- Added side-by-side dual-lyrics mode (`SPlayer` | `LX`) on both the panel and expanded popup when both players are playing simultaneously.
- Preserved auto-hide and zero-width collapse when both APIs are offline.

### v1.2.0

- Added native LX Music Desktop (2.7+) Open API support (`/status`, `/lyric-all`, `/lyric` fallback, `lxlyric` word-level parser, and GET playback/seek controls) alongside SPlayer-Next.

## Maintainers

- [@qssn70](https://github.com/qssn70)

Adapted from the original upstream project [mhpsy/kde-splayer-lyrics](https://github.com/mhpsy/kde-splayer-lyrics). SPlayer-Next and LX Music Desktop are independent upstream projects.

## Contributing

Issues and pull requests are welcome! Before opening a pull request:

1. Preserve the strict local-only (`127.0.0.1`) policy—do not add external lyric search services.
2. Run all unit tests in `tests/` and `python3 tests/check_structure.py`.
3. Verify visual changes on a live KDE Plasma 6 desktop (both light and dark themes) when modifying QML views.

## License

[MIT](LICENSE) © qssn70 and contributors. Retains the original MIT license and copyright notices from [mhpsy/kde-splayer-lyrics](https://github.com/mhpsy/kde-splayer-lyrics).
