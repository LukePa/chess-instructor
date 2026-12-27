---
name: working-style
description: How the user wants to work with Claude on chess-instructor and general communication preferences
metadata:
  type: feedback
---

User is a mid-level software developer exploring AI-driven development and wants it as AI-driven as possible while keeping high standards.

- Discuss design and write documentation before committing any code; do not commit during the design phase.
- When they ask for brevity ("brief answer, yes or no and explain misunderstanding"), comply strictly.
- They check my reasoning and correct it directly; state corrections plainly (e.g. a downside is a downside, not a benefit).
- They decide module boundaries themselves (e.g. rejected Opening Service importing Chess Core); present options with a recommendation, then follow their call.

**Why:** they are learning AI development practice and want deliberate, well-documented decisions.
**How to apply:** end design turns with one clear question; keep specifics they've deferred (e.g. branching UI) out of scope. See [[project-overview]].
