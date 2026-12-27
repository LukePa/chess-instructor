---
name: opening-service-design
description: Agreed design of the Opening Service package, its data source, and transposition handling
metadata:
  type: project
---

Data: https://github.com/lichess-org/chess-openings (CC0, verified 2026-12-27; also published as Parquet at https://hf.co/datasets/Lichess/chess-openings). Source files a-e.tsv have only eco/name/pgn; the epd position column exists only in generated dist/ (not committed), so we generate position keys ourselves. Dataset has no popularity stats; "common responses" in v1 = named continuations.

Design:
- Standalone pure package (no DOM, fetch, or chess library), runs on the client for now but must stay movable to server/worker.
- Does NOT import Chess Core. The client passes plies as [{san, key}] with keys computed by Chess Core; PositionKey is a branded type only Chess Core produces.
- Build-time pipeline (imports Chess Core, build only) replays every line and emits a position graph (nodes = positions, edges = moves, named nodes tagged). Dataset pinned to a commit SHA; updates ship as a new package version.
- Lookup: exact move-sequence match first, then position-key fallback for transpositions, applied per prefix when walking back to detect where the user left book. Result has a `primary` name (exact match, else shortest line) plus `alsoKnownAs` list (capped) which is also given to the tutor.
- Guards: contract test that Chess Core keys are found in the generated index; data records the key-format version and refuses mismatches.
- Known limitation pre-pipeline: move-sequence-only matching misses transpositions and can wrongly report "left theory".

**Why:** portability of the module, and correct transposition feedback matters because the tutor states things as fact.
**How to apply:** keep keys out of Opening Service imports; decisions here supersede earlier ideas of the service importing Chess Core. See [[architecture-decisions]].
