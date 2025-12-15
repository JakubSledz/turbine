# Assembly Guide — BDDR-700 (Prototype)

This is the recommended assembly order to avoid wasted prints and avoid building an unsafe configuration.

---

## Tools
- Hex keys / sockets for M5 hardware
- Calipers / tape measure
- Threadlocker (medium) for vibration-prone bolts
- Epoxy (for reinforcement where planned)
- Sandpaper / deburring tools
- Optional: heat-set insert tool

---

## Materials / print settings (baseline)
- Material: PETG or ASA
- Prefer thicker perimeters over high infill for large shells.
- Deburr all edges that mate.

---

## Step-by-step assembly

### Step 0 — Print one segment only (A1)
- Print A1(v0) or A1(v1) single segment.
- Check:
  - dimensions match `03_geometry_spec.md`
  - no warping that prevents edge mating
  - wall thickness and rigidity acceptable

Stop if it’s not good.

---

### Step 1 — Build one full ring per module
- Print 12× A1 segments.
- Assemble into a ring:
  - loosely bolt all seams first
  - then tighten gradually in a star pattern
- Verify:
  - ring is close to circular (measure ID at multiple angles)
  - seams close without forcing excessive bending

Repeat for A2 (Module B).

---

### Step 2 — Join Module A ↔ Module B (axial seam)
- Use C1 splice plates (or equivalent) evenly distributed.
- Align the module seam so the ring remains circular.
- Tighten gradually and re-check ID.

---

### Step 3 — Add throat ring + brim
- Attach A4 throat ring to the inlet end.
- Attach A3 brim extension to exit end.
- Re-check roundness at both ends.

---

### Step 4 — Add reinforcement
- Install B1 ribs (12×).
- Install hoop bands (metal) + B3 clamp blocks (if used).
- Goal: prevent ovalization and seam creep.

---

### Step 5 — Install rotor subsystem (only after duct is stiff)
- Install bearings and shaft in proper housings (avoid “printed bearing seat only” for final).
- Confirm rotor clearance:
  - rotate through full revolution
  - ensure minimum clearance is maintained
- Balance rotor statically before any wind test.

---

### Step 6 — Install drivetrain + generator
- Mount generator.
- Install belt and set tension:
  - not so tight that it overloads bearings
  - not so loose that it slips
- Spin test by hand:
  - confirm rectifier produces voltage
  - confirm no rubbing

---

### Step 7 — Electrical enclosure + dump load (required)
- Install rectifier, fuse, wiring, dump load, and control.
- Verify dump triggers properly before wind testing.

---

## Final pre-test checklist
- All M5 bolts tightened and marked (paint marker).
- No loose cables near moving parts.
- Duct is stiff; no visible ovalization under light manual pressure.
- Rotor spins freely and quietly by hand.
- Dump load is functional.
- Test area is clear (no people/animals).

---

## Notes
If any step requires “forcing” large parts into alignment, stop and fix geometry. Forced assembly usually becomes vibration + cracks later.
