# ADR-004: Learning-First Development with Multiple AI Collaborators

- **Status:** DECIDED
- **Date:** 2026-12-16

## Context

The owner expects to use Claude Code heavily for implementation and may consult ChatGPT, Gemini, or other models for independent reviews, research, critique, and decisions. The owner wants to complete the project while learning the engineering underneath it.

## Decision

This repository is the shared source of project context. Claude Code should read and follow `CLAUDE.md`. Other models may act as reviewers or collaborators. No model is automatically authoritative; the owner remains the decision-maker. Recommendations, evidence, assumptions, and accepted decisions must remain distinct.

Meaningful implementation tasks should include a goal, plan, explanation of concepts, verification steps, and a small learning checkpoint.

## Consequences

Claude Code loads project docs at the start of a session. Product and architectural changes require explicit owner acceptance. AI-generated code must be explainable and testable. Feedback from other models must be reconciled against requirements, decisions, and verified facts. Accepted changes are recorded in this repository.
