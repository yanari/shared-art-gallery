# ADR-003: Disable LCD Backlight at Night While Keeping the Pi Powered

- **Status:** DECIDED behavior; control implementation OPEN
- **Date:** 2026-12-16

## Context

The display will live in a bedroom. A dark image may still leave an LCD visibly glowing because its backlight remains on.

## Decision

During daytime, the display is illuminated and gallery rotates while sync/cache maintenance run. At night, LCD backlight is fully turned off. Raspberry Pi remains powered and may continue synchronization/maintenance. In the morning, the backlight turns on automatically.

## Consequences

The selected display must expose a supported backlight control path, or a safe external control must be designed and validated. Showing a black image does not satisfy this requirement. Backlight control must be independent of Pi power. Exact schedule and mechanism remain OPEN.

## Safety and validation

Do not assume HDMI controls the backlight. Do not connect GPIO or a relay to unidentified pins. Verify exact documentation, voltage/current requirements, and actual off/on behavior before enclosure integration.
