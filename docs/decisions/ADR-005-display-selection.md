# ADR-005: Display Selection Criteria and Candidates

- **Status:** OPEN (selection criteria PROPOSED; no display selected)
- **Date:** 2026-12-17
- **Related:** [ADR-002](ADR-002-raspberry-pi-first-mvp.md), [ADR-003](ADR-003-night-mode.md)

## Context

ADR-003 makes a real backlight-off at night a DECIDED behavior. ADR-002 named an HDMI display as the leading direction, but HDMI is a video interface: it does not guarantee any software access to the backlight. The display choice must therefore be driven by the backlight requirement first.

Owner inputs (2026-12-17):

- Touch input is not required. A display without touch is preferred only if it is cheaper and has the same relevant capabilities.
- 7 inches is preferred; 6 inches is acceptable.
- Horizontal orientation.
- The delivery date is flexible, so the display can be validated before the enclosure is designed.

Two external reviews were supplied by the owner on 2026-12-17 (Claude and ChatGPT). Their agreements and disagreements are recorded below.

## Proposed selection criteria

A display is eligible only if all of these hold:

1. **Software backlight control is documented** for Raspberry Pi OS on the exact model, for example a kernel backlight device under `/sys/class/backlight/`. A physical switch, a GUI-only tool or an undocumented solder modification does not qualify.
2. **Raspberry Pi 3B support is documented** by the manufacturer.
3. IPS panel (or equivalent viewing angles), at least 800×480, usable horizontally.
4. It can be bought from a seller with a return policy, at a price and lead time the owner accepts.

If the display has touch, touch is disabled in the MVP (`disable_touchscreen=1` on Waveshare DSI panels).

No display becomes DECIDED until the backlight validation in [HARDWARE.md](../HARDWARE.md#backlight-validation-procedure) passes on the actual unit.

## Candidates

| Display | Key facts (from manufacturer docs unless noted) | Eligibility |
|---|---|---|
| **Waveshare 7inch DSI LCD (C)**, SKU 20429 | IPS, 1024×600, DSI, capacitive touch. The wiki lists Pi 3B and has Pi 3B wiring instructions; store pages list only Pi 4B/3B+/3A+ (discrepancy noted). On Trixie/Bookworm, setup is `dtoverlay=vc4-kms-v3d` plus `dtoverlay=vc4-kms-dsi-waveshare-panel,7_0_inchC,i2c1`; the driver install script on the wiki applies to Buster/Bullseye only. Brightness via `/sys/class/backlight/*/brightness` (0–255; "0 means the darkest backlight"). About 500 mA with the backlight on, about 100 mA with it off. Mounts on the back of the display; a 4-pin cable carries 5 V and I2C1. | **Eligible. Leading candidate.** |
| **Raspberry Pi Touch Display 2 (7")** | 720×1280, native portrait (1280×720 when rotated), DSI, powered from the Pi GPIO, compatible with Pi 1B+ and later. The official docs show brightness control only; an onboard MCU manages power and backlight over I2C. In Brazilian retail stock on 2026-12-17. | **Eligible. Fallback** (needs rotation; backlight-off equally unproven). |
| **Waveshare 7inch DSI LCD (B)** | IPS, 800×480, DSI, capacitive touch, Pi 3B listed, software brightness control. | **Eligible.** Lower resolution; consider only if clearly cheaper or available. |
| **Waveshare 7inch DPI LCD**, SKU 12885 | IPS, 1024×600, **no touch**, driven through the 40-pin GPIO (DPI). Its FAQ says it does not support PWM brightness adjustment; the backlight is a physical switch. No software backlight-off is documented. | **Not eligible** (criterion 1) unless a documented software control path is found. |
| **Waveshare 7inch HDMI LCD (C)** | IPS, 1024×600, HDMI. Rev4.1 adds brightness over USB, but the Raspberry Pi tool is a GUI app; physical backlight switch; a PWM input needs removing a 0 Ω resistor. Knock-offs are common. | **Not eligible** until an automatable control path is proven. |
| Generic 7" HDMI 1024×600 panels | Controller and backlight circuit unidentified. | **Not eligible.** |
| Waveshare 7-DSI-TOUCH-C, SKU 33259 | Looks similar to the DSI LCD (C), but its wiki says Pi 5 / CM5 only. | **REJECTED** (incompatible with Pi 3B). |
| Waveshare 6.25inch DSI LCD (B) | 720×1560, native portrait, touch. | Not preferred (proportion is poor for a horizontal gallery). |

Sources: Waveshare wiki pages for each model ([7inch DSI LCD (C)](https://www.waveshare.com/wiki/7inch_DSI_LCD_%28C%29), [7inch DPI LCD](https://www.waveshare.com/wiki/7inch_DPI_LCD), [7inch HDMI LCD (C)](https://www.waveshare.com/wiki/7inch_HDMI_LCD_%28C%29), [7-DSI-TOUCH-C](https://www.waveshare.com/wiki/7-DSI-TOUCH-C), [7inch DSI LCD (B)](https://www.waveshare.com/wiki/7inch_DSI_LCD_%28B%29)) and the [Raspberry Pi Touch Display 2 documentation](https://www.raspberrypi.com/documentation/accessories/touch-display-2.html), read on 2026-12-16/17. Re-check before ordering; vendor pages change.

## Review agreements and disagreements

Both reviews agree:

- Keep the Raspberry Pi 3B.
- HDMI is not a guarantee of backlight control.
- No display is approved before a physical test.
- Do not buy generic HDMI panels or improvise relay/transistor backlight control without the panel's schematic.

Disagreements to resolve:

- **DPI LCD as first choice.** ChatGPT ranked it first on cost (about half the price of the DSI LCD (C)). Claude found that the manufacturer documents no software backlight control for it, which fails criterion 1. Status: OPEN until someone finds a documented control path.
- **DSI LCD (C) installation.** ChatGPT read the wiki as requiring a driver install on Trixie/Bookworm. The current wiki separates the procedures: two `config.txt` lines for Trixie/Bookworm, and the driver script for Buster/Bullseye. Verify on the actual unit.
- **Pi 3B confirmation.** ChatGPT suggested asking Waveshare for written confirmation. Claude considers the wiki's Pi 3B section plus the overlay in the official Raspberry Pi firmware sufficient, and proposes mitigating the residual risk by buying from a seller that accepts returns. Owner to decide.

## Consequences

- If accepted, these criteria replace the "HDMI preferred" direction in ADR-002 with "software-controllable backlight first", which in practice favors DSI panels. ADR-002 itself stays unchanged until a display is selected.
- The enclosure design waits for the selected display's measured dimensions.
- The backlight-off result decides the display. If no eligible display passes, the owner reassesses with the panel's electrical documentation in hand.

## Open questions

- Which eligible display can be bought, at what final price (including import taxes, if imported) and lead time?
- Owner idea (2026-12-17), OPEN: on a touch display, swipe to the next/previous image. Not part of the MVP; it would need discussion against ADR-001's passive model.
