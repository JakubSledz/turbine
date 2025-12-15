# BDDR-700 — Ducted “Wind-Lens” Backyard Wind Turbine (Prototype)

## What this is
A small, backyard-safe wind turbine concept designed for rapid prototyping with a 3D printer.  
Architecture: **3-blade rotor inside a brimmed diffuser duct** (“wind-lens” style). The duct/brim aims to increase mass flow through the rotor by creating a lower-pressure wake behind the exit.

This repo contains **parametric CAD generators (Python)** that export STEP/STL parts for printing and assembly.

## Design goals (non-negotiable)
- **Maximize power** within backyard constraints (noise/safety).
- **Backyard-safe**: rotor contained by duct (no exposed blade tips).
- **Quiet-biased**: target TSR ~3.5–4.0 (exact control via rotor design + electrical loading).
- **Easy manufacturing**: printable modules + simple fasteners.
- **Fits printer volume**: 340×320×340 mm.

## Current baseline geometry (v1)
**Duct**
- Throat ID: **710 mm**
- Exit ID: **950 mm**
- Diffuser length: **600 mm**, split into:
  - Module A: **300 mm**
  - Module B: **300 mm**
- Brim extension length: **100 mm**
- Segment count: **12** (30° each)
- Shell thickness: **3 mm**
- Duct fasteners: **M5**

**Rotor (concept)**
- Rotor diameter: **700 mm**
- Rotor is inside throat with ~2 mm clearance (final clearance depends on assembly stiffness)

## Printed parts (high-level)
See `docs/02_parts_list.md`.

## What works right now
- **Part A1(v0)**: Module A shell segment (30° wedge, 300 mm) exports correctly as STEP/STL.

## Known issues / current blockers
- **Flange/join feature attempts for A1** produced geometry that does not reliably conform to the tapered diffuser edge (appears twisted/floating in CAD).  
  We likely need to generate flanges by **offsetting / thickening the actual edge surfaces** (surface-based approach), not planar trapezoids.

See `docs/06_issue_log.md`.

## How to run (local recommended)
### Environment
Python 3.10+ recommended.

### Install
```bash
pip install cadquery
