# Hardware Inventory and Validation

**Status:** Preliminary. Identify exact parts before ordering or wiring.

## Known equipment

| Component | Status | Notes |
|---|---|---|
| Raspberry Pi 3B | Owned | Leading compute candidate. Full-size HDMI; 2.4 GHz Wi-Fi. Verify board revision and power supply. |
| ESP8266 NodeMCU | Owned | Not the leading controller for the full-colour 6–7 inch HDMI gallery. |
| 2.8-inch TFT LCD Shield | Owned | Controller/interface unknown; possibly useful for a small prototype. |
| RFID RC522 + key fob | Owned | Not part of product direction; do not integrate. |
| 4-channel relay module | Owned | No planned use. Do not assume it is appropriate for backlight control. |
| Breadboard and jumper wires | Owned | Low-voltage prototyping only after pinout and electrical requirements are confirmed. |
| Other miscellaneous parts | Unknown | Inventory only when relevant. |

No Arduino board has been confirmed.

## Display direction

**DECIDED ([ADR-005](decisions/ADR-005-touch-display-2-dsi.md)):** Raspberry Pi Touch Display 2, 7", DSI, rotated to 1280×720 landscape, powered from the Pi's GPIO 5 V. The 6-inch option and HDMI displays are no longer candidates. Real backlight-off behavior is still unvalidated and must be tested on arrival, before cutting the enclosure.

## Critical backlight requirement

Night mode requires LCD backlight fully off while Pi remains powered.

- A black frame darkens image pixels but does not necessarily disable the backlight.
- HDMI does not guarantee software access to brightness/backlight control.
- Control varies by display/controller board; some expose a documented interface, others need a separate driver or modification.

Before selecting a display: read exact manufacturer manual/schematic; identify control method; confirm independence from Pi power; check automation feasibility; test real off/on behavior. Never connect GPIO/relay to an unknown pin. Determine voltage, current, polarity, and isolation requirements first.

## Raspberry Pi considerations

Test Pi on an existing TV/monitor before buying a display. Confirm power, boot, Wi-Fi at destination, and player performance. Provide ventilation. Consider safe shutdown or filesystem protection for SD-card integrity.

## Enclosure constraints

Do not finalize dimensions until display measurements/mounting holes, Pi and connector access, power/HDMI cable routing, backlight-control components, ventilation, and service access are known.

Soft Box, Prism, Retro TV, and Pixel Glass remain design directions. Retro TV + Soft Box may provide useful internal volume, but no form is final.

## Validation checklist

- [ ] Identify exact Pi model/revision.
- [ ] Test Pi boot and HDMI output.
- [ ] Test Wi-Fi at intended location.
- [x] Choose display (Touch Display 2, ADR-005).
- [ ] Verify manufacturer backlight-control documentation.
- [ ] Test backlight off/on while Pi stays powered.
- [ ] Check brightness/viewing angles at about 2 m.
- [ ] Measure all physical parts before enclosure design.
- [ ] Validate power, thermal behavior, and cable strain relief.
