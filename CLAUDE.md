# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Clash Verge Rev is a desktop GUI application for Clash Meta (mihomo) built with:
- **Frontend**: React 18 + TypeScript + Vite + Material-UI + Sass
- **Backend**: Rust + Tauri 2.x framework
- **Core**: Embeds Clash.Meta (mihomo) binary as sidecar process
- **Package Manager**: pnpm

## Development Commands

### Prerequisites Setup
```bash
# Install dependencies
pnpm install

# Download Clash mihomo core binary (required before first run)
pnpm run check
# Use --force to force update to latest version
pnpm run check --force
```

### Development
```bash
# Start development server
pnpm dev

# Start with different app instance (if one already exists)
pnpm dev:diff

# Frontend-only development (web view)
pnpm run web:dev

# Typecheck frontend code
pnpm run web:build
```

### Build & Release
```bash
# Build complete application
pnpm run build

# Build frontend only
pnpm run web:build

# Preview frontend build
pnpm run web:serve
```

### Utility Scripts
```bash
# Build updater artifacts
pnpm run updater
pnpm run updater-fixed-webview2

# Build portable versions
pnpm run portable
pnpm run portable-fixed-webview2

# Fix alpha version numbering
pnpm run fix-alpha-version
```

## Architecture

### Frontend Structure (`src/`)
- **`main.tsx`**: Application entry point with context providers
- **`pages/`**: Main application views (profiles, proxies, connections, logs, settings, rules, test)
- **`components/`**: Reusable UI components
- **`services/`**: API communication, state management, i18n
- **`hooks/`**: Custom React hooks
- **`utils/`**: Utility functions
- **`assets/`**: Static assets and SCSS styles

### Backend Structure (`src-tauri/`)
- **`src/main.rs`**: Tauri application entry point
- **`src/lib.rs`**: Main library with Tauri commands
- **`src/cmds.rs`**: Tauri command implementations
- **`src/feat.rs`**: Core feature implementations
- **`src/core/`**: Core clash management logic
- **`src/config/`**: Configuration management
- **`src/enhance/`**: Profile enhancement (merge/script)
- **`src/utils/`**: Utility modules

### Key Technologies
- **State Management**: Zustand + SWR for data fetching
- **Routing**: React Router DOM
- **UI Framework**: Material-UI v6 with custom theming
- **HTTP Client**: Axios (frontend), reqwest (backend)
- **Build System**: Vite with Monaco Editor, SVGR, Legacy plugins
- **Process Management**: Tauri sidecar for clash binary
- **System Integration**: System proxy, TUN mode, auto-start

### Tauri Configuration
- **Main config**: `src-tauri/tauri.conf.json`
- **Platform-specific**: `tauri.{windows,linux,macos}.conf.json`
- **External binaries**: `verge-mihomo` and `verge-mihomo-alpha` sidecars
- **Capabilities**: File system, shell, notifications, global shortcuts, updater

## Development Notes

### TypeScript Configuration
- Path aliases: `@/*` → `src/*`, `@root/*` → `./*`
- Strict mode enabled
- React JSX transform

### Code Formatting
- Prettier with 2-space tabs, semicolons, double quotes, LF line endings
- Pre-commit hook runs `pnpm pretty-quick --staged`

### Platform Requirements
- **Windows**: MSVC toolchain required
- **Rust target**: Add `x86_64-pc-windows-msvc` for Windows
- **Node.js**: Required for frontend build
- **Clash binary**: Auto-downloaded via `pnpm run check`

### External Dependencies
- Clash Meta binary managed as Tauri sidecar
- System proxy management via `sysproxy-rs`
- Platform-specific features (tray, auto-start, global shortcuts)