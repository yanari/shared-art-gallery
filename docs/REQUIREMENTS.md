# Requirements and MVP Scope

**Status:** Initial baseline. OPEN items require validation or a decision.

## Functional requirements

| ID | Requirement | Status |
|---|---|---|
| FR-01 | Two contributors can access a mobile-friendly web app. | DECIDED |
| FR-02 | A contributor can add an image or photograph. | DECIDED |
| FR-03 | MVP: a contributor can add a freehand drawing as a photo of the paper drawing (same flow as FR-02). The in-app drawing editor is the first improvement after delivery. | DECIDED (owner, 2026-12-16; editor moved out of MVP) |
| FR-04 | Contributions are stored in a shared gallery. | DECIDED |
| FR-05 | Display automatically rotates through content. | DECIDED |
| FR-06 | Locally cached content plays without internet. | DECIDED |
| FR-07 | Device synchronizes new content when online. | DECIDED |
| FR-08 | Backlight turns fully off on a night schedule while Pi remains on. | Behavior DECIDED; hardware method OPEN |
| FR-09 | Player starts automatically after boot. | WORKING HYPOTHESIS / autonomy requirement |
| FR-10 | System recovers from temporary network/service interruptions. | OPEN implementation |
| FR-11 | Initial gallery can be curated before delivery. | DECIDED |
| FR-12 | Each contributor sees their own items labeled with their own display name and the other contributor's items labeled with a configurable affectionate nickname. Real names and the nickname live in app configuration, never in this repository. See [design](design/README.md). | DECIDED (owner, 2026-12-16) |
| FR-13 | Each contributor can hide (and unhide) the items they uploaded. The contributor who keeps the device in their room can hide any item. Hidden items stop playing on the device but remain in the app list. | DECIDED (owner, 2026-12-16) |

## Non-functional requirements

- **NFR-01 Autonomous:** ordinary playback requires no user interaction.
- **NFR-02 Offline-first playback:** internet loss must not stop cached content.
- **NFR-03 Low friction:** mobile contribution should be simple.
- **NFR-04 Quiet:** no alerts, notification sounds, or message-like interruptions.
- **NFR-05 Maintainable:** sync and playback are independently understandable and diagnosable.
- **NFR-06 Safe/stable:** power, ventilation, cabling, and storage are validated on actual hardware.
- **NFR-07 Learning:** implementation is documented so the owner understands it.

## Explicitly out of scope for MVP

Chat/instant messaging; push notifications/inbox/toasts; voice; RFID/NFC; weather/clock/dashboard; likes/comments/public profiles/social feed; real-time collaborative drawing; in-app drawing editor (first post-delivery improvement, see FR-03); pixel-art editor; "Agora na galeria" (now playing) screen or any device-state reporting to the app; complex image editor; elaborate animations; remote monitoring/administration unless a concrete deployment issue justifies it.

## Acceptance criteria

### Contribution
- Phone user can open app and add an image.
- Upload persists and appears in the shared gallery.
- A photo of a paper drawing can be uploaded and is shown whole (contain) on paper background.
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
- Backlight is disabled, not merely showing black pixels.
- Pi remains powered.
- Display returns according to configured schedule.
- Actual hardware control is tested on the selected model.

### Delivery
- Extended test without manual intervention.
- Startup, offline playback, network recovery, and night mode tested.
- Enclosure is safe, ventilated, and reasonably finished.
