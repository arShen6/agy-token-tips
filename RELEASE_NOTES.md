# agy-token-tips v0.3.4

## Native macOS Obsidian HUD (`TokenLensHUD.app`) — Multi-Space, App Update & Window-Anchor Reliability Fix

A standalone native Swift macOS app for Antigravity Desktop — **no custom launcher, no background daemon, no CDP injection, and no Antigravity restart required**.

**[Download `TokenLensHUD-macos-arm64.zip`](https://github.com/arShen6/agy-token-tips/releases/download/v0.3.4/TokenLensHUD-macos-arm64.zip)** (macOS 14+ Apple Silicon, ~456 KB)

### What's Fixed in v0.3.4
- **Fixes HUD Disappearing After Antigravity Auto-Updates or Desktop Space Switches (`main.swift`)**:
  - Fixed CoreGraphics `kCGWindowIsOnscreen` check (`== true` instead of `!= false`, because macOS omits the key as `nil` for off-screen/other-Space windows).
  - Subscribed to `NSWorkspace.activeSpaceDidChangeNotification` with a post-animation re-anchor so switching macOS Spaces always re-attaches cleanly.
  - Eliminated the hidden-window deadlock when Antigravity relaunches/updates (`isAntigravityFrontmost == true` before its first Electron window finishes painting): the HUD now keeps its calm `1.5s` window watcher alive until the main window appears, while still dropping to `0 Hz` when switching to other apps.
  - Rejects off-display mid-Space-swipe ghost rects (e.g. `X = -1534`) and selects the **largest** visible Antigravity window so auxiliary popups (`500×500`) never steal or misplace the pill.

### Previous Highlights (v0.3.3 / v0.3.2)
- Dynamic macOS System Proxy inheritance via `CFNetworkCopySystemProxySettings()` + zero background OAuth browser popups.
- Zero-allocation streaming Protobuf decoder (`18–19 MB` physical footprint, `0.13%` avg CPU measured across 92 hours continuous uptime).
- Incremental SQLite reader + `posix_spawn` process-group isolation with zero FD/grandchild leaks.

### First-Launch Note (Unsigned macOS Build)
Right-click `TokenLensHUD.app` → **Open**, or run `xattr -cr /Applications/TokenLensHUD.app && open /Applications/TokenLensHUD.app`. Legacy Windows/Linux/macOS v0.2.5 packages remain archived in the `v0.2.5` release.
