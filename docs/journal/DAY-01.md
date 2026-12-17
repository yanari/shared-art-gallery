# Project Journal — Day 01: First Review Round

- **Date:** 2026-12-17
- **Phase:** Review of the discovery baseline; no code yet

## What happened

- Claude reviewed the repository. The owner then gave ChatGPT a review prompt containing Claude's notes and a full repository snapshot. ChatGPT produced a review and a follow-up decision quiz, which the owner answered.
- The findings were reconciled into ADR-005 to ADR-008 and the related documents. Disagreements between the reviews are recorded rather than averaged (see ADR-005 and `decisions/README.md`).

## Owner decisions

- All repository content is in English.
- Night schedule: backlight off at 00:00, on at 08:30 local time, configurable. Daytime stays on.
- No RTC in the MVP; the schedule may wait for internet time after a power cut.
- The destination Wi-Fi network is preconfigured (credentials kept only on the device).
- The delivery date is flexible.
- Touch is not required; a display without touch is preferred only if cheaper and equally capable.
- A 6-inch display is acceptable; 7 inches is preferred; horizontal orientation.
- A power supply and a microSD card must be bought.

## Main open items

- Display selection (ADR-005). Leading candidate: Waveshare 7inch DSI LCD (C), not yet confirmed in Brazilian stock. Fallback: Raspberry Pi Touch Display 2. The DPI LCD is excluded unless a documented software backlight control is found.
- Backend provider and access model (Supabase leads).
- Whether to restart the player nightly.
- Whether to accept ADR-006 (image normalization) and the ADR-007 delivery checklist.

## Next actions

1. Buy the official 12.5 W micro-USB power supply and a 32 GB A1 microSD.
2. Boot the Pi on a TV and confirm stable power and a Chromium kiosk.
3. Choose and order the display against the ADR-005 criteria.
4. Confirm the destination network offers 2.4 GHz and is not WPA3-only.
