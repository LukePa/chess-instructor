---
name: architecture-decisions
description: Agreed module boundaries and API model for chess-instructor
metadata:
  type: project
---

Modular monolith (modules with strict interfaces, not networked microservices): Web Client, Chess Core, Opening Service, Tutor Service, LLM Adapter, thin server; Knowledge Store (cached reviewed explanations) later.

- API is stateless. The client owns the move list (SAN array + cursor) and sends it with each tutor request; server replays it with Chess Core to verify. Streaming reply over SSE.
- Tutor only receives facts (a TutorContext object) and never calls the Opening Service. Opening Service is not called by the LLM.
- Client UI must have clear controls over the move sequence (step, jump, undo, reset, flip, PGN import/export). Truncate vs branch on mid-list moves is deliberately deferred.
- Planned TypeScript monorepo: packages/core, openings, tutor, llm; apps/server, web.

**Why:** keeps each part testable in isolation and the hosting choice reversible; stateless server moves to hosting easily.
**How to apply:** don't propose designs that make the tutor fetch data or the server hold game state. See [[opening-service-design]].
