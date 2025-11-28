# Dayflow Tech Stack Overview

Dayflow is a **native macOS desktop application** that records screen activity and analyzes it with AI to generate an automatic timeline of daily activities.

---

## Frontend / UI Framework

### SwiftUI (Native Apple Framework)
- Modern declarative UI framework for building native macOS interfaces
- Swift 5.0
- Used for all UI components, views, and animations
- Key UI patterns:
  - `@State`, `@Published`, `@EnvironmentObject` for state management
  - Custom view components and modifiers
  - Complex animations and transitions

### Custom Design System
Located in `/Views/Components/` and `/Views/UI/`:

| Component | Purpose |
|-----------|---------|
| `DayflowButton` | Custom button styling |
| `DayflowSurfaceButton` | Surface-level button variant |
| `SunriseGlassPillToggleStyle` | Custom toggle switch style |
| `TimelineCardColorPicker` | Custom color picker |
| Modal views | VideoPlayerModal, WhatsNewView, BugReportView |

### Typography
- **Nunito** - Variable font weights (primary)
- **Instrument Serif** - Regular & Italic (headings)
- **Figtree** - Variable font weights (UI)

---

## State Management

### SwiftUI Native Patterns
| Pattern | Use Case |
|---------|----------|
| `@State` | Local view state |
| `@Published` | Observable properties via `ObservableObject` |
| `@EnvironmentObject` | Shared app-wide objects |
| `@AppStorage` | UserDefaults-backed properties |

### Key State Stores
- `AppState.shared` - Global app state singleton
- `CategoryStore` - Timeline categories management (MVVM pattern)
- `Combine` framework for reactive updates

---

## Build System & Project Configuration

| Property | Value |
|----------|-------|
| Project | `Dayflow.xcodeproj` |
| Language | Swift 5.0 |
| Min macOS | 14.0 (Sonoma) |
| Build | 60 |
| Version | 1.1.20 |
| Bundle ID | `teleportlabs.com.Dayflow` |

### Code Organization
```
Dayflow/
├── App/                 # Application lifecycle, delegates, routing
├── Core/               # Business logic
│   ├── AI/            # LLM providers (Gemini, Ollama, Dayflow Backend)
│   ├── Analysis/      # Timeline generation and analysis
│   ├── Recording/     # Screen capture and storage
│   ├── Net/           # Networking (Favicon service)
│   ├── Security/      # Keychain management
│   └── Thumbnails/    # Video thumbnail generation
├── Views/              # UI components
│   ├── Components/    # Reusable UI components
│   ├── UI/           # Main application screens
│   └── Onboarding/   # Setup flow screens
├── Models/            # Data models
├── Utilities/         # Helper functions
└── System/            # System-level services
```

---

## External Dependencies (Swift Package Manager)

| Dependency | Version | Purpose |
|------------|---------|---------|
| **GRDB** | Master | SQLite database abstraction layer |
| **Sparkle** | 2.7.1+ | Automatic app updates framework |
| **PostHog** | 3.31.0+ | Product analytics and feature flags |
| **Sentry** | 8.56.2+ | Crash reporting and error tracking |

---

## Database

**SQLite via GRDB**
- Local database file: `chunks.sqlite` in Application Support
- Schema: Recording chunks with timestamps, status, and metadata
- Auto-cleanup: Removes recordings older than 3 days

---

## Backend & AI Services

### Multiple LLM Provider Support
| Provider | Description |
|----------|-------------|
| `GeminiDirectProvider` | Direct API calls to Google Gemini |
| `OllamaProvider` | Local model inference via Ollama |
| `DayflowBackendProvider` | Custom backend with token auth |
| `LLMService` | Provider abstraction with model fallback |

### Video Processing Pipeline
1. Frame extraction from screen recordings
2. Video chunk analysis (15-second chunks at 1 FPS)
3. AI-powered activity summarization every 15 minutes
4. Gemini: 2 LLM calls (upload + generate) vs Local: 33+ calls (frame-by-frame)

---

## Core Services & Frameworks

### Screen Recording & Capture
- `ScreenCaptureKit` - macOS native screen capture
- `AVFoundation` - Video encoding and processing
- Resolution: ~1080p target
- Frame rate: 1 FPS (CPU efficiency)
- Chunk duration: 15 seconds per file

### Security & Storage
- `KeychainManager` - Secure credential storage
- `UserDefaults` - Configuration with migration support
- No app sandbox - allows system-level screen recording

### System Integration
| Framework | Purpose |
|-----------|---------|
| `ServiceManagement` | Login item registration |
| `NSApplication` | Menu bar integration |
| `AppKit` | macOS native UI toolkit |
| `IOKit` | Power management monitoring |

---

## Monitoring & Analytics

### PostHog Analytics
- Event tracking for user actions and system events
- Anonymous UUID stored in Keychain
- Opt-in enabled by default (can disable)
- Events: `app_opened`, `recording_toggled`, `analytics_opt_in_changed`, `whats_new_viewed`

### Sentry Error Tracking
- Stack trace attachment enabled
- App hang detection (5-second threshold)
- Trace sampling: 100% debug, 10% production
- Thread-safe wrapper: `SentryHelper`

---

## Testing

**XCTest** (Apple's Native Testing Framework)
- Unit tests for timeline parsing (`TimeParsingTests`)
- Test targets:
  - `DayflowTests` - Unit tests
  - `DayflowUITests` - UI integration tests

---

## Auto-Updates & Distribution

### Sparkle Framework
- Feed URL: `https://dayflow.so/appcast.xml`
- Auto-check interval: 1 hour
- Features: Delta updates, silent updates, signed releases

### Distribution Methods
- DMG downloads from GitHub Releases
- Homebrew cask: `brew install --cask dayflow`
- App notarization for macOS 10.15+
- Login item helper for auto-launch

---

## Deep Linking

**URL Scheme: `dayflow://`**
- `dayflow://start-recording`
- `dayflow://stop-recording`
- Integration with Shortcuts and automation tools

---

## Key Technical Decisions

| Decision | Rationale |
|----------|-----------|
| Native macOS | Direct system access and performance over Electron/web |
| SwiftUI | Modern declarative UI with built-in animations |
| GRDB | Type-safe SQLite operations |
| Pluggable LLM | Supports cloud (Gemini) and local (Ollama) models |
| Security by Default | Keychain for credentials, user choice of AI provider |
| Minimal Resources | 1 FPS recording, lightweight DB, <1% CPU target |
| Open Source (MIT) | Transparency for privacy-critical screen recording |

---

## Project Statistics

| Metric | Value |
|--------|-------|
| Swift Files | ~73 |
| App Size | ~25 MB |
| RAM Usage | ~100 MB |
| CPU Usage | <1% idle |
| Min macOS | 13.0 |

---

## Development Workflow

- **Source Control**: Git (GitHub)
- **Build Tool**: Xcode 15+
- **Package Management**: Swift Package Manager
- **Configuration**: Environment variables, Info.plist, UserDefaults
- **Release Scripts**: `/scripts/` for DMG, notarization, appcast, Sparkle signing
