# AI HANDOFF PROMPT — BDDR-700

You are assisting with a prototype wind turbine project named **BDDR-700**.
Goal: **maximize power** while remaining **backyard-safe and quiet**.
Primary innovation is a **brimmed diffuser duct** (“wind-lens” style) containing a rotor.

## Non-negotiable constraints
- Printer volume: **340×320×340 mm**
- Duct split: **Module A = 300 mm**, **Module B = 300 mm**, plus **Brim = 100 mm**
- Duct segmentation: **12 segments** (30° each)
- Duct fasteners: **M5**
- Shell thickness: **3 mm**
- Throat ID: **710 mm**
- Exit ID: **950 mm**
- Rotor diameter concept: **700 mm**, target clearance ≥ **2 mm**

## Repo structure
- `docs/01_parameters.yml` is the single source of truth (all scripts must read it).
- CAD generators live in `cad/` and export STEP/STL to `out/` (gitignored).
- Screenshots/renders stored in `images/`.

## What already works
- Part **A1(v0)** (Module A shell segment only) exports correctly in STEP/STL.
- A1(v0) geometry spec:
  - z=0 inner radius = 355 mm
  - z=300 inner radius = 415 mm
  - thickness = 3 mm
  - wedge angle = 30°

## Current blocker (high priority)
Seam joining features for A1 are not correct.
Attempts to add overlap flanges via planar trapezoid extrusions rotated onto edges resulted in flanges that appear twisted/floating in CAD. They do not conform to the diffuser taper.

You must fix A1 “assemblable” geometry. Requirements:
- Joining must tolerate print warp.
- Preferred approach: **overlap flanges + M5 bolts + separate alignment keys**.
- Avoid full-length tongue-and-groove (binds when warped).
- Flanges must follow taper and remain bonded along full length.

## Requested next output from you
1) Implement A1(v1) seam features using a **surface/edge-based method**, not planar approximations:
   - extract the two radial boundary edges of the wedge shell,
   - create flanges by sweeping a rectangular profile along these edges,
   - union to shell,
   - drill M5 clearance holes along the flange length.
2) Keep changes isolated to `cad/generate_a1_moduleA_with_seam.py`.
3) Export `STEP` + `STL`.
4) Include a simple validation snippet that prints key dimensions:
   - length
   - inner radius at z=0 and z=300
   - flange width/thickness
   - hole count and z positions

## Notes / Rationale
- The diffuser/brim aims to increase mass flow through rotor by creating lower-pressure wake at exit.
- Project is prototype-first; measurements will decide improvements. See `docs/05_test_plan.md`.

## Communication style
Be direct and precision-first. If you need to assume anything, label it explicitly.
