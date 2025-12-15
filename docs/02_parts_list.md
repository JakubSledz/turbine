# Parts List — BDDR-700 Prototype (Printed + Mixed)

This is the printing/manufacturing list for the current baseline geometry (see `01_parameters.yml`).
Naming convention:
- **A** = duct system
- **B** = structure/reinforcement
- **C** = connectors/interfaces
- **D** = rotor system
- **E** = mounting & safety

Quantities assume **12 segments** (30° each).

---

## A) Duct system (primary printed parts)

### A1 — Diffuser Module A shell segment
- Qty: **12**
- Description: 30° wedge, **L=300 mm**, tapering throat→exit
- Material: PETG/ASA
- Notes: This part exists as **v0 (shell only)** and needs an **assemblable v1** with seam join features.

### A2 — Diffuser Module B shell segment
- Qty: **12**
- Description: 30° wedge, **L=300 mm**, continues taper
- Material: PETG/ASA

### A3 — Brim extension shell segment
- Qty: **12**
- Description: 30° wedge, **L=100 mm**, attached at diffuser exit
- Material: PETG/ASA

### A4 — Throat ring segment
- Qty: **12**
- Description: 30° wedge stiffening ring at inlet/throat (axial thickness ~10–15 mm)
- Material: PETG/ASA

### A5 — Inlet lip segment (optional but recommended)
- Qty: **12**
- Description: Rounded entry lip to reduce separation/noise (L=40–80 mm)
- Material: PETG/ASA
- Status: Optional; do after duct assembly works mechanically.

---

## B) Structure / reinforcement (printed “hardware”)

### B1 — Radial rib
- Qty: **12**
- Description: Rib tying throat ring to diffuser shell for stiffness
- Material: PETG/ASA

### B2 — Rib gusset / bracket (optional)
- Qty: **12–24**
- Description: Small corner braces to stiffen rib joints
- Material: PETG/ASA

### B3 — Hoop band clamp block
- Qty: **12–24**
- Description: Clamps a metal hoop band to plastic (instead of printing the hoop)
- Material: PETG/ASA

---

## C) Assembly connectors (printed interfaces)

### C1 — Axial seam splice plate (Module A ↔ Module B)
- Qty: **12**
- Description: Plate that bridges the A/B interface to align + stiffen the axial joint
- Material: PETG/ASA

### C2 — Edge seam alignment keys (recommended)
- Qty: **24–48**
- Description: Short keys/dowels that index neighboring segments
- Material: PETG/ASA
- Notes: Recommended even if using overlap flanges; avoids “creep alignment.”

---

## D) Rotor system (printed or mixed)

### D1 — Blade segments
- Qty: **6–9 total pieces**
- Description: 3 blades, each split into 2–3 printable sections
- Material: PETG/ASA (often reinforced with fiberglass tape/epoxy)
- Note: Blade roots should be mechanically robust; consider metal hub plates.

### D2 — Nose cone / spinner (optional)
- Qty: **1**
- Description: Protects hub and can reduce noise
- Material: PETG/ASA

### D3 — Rotor-to-shaft adapter (print only if necessary)
- Qty: **1**
- Description: Adapter if a metal coupler isn’t used
- Material: PETG/ASA (prefer metal for real loads)

---

## E) Mounting + safety (printed)

### E1 — Generator mount plate
- Qty: **1**
- Description: Mounting interface for generator + belt tensioning (final depends on generator choice)

### E2 — Cable strain relief / grommet
- Qty: **1–2**
- Description: Keeps wires from chafing on plastic edges

### E3 — Front safety grille (optional)
- Qty: **1**
- Description: Extra finger safety in addition to duct containment

---

## Recommended build order
1. **A1(v0)** print 1 segment to verify geometry + printer fit.
2. Finalize **A1(v1)** seam joining method (overlap flanges + M5 + keys).
3. Generate/print remaining **A1** segments ×12.
4. Repeat for **A2**.
5. Add **A4 throat ring** and **A3 brim**.
6. Add **B1 ribs** + **C1 splice plates**.
7. Only then: rotor (D1/D2/D3) and drivetrain.
