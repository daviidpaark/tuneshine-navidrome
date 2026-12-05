# Changelog

All notable changes to this project are documented in this file.

## [0.4.11] - 2026-12-05

### Fixed

- **Performance:** Requested 128px cover art instead of 300px in Hub mode to cut WASM IPC and Hub decode overhead, and skipped empty or non-image `getCoverArt` responses before uploading or converting.

## [0.4.10] - 2026-11-11

### Fixed

- **Sleep schedule:** Uploads ask the device to hold artwork during its scheduled sleep (`showDuringSleep: false`) and show it when sleep ends, instead of lighting the display.

## [0.4.9] - 2026-11-09

### Fixed

- **Track IDs:** The track ID is URL-escaped in the cover art request, as the username already was.

### Changed

- Updated `golang.org/x/image` to v0.47.0 and `github.com/stretchr/testify` to v1.12.1. `golang.org/x/image` now needs Go 1.26, so `go.mod` requires it.

## [0.4.8] - 2026-11-09

### Fixed

- **Long Tracks:** Pausing or stopping a track more than an hour after it started now clears the display. The plugin forgot the displayed track after an hour and ignored the pause, which in Hub mode also kept Spotify off the display.

## [0.4.7] - 2026-11-06

### Security

- **WebP Decoder:** Updated `golang.org/x/image` to v0.43.0, which fixes a panic when decoding WebP images with a mismatched alpha chunk (GO-2026-5061).

## [0.4.6] - 2026-09-30

### Fixed

- **Hub Client Slot:** Hub mode requests now send `?source=navidrome`, so Tuneshine Hub 0.2.7+ tracks Navidrome in its own slot and another client stopping no longer clears Navidrome's display. Direct mode requests are unchanged.

### Removed

- **Unused Image Hash:** Removed `imageHash()`, left over from the plugin-side hash suppression removed in 0.4.x.

## [0.4.5] - 2026-09-30

### Added

- **Track Names:** Uploads include `trackName` again. The Hub now sends metadata-only updates for tracks that share artwork, so titles no longer go stale.

### Fixed

- **Multipart Boundary:** Uploads use a random boundary from `mime/multipart` instead of a fixed string that could appear inside image bytes.
- **Hub Cover Content Type:** Hub mode labels PNG and WebP covers with their real content type instead of always `image/jpeg`.
- **Non-Square Artwork:** Direct mode center-crops artwork to a square before resizing instead of stretching it.

## [0.4.4] - 2026-09-28

### Fixed

- **Cover Art Username Escaping:** The username in the `getCoverArt` Subsonic call is now URL-encoded, so names with spaces, `&`, or `+` fetch artwork correctly.

## [0.4.3] - 2026-09-10

### Changed

- **Operation Mode Labels:** Standardized the Navidrome settings labels to `Direct to Device` and `Tuneshine Hub` so they match the Tuneshine ecosystem terminology.

## [0.4.2] - 2026-08-26

### Fixed

- **Subsonic Player Support:** Implemented `NowPlaying` scrobbler handler so external Subsonic / OpenSubsonic desktop and mobile clients (e.g., Feishin, Symfonium, DSub) reliably trigger artwork and metadata display updates on every track change.
- **Session Expiry & Connection Teardown Protection:** `PlaybackReport` stop/expired events now verify the report explicitly matches the currently active track ID. Events with empty track IDs (such as mobile client streaming buffer teardowns or WebSocket disconnects) or mismatched tracks are ignored to prevent premature display blanking mid-playback.
- **Continuous Album Artwork Forwarding:** Removed plugin-side image hash suppression that prevented subsequent tracks from the same album from notifying Tuneshine Hub of active playback state.
- **Debounce Delay:** Extended `pauseClearDelay` to 5 seconds to ensure smooth buffering and seek transitions.

## [0.4.1] - 2026-08-26

### Fixed

- Enable debounced display clearing in Hub mode (same 3-second scheduler timer as Direct mode) to prevent screen flicker and premature clearing during track transitions, seeks, and player reconnects.

## [0.4.0] - 2026-08-25

### Highlights

- **Dual Operation Modes:** Added support for **Direct to Device (Standalone)** and **Tuneshine Hub (Offload Processing)**.
- Offloaded image downscaling and WebP compression when connected to a `tuneshine-hub` Docker container.
- Automated CI/CD release workflow for building and attaching `.ndp` distribution packages.

### Added

- `mode` configuration setting in `manifest.json` (`direct` vs `hub`).
- Direct Hub forwarding support, streaming raw cover art to `tuneshine-hub` without WASM CPU overhead.
- Automated GitHub Actions release workflow (`.github/workflows/release.yml`).
- Unit test suite for WebP conversion, bilinear scaling, FNV-64a hash deduplication, and user authorization (`main_test.go`).
- MIT License.

### Changed

- Renamed module and documentation references to `tuneshine-navidrome` for ecosystem consistency.
- Streamlined production logging with clean `[Tuneshine]` prefixes.

## [0.3.0] - 2026-07-28

### Highlights

- Added debounced display clearing to eliminate screen flicker during seeks and rapid track transitions.
- Added artwork hash deduplication to skip redundant WebP re-encoding and HTTP uploads for identical cover art.

### Added

- Debounced display clearing via Navidrome Scheduler API (`scheduler` permission).
- Artwork hash deduplication (FNV-64a) for consecutive tracks with identical cover art.

### Changed

- Omit track title from uploaded metadata so display retains accurate album/artist info without stale track names.

## [0.2.4] - 2026-07-08

### Fixed

- Handle `json.Marshal` error for track metadata instead of silently discarding it.

## [0.2.3] - 2026-07-04

### Highlights

- Fixed artwork refresh when switching tracks during active playback.
- Improved packaging hygiene for Windows-based development environments.

### Fixed

- Refresh artwork correctly when switching tracks by handling playback state `starting` as an active playback event.

### Build

- Update `clean` target to remove accidental Windows executable artifacts (`tuneshine.exe`).
- Ignore `.exe` build outputs in Git.

## [0.2.2] - 2026-06-08

### Added

- Optional user allowlist (`user`) to restrict which Navidrome users can update the Tuneshine display.

### Changed

- Updated installation instructions to use plugin rescan flow.

## [0.2.1] - 2026-06-08

### Changed

- Updated dependencies for Navidrome `v0.62.0` compatibility.
- Updated README to document the Navidrome `v0.62.0+` requirement.

## [0.2.0] - 2026-05-03

### Changed

- Switched playback handling to `PlaybackReport` events.
- Removed scheduler-based state management.

### Fixed

- Clear the Tuneshine display immediately on pause, stop, or expired playback states.

## [0.1.0] - 2026-04-11

### Added

- Initial Tuneshine plugin release for Navidrome.
- Album art upload pipeline with metadata posting to Tuneshine devices.
- Display clearing on non-playing states.
- 64x64 artwork processing and WebP conversion.
