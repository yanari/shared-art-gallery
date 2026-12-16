# ADR-002: Raspberry Pi 3B as Leading MVP Platform

- **Status:** SUPERSEDED in part by [ADR-005](ADR-005-touch-display-2-dsi.md) (display choice). Raspberry Pi 3B remains the WORKING HYPOTHESIS platform.
- **Date:** 2026-12-16

## Context

The owner has strong web-development experience and less experience with embedded display programming. The product needs a full-colour screen for photos, illustrations, and drawings, plus local caching and autonomous playback. Existing equipment includes a Raspberry Pi 3B and ESP8266 NodeMCU; a 2.8-inch TFT shield exists but its exact controller/interface is unknown.

## Current direction

Use Raspberry Pi 3B as the leading compute candidate, paired with a colour IPS HDMI display. Seven inches currently leads, while 6 inches remains worth comparing. Chromium kiosk and a small sync process are candidate implementation choices.

## Rationale

This reuses existing hardware, supports familiar web technologies, simplifies initial display integration through HDMI, and offers Linux filesystem/network/process capabilities. Separating sync from playback supports offline use.

## Risks/consequences

Pi 3B resources and 2.4 GHz Wi-Fi are limited. It needs suitable stable power and ventilation. SD-card corruption and recovery need consideration. HDMI does not guarantee software backlight control. Exact screen must be validated before enclosure design.

## Alternatives

ESP32/ESP8266 as main platform is not preferred for this first full-colour web-oriented MVP. LED matrix/HUB75 is not the leading direction because photographs and conventional illustrations are important content.

## Validation required

Test boot/HDMI, performance at target resolution, Wi-Fi at intended location, display availability/documentation, and actual backlight-off while Pi remains powered. Supersede this ADR if tests justify a different platform.
