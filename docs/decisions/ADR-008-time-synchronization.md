# ADR-008: Time Synchronization Without an RTC

- **Status:** DECIDED (no RTC module in the MVP). Behavior with an unsynchronized clock PROPOSED.
- **Date:** 2026-12-17
- **Related:** [ADR-003](ADR-003-night-mode.md)

## Context

The night schedule (ADR-003) depends on the system clock. The Raspberry Pi 3B has no battery-backed real-time clock, so after a power cut the time is only reliable once it has been synchronized over the internet (NTP). The owner decided that the schedule does not need to hold after a prolonged power cut without internet; what matters is that the screen does not stay lit at night in normal operation.

## Decision

- No RTC module (for example a DS3231) in the MVP.
- Rely on NTP time synchronization (`systemd-timesyncd` on Raspberry Pi OS).

## Proposed behavior with an unsynchronized clock

- At boot, check whether the clock is synchronized (for example `timedatectl show -p NTPSynchronized --value`).
- Until it is, keep the player running and do not apply a night-mode transition based on that clock.
- Once it is synchronized, apply the schedule normally.

## Consequences

- In the rare case of power returning at night with no internet, the screen may stay lit until time sync succeeds. Accepted for the MVP: the router usually comes back with the power.
- An RTC can be added later if this proves to be a real problem.

## Validation required

- Boot with the network disconnected and confirm that no night-mode transition happens on an unsynchronized clock.
- Reconnect and confirm the schedule takes effect.
