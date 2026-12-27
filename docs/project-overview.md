---
name: project-overview
description: What chess-instructor is, its goals, and the current phase (design only, no code yet)
metadata:
  type: project
---

Chess-instructor: a local-first web app for learning chess openings. Built with web tech so it can later move to a phone (PWA). The user plays both colours on a board with turn order enforced; an AI tutor comments in a side panel (opening theory, why each move, common replies), acting as a general tutor.

Facts come from deterministic sources (chess library for rules, opening dataset for names/lines); the LLM only explains facts it is given.

**Why:** AI-driven development with high standards, so LLM output must be grounded and checkable.
**How to apply:** As of 2026-12-27 the project is in design/documentation phase; nothing is committed. Planned next: README, docs/architecture.md, ADRs in docs/adr/, one spec per module. Still open: LLM provider, whether client sends opening facts to server (recommended yes), vendoring dataset at pinned commit, frontend framework (leaning React), tutor comment frequency. See [[architecture-decisions]] and [[opening-service-design]].
