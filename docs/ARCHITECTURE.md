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
          IPS display with software backlight control (interface per ADR-005)
```

## Responsibilities

### Contribution app
Runs in a mobile browser. Lets contributors browse the gallery, upload images, and create simple freehand drawings. Produces a display rendition of every contribution before upload: fitted to the display resolution, no automatic crop, with PNG for drawings and pixel art (PROPOSED, ADR-006).

### Backend and storage
Stores gallery metadata and image assets, and exposes a way for the Pi to discover additions/updates. No provider is selected; Supabase leads in both reviews (WORKING HYPOTHESIS, owner decision pending). Known constraints:

- Supabase Free projects pause after about a week of low database activity; paid plans do not pause. The Pi's regular sync queries may keep the project active, but that is not guaranteed.
- Cloud Storage for Firebase requires the pay-as-you-go Blaze plan, even when usage stays within the free quota.

Proposed access model (OPEN):

- Each contributor signs in (for example with Supabase Auth).
- Images live in a private bucket and are served through authenticated access or short-lived signed URLs, never permanent public URLs. This repository is public, so nothing private may depend on obscurity.
- The device has its own restricted, read-only credential, kept in a local environment file on the Pi. An administrative key (for example Supabase's `service_role`) must never be on the device or in the web app.

### Pi synchronization service
Discovers new/updated items, downloads files locally, verifies each download before publishing it in the local manifest, handles temporary network failure, and maintains local gallery state.

### Display player
Reads local state/assets during normal playback, rotates available content, does not rely on internet during playback, and starts automatically in kiosk mode. Shows each item with `object-fit: contain` on a neutral background; pixel art uses nearest-neighbor scaling. If internet disappears, nothing changes visually.

Supervision: a systemd service with restart-on-failure, a startup timeout, and accessible logs (agreed in both reviews). A scheduled nightly player restart while the backlight is off is OPEN. One review proposes it as cheap insurance against degradation over weeks of uptime that a short test would not reveal; the other would add it only if tests show degradation. Restarting the player never means rebooting the Pi or interrupting sync.

### Night-mode controller
Controls actual LCD backlight independently of Pi power. It must be compatible with the exact display and validated hardware. It is separate from playlist logic. Default schedule: off at 00:00, on at 08:30 local time, configurable (FR-08). It acts only when the system clock is synchronized (PROPOSED, ADR-008).

## Why separate sync and playback?

If the display process also downloads files, slow requests can interfere with visible playback. Separate responsibilities mean cached items stay visible during sync failures, sync can retry without interrupting the player, and each component can be tested separately.

## Candidate technology

| Layer | Candidate | Status |
|---|---|---|
| Frontend | React + TypeScript | WORKING HYPOTHESIS |
| Drawing | Browser Canvas API | WORKING HYPOTHESIS |
| Backend | Supabase (leading) or Firebase | OPEN |
| Local sync | Node.js or Python service | OPEN |
| Playback | Chromium kiosk web app | WORKING HYPOTHESIS |
| Host | Raspberry Pi 3B | Leading candidate |
| Display | 6–7 inch IPS LCD with software backlight control | OPEN (ADR-005); Waveshare 7inch DSI LCD (C) leads |
| Process supervision | systemd services | WORKING HYPOTHESIS |
| Time source | NTP via systemd-timesyncd, no RTC | DECIDED (ADR-008) |
| Offline cache | Local filesystem + manifest | WORKING HYPOTHESIS |

## Desired qualities

- Offline-first playback.
- Atomic publication: partially downloaded assets are never playable.
- Idempotent sync: repeating a sync does not create duplicates.
- Recoverability after restarts and temporary outages.
- Useful logs without creating a monitoring product.
- Low coupling so backend changes do not require rewriting the player.

## Open questions

1. Backend provider (Supabase leads; owner decision pending).
2. Authentication and the device credential (see the proposed access model above).
3. Node.js vs Python for sync on Pi.
4. Monorepo structure and package boundaries.
5. Playlist ordering, cadence, and prioritization of new items.
6. Backlight control interface on the selected display (the schedule is decided).
7. Safe update/restart behavior on Pi, including whether to restart the player nightly.
8. Failure cases to test: interrupted download, invalid file, invalid manifest, full disk, process killed unexpectedly.
