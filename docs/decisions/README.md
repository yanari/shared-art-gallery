# Decision Register

Records decisions that shape product behavior, architecture, or hardware. A meaningful ADR includes status/date, context, decision, consequences/trade-offs, alternatives, and validation still required.

Statuses: **DECIDED** (explicitly accepted), **PROPOSED** (awaiting owner), **SUPERSEDED** (replaced by later record), **OPEN** (not decided), **WORKING HYPOTHESIS** (leading direction, not validated).

AI suggestions are not accepted decisions until the owner explicitly agrees.

| ADR | Topic | Status |
|---|---|---|
| [ADR-001](ADR-001-product-concept.md) | Passive shared art gallery | DECIDED |
| [ADR-002](ADR-002-raspberry-pi-first-mvp.md) | Pi 3B and HDMI display direction | WORKING HYPOTHESIS |
| [ADR-003](ADR-003-night-mode.md) | Backlight off while Pi remains on | DECIDED behavior; implementation OPEN |
| [ADR-004](ADR-004-learning-and-multi-model-workflow.md) | Learning-first, multi-model collaboration | DECIDED |
| [ADR-005](ADR-005-display-selection.md) | Display selection criteria and candidates | OPEN (criteria PROPOSED) |
| [ADR-006](ADR-006-image-asset-normalization.md) | Image asset normalization for playback | PROPOSED |
| [ADR-007](ADR-007-device-provisioning-and-delivery.md) | Device provisioning and delivery | DECIDED (preconfigured network); checklist PROPOSED |
| [ADR-008](ADR-008-time-synchronization.md) | Time synchronization without an RTC | DECIDED (no RTC); behavior PROPOSED |

## Decided since the initial baseline

- 2026-12-17: All repository content is in English.
- 2026-12-17: Night schedule: backlight off at 00:00 and on at 08:30 local time, configurable (see `REQUIREMENTS.md`, FR-08).
- 2026-12-17: Touch input is not required; touch is not a purchase criterion.
- 2026-12-17: The delivery date is flexible; the seven-day estimate is no longer a hard deadline.

## Open decisions

- Exact display model (ADR-005): 7-inch preferred, 6-inch acceptable, horizontal.
- Backlight control mechanism, validated on the selected display.
- Backend provider: Supabase leads in both reviews; owner decision pending.
- Authentication and access model, including the device's own credential.
- Sync runtime (Node.js or Python).
- Playlist ordering and cadence.
- Player supervision: systemd restart-on-failure is agreed; a scheduled nightly player restart is disputed between the reviews.
- Enclosure design and fabrication method.
