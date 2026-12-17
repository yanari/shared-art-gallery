# Requirements and MVP Scope

**Status:** Baseline, updated 2026-12-17 after the first review round. OPEN items require validation or a decision.

## Functional requirements

| ID | Requirement | Status |
|---|---|---|
| FR-01 | Two contributors can access a mobile-friendly web app. | DECIDED |
| FR-02 | A contributor can add an image or photograph. | DECIDED |
| FR-03 | A contributor can create a freehand drawing. | DECIDED |
| FR-04 | Contributions are stored in a shared gallery. | DECIDED |
| FR-05 | Display automatically rotates through content. | DECIDED |
| FR-06 | Locally cached content plays without internet. | DECIDED |
| FR-07 | Device synchronizes new content when online. | DECIDED |
| FR-08 | Backlight turns fully off on a night schedule while Pi remains on. Default schedule: off at 00:00, on at 08:30 local time, configurable without code changes. Daytime stays on regardless of whether anyone is home. | Behavior and schedule DECIDED; hardware method OPEN (ADR-005) |
| FR-09 | Player starts automatically after boot. | WORKING HYPOTHESIS / autonomy requirement |
| FR-10 | System recovers from temporary network/service interruptions. | OPEN implementation |
| FR-11 | Initial gallery can be curated before delivery. | DECIDED |
| FR-12 | Every contribution gets a display rendition (fitted to the display resolution, no automatic crop); the player never loads originals. | PROPOSED (ADR-006) |
| FR-13 | Night-mode transitions happen only when the system clock is synchronized; until then, playback continues. | PROPOSED (ADR-008) |
| FR-14 | The device joins the preconfigured destination network automatically; the recipient configures nothing. | DECIDED (ADR-007) |
| FR-15 | Touch input, if the display has it, is disabled in the MVP. | PROPOSED (ADR-005) |

## Non-functional requirements

- **NFR-01 Autonomous:** ordinary playback requires no user interaction.
- **NFR-02 Offline-first playback:** internet loss must not stop cached content.
- **NFR-03 Low friction:** mobile contribution should be simple.
- **NFR-04 Quiet:** no alerts, notification sounds, or message-like interruptions.
- **NFR-05 Maintainable:** sync and playback are independently understandable and diagnosable.
- **NFR-06 Safe/stable:** power, ventilation, cabling, and storage are validated on actual hardware.
- **NFR-07 Learning:** implementation is documented so the owner understands it.

## Explicitly out of scope for MVP

Chat/instant messaging; push notifications/inbox/toasts; voice; RFID/NFC; weather/clock/dashboard; likes/comments/public profiles/social feed; real-time collaborative drawing; complex image editor; elaborate animations; remote monitoring/administration unless a concrete deployment issue justifies it.

## Acceptance criteria

### Contribution
- Phone user can open app and add an image.
- Upload persists and appears in the shared gallery.
- A simple freehand drawing can be created and saved.
- App gives clear success/failure feedback.

### Playback
- Pi launches player automatically after boot.
- Player renders local items in a controlled rotation.
- No internet needed for cached playback.
- Incomplete/corrupt downloads are never presented as playable items.

### Synchronization
- Device discovers new or updated contributions online.
- Assets finish downloading before publication into the local gallery manifest.
- Network failure does not crash playback.
- Synchronization resumes after connectivity returns.

### Night mode
- Backlight is disabled, not merely showing black pixels: in a dark room, the "off" state is visibly different from a black image (by eye and in a phone photo).
- Pi remains powered and reachable over SSH while the backlight is off; synchronization keeps working.
- Display returns according to the configured schedule.
- Five consecutive off/on cycles pass.
- No transition happens while the clock is unsynchronized (FR-13).
- Actual hardware control is tested on the selected model (procedure in `HARDWARE.md`).

### Images
- Large phone photos, drawings, and pixel art play without crops, with pixel art kept crisp.
- Vertical, square, and horizontal images are letterboxed on a neutral background.

### Delivery
- Extended test without manual intervention.
- Startup, offline playback, network recovery, and night mode tested.
- Delivery checklist in ADR-007 passes, including the on-site network test.
- The recipient needs no apps, accounts, keyboard, or terminal.
- Enclosure is safe, ventilated, and reasonably finished.
