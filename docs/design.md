# kynex design

## Product Summary

kynex is designed to feel cinematic, fast, and controlled. The interface should resemble a premium local media surface rather than a file explorer or streaming platform clone.

## UX Principles

- Favor poster-based grid browsing over list-heavy file views
- Keep navigation shallow and predictable
- Make playback state legible at a glance
- Avoid animation that competes with the media content
- Surface metadata as supporting context, not the main event
- Render only what matters through virtualized viewports

## Primary Users

- People with large local video collections who want a fast desktop browser
- Technical users who value control, speed, and clarity
- Open-source contributors working on desktop media systems

## MVP Experience

### Library

The working library view is a virtualized poster-based grid with search and filtering. Sidebar navigation should stay small and functional, covering home, library, collections, and settings without secondary content feeds. Import should begin from a clear folder-selection action in settings rather than from a raw path entry field. When metadata is sparse, the library should still feel polished through filename-cleanup fallbacks and thumbnail placeholders that avoid unnecessary blank cards.

### Browse and Detail

Grid items should transition smoothly into detail views showing full metadata: duration, resolution, codec, file size, and source path. Detail views should serve as the entry point to playback rather than requiring a separate player route.

### Playback

Playback controls live in a persistent overlay with clear transport actions, current media identity, progress, and duration. Core actions should be available with minimal pointer movement. The selected item in the grid should immediately become the active shell media.

The playback contract should move command authority to Rust through a narrow Tauri contract and push playback snapshots back to the shell through named events. The shell should remain a renderer/controller rather than the playback authority.

### Thumbnails

Thumbnails should be generated during the scan pipeline and cached locally. The generation process should be throttled to avoid blocking the UI or saturating disk I/O during large imports. Missing thumbnails should degrade to a styled placeholder rather than an empty card.

## Visual Direction

- Dark, content-first palette optimized for media browsing
- Edge-to-edge poster grid layout with minimal chrome
- Typography should feel utilitarian and compact
- Dense information display in detail views
- Artwork and thumbnails are the primary visual anchor in the grid
- Persistent shell chrome should feel like a desktop media surface with a left navigation rail

## Interaction Constraints

- No feed-style infinite-scroll patterns
- No animated backgrounds or persistent decorative motion
- No large global state containers for the full library dataset
- No blocking UI during indexing, metadata extraction, or thumbnail generation

## Technical Design Decisions

- The app name remains lowercase as `kynex` across README and docs by repository convention
- Local library onboarding should use a desktop directory picker and recursive video discovery
- Playback-critical source resolution and library persistence flows are owned by Rust to reduce frontend complexity
- Thumbnail generation should happen during scan, not on-demand during browsing, to keep grid rendering predictable
- Format support should remain additive: new video codecs should fit the same normalization, query, and playback shell contracts
- The desktop client should use a persistent routed shell so home, library, collections, and settings share the same navigation and playback frame
- The playback overlay and detail view should both read from the same active-media state so transport and identity cannot drift apart
- External drives and flash storage should be treated as first-class sources once multi-source management is implemented

## Non-Goals

- Streaming service or media server design
- Mobile-first adaptation
- Subtitle editing or advanced subtitle management in v1
- Content recommendation or discovery algorithms
- Cloud sync in the first public release

## Overrides

No active design overrides are recorded.
