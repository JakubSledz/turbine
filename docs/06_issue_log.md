# Issue Log — BDDR-700

Purpose: track problems, hypotheses, and next experiments so iteration is repeatable.
Keep entries short and factual.

---

## ISSUE-001 — A1 seam flange geometry incorrect (floating/twisted)
**Status:** Open  
**Affected parts:** A1 (Module A segment) seam features (v1 attempts)  
**Observed:** In CAD previews, overlap flanges intended to run along the segment edges do not conform to the diffuser taper. Flanges appear to float away from the shell or behave like straight “sticks” rather than bonded lips. Holes may align to flange but flange does not remain attached along the full length.  
**Why this matters:** A1 must be mechanically joinable (12 segments into a ring). Poor flange conformity = weak seam + misalignment + assembly stress.

### Hypothesis
Current flange creation method (planar trapezoid extruded in Y then rotated) is not aligned to the true tapered edge surfaces of the diffuser segment. The flange should be generated using surface-based operations:
- extract the two radial edge curves/surfaces of the shell,
- offset/extend those surfaces outward,
- thicken to flange thickness,
- then boolean union.

### Next experiments
1. Generate flange by:
   - extracting segment side-edge wires (two radial boundaries),
   - sweeping a rectangular profile along each edge (sweep/pipe),
   - then union to shell.
2. Alternatively:
   - construct flanges as lofts between start and end edge profiles (two profiles per flange), matching taper.
3. Add “alignment keys” as separate printed parts rather than relying on a long tongue-and-groove.

### Acceptance criteria
- Flanges remain bonded to shell along full length (no separation in CAD).
- Seam bolts can be placed without collisions.
- Printability: no extreme overhangs, minimal supports.

### Evidence
- Screenshots captured from CAD preview showing flange misbehavior (store in `images/screenshots/`):
  - `A1_flange_top.png`
  - `A1_flange_side.png`

---

## ISSUE-002 — Colab environment instability / iteration friction
**Status:** Open  
**Observed:** Colab is workable for single script runs but is inefficient for iterative CAD feature debugging and version control.  
**Impact:** Slower iteration, harder to track which script version generated which part.

### Decision
Move active development to an IDE (e.g., Cursor) with a repo structure and parameter file.

### Next step
- Create repo with `/docs`, `/cad`, `/out` (gitignored), `/images`.
- Port working A1(v0) script into `cad/generate_a1_shell.py`.
- Implement A1 seam features using surface-based approach in a dedicated script.

---

## ISSUE-003 — DXF drawing script path assumptions (Colab output path)
**Status:** Resolved  
**Observed:** Attempted to save DXF to `/mnt/data`, which does not exist in Colab by default.  
**Fix:** Use `/content/` or create output directory before saving.
