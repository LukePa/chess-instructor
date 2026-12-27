# chess-instructor

A local-first web app for learning chess openings. The user plays both colours on a board (turn order enforced) while an AI tutor comments on the opening in a side panel. Built with web technology so it can later run on a phone (PWA).

## Status

Design phase. No application code exists yet. Do not scaffold or commit code until the user says to. The design is recorded in [docs/](docs/README.md); read it before proposing changes, and update it when a decision changes.

## How to work in this repo

- Discuss design and write documentation before code. Record decisions as short ADRs in `docs/adr/` once that folder exists.
- The user decides module boundaries. Present options with a recommendation, then follow their call.
- Keep answers brief when asked to. State corrections plainly.
- Standards are high because AI writes much of the code: strict TypeScript, tests as the gate, linting and CI from the first commit, one written spec per module before implementing it.

## Architecture rules (do not violate without asking)

- Facts come from deterministic sources, never the LLM: **Chess Core** (rules, position keys) and the **Opening Service** (opening names and lines). The LLM only explains facts it is handed.
- The Tutor only receives facts (a typed `TutorContext`). It never calls the Opening Service or looks up data itself.
- The API is stateless. The client owns the move list and sends it with every tutor request; the server replays it with Chess Core to verify.
- The Opening Service is a pure, portable package (no DOM, fetch, or chess library) and must not import Chess Core. Callers pass plies as `{san, key}`.
- The UI needs clear controls over the move sequence (step, jump, undo, reset, flip, PGN import/export).

Details and open questions: [architecture](docs/architecture-decisions.md), [Opening Service](docs/opening-service-design.md), [overview](docs/project-overview.md).

## Data

Opening names come from https://github.com/lichess-org/chess-openings (CC0). Pin the commit SHA when vendoring it.
