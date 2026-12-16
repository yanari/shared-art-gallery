# System Architecture

**Status:** WORKING HYPOTHESIS. High-level separation is intentional; providers and libraries are not selected.

## Candidate architecture

```text
Mobile browser
    |
    v
Gallery web app (React + TypeScript)
    |
    v
Backend API + asset storage
    ^
    | network synchronization
    |
Raspberry Pi 3B
    |
    +--> Sync service --> local asset cache + gallery manifest
    |
    +--> Display player (Chromium kiosk or dedicated web player)
                |
                v
          Touch Display 2 (DSI, 1280×720 landscape)
```

## Responsibilities

### Contribution app
Runs in a mobile browser. Lets contributors browse the gallery, upload images, and create simple freehand drawings. On upload, the phone produces a reduced original (≤2048 px; pixel art as native-size PNG), a normalized crop, and a derived screen version (see [ADR-006](decisions/ADR-006-image-pipeline.md)). The device downloads only the screen version.

### Backend and storage
Stores gallery metadata and image assets, and exposes a way for the Pi to discover additions/updates. Supabase or Firebase may fit, but no provider is selected.

### Pi synchronization service
Discovers new/updated items, downloads files locally, verifies each download before publishing it in the local manifest, handles temporary network failure, and maintains local gallery state.

### Display player
Reads local state/assets during normal playback, rotates available content, does not rely on internet during playback, and starts automatically in kiosk mode.

### Night-mode controller
Controls actual LCD backlight independently of Pi power. It must be compatible with the exact display and validated hardware. It is separate from playlist logic.

## Why separate sync and playback?

If the display process also downloads files, slow requests can interfere with visible playback. Separate responsibilities mean cached items stay visible during sync failures, sync can retry without interrupting the player, and each component can be tested separately.

## Candidate technology

| Layer | Candidate | Status |
|---|---|---|
| Frontend | React + TypeScript | WORKING HYPOTHESIS |
| Drawing | Browser Canvas API | WORKING HYPOTHESIS |
| Backend | Supabase or Firebase | OPEN |
| Local sync | Node.js or Python service | OPEN |
| Playback | Chromium kiosk web app | WORKING HYPOTHESIS |
| Host | Raspberry Pi 3B | Leading candidate |
| Display | Raspberry Pi Touch Display 2, 7", DSI, 1280×720 landscape | DECIDED ([ADR-005](decisions/ADR-005-touch-display-2-dsi.md)); hardware validation pending |
| Offline cache | Local filesystem + manifest | WORKING HYPOTHESIS |

## Desired qualities

- Offline-first playback.
- Atomic publication: partially downloaded assets are never playable.
- Idempotent sync: repeating a sync does not create duplicates.
- Recoverability after restarts and temporary outages.
- Useful logs without creating a monitoring product.
- Low coupling so backend changes do not require rewriting the player.

## Open questions

1. Supabase vs Firebase vs another backend.
2. Authentication or private shared-link access.
3. Node.js vs Python for sync on Pi.
4. Monorepo structure and package boundaries.
5. Playlist ordering, cadence, and prioritization of new items.
6. Night schedule and backlight control interface.
7. Safe update/restart behavior on Pi.
