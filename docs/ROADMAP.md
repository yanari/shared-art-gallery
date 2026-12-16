# Roadmap and Delivery Estimate

**Target:** working MVP in seven calendar days. **Confidence:** low-to-medium until display, backlight method, and enclosure are validated.

## Assumptions

- 6–8 focused hours daily (42–56 hours total).
- Heavy use of AI coding assistants.
- Owner is experienced with React/TypeScript/JavaScript, less experienced with electronics.
- Raspberry Pi 3B is already available.
- Parts can be sourced quickly.
- Target is a functional, presentable prototype, not a production-ready consumer product.

AI can accelerate scaffolding, implementation, explanations, debugging, and documentation. It cannot remove physical lead times or prove hardware behavior without testing.

## Seven-day plan

| Day | Focus | Expected outcome | Learning topics |
|---|---|---|---|
| 1 | Hardware/environment validation | Pi boots, HDMI and Wi-Fi tested, display candidate investigated | Linux, Pi, HDMI, processes |
| 2 | Web app foundation | React/TypeScript app, gallery UI, data model | Components, state, data modeling |
| 3 | Contributions | Image upload with crop (drawings as photos of paper), persistent shared gallery | APIs, storage, Canvas API (resize/crop) |
| 4 | Display player | Kiosk player and local gallery rendering | Chromium kiosk, filesystem, startup |
| 5 | Sync/offline | Asset downloader, local manifest, retry/recovery | Offline-first, idempotency, errors |
| 6 | Physical integration | Display, Pi, backlight control, enclosure prototype | Power, electronics, GPIO/PWM if applicable |
| 7 | Validation/delivery | Extended test, curated gallery, stable startup, usable enclosure | Integration testing and debugging |

## Workstream estimate (focused hours)

| Workstream | Estimate |
|---|---:|
| Pi and display validation | 3–6 h |
| App foundation and gallery UI | 4–7 h |
| Upload with crop and derived screen version | 4–6 h |
| Backend and storage integration | 3–6 h |
| Player and playlist | 4–6 h |
| Local sync and offline cache | 5–8 h |
| Startup, recovery, scheduling | 3–5 h |
| Backlight integration and testing | 3–8 h |
| Enclosure prototype and assembly | 5–10 h |
| Final tests and fixes | 4–6 h |
| **Total** | **38–68 h** |

The working planning target is 42–56 hours. Range is wide because hardware integration is not validated.

## Confidence and risks

**High confidence with AI:** React scaffolding, gallery UI, basic upload flows, tests/docs.

**Medium confidence:** backend integration, kiosk setup, offline sync, startup/recovery.

**Highest risk:** sourcing a suitable display quickly, proving real backlight-off behavior, enclosure fabrication/finish, and power/thermal stability.

## Delivery tiers

### Tier A — must work by day 7
Mobile contribution app; image upload with crop (drawings as photos of paper); shared gallery; automatic rotation; Pi playback; local cache/offline playback; genuine backlight-off if a validated display/control path is available; safe functional enclosure even if finish is temporary.

### Tier B — desirable
In-app freehand drawing editor (**first improvement after delivery**, owner decision 2026-12-16); refined visual design, polished transitions/cadence, cleaner enclosure, better diagnostics.

### Tier C — later
Pixel-art editor, "Agora na galeria" now-playing screen (only after agreeing with the person who keeps the device; no screen on/off state), collections, advanced animation, sophisticated playlist scheduling, remote device administration.

## Schedule protection

1. Validate Pi and display early, before most app work.
2. Do not design enclosure around an unselected display.
3. Avoid early UI polish.
4. Keep player independent from sync.
5. If finish threatens deadline, deliver safe functional prototype and improve case later.
6. If real backlight control cannot be validated, black pixels do not satisfy the requirement; reassess display/control with owner.

## Definition of done

- [ ] Contributions can be added from a phone.
- [ ] Gallery persists remotely.
- [ ] A photo of a paper drawing can be uploaded and displayed.
- [ ] Pi launches player on boot.
- [ ] Cached gallery plays offline.
- [ ] New contributions sync online.
- [ ] Network outage does not stop playback.
- [ ] Backlight truly turns off at night and returns in morning.
- [ ] Extended stability test passes.
- [ ] Enclosure is safe and presentable.
- [ ] Owner can explain main components and flow.
