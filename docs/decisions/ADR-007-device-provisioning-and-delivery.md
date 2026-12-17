# ADR-007: Device Provisioning and Delivery

- **Status:** DECIDED (preconfigured network; no setup interface in the MVP). Delivery checklist PROPOSED.
- **Date:** 2026-12-17
- **Related:** [ADR-001](ADR-001-product-concept.md), [ADR-008](ADR-008-time-synchronization.md)

## Context

The device will live in the recipient's home, on a network other than the owner's. The recipient should not need to configure anything. The owner has the destination network name and password.

## Decision

- The destination Wi-Fi network is configured on the device before delivery, alongside the owner's own network used during development. The device joins whichever known network is in range.
- Network credentials exist only on the device (NetworkManager connection profiles). They are never committed to git, written into the web app, or stored in the backend.
- No captive portal, hotspot setup flow or network UI in the MVP.
- The device ships with a curated initial gallery and works as soon as it is plugged in. The recipient does not install apps, create accounts, connect a keyboard, open a terminal, or need to understand synchronization.

## Known constraints

- The Raspberry Pi 3B radio supports 2.4 GHz only. The destination router must offer 2.4 GHz. Most dual-band home routers do, either as a separate network name or combined under one name. Still to confirm on site.
- Raspberry Pi Wi-Fi chips have a poor track record with WPA3. The destination network should use WPA2 or WPA2/WPA3 mixed mode, not WPA3-only. Still to confirm.
- Wi-Fi signal strength at the final location can only be checked on site. The Pi's antenna is weaker than a phone's.

## Delivery checklist (proposed)

1. **Rehearsal at home:** create a phone hotspot with the destination network's exact name and password (2.4 GHz, WPA2). The device should join it automatically, which confirms the profile has no typos.
2. **On-site test** (the bare board is enough, before the enclosure exists): plug it in at the final location and confirm it connects and syncs.
3. Reboot and confirm automatic reconnection.
4. Unplug the router and confirm the gallery keeps playing from the cache.
5. Restore the router and confirm synchronization resumes.

## Fallbacks (OPEN)

- If the router is WPA3-only or 5 GHz-only: switch it to mixed or dual-band mode, or add a USB Wi-Fi adapter with in-kernel Linux support.
- If the network changes after delivery: a documented recovery procedure (temporary SSH or a USB keyboard), performed by the owner.

## Open questions

- An optional device heartbeat (for example, a "last synced" timestamp written by the sync service) would let the owner confirm the device is online after delivery. It would also generate the regular database activity that keeps a free-plan Supabase project from pausing. PROPOSED, not accepted; check against the "no remote monitoring" constraint in `CLAUDE.md`.
