# kynex roadmap

## Product Direction

kynex aims to become a high-performance media system for local video libraries, balancing immediate browsing, clear library management, and cinematic playback without becoming a bloated media platform.

## MVP Outcomes

- Local video libraries can be imported through a folder picker and indexed recursively
- Media metadata is persisted and queryable through SQLite
- Users can search, browse, and play video files reliably
- Thumbnails are generated and cached for fast grid rendering
- The first public release stays local-first and open source

## Milestone 1: Foundation

- Establish `server/`, `client/`, and `docs/` baseline
- Capture product, architecture, and design decisions
- Define metadata extraction strategy and thumbnail pipeline
- Confirm supported video format scope for v1

## Milestone 2: Application Skeleton

- Scaffold Tauri desktop application
- Create Rust core crate structure for services and commands
- Create React + Vite client shell
- Establish shared command and event contract between client and server

## Milestone 3: Library Foundation

- Define SQLite schema for media items, sources, and thumbnails
- Implement local folder picker flow through Tauri
- Implement recursive video file discovery for selected folders and nested directories
- Add metadata extraction (duration, resolution, codec)
- Add thumbnail generation and caching pipeline
- Add search and sort capabilities for the main library view with indexed query paths and cursor-backed browsing

## Milestone 4: Playback and Navigation

- Implement playback state management for active local media selection and shell sync
- Add transport controls: play, pause, seek, previous, next
- Add progress tracking and backend-driven timing updates
- Support smooth navigation between grid browse and detail/playback views

## Milestone 5: Collections

- Add watchlists and playlists
- Support ordered viewing sequences
- Add concept-based groupings (series, arcs)

## Milestone 6: Polish and Performance

- Optimize thumbnail generation for large libraries
- Add external drive detection and multi-source management
- Refine grid virtualization for smooth scrolling at scale
- Add keyboard navigation and accessibility improvements

## Deferred Scope

- Subtitle support and management
- Advanced codec transcoding
- Media server or streaming capabilities
- Cloud sync or remote library access
- Social features or sharing
- Content analysis or recommendation engines

## Dependencies and Open Questions

- Video metadata extraction library choice (FFmpeg bindings vs. native Rust)
- Thumbnail generation strategy and format (WebP, JPEG, resolution)
- Supported video container and codec scope for v1
- External drive filesystem event handling approach
- Performance benchmarks for initial scan of large libraries (10k+ files)

## Release Gate

- Frontend CI should run `npm test` and `npm run build` on every push and pull request
- Backend CI should run `cargo test` and `cargo check` before the public v1 tag is cut
- Release tagging should happen only after the local-first import, browsing, and playback flows are covered by passing automation
