# OhMyMac Cleaner — Releases & Feedback

OhMyMac Cleaner is a native Swift macOS storage analyzer, transparent cache cleaner, application uninstaller, and developer maintenance tool built for Apple Silicon Macs (macOS 14+).

- **100% Native Swift** — zero Electron, zero background bloat
- **Apple Notarized** — signed with Developer ID and verified by Gatekeeper
- **Transparent Review** — inspect every discovered path, consequence, and protection rule before removing anything
- **Built for Developers** — Xcode/Simulator, pnpm/uv/Go/Bun caches, project build artifacts, Homebrew Cask uninstall, and Mach-O Apple Silicon app slimming

## Install

### Download DMG
Grab the latest signed `.dmg` from [Releases](https://github.com/badships/ohmymac-releases/releases).

### Install via Homebrew
```bash
brew tap badships/tap
brew install --cask badships/tap/ohmymac
```

## Public Beta Notice
During Public Beta, all capabilities are open for evaluation. Starting with v1.0, Space Analysis, Performance monitoring, Menu Bar metrics, and full scans remain free forever, while execution workflows (Smart Care cleanup, Uninstall, Duplicate removal, and Toolbox maintenance/slimming) will be available via a one-time Pro license.

## System Requirements
- Apple Silicon Mac (M1 or newer)
- macOS 14.0 (Sonoma) or newer

## Feedback & Bug Reports
Please open an issue in [Issues](https://github.com/badships/ohmymac-releases/issues) with your macOS version, OhMyMac version, and steps to reproduce.
