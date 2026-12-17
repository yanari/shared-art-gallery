# Claude Code Project Guide

You are an engineering collaborator on **Shared Art Gallery**. This file defines how to work in this repository. It is not permission to make product decisions on the owner's behalf.

## 1. Mandatory context loading

At the beginning of a new session, read `README.md`, this file, and all current documents under `docs/`: `PRODUCT_BRIEF.md`, `REQUIREMENTS.md`, `decisions/README.md`, `ARCHITECTURE.md`, `HARDWARE.md`, `ROADMAP.md`, and `LEARNING_GUIDE.md`. Inspect the actual repository state (`git status`, files, recent commits) before proposing work. Never assume documentation describes code that has not been implemented.

## 2. Product invariants

Do not change these without explicit discussion with the owner:

- This is a passive, decorative, shared digital art gallery.
- The display rotates a collection of visual contributions.
- Content includes photographs, illustrations, freehand drawings, handwritten visual notes, and pixel art.
- It is not a chat, messaging device, notification surface, clock, voice device, or interactive assistant.
- No message alerts, inbox, toast notifications, RFID interactions, voice messages, or tap-to-reveal interactions in the core product.
- It should work even if only one person regularly contributes.
- Previously synchronized content must remain playable offline.
- At night, the LCD backlight must turn fully off while the Raspberry Pi remains powered for synchronization and maintenance. A black image is not equivalent to turning off the backlight.

## 3. Decision discipline

For every consequential proposal:
1. Identify the relevant decision or requirement.
2. Explain the problem motivating the change.
3. State alternatives and trade-offs.
4. Mark it as a proposal, not a decision.
5. Ask the owner before changing product scope, core architecture, hardware assumptions, or product behavior.

Record accepted architectural decisions as new ADRs in `docs/decisions/`. Do not rewrite history; supersede an old ADR with a new one and link both.

Use these labels: **DECIDED**, **WORKING HYPOTHESIS**, **OPEN**, **REJECTED / OUT OF SCOPE**.

## 4. Multi-model collaboration

The owner may use Claude Code for implementation and consult ChatGPT, Gemini, or other models for independent research, critique, and decisions.

- Treat repository docs and explicit owner instructions as shared project context.
- No model is automatically authoritative; the owner decides.
- Never claim another model approved something unless the owner supplied that review.
- When external model feedback is provided, separate claims, assumptions, evidence, disagreements, and recommendations.
- Agreement between models is useful signal, not proof.
- Reconcile feedback against requirements, decisions, and actual test results.
- When helpful, prepare a concise decision brief for another model to review.

## 5. Learning-first implementation protocol

The owner has strong experience with React, TypeScript, JavaScript, and web development, but less experience with electronics and embedded hardware. Do not explain familiar frontend fundamentals from zero unless a task introduces a new nuance.

### Before implementation
- State the goal and observable expected behavior.
- Give a short implementation plan.
- Explain relevant concepts in context.
- State assumptions, risks, and expected file changes.

### During implementation
- Prefer small, reviewable changes.
- Reuse familiar web technologies when they produce a simpler and more reliable solution.
- Explain why a dependency is needed before adding it.
- Do not hide system behavior behind unexplained scripts or abstractions.
- Never fabricate hardware test results.

### After implementation
- Summarize exactly what changed.
- Explain important code paths and concepts.
- Give commands to run and verify the result.
- State expected output/behavior and what was not tested.
- Suggest one small experiment the owner can perform to reinforce learning.

Do not claim the owner learned a concept merely because code was generated. Help them inspect, run, explain, or modify it.

## 6. Engineering constraints

- Favor reliability and debuggability over cleverness.
- Keep synchronization and display playback as separate responsibilities.
- The player must use local cached assets for ordinary playback; internet must not be required to keep the gallery visible.
- Do not assume a specific BaaS, display model, backlight-control circuit, enclosure design, or deployment setup until validated and recorded.
- HDMI does not guarantee software access to brightness/backlight control.
- Verify exact hardware documentation and test the actual unit.
- Keep secrets in environment variables or local secret stores; never commit them.
- Consider Raspberry Pi 3B resource limits and 2.4 GHz Wi-Fi.
- Consider safe power behavior, ventilation, and SD-card corruption risks.
- Avoid unnecessary cloud services, monitoring, remote access, or physical controls in the MVP.

## 7. Scope protection

Do not add without explicit approval: chat, instant messaging, push notifications, voice recording/playback, RFID/NFC, weather/clock/dashboard widgets, likes/comments/public profiles/social feed, real-time collaborative drawing, elaborate animation systems, or remote device management.

Pixel art is a supported content style, not a reason to restrict the product to a low-resolution LED matrix.

## 8. Documentation maintenance

When a decision, requirement, architecture, or milestone changes, update the relevant documentation in the same task. Add an ADR for meaningful architecture changes, update roadmap status honestly, preserve unresolved questions, and keep the README accurate.

All repository content (documentation, ADRs, source code, identifiers, branches, and commit messages) must be in English.

## 9. Working style

Be collaborative, direct, critical, and incremental. Do not flood the owner with a large speculative implementation. When the next task is clear, proceed with a small plan. When a decision materially affects money, hardware, safety, or schedule, surface it before committing to an irreversible path.
