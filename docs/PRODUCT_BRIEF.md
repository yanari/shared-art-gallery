# Product Brief — Shared Art Gallery

**Status:** Product direction DECIDED; implementation details remain open.

## 1. Summary

A small custom-built digital display for a bedroom. It acts as a shared, continuously available art gallery for two people. Both can contribute visual content through a mobile-friendly web application. The physical device autonomously rotates through the shared collection as a quiet decorative object.

The product should feel personal and intentional, not like a generic tablet, notification terminal, or productivity gadget.

## 2. Experience and purpose

The display makes shared visual creations present in a physical space. It should be enjoyable to look at without requiring interaction. It must remain useful even if contributions are occasional or mostly come from one person; there is no daily creation obligation. The initial gallery should be curated and populated before delivery.

## 3. Content

Supported content: photographs, conventional illustrations and images, freehand drawings, handwritten phrases and doodles, and pixel art. Pixel art is an artistic format, not a hardware constraint. Conventional photos and illustrations are first-class content.

## 4. Interaction model

- Both contributors can access a mobile-friendly web app.
- Contributions enter a shared collection.
- The physical display rotates through the collection automatically.
- Playback should be calm rather than a rapid slideshow.
- The device should require little or no physical interaction and no routine maintenance by the recipient.
- Touch input is not required (owner, 2026-12-17). Proposed: if the selected display has touch, disable it in the MVP (FR-15).
- Exact rotation cadence, ordering, and prioritization of new contributions remain open.

## 5. Physical context

- Relatively small bedroom; device may sit near a television or on a desk among decorative objects.
- Approximate viewing distance from bed: 2 metres.
- Horizontal orientation is acceptable.
- 7-inch display currently leads; 6 inches remains worth comparing.
- The object should have its own visual identity and considered finish, not look like a bare tablet on a stand.

## 6. Industrial design exploration

Four visual directions remain candidates:
- **Soft Box:** rounded, warm, contemporary body; cream, off-white, or pastel palette.
- **Prism:** transparent acrylic and visual depth, with electronics carefully concealed.
- **Retro TV:** nostalgic, playful enclosure with depth to hide electronics and cables.
- **Pixel Glass:** translucent, minimal, contemporary interpretation.

A Retro TV + Soft Box hybrid may be practical, but no enclosure direction is final. Dimensions must follow the chosen display and electronics.

## 7. Autonomy and offline behavior

The device synchronizes new contributions when connected, caches synchronized content locally, and continues playing cached content offline. Player and synchronization process should be separate responsibilities. Wi-Fi recovery and automatic startup must be considered.

## 8. Day and night behavior

**DECIDED intended behavior:**
- Day: display/backlight on, gallery playing, synchronization and cache maintenance active.
- Night: LCD backlight fully off; Raspberry Pi remains powered and may continue synchronization/maintenance.
- Morning: backlight returns automatically.

A black image is insufficient because an LCD backlight may still glow. The selected display must support actual backlight-off behavior via documented control or a validated external circuit.

**DECIDED schedule (2026-12-17):** backlight off at 00:00 and on at 08:30 local time, configurable. During the day the display stays on whether or not anyone is home. The control method remains OPEN (ADR-005).

## 9. Non-goals

Not a chat, instant messaging device, notification terminal, smart clock/weather station, voice-message device, RFID/NFC object, tap-to-reveal interface, or social network with likes/comments.

## 10. Success criteria

1. Add visual content from a phone without friction.
2. Display shared collection automatically.
3. Previously synchronized content remains available offline.
4. Device operates autonomously after power-up.
5. Backlight fully turns off at night while Pi stays powered.
6. Physical object feels intentional and suitable for the room.
7. Owner can explain main system components and their behavior.
