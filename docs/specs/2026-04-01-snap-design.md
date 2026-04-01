# Snap — Design Document

> A minimal, elegant screenshot & annotation tool for macOS.

**Author:** Major (AI) + Steins (Human)
**Date:** 2026-04-01
**Repo:** <https://github.com/GhostComplex/snap>
**Project Board:** <https://github.com/orgs/GhostComplex/projects/2>
**Status:** Draft — pending human approval

---

## 1. Vision

Snap is a free, open-source macOS screenshot tool that does two things exceptionally well: **capture** and **annotate**. No bloat, no subscriptions, no watermarks. Ship to the App Store as a polished, native experience.

### Non-Goals (v1)

- Cloud sync / sharing service
- Video / GIF recording
- Plugin system
- Image editing beyond annotations

### Future Considerations (v2+)

- **OCR / text recognition** — Leverage macOS Vision framework (`VNRecognizeTextRequest`) for on-device text extraction. Fully local, no API calls. Potential differentiator.

---

## 2. Requirements

| # | Requirement | Priority |
|---|---|---|
| R1 | Region selection capture (click-drag) | P0 |
| R2 | Window capture (click to select) | P0 |
| R3 | Fullscreen capture | P0 |
| R4 | Scrolling capture (long screenshot) | P1 (M2) |
| R5 | Annotation: rectangle, ellipse, arrow, line | P0 |
| R6 | Annotation: text, mosaic/blur | P0 |
| R7 | Annotation: freehand drawing, highlighter | P0 |
| R8 | Copy to clipboard | P0 |
| R9 | Save to file (user-chosen location) | P0 |
| R10 | Global hotkey trigger | P0 |
| R11 | Menu bar app (no dock icon) | P0 |
| R12 | Undo/redo in annotation | P0 |
| R13 | Pin screenshot (floating window) | P1 |
| R14 | Multi-display support | P0 |
| R15 | Retina / HiDPI correct rendering | P0 |
| R16 | App Store distribution (sandboxed) | P0 |
| R17 | Universal Binary (ARM + Intel) | P0 |
| R18 | macOS 14 (Sonoma) minimum | P0 |

---

## 3. Architecture

### 3.1 High-Level Modules

```
┌─────────────────────────────────────────────┐
│                  Snap.app                    │
├──────────┬──────────┬───────────┬───────────┤
│ Capture  │ Annotate │    UI     │  Output   │
│ Engine   │ Engine   │  Layer    │  Manager  │
├──────────┴──────────┴───────────┴───────────┤
│              Core Services                   │
│  (Hotkeys, Permissions, Preferences, State) │
└─────────────────────────────────────────────┘
```

### 3.2 Module Breakdown

#### Capture Engine (AppKit + Core Graphics)

- **ScreenCaptureService** — wraps `CGWindowListCreateImage` for region/window/fullscreen capture
- **SelectionOverlayWindow** — fullscreen transparent `NSWindow` (one per display) for region selection
  - Handles mouse events (mouseDown → mouseDragged → mouseUp)
  - Draws selection rectangle with dimension labels
  - Crosshair cursor with coordinate display
- **WindowDetector** — uses `CGWindowListCopyWindowInfo` to identify windows under cursor for window capture mode
- **DisplayManager** — enumerates displays via `NSScreen`, handles coordinate mapping for multi-monitor

#### Annotate Engine (AppKit — NSView custom drawing)

- **AnnotationCanvas** — `NSView` subclass, the core drawing surface
  - Maintains an ordered list of `Annotation` objects
  - Each annotation is a value type conforming to `Annotatable` protocol
  - Renders via `draw(_:)` using Core Graphics
- **Annotation Types:**
  - `RectangleAnnotation` — stroke rectangle with configurable color/width
  - `EllipseAnnotation` — stroke ellipse
  - `ArrowAnnotation` — line with arrowhead (start → end)
  - `LineAnnotation` — straight line
  - `TextAnnotation` — positioned text with font/color, inline editing
  - `MosaicAnnotation` — pixelation or Gaussian blur within a rect region
  - `FreehandAnnotation` — array of points, rendered as smooth bezier path
  - `HighlighterAnnotation` — semi-transparent wide stroke path
- **AnnotationToolManager** — tracks current tool, color, stroke width
- **UndoManager** — leverages `Foundation.UndoManager` for undo/redo stack

#### UI Layer (SwiftUI + AppKit bridge)

- **ToolbarView** (SwiftUI) — floating toolbar near selection
  - Tool selector (icons for each annotation type)
  - Color picker, stroke width slider
  - Undo/redo buttons
  - Done (✓) and Cancel (✕) buttons
- **PreferencesView** (SwiftUI) — settings window
  - Hotkey configuration
  - Default save location
  - Capture behavior (copy to clipboard, auto-save, etc.)
