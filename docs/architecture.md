# kynex architecture

## Overview

kynex is a local-first desktop media system optimized for fast indexed browsing, responsive playback, and clear separation between UI concerns and core media logic. The public v1 architecture is centered on local library import, metadata extraction, thumbnail generation, and stable desktop shell behavior.

## Goals

- Keep browsing responsive for large local video libraries
- Support collections at scale without storing the full catalog in the initial React boot payload
- Persist operational state and metadata in SQLite
- Leave clean extension points for future analysis and collection features
- Keep the application architecture open source and portable

## System Context

```text
React UI
  -> Tauri commands and events
  -> Rust core services
  -> SQLite metadata store
  -> Local filesystem
```

## Top-Level Components

### client

The desktop UI provides library navigation, grid-based browsing, detail views, playback controls, and collection management. It should remain content-first and performant, with virtualized rendering and event-driven updates instead of global library hydration.

Planned frontend structure:

- `components/layout`: persistent shell elements such as the frame, sidebar, and playback overlay
- `components/ui`: generic state screens and smaller UI-only pieces
- `pages`: route-owned screens such as home, library, collections, and settings
- `hooks`: shell-level composition hooks for query/bootstrap state and playback coordination
- `types`, `constants`, `utils`: shared client-side contracts and helpers

### server

The Rust side owns media orchestration, metadata extraction, thumbnail generation, source resolution, playback state, and index management. Tauri exposes narrow command and event boundaries to the UI.

## Planned Rust Module Boundaries

### `commands`

- Owns the Tauri command boundary and command payload shapes
- Translates UI-facing inputs into calls on library and database-backed services
- Keeps desktop-shell state shaping separate from persistence and indexing logic

### `playback`

- Owns the Rust-side playback contract for the desktop video player
- Defines the command surface that mutates backend playback state
- Defines the event surface that broadcasts playback snapshots back to the frontend shell
- Keeps playback ownership decisions explicit at the shell boundary

### `library`

- Owns local filesystem scan orchestration and normalized media ingestion
- Owns metadata extraction including duration, resolution, codec, and thumbnail generation
- Owns query shaping for search, sort validation, and backend pagination/cursor handling
- Keeps metadata normalization and library-domain models close to the scan/query flows that use them

Planned submodules:

- `scanner`: scan orchestration, file discovery, and incremental update logic
- `normalization`: media normalization flow, metadata assembly, and thumbnail pipeline
- `query`: count/query helpers, cursor encoding, sort helpers, and search SQL generation
- `models`: library-domain payloads, query inputs, and scan errors

### `database`

- Owns SQLite runtime setup, connection policy, and migration application
- Keeps schema constants and persisted-state enums separate from boot/runtime concerns
- Serves as the infrastructure layer consumed by library services rather than by the UI directly

Planned submodules:

- `runtime`: database initialization, connection creation, and migration status reporting
- `migration`: ordered migration declaration and application logic
- `schema`: migration SQL includes, table-name constants, and enum-to-SQL value mapping

## Service Ownership

### Tauri Command Layer

- Lives in `commands`
- Responsible for command registration, shell payload shaping, and command argument parsing
- Should not absorb indexing algorithms, SQL construction, or filesystem traversal details

### Library Service Layer

- Lives in `library`
- Responsible for local import, metadata extraction, normalization, reconciliation, and read/query behavior
- Owns domain decisions like relative-path identity, cursor semantics, and sort-key validation

### Persistence Infrastructure Layer

- Lives in `database`
- Responsible for SQLite lifecycle, migrations, and schema-level contracts
- Should not take on desktop-shell concerns or library-domain orchestration

## Data Flow

```text
filesystem
  → scanner
  → metadata extraction
  → normalization
  → SQLite index
  → query layer
  → UI render (virtualized grid)
```

- No direct filesystem reads during browsing
- All queries resolved through the index
- Playback controlled by backend state
- Thumbnails generated once and cached locally

## Scan Pipeline Design

The local import path is structured as a pipeline rather than a single filesystem pass:

1. Traverse the selected root directory with an explicit stack
2. Filter and collect supported video files
3. Extract metadata (duration, resolution, codec) from each file
4. Generate thumbnails and persist to local cache
5. Normalize metadata into stable internal records
6. Diff discovered media against persisted records by relative path
7. Upsert changed records and delete stale records in one transaction

### Algorithmic Rationale

- Explicit stack + visited-set: avoids duplicate traversal work and gives tight control over recursive directory scanning
- Relative-path hash map for persisted records: reduces rescan reconciliation from repeated pairwise comparison toward O(n + m) lookup behavior
- Deterministic ordering: sorting discovered paths before normalization makes tests, debugging, and persistence behavior stable across runs
- Transactional persistence: groups metadata and thumbnail updates into one write boundary so the database never observes a half-applied scan

## Growth Characteristics

- Directory traversal grows with the number of visited directories and files rather than with the square of the library size
- Reconciliation cost is bounded by one pass over discovered files plus one pass over persisted rows for the selected library root
- Cursor pagination remains the backend query primitive to avoid linear row-skip cost that deep offset pagination accumulates
- Indexed query paths let SQLite perform ordered reads close to the stored data instead of forcing the application to load and sort the full library in memory

## Data Model Direction

### Media Item

- Stable internal ID
- Display metadata: title, duration, resolution, codec, thumbnail reference
- Source descriptor for local path
- Relative path identity under a library root
- File extension for format awareness

### Thumbnail

- Media item ID
- Cache state: none, generating, ready, stale
- Local path reference when materialized
- Dimensions and format metadata

## Operational Flows

### Local Import

1. User selects a library folder through a desktop directory picker
2. Rust scanning service walks the selected directory recursively
3. Supported video files are discovered in the root and nested subfolders
4. Metadata is extracted and normalized for the local-first library
5. Thumbnails are generated and cached
6. Normalized records are stored in SQLite
7. UI refreshes the virtualized grid through Tauri-backed queries

### Library Query Flow

1. UI requests query slices with search text, sort key, direction, and optional cursor
2. Rust validates the sort path against a fixed whitelist
3. SQLite executes the search and sort using the available indexes
4. Results are returned with a stable next-cursor token for the following page
5. The client renders only the visible viewport instead of hydrating the full library

### Playback Flow

1. A grid item selection marks the active local item in shell state
2. The frontend requests track loading through the Tauri bridge
3. Rust resolves the source and starts local output inside the playback runtime
4. Rust emits playback state changes on transport, timing, and completion transitions
5. The shell playback overlay renders backend-owned snapshots

## Performance Constraints

- No full-library React state
- No continuous rescanning loops
- Minimal GPU-heavy effects or transparency stacks outside playback
- Event-driven updates over polling where possible
- Thumbnail generation must be throttled and interruptible

## Risks

- Video codec support scope needs careful boundary definition
- Thumbnail generation performance varies widely across formats and resolutions
- External drive hot-plug detection adds filesystem event complexity
- Large video files increase metadata extraction time during initial scan
- Recursive directory scanning needs careful filtering so non-video files and permission failures do not degrade import reliability

## Implementation Notes

The public v1 implementation should prioritize a dependable local-first browser and player before layering on collections, smart filtering, and advanced metadata features. The key architectural decision is the separation between Tauri command boundaries, Rust service ownership, and React rendering responsibilities.
