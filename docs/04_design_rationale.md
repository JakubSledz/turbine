# Design Rationale — Why BDDR-700 Should Work (and what it does NOT claim)

## Goal
Maximize useful power **within backyard-safe and quiet constraints** by using a **guarded duct + brimmed diffuser** around a rotor.

This is not a “mini standard wind turbine” because the primary design focus is **flow management + containment**, not just scaling down a bare propeller.

---

## Core physics (constraints)
Wind power available to any device is proportional to:
- swept/capture area **A**
- cube of wind speed **v³**

A small device in low/turbulent backyard wind will produce limited average power. The design therefore prioritizes:
1. placement in higher wind (roof edge / above obstacles),
2. consistent operation in turbulence,
3. safer containment so a larger rotor can be used.

---

## Why a ducted brimmed diffuser
A diffuser can help by encouraging **more mass flow through the rotor** than a bare rotor of the same diameter. The intended mechanism is:

1) **Diffuser expansion** increases downstream area  
2) **Brim/exit lip** helps create a lower-pressure region behind the exit  
3) Lower pressure behind the duct increases pressure differential across the rotor  
4) Increased pressure differential increases flow through the rotor

This is not free energy. Any gain must be validated with measured power vs wind speed.

---

## Why “backyard-safe + quiet” changes design choices
### Safety
- Rotor is fully contained by the duct.
- Containment must handle imbalance events; plastic alone can creep/deform.
- Reinforcement via ribs and metal hoop bands is part of the concept.

### Noise
Primary noise drivers include high tip speed and turbulent tip flow.
- Target TSR ~3.5–4.0 (lower than typical high-efficiency HAWTs) to reduce noise.
- Duct can also act as a partial acoustic shield.

---

## Why 12 segments + 300/300 split
- 12 segments (30°) is a practical balance of:
  - manageable print size,
  - manageable assembly complexity,
  - acceptable seam count.
- Axial split 300+300 mm is forced by printer Z limit (340 mm).

---

## Why overlap flanges + alignment keys (instead of full-length tongue-and-groove)
- Long tongue-and-groove joints bind when prints warp or shrink unevenly.
- Overlap flanges allow pulling parts together with bolts.
- Short alignment keys provide indexing without forcing perfect straightness.

---

## What this design does NOT assume
- It does not assume “omnidirectional without yaw.” Practical capture improves with yawing to wind direction.
- It does not assume marketing-level AEP claims.
- It does not assume printed plastic can carry structural loads alone.

---

## Validation approach
This design only “wins” if tests show:
- stable rotation in turbulent wind,
- controllable RPM (load/dump),
- measurable electrical power improvement relative to a bare rotor of similar diameter,
- safe mechanical behavior (no rubbing, no severe ovalization).

See `docs/05_test_plan.md`.