- **MenuBarController** (AppKit) — `NSStatusItem` menu bar icon
  - Dropdown: Capture Region / Window / Fullscreen / Scrolling
  - Preferences, About, Quit
- **PinWindow** (AppKit) — `NSPanel` with `.floating` level for pinned screenshots

#### Output Manager

- **ClipboardWriter** — writes `NSImage` / `CGImage` to `NSPasteboard`
- **FileWriter** — `NSSavePanel` for user-chosen save location
  - Formats: PNG (default), JPEG
  - Respects sandbox file access (security-scoped bookmarks if needed)
- **OutputPipeline** — configurable: clipboard only / save only / both

#### Core Services

- **HotkeyManager** — global hotkey registration
  - App Store compatible: uses `CGEvent` tap with Accessibility permission, or `addLocalMonitorForEvents` + `NSEvent.addGlobalMonitorForEvents`
  - Default: `⌘⇧5` alternative (configurable, avoid conflict with system)
- **PermissionManager** — checks & requests Screen Recording permission (`CGPreflightScreenCaptureAccess` / `CGRequestScreenCaptureAccess` on macOS 14+)
- **PreferencesStore** — `@AppStorage` / `UserDefaults` backed
- **AppState** — `@Observable` (macOS 14+) shared state object

### 3.3 Technology Choices

| Concern | Choice | Rationale |
|---|---|---|
| Language | Swift 5.9+ | Modern, type-safe, native |
| UI Framework | AppKit (core) + SwiftUI (panels) | AppKit for low-level control, SwiftUI for standard UI |
| Capture API | `CGWindowListCreateImage` | Direct, works in sandbox with permission |
| Drawing | Core Graphics (`CGContext`) | Hardware-accelerated, pixel-perfect |
| State | `@Observable` (Observation framework) | macOS 14+ native, no Combine overhead |
| Build | Xcode project (not SPM-only) | Required for App Store signing & entitlements |
| Architecture | Universal Binary (arm64 + x86_64) | Zero extra effort, broader reach |
| Min OS | macOS 14.0 (Sonoma) | Enables modern APIs (`@Observable`, newer CG APIs) |

### 3.4 Sandbox & Security

**Critical — this is a core design constraint.**

- App Store requires sandboxing. Entitlements needed:
  - `com.apple.security.app-sandbox` = YES
  - Screen capture: requires **Screen Recording** permission (TCC prompt)
  - File save: `NSSavePanel` grants temporary sandbox access to user-selected path
  - No network entitlement needed (no cloud features)
- **File safety:**
  - NEVER write to user directories without explicit `NSSavePanel` selection
  - Use temporary directory (`FileManager.default.temporaryDirectory`) for intermediate files
  - Clean up temp files on app termination
  - No reading of arbitrary user files — only capture framebuffer data
- **Privacy:**
  - No analytics, no telemetry, no network calls
  - Captured images exist only in memory and user-chosen save locations
  - No persistent cache of screenshots

---

## 4. Milestones

### M1 — Core Capture

**Goal:** Ship a working screenshot capture tool (no annotation yet).

| Task | Description |
|---|---|
| M1.1 | Xcode project setup (app target + test target, entitlements, Info.plist) |
| M1.2 | Menu bar app shell (NSStatusItem, basic dropdown) |
| M1.3 | Permission manager (screen recording check/request) |
| M1.4 | Region selection overlay (fullscreen NSWindow, mouse tracking, selection rect) |
| M1.5 | Screen capture service (CGWindowListCreateImage for region) |
| M1.6 | Window capture (window detection + highlight + capture) |
| M1.7 | Fullscreen capture |
| M1.8 | Multi-display support |
| M1.9 | Output: clipboard + file save |
| M1.10 | Global hotkey |
| M1.11 | Preferences panel |
| M1.12 | HiDPI / Retina correctness |
| M1.13 | Comprehensive unit + UI tests |

### M2 — Annotation

**Goal:** Add annotation capabilities to captured screenshots.

| Task | Description |
|---|---|
| M2.1 | Annotation canvas (NSView + rendering pipeline) |
| M2.2 | Annotation tools: rectangle, ellipse, arrow, line |
| M2.3 | Annotation tools: text (inline editing) |
| M2.4 | Annotation tools: mosaic/blur |
| M2.5 | Annotation tools: freehand + highlighter |
| M2.6 | Floating toolbar (SwiftUI) |
| M2.7 | Undo/redo |
| M2.8 | Integration with capture pipeline (capture → annotate → output) |
| M2.9 | Unit + UI tests for annotation |

### M3 — Scrolling Capture

**Goal:** Add long screenshot capability.

