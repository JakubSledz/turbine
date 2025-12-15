# Geometry Specification — BDDR-700 (Baseline)

Purpose: define **measurable truths** so parts can be validated in CAD and after printing.
Units: **mm** unless stated otherwise.

Source of truth: `docs/01_parameters.yml`

---

## Global reference
- Coordinate system (convention used in scripts):
  - **Z** = axial direction (wind flows +Z through diffuser)
  - **X/Y** = radial/tangential plane
- Duct is split into **12 segments**, each **30°**.

---

## Duct core dimensions (baseline)
- Throat inner diameter (ID): **710**
- Exit inner diameter (ID): **950**
- Total diffuser length: **600**
- Module A length: **300**
- Module B length: **300**
- Brim extension length: **100**
- Wall thickness (nominal): **3**

Rotor:
- Rotor diameter: **700**
- Target tip clearance to duct inner surface: **≥2** (final depends on assembly ovalization)

---

## Diffuser radius law (baseline assumption)
Baseline diffuser inner radius is **linear** from throat to exit along Z:

Let:
- `r_th = 710 / 2 = 355`
- `r_ex = 950 / 2 = 475`
- `L = 600`

Then:
- `r_inner(z) = r_th + (r_ex - r_th) * (z / L)`

Outer surface:
- `r_outer(z) = r_inner(z) + 2 * t_wall`
  (because shell is formed as outer skin [r+t..r+2t] minus inner skin [r..r+t])

---

## A1 — Diffuser Module A shell segment (v0)
- Extents:
  - Z range: **0 → 300**
  - Angle: **30° sector**
- Must-measure checks:
  1. Total length = **300**
  2. Inner radius at z=0 = **355**
  3. Inner radius at z=300:
     - z/L = 300/600 = 0.5
     - r = 355 + (475-355)*0.5 = 355 + 60 = **415**
     - Therefore inner diameter at z=300 = **830**
  4. Nominal shell thickness = **3**
- Expected look:
  - Trapezoid in side view (because radius increases with z)
  - Curved wedge in top view

---

## A2 — Diffuser Module B shell segment (v0)
- Extents:
  - Z range: **300 → 600**
  - Angle: **30° sector**
- Must-measure checks:
  1. Total length = **300**
  2. Inner radius at z=300 = **415**
  3. Inner radius at z=600 = **475**
  4. Shell thickness = **3**

---

## A3 — Brim extension segment
- Extents:
  - Z range: **600 → 700**
  - Inner radius constant = **475**
  - Angle: **30° sector**
  - Wall thickness = **3**
- Purpose:
  - Intended to help create a stable low-pressure wake behind duct exit (performance/noise effect depends on final shape).

---

## A4 — Throat ring segment
- Located at inlet/throat end (near z=0).
- Inner diameter matches throat ID: **710**
- Thickness target: **10–15**
- Purpose:
  - Stiffens throat area and provides robust mounting/alignment for ribs.

---

## Seam joining features (A1/A2 “assemblable” versions)
Baseline approach: **overlap flanges + M5 bolts + separate alignment keys**.

Requirements:
- Flanges must **follow the taper** of the diffuser (no constant-radius “stick”).
- Hole diameter: **5.5** (M5 clearance)
- Hole pitch (initial): **70**
- Hole end margin (initial): **25**
- Assembly must allow tolerance/warp without binding.

---

## Print fit constraint
Printer volume: **340×320×340**
- Any single part must fit within this envelope in at least one orientation.
- 300 mm module length is chosen to fit Z.

---

## Status
- A1(v0) geometry verified visually in CAD.
- A1(v1) seam flange generation is under development (currently problematic; see issue log).
