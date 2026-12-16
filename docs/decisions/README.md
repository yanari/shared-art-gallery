# Decision Register

Records decisions that shape product behavior, architecture, or hardware. A meaningful ADR includes status/date, context, decision, consequences/trade-offs, alternatives, and validation still required.

Statuses: **DECIDED** (explicitly accepted), **PROPOSED** (awaiting owner), **SUPERSEDED** (replaced by later record), **OPEN** (not decided), **WORKING HYPOTHESIS** (leading direction, not validated).

AI suggestions are not accepted decisions until the owner explicitly agrees.

| ADR | Topic | Status |
|---|---|---|
| [ADR-001](ADR-001-product-concept.md) | Passive shared art gallery | DECIDED |
| [ADR-002](ADR-002-raspberry-pi-first-mvp.md) | Pi 3B and HDMI display direction | Display part SUPERSEDED by ADR-005; Pi 3B WORKING HYPOTHESIS |
| [ADR-003](ADR-003-night-mode.md) | Backlight off while Pi remains on | DECIDED behavior; implementation OPEN |
| [ADR-004](ADR-004-learning-and-multi-model-workflow.md) | Learning-first, multi-model collaboration | DECIDED |
| [ADR-005](ADR-005-touch-display-2-dsi.md) | Touch Display 2 (DSI, 1280×720 paisagem) como tela | DECIDED; hardware validation pending |
| [ADR-006](ADR-006-image-pipeline.md) | Original reduzido, recorte normalizado e versão derivada para a tela | DECIDED |

## Open decisions

- Backlight control mechanism (software path on Touch Display 2 to be validated; see ADR-005) and schedule.
- Backend provider.
- Authentication/access model.
- Sync runtime.
- Playlist ordering and cadence.
- Enclosure design and fabrication method.
