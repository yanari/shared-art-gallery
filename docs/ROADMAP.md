# Roadmap and Delivery Estimate

**Target:** a working, presentable MVP delivered in stages. **Updated:** 2026-12-17. The owner made the delivery date flexible, so the original seven-day estimate is no longer a hard deadline. **Confidence:** low-to-medium until the display, backlight method, and enclosure are validated.

## Assumptions

- About 42–56 focused hours in total (see the estimate below), at a pace the owner chooses.
- Heavy use of AI coding assistants.
- Owner is experienced with React/TypeScript/JavaScript, less experienced with electronics.
- Raspberry Pi 3B is already available; power supply and microSD must be bought (see `HARDWARE.md`).
- The display must be selected and bought (ADR-005); lead time depends on availability.
- Target is a functional, presentable prototype, not a production-ready consumer product.

AI can accelerate scaffolding, implementation, explanations, debugging, and documentation. It cannot remove physical lead times or prove hardware behavior without testing.

## Stage plan

Stages 3–6 do not depend on the display and can run while it ships. Start stage 7 as soon as the display arrives, even if software is unfinished.

| Stage | Focus | Done when | Learning topics |
|---|---|---|---|
| 1 | Power supply, microSD, Pi on a TV over HDMI | Pi boots reliably on the official supply; Chromium kiosk runs | Linux, Pi, processes |
| 2 | Display selection (ADR-005) | Eligible display chosen and ordered | Display interfaces, datasheets |
| 3 | Web app and backend | Gallery UI, data model, contributions persisted | Data modeling, auth, storage |
| 4 | Upload and drawing | Image upload with display renditions (ADR-006); simple drawing saved | Canvas API, image processing |
| 5 | Player | Kiosk player renders local items in rotation | Chromium kiosk, filesystem, systemd |
| 6 | Sync and offline | Downloader, atomic manifest, retry/recovery; offline playback | Offline-first, idempotency, errors |
| 7 | Hardware integration | Backlight validation passes; night schedule runs automatically; power and thermal checked | Power, backlight control, GPIO if applicable |
| 8 | Enclosure | Safe, ventilated, presentable object | Physical design, measurements |
| 9 | Delivery test | ADR-007 checklist passes; extended autonomous run | Integration testing |

## Workstream estimate (focused hours)

| Workstream | Estimate |
|---|---:|
| Pi and display validation | 3–6 h |
| App foundation and gallery UI | 4–7 h |
| Upload and drawing | 5–8 h |
| Backend and storage integration | 3–6 h |
| Player and playlist | 4–6 h |
| Local sync and offline cache | 5–8 h |
| Startup, recovery, scheduling | 3–5 h |
| Backlight integration and testing | 3–8 h |
| Enclosure prototype and assembly | 5–10 h |
| Final tests and fixes | 4–6 h |
| **Total** | **39–70 h** |

The working planning target is 42–56 hours. Range is wide because hardware integration is not validated.

## Confidence and risks

**High confidence with AI:** React scaffolding, gallery UI, basic upload flows, tests/docs.

**Medium confidence:** backend integration and access rules, kiosk setup, offline sync, startup/recovery.

**Highest risk:** sourcing an eligible display, proving real backlight-off behavior, the network at the destination, enclosure fabrication/finish, and power/thermal stability.

## Delivery tiers

### Tier A — must work for delivery
Mobile contribution app; image upload with display renditions; basic drawing; shared gallery; automatic rotation; Pi playback; local cache/offline playback; genuine backlight-off on the validated display; automatic network join at the destination; safe functional enclosure even if finish is temporary.

### Tier B — desirable
Refined visual design, better drawing tools, polished transitions/cadence, cleaner enclosure, better diagnostics.

### Tier C — later
Pixel-art editor, collections, advanced animation, sophisticated playlist scheduling, remote device administration, RTC module, read-only root filesystem, touch navigation (owner idea, OPEN; see ADR-005).

## Schedule protection

1. Buy the power supply and microSD now; they do not depend on the display.
2. Do not design the enclosure around an unselected display.
3. Develop the app, player, and sync on a TV while the display ships.
4. Run the backlight validation in the first session with the real display.
5. Prototype open (no enclosure) first; confirm power, cables, and temperature.
6. Build the full flow for a single image (phone to display) before broadening features.
7. Avoid early UI polish. Keep player independent from sync.
8. If real backlight control cannot be validated, black pixels do not satisfy the requirement; reassess display/control with owner.

## Definition of done

- [ ] Contributions can be added from a phone.
- [ ] Gallery persists remotely.
- [ ] A freehand drawing can be saved.
- [ ] Pi launches player on boot.
- [ ] Cached gallery plays offline.
- [ ] New contributions sync online.
- [ ] Network outage does not stop playback.
- [ ] Backlight truly turns off at 00:00 and returns at 08:30 (or the configured times).
- [ ] No night-mode transition on an unsynchronized clock.
- [ ] Extended stability test passes.
- [ ] Device joins the destination network automatically; the recipient needs no setup.
- [ ] Device ships with a curated initial gallery.
- [ ] Enclosure is safe and presentable.
- [ ] Owner can explain main components and flow.
