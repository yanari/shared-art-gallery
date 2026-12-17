# ADR-006: Image Asset Normalization

- **Status:** PROPOSED (recommended by both reviews; awaiting owner acceptance)
- **Date:** 2026-12-17
- **Related:** [ADR-002](ADR-002-raspberry-pi-first-mvp.md), [ADR-005](ADR-005-display-selection.md)

## Context

The player runs Chromium on a Raspberry Pi 3B with 1 GB of RAM. Phone photos are often 12 MP or more. A decoded 12 MP RGBA bitmap takes about 48 MB of memory no matter how small the JPEG file is. If the player loads originals, memory use becomes unpredictable and long-running playback is at risk. `ARCHITECTURE.md` previously said assets are prepared for the target screen "where practical".

## Decision (proposed)

Every contribution gets a **display rendition** before it is stored for playback, produced in the contribution app (client side, Canvas API):

| Content | Rendition |
|---|---|
| Photographs | JPEG, fitted within the display resolution |
| Illustrations | JPEG, or PNG when transparency matters |
| Freehand drawings | PNG |
| Pixel art | PNG at its native size; scaled up in the player with nearest-neighbor rendering (`image-rendering: pixelated`) so pixels stay crisp |

Rules:

- Fit within the selected display's resolution (1024×600 for the leading candidate; see ADR-005). Preserve the aspect ratio. **No automatic cropping.**
- The player shows every item with `object-fit: contain` on a neutral background (letterboxing), with discreet transitions and no aggressive automatic zoom.
- The player never loads originals.
- Keep originals in remote storage only if a concrete need appears (OPEN).

## Consequences

- Player memory use is predictable and independent of what phones produce.
- Upload size and sync time drop.
- The target resolution is a parameter tied to the display chosen in ADR-005.
- Vertical, square and horizontal images all display without unexpected crops.

## Alternatives

- Resize on the backend: adds server-side processing to a project that otherwise needs none.
- Resize on the Pi during sync: moves CPU and memory load onto the weakest device.
- Load originals in the player: rejected for memory reasons.

## Validation required

- A soak test with representative content (large photos, drawings, pixel art) on the Pi 3B, watching memory use over several hours.
- A visual check of each content type at about 2 m.
