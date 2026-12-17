# Hardware Inventory and Validation

**Status:** Preliminary, updated 2026-12-17. Identify exact parts before ordering or wiring.

## Known equipment

| Component | Status | Notes |
|---|---|---|
| Raspberry Pi 3B | Owned | Leading compute candidate. Full-size HDMI; Wi-Fi is 2.4 GHz only. Verify board revision. |
| ESP8266 NodeMCU | Owned | Not the leading controller for a full-colour 6–7 inch gallery. |
| 2.8-inch TFT LCD Shield | Owned | Controller/interface unknown; possibly useful for a small prototype. |
| RFID RC522 + key fob | Owned | Not part of product direction; do not integrate. |
| 4-channel relay module | Owned | No planned use. Do not assume it is appropriate for backlight control. |
| Breadboard and jumper wires | Owned | Low-voltage prototyping only after pinout and electrical requirements are confirmed. |
| Other miscellaneous parts | Unknown | Inventory only when relevant. |

No Arduino board has been confirmed.

## Required, not yet owned

| Component | Notes |
|---|---|
| Official Raspberry Pi 12.5 W micro-USB power supply (5.1 V / 2.5 A) | Needed regardless of the display. Avoid generic supplies without a reliable current and regulation spec. A DSI display powered from the Pi adds about 0.5 A, so undervoltage must be checked under the combined load. |
| 32 GB microSD, A1, reputable brand (for example SanDisk Ultra or Kingston Canvas Select Plus) | Needed regardless of the display. High-endurance cards are optional for the MVP. |
| Display | See ADR-005. Do not order before the selection criteria are met. |

Buy after the display is chosen: any cable, adapter, or extra power wiring specific to it.

Do not buy now: an RTC module (ADR-008), relays or transistors for the backlight, generic HDMI panels, the final enclosure, or heatsinks before a thermal test.

## Display direction

See [ADR-005](decisions/ADR-005-display-selection.md). The "HDMI preferred" direction from ADR-002 has been reopened: the first criterion is now **documented software backlight control** on the exact model. Other criteria: 7 inches preferred (6 acceptable), horizontal, IPS, at least 800×480 (1024×600 desirable). Touch is not required; if present, the proposal is to disable it in the MVP (FR-15).

Do not order based on size or resolution alone.

## Critical backlight requirement

Night mode requires LCD backlight fully off while Pi remains powered.

- A black frame darkens image pixels but does not necessarily disable the backlight.
- HDMI does not guarantee software access to brightness/backlight control.
- Control varies by display/controller board; some expose a documented interface, others need a separate driver or modification.

Before selecting a display: read exact manufacturer manual/schematic; identify control method; confirm independence from Pi power; check automation feasibility; test real off/on behavior. Never connect GPIO/relay to an unknown pin. Determine voltage, current, polarity, and isolation requirements first.

## Backlight validation procedure

Run this on the actual unit before any enclosure work.

1. **Baseline.** Boot the Pi with the display working. Show a full white image, then a full black image. In a completely dark room, look at the panel and take a phone photo of each state from a fixed position.
2. **Inspect the backlight device.**
   ```bash
   ls -la /sys/class/backlight/
   cat /sys/class/backlight/*/brightness
   cat /sys/class/backlight/*/max_brightness
   ```
3. **Turn it off and on.**
   ```bash
   echo 0 | sudo tee /sys/class/backlight/*/brightness
   echo 255 | sudo tee /sys/class/backlight/*/brightness
   ```
   (Use the actual `max_brightness` value. Check whether a `bl_power` file exists too.)
4. **Compare in the dark.** The "off" state must be visibly different from the black image, by eye and in the photo. Black pixels may glow; "off" must not.
5. **Optional current check.** With a USB power meter between the supply and the Pi, the manufacturer's figures for the Waveshare DSI LCD (C) predict a drop from about 500 mA to about 100 mA on the display. A drop supports the result but does not prove it on its own.
6. **Robustness.** While the backlight is off: the Pi stays reachable over SSH and sync keeps working. Run five consecutive off/on cycles. Reboot and confirm the schedule resumes.

`wlr-randr --output <name> --off` disables a video output; on its own, it does not prove the backlight circuit is off.

## Raspberry Pi considerations

- Test the Pi on an existing TV/monitor over HDMI before the display arrives: power, boot, and player performance.
- Wi-Fi: 2.4 GHz only. Raspberry Pi Wi-Fi chips have a poor WPA3 track record, so prefer WPA2 or WPA2/WPA3 mixed networks. See ADR-007 for provisioning.
- Thermal: run at least two hours with Chromium, the display on, and occasional sync, inside the enclosure or an equivalent space, and record:
  ```bash
  vcgencmd measure_temp
  vcgencmd get_throttled
  ```
- SD-card integrity: write files atomically (write to a temporary file, then rename), keep logs bounded, and avoid frequent writes. A read-only root filesystem is deferred until after the MVP.

## Enclosure constraints

Do not finalize dimensions until display measurements/mounting holes, Pi and connector access, power/display cable routing, backlight-control components, ventilation, and service access are known.

Soft Box, Prism, Retro TV, and Pixel Glass remain design directions. Retro TV + Soft Box may provide useful internal volume, but no form is final.

## Validation checklist

- [ ] Identify exact Pi model/revision.
- [ ] Buy and test the official power supply and microSD.
- [ ] Test Pi boot and HDMI output on a TV/monitor.
- [ ] Select a display that meets the ADR-005 criteria.
- [ ] Pass the backlight validation procedure above.
- [ ] Check brightness/viewing angles and legibility at about 2 m (photo, small-detail illustration, drawing, handwriting, light and dark backgrounds).
- [ ] Check for undervoltage with the display connected (`vcgencmd get_throttled`).
- [ ] Run the thermal test.
- [ ] Test Wi-Fi at the intended location (ADR-007).
- [ ] Measure all physical parts before enclosure design.
- [ ] Validate cable strain relief.