| Task | Description |
|---|---|
| M3.1 | Scroll detection and automation (CGEvent-based scrolling) |
| M3.2 | Frame capture during scroll |
| M3.3 | Image stitching engine (pixel-row matching / feature alignment) |
| M3.4 | Overlap detection and deduplication |
| M3.5 | Scroll boundary detection (stop condition) |
| M3.6 | UI for scroll capture mode (progress indicator, cancel) |
| M3.7 | Edge cases: lazy-loading content, variable-height rows |
| M3.8 | Tests for stitching accuracy |

### M4 — Polish & App Store

**Goal:** Ship to App Store.

| Task | Description |
|---|---|
| M4.1 | Pin screenshot (floating window) |
| M4.2 | App icon & branding |
| M4.3 | Onboarding / first-launch permission guide |
| M4.4 | Localization (English + Chinese) |
| M4.5 | Performance profiling & optimization |
| M4.6 | App Store metadata, screenshots, description |
| M4.7 | Sandbox audit & entitlements review |
| M4.8 | App Review submission |

---

## 5. File Structure

```
Snap/
├── Snap.xcodeproj/
├── Snap/
│   ├── App/
│   │   ├── SnapApp.swift              # @main entry, menu bar setup
│   │   ├── AppState.swift             # @Observable shared state
│   │   └── AppDelegate.swift          # NSApplicationDelegate
│   ├── Capture/
│   │   ├── ScreenCaptureService.swift
│   │   ├── SelectionOverlayWindow.swift
│   │   ├── SelectionOverlayView.swift
│   │   ├── WindowDetector.swift
│   │   └── DisplayManager.swift
│   ├── Annotate/
│   │   ├── AnnotationCanvas.swift
│   │   ├── Annotations/
│   │   │   ├── Annotatable.swift      # Protocol
│   │   │   ├── RectangleAnnotation.swift
│   │   │   ├── EllipseAnnotation.swift
│   │   │   ├── ArrowAnnotation.swift
│   │   │   ├── LineAnnotation.swift
│   │   │   ├── TextAnnotation.swift
│   │   │   ├── MosaicAnnotation.swift
│   │   │   ├── FreehandAnnotation.swift
│   │   │   └── HighlighterAnnotation.swift
│   │   └── AnnotationToolManager.swift
│   ├── UI/
│   │   ├── ToolbarView.swift          # SwiftUI
│   │   ├── PreferencesView.swift      # SwiftUI
│   │   ├── MenuBarController.swift
│   │   └── PinWindow.swift
│   ├── Output/
│   │   ├── ClipboardWriter.swift
│   │   ├── FileWriter.swift
│   │   └── OutputPipeline.swift
│   ├── Services/
│   │   ├── HotkeyManager.swift
│   │   ├── PermissionManager.swift
│   │   └── PreferencesStore.swift
│   ├── Resources/
│   │   ├── Assets.xcassets/
│   │   └── Localizable.strings
│   └── Info.plist
├── SnapTests/
│   ├── Capture/
│   ├── Annotate/
│   ├── Output/
│   └── Services/
├── SnapUITests/
├── docs/
│   └── specs/
│       └── 2026-04-01-snap-design.md
├── LICENSE
└── README.md
```

---

## 6. Testing Strategy

- **Unit tests** for all non-UI logic:
  - Annotation model creation, mutation, serialization
  - Coordinate math (screen → image, HiDPI scaling)
  - Output pipeline (mock pasteboard, mock file system)
  - Hotkey registration/deregistration
  - Permission state machine
- **Integration tests:**
  - Capture → Annotate → Output full pipeline (with mock screen data)
- **UI tests (XCUITest):**
  - Menu bar interaction
  - Preferences panel
  - Toolbar tool switching
- **Manual test checklist** (human-assisted):
  - Multi-display capture correctness
  - Retina vs non-Retina rendering
  - App Store sandbox behavior
  - Screen Recording permission flow

**Target: >80% code coverage on testable logic.**

---

## 7. Decisions (Resolved)

1. **Default hotkey** — `⌘⇧X` (Command+Shift+X). User-configurable in preferences.
2. **License** — MIT
3. **App icon & UI style** — Minimalist. Target Liquid Glass aesthetic (macOS 26 design language): translucent materials, vibrancy, depth through layered glass effects. Use `NSVisualEffectView` / `.ultraThinMaterial` in SwiftUI for toolbar and panels. Icon should be a simple geometric form (e.g., rounded square viewfinder/crop marks) with glass-like translucency.

---

## 8. Risk Assessment

| Risk | Impact | Mitigation |
|---|---|---|
| Screen Recording permission UX | Users confused by macOS TCC prompt | First-launch guide with clear instructions |
| App Store sandbox limitations | Some capture modes may not work | Test thoroughly in sandboxed build from day 1 |
| Scrolling capture reliability | Different apps behave differently | Gradual rollout, user-reported edge cases |
| Agent-driven development | Code quality, architecture drift | Design doc as source of truth, comprehensive tests |

---

**Next step:** Steins reviews this doc → approve / request changes → start M1 implementation.
