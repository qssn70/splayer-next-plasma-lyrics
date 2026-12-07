# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Rewrote `README.md` and `README_CN.md` to comply with the Standard Readme specification and moved release history into `CHANGELOG.md`.

## [1.3.1] - 2026-10-19

### Fixed

- Fixed karaoke lyrics rendering as black text on dark KDE Plasma panels, particularly for LX Music `lxlyric` tracks.
- Moved theme foreground and highlight color resolution from the offscreen `PlayerBridge` into `CompactRepresentation.qml`, encoding colors as `#RRGGBB` hex values so original lines, translations, romanization, and both dual-lyrics slots inherit the active panel theme while preserving custom color overrides.

## [1.3.0] - 2026-10-17

### Added

- Added automatic dual-player selection mode (`selectionMode = "auto"`, now the default) backed by two independent `PlayerBridge` instances.
- Added side-by-side dual-lyrics mode (`SPlayer` | `LX`) on both the panel and the expanded popup when both players are playing simultaneously.
- Added `PlayerSelection.js` and concurrent dual-API test coverage.

### Changed

- Retained the most recently active connected player when neither player is playing, and preserved automatic hiding (zero panel width) when all enabled APIs are unreachable.

## [1.2.0] - 2026-10-17

### Added

- Added native LX Music Desktop (2.7+) Open API support (`GET /status`, `GET /lyric-all`, `GET /lyric` fallback, and GET playback/seek controls) on default port `23330`.
- Added `LxLyrics.js` parser supporting standard LRC timestamps, multi-timestamps, `[offset]`, translations, romanization, and LX `lxlyric` word-by-word timestamps.
- Added independent player port configuration while keeping SPlayer-Next settings and widget ID (`org.mhpsy.splayernext.lyrics`) unchanged.

## [1.1.2] - 2026-10-10

### Added

- Initial published KDE Plasma 6 panel lyrics widget adapted from `mhpsy/kde-splayer-lyrics` for SPlayer-Next's local HTTP API (`14558`) and optional WebSocket (`/ws`).
- Added `install.sh` with automatic repair of missing `KPackageStructure` metadata from `v1.1.0`/`v1.1.1` installations.

[Unreleased]: https://github.com/qssn70/splayer-next-plasma-lyrics/compare/2b69272...HEAD
[1.3.1]: https://github.com/qssn70/splayer-next-plasma-lyrics/compare/eb27d6c...2b69272
[1.3.0]: https://github.com/qssn70/splayer-next-plasma-lyrics/compare/1eb63fc...eb27d6c
[1.2.0]: https://github.com/qssn70/splayer-next-plasma-lyrics/compare/1c77e0d...1eb63fc
[1.1.2]: https://github.com/qssn70/splayer-next-plasma-lyrics/commit/1c77e0d
