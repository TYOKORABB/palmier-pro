# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

The import above carries the canonical rules for this repo: build basics, the
**minimal-comments** code style, the **AppTheme design system** (never hardcode UI
values), the **drag-and-drop / native-AppKit** rule, and the product **voice**. Read it
first — the sections below add commands and architecture, they do not repeat it.

## Platform

Swift 6.2, SwiftUI + AppKit, AVFoundation. macOS 26 (Tahoe), Apple Silicon only.
Non-sandboxed Developer ID app. Requires Xcode 16+.

## Commands

```bash
swift build                      # debug build
swift build -c release           # release build
swift run                        # build + launch from CLI

swift test                       # run all tests
swift test --filter RippleEngineTests                      # one test class/suite
swift test --filter PalmierProTests.RippleEngineTests/test_ripple_insert   # one test
```

```bash
./scripts/dev.sh                 # bundle a debug .app, launch it, stream OSLog
./scripts/dev.sh --no-stream     # launch without streaming logs
./scripts/bundle.sh debug --fast # fastest bundled build (skips dSYM + deep sign)
./scripts/bundle.sh release --dist  # build + sign + notarize + staple + DMG
```

Logs use OSLog under subsystem `io.palmier.pro` (see `Log.*` categories such as
`Log.mcp`, `Log.project`). `dev.sh` streams them; otherwise use `Console.app` or
`log stream --predicate 'subsystem == "io.palmier.pro"'`.

`bundle.sh`/`release.sh` read a `.env` (or `.env.prod` for release) for signing identity,
notary profile, and `SENTRY_DSN`. Without `SENTRY_DSN`, telemetry is a no-op.

## Architecture

A single-process macOS document app. Everything UI-facing is `@MainActor`.

**Document & state.** `VideoProject` (`Project/`) is an `NSDocument` backed by a package
(directory) file wrapper: `timeline.json`, the media manifest, a generation log, a
thumbnail, and chat-session files. It decodes off-main in `read()` and applies on main in
`makeWindowControllers()`; saves snapshot on main then write the wrapper possibly off-main.
`AppState.shared` (`App/`) holds the `activeProject` and owns the MCP service. Each project
owns one `EditorViewModel`.

**EditorViewModel** (`Editor/ViewModel/`) is the hub the whole app mutates through, split
across ~18 `EditorViewModel+*.swift` extensions by concern (ClipMutations, Tracks, Ripple,
Keyframes, Captions, MediaLibrary, GeneratedClips, Linking, Clipboard, …). When adding
editor behavior, extend the matching file rather than growing the core type.

**Timeline model** (`Models/Timeline.swift`) is the serialized source of truth:
`Timeline` → `[Track]` → `[Clip]`, frame-based (`fps`, `width`, `height`). Codable with
defensive per-field decoding for forward/backward compatibility — preserve that when
changing the schema. Editing semantics live in dedicated engines: `RippleEngine`,
`OverwriteEngine` (`Editor/`), and `SnapEngine` (`Timeline/`); these are pure and the most
heavily unit-tested part of the codebase.

**Timeline UI** (`Timeline/`) is a hybrid: SwiftUI views over AppKit drawing/hit-testing
(`TimelineInputController`, geometry, overlays for playhead/snap/selection). The
drag-and-drop rule in AGENTS.md matters most here and in `MediaPanel/`.

**Agent & MCP** (`Agent/`) — both the in-app chat agent and the external MCP server drive
the editor through one shared `ToolExecutor` (`Agent/Tools/`, split into `ToolExecutor+*`
by domain: Clips, Timeline, Captions, Generate, Import, Search, Texts, Folders). Tool
schemas are in `ToolDefinitions.swift`; agent/server prompts in `AgentInstructions.swift`.
`MCPService`/`MCPHTTPServer` expose an HTTP MCP server on `127.0.0.1:19789` (toggle via
`MCPService.isEnabledPreference`); `AgentService` runs the in-app chat against
`AnthropicClient`/`PalmierClient`. Add a capability once in `ToolExecutor` and it is
reachable from both surfaces.

**Generation** (`Generation/`) is the closed-source-backed generative AI (video/image
models via the Palmier backend; auth through Clerk/Convex). The editor itself works fully
without it. **Search** (`Search/`) does on-device visual + transcript search using
CoreML/`swift-transformers` embeddings with a local embedding store.

## Tests

Tests live in `Tests/PalmierProTests/`, mirroring source areas (Timeline, Export, Search,
Agent, Captions, Rendering). `Fixtures.swift` and `Search/FixtureVideo.swift` provide
shared fixtures. Engines and exporters are pure and fast to test; prefer testing logic
there rather than through the UI.
