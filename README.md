# Shared Art Gallery

A small, autonomous, shared digital art gallery designed as a decorative object for a bedroom.

The device displays a curated, rotating collection of photographs, illustrations, freehand drawings, handwritten notes-as-art, and pixel art contributed through a mobile-friendly web application. It is intentionally **not** a messaging device, notification terminal, clock, or interactive assistant.

> Project status: discovery and hardware validation. Product direction is established; the display is not yet selected (see [ADR-005](docs/decisions/ADR-005-display-selection.md)) and several implementation choices remain open. No code yet.

## Start here (especially for Claude Code)

Before changing code or proposing implementation, read these files in order:

1. [Claude Code operating guide](CLAUDE.md)
2. [Project brief](docs/PRODUCT_BRIEF.md)
3. [Requirements](docs/REQUIREMENTS.md)
4. [Decision log](docs/decisions/README.md)
5. [Architecture](docs/ARCHITECTURE.md)
6. [Hardware](docs/HARDWARE.md)
7. [Roadmap](docs/ROADMAP.md)
8. [Learning guide](docs/LEARNING_GUIDE.md)

## Collaboration principles

This project may be developed with Claude Code and reviewed with ChatGPT, Gemini, and other tools when useful. No model is automatically authoritative. This repository is the shared source of project context; the owner remains the decision-maker.

- Distinguish confirmed decisions, working hypotheses, and open questions.
- Do not silently turn a suggestion into a decision.
- Cite external research and separate verified facts from recommendations.
- Verify hardware claims against the exact manufacturer's documentation or actual tests.
- Prefer the smallest reliable solution that meets the intended experience.

## Learning-first development

AI assistance is welcome, but generated code must remain understandable to the project owner. For each meaningful task, explain the problem, approach, files changed, key concepts, how to run and verify the result, and what remains untested. Do not dump unexplained code.

## Current target

Build a working, presentable MVP in stages, with intensive AI-assisted development. The original seven-day estimate is no longer a hard deadline. Software work proceeds on a TV while the display ships. The exact display/backlight behavior and the physical enclosure are the largest schedule risks. See [roadmap](docs/ROADMAP.md).

## Conventions

- Language: everything committed to this repository (documentation, ADRs, source code, identifiers, branches, and commit messages) is written in English.
- Architectural decisions: ADR-style records in `docs/decisions/`.
- Never commit secrets or credentials (including Wi-Fi credentials), private gallery content, or the real names of the people involved. This repository is public.
