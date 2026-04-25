# kynex

kynex is a local-first desktop media system built for organizing, browsing, and playing video content directly from local storage. It combines a React user interface, a Tauri desktop shell, a Rust core, and SQLite-backed indexing to deliver a smooth, streaming-like experience while keeping everything on your machine.

## Product Goal

Build a private, performance-first video browser and player that feels closer to a cinematic media surface than a traditional file explorer. The public v1 focus is dependable local playback, folder-based library import, fast indexed browsing, and a dense desktop shell. Remote storage and advanced analysis remain follow-up releases rather than part of the first public tag.

## MVP Scope

- Select a local media folder through the desktop app instead of entering raw filesystem paths
- Recursively discover video files in the selected folder and nested subfolders
- Persist track metadata in SQLite with duration, resolution, and codec extraction
- Generate and cache thumbnails for indexed video files
- Browse large libraries in a virtualized poster-based grid with search and filtering
- Play indexed local video files with persistent transport controls and progress sync
- Manage playback queue with play/pause, previous, next, and seek behavior
- Support multi-source libraries including internal and external drives

## Non-Goals

- Streaming service or cloud library behavior
- Media server or remote transcoding
- Social features, sharing, or collaborative playlists
- Recommendation or feed-based discovery interfaces
- Heavy visualizations or animation-driven UI in v1

## User Segments

- Users with large local video collections who want a fast desktop browser
- Technical users who want local control without streaming-platform clutter
- Builders interested in a clean open-source desktop media stack

## Core Principles

- Local-first: all media stays on your machine
- Predictable performance at scale through indexed queries
- Minimal React state and rendering overhead through virtualized grids
- Clear, content-first interface over entertainment-platform patterns
- Open-source core with private user-controlled media storage

## Planned Architecture

```text
[ React UI ]
     ↓
[ Tauri Bridge ]
     ↓
[ Rust Core ]
 ├── Library Engine
 ├── Scanner / Indexer
 ├── Metadata Extractor
 ├── Thumbnail Generator
 ├── Playback Engine
 └── Database Layer
```

## Repository Layout

```text
.
├── client/              # React + Vite desktop UI
├── server/              # Rust core, Tauri integration, data services
├── docs/
│   ├── architecture.md
│   ├── roadmap.md
│   ├── design.md
│   └── bug-log.md
├── .gitignore
└── README.md
```

## Technical Direction

- Frontend: React with TypeScript and Vite
- Desktop shell: Tauri
- Core engine: Rust
- Database: SQLite
- Media path: Rust-owned playback state and native local output, with the React shell acting as renderer/controller for transport and browse surfaces
- Metadata: FFmpeg-based or native Rust extraction for duration, resolution, codec, and thumbnail generation

## Performance Model

- Import: O(n) one-time scan builds persistent index
- Search / filter: O(log n) through indexed SQLite queries
- UI render: O(visible items) through virtualized grid rendering
- No direct filesystem reads during browsing — all queries resolved through the index

## Performance Targets

| State | RAM | CPU |
| --- | --- | --- |
| Idle | 30–80 MB | ~0% |
| Browsing library | Minimal increase | 1–3% |
| Playing local video | Moderate increase | 5–15% |

## Current Implementation Status

Implemented:

- Repository scaffold and planning artifacts

Not implemented yet:

- Tauri desktop application shell
- Rust scanner and indexing pipeline
- SQLite schema and metadata persistence
- React client with virtualized grid browsing
- Native video playback pipeline
- Thumbnail generation and caching

## Documentation

- [Architecture](docs/architecture.md): system boundaries, module ownership, and data flow
- [Roadmap](docs/roadmap.md): phased implementation plan and milestone tracking
- [Design Log](docs/design.md): accepted decisions, UX direction, and tradeoffs
- [Bug Log](docs/bug-log.md): fix history and verification records

## Tech Stack

### Server

- Rust
- Tauri runtime
- SQLite
- Native media libraries for metadata extraction and playback

### Client

- React with TypeScript
- Vite build tooling
- Virtualized rendering for large collections

## Quick Start

### 1. Start the desktop app

```bash
cd server
cargo tauri dev
```

### 2. Start the client (standalone)

```bash
cd client
npm install
npm run dev
```

## Quality Gates

```bash
# Server
cd server && cargo test && cargo check

# Client
cd client && npm test && npm run build
```

## Known Gaps

- Video codec support scope not yet defined beyond common formats
- Thumbnail generation strategy not yet benchmarked
- External drive hot-plug detection not yet designed
- Playback pipeline codec/container support boundaries not yet established

## Ecosystem

kynex is part of a local-first suite:

- Resona — music library and playback
- Tacet — end-to-end encryption layer
- kynex — video and cinematic media

Shared principles: local-first ownership, indexed data models, minimal system-like UX.

## Initial Development Slices

1. Establish architecture docs and fixed repository layout
2. Scaffold the Tauri, Rust, and React application shells
3. Implement SQLite schema, scanning pipeline, and metadata extraction
4. Add thumbnail generation, grid browsing, and library queries
5. Implement native video playback with transport controls and progress sync

## Verification Expectations

Each implementation slice should include:

- Updated docs when scope or architecture changes
- Build, lint, type, and test checks relevant to the slice
- A short risk summary and the exact verification commands used

## Development Workflow

1. Capture design decisions first.
2. Build in branch slices (`feat/<slice>`).
3. Add tests for each behavior change.
4. Sync docs in the same working session.
5. Keep PR scope narrow and reviewable.
