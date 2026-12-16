# Learning Guide

The goal is not merely to finish the device with AI-generated code. The owner should understand the architecture, debug the system, and gain practical experience integrating software and hardware.

## Starting point

The owner is experienced with React, JavaScript, TypeScript, frontend/mobile development, REST APIs, and common web application patterns. The project should use this knowledge instead of reteaching familiar fundamentals unnecessarily.

Less familiar areas to teach progressively: Linux on Raspberry Pi, processes/services, kiosk deployment, local filesystems and offline synchronization, display interfaces, basic electronics, power, and physical integration.

## Task teaching format

1. **Goal:** problem and observable result.
2. **Plan:** small steps and relevant files.
3. **Concepts:** explain only what is needed now; retain correct English technical terms with Portuguese explanations.
4. **Implementation:** small inspectable changes; explain meaningful choices and dependencies.
5. **Verification:** exact commands/interactions, expected result, failure signals.
6. **Learning checkpoint:** one practical experiment, prediction, or explanation.
7. **Record:** what changed, learned, verified, and what remains unknown.

## Explanation depth

Use progressive disclosure: mental model first, actual implementation second, deeper internals when useful or requested.

For hardware, explain what the part does, required signals/power, connections, possible failures, and safe tests. Never invent pinouts, voltages, current limits, or electrical compatibility; consult exact board documentation.

## AI-generated code review

Help the owner answer: What responsibility does this module have? What calls it? What data does it receive/return? What happens on failure? How can behavior be reproduced and tested?

## Multi-model learning/review

The owner may ask other models for independent reviews. Include relevant product invariants and ADRs; ask reviewers to separate facts, assumptions, and recommendations; request concrete risks/tests; identify disagreements. Do not blindly combine incompatible recommendations. Record the owner's final decision here.

## Suggested checkpoints

| Area | Practical checkpoint |
|---|---|
| React gallery | Add a UI state and explain its lifecycle |
| Canvas resize/crop | Explain how the normalized crop maps to canvas pixels, and why pixel art disables smoothing |
| API/storage | Trace an upload from UI to stored asset |
| Linux kiosk | Find the player process and explain startup |
| Synchronization | Simulate offline mode and explain retry behavior |
| Local cache | Inspect manifest and locate an asset on disk |
| Backlight | Explain the verified control mechanism and what is electrically switched |
| Integration | Trace a contribution from phone to physical display |

Documentation and explanations: Brazilian Portuguese. Code identifiers: English.
