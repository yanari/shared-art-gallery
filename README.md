# Shared Art Gallery

A small, autonomous, shared digital art gallery designed as a decorative object for a bedroom.

The device displays a curated, rotating collection of photographs, illustrations, freehand drawings, handwritten notes-as-art, and pixel art contributed through a mobile-friendly web application. It is intentionally **not** a messaging device, notification terminal, clock, or interactive assistant.

> Project status: discovery and hardware validation. Product direction is established; several implementation choices remain open.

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
9. [Design — propostas visuais](docs/design/README.md) (WORKING HYPOTHESIS)
10. [Revisão externa de 16/12/2026](docs/reviews/2026-12-16-validacao-independente-claude.md) (não é decisão)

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

Build a working MVP in approximately seven calendar days, assuming intensive AI-assisted development and focused daily work. This is an aggressive target, not a guarantee. The physical enclosure and exact display/backlight behavior are the largest schedule risks. See [roadmap](docs/ROADMAP.md).

## Conventions

- Documentation and explanations: Brazilian Portuguese.
- Source code, identifiers, branches, and commit messages: English.
- Architectural decisions: ADR-style records in `docs/decisions/`.
- Never commit secrets, credentials, or private gallery content.
