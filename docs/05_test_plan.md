# Test Plan — BDDR-700 Prototype

Purpose: measure performance and safety in a way that supports iteration.
This plan is optimized for early prototypes (duct + rotor + basic generator).

---

## Test phases (milestones)

### Phase 0 — Geometry & assembly fit
**Goal:** prove printed modules assemble into a round duct without rotor rub risk.

Checks:
- A1/A2 segments fit within printer volume.
- 12 segments assemble into a ring:
  - seam gaps ≤ 0.5 mm after bolting (target)
  - no forced bending required
- Module A ↔ Module B seam aligns with splice plates.
- Duct remains sufficiently round (ovalization small).

Measurements:
- Inner diameter at multiple angles (0°, 45°, 90°, …) at throat and exit.
- Maximum radial deviation from circularity.

Acceptance:
- Ovalization small enough that rotor clearance can be maintained:
  - target clearance ≥ 2.0 mm (minimum) everywhere.

---

### Phase 1 — Static rotor clearance & spin by hand
**Goal:** prove the rotor can rotate freely with assembly tolerances.

Checks:
- Rotor spins freely by hand with duct installed.
- No contact over full rotation.
- Bearings aligned; no obvious wobble.

Acceptance:
- No rub marks after 2 minutes of hand spin + light vibration tapping.

---

### Phase 2 — Low-risk spin test (no generation)
**Goal:** check vibration modes and structural behavior at modest RPM.

Setup:
- Mount turbine securely (no hand-holding).
- Use a safe location (no people/animals nearby).
- Add simple RPM measurement:
  - optical tachometer OR
  - phone video + frame counting OR
  - hall sensor + magnet.

Checks:
- Identify RPM where vibration spikes occur.
- Verify seams don’t loosen.

Acceptance:
- No visible wobble growth with RPM.
- No fastener loosening after a short run.

---

### Phase 3 — Electrical load testing (baseline power curve)
**Goal:** measure electrical power vs wind speed under controlled loads.

Instrumentation:
- Anemometer at rotor height (ideally logged).
- DC voltage + current logging after rectifier.
- Known resistive loads (fixed resistors), or an adjustable electronic load.

Procedure:
1. Choose 3–5 resistive loads (low, medium, high).
2. For each load, record:
   - wind speed (m/s)
   - RPM
   - Vdc, Idc
3. Compute power:
   - P = Vdc * Idc
4. Repeat across multiple wind conditions.

Output:
- Power vs wind speed plot(s)
- RPM vs wind speed plot(s)
- Power vs RPM plot(s)

Acceptance:
- Stable operation without overspeed events.
- Consistent data (repeatable within expected wind variability).

---

### Phase 4 — Compare against a baseline
**Goal:** verify the duct actually helps.

Baselines (pick at least one):
- Bare rotor (same rotor, no duct)
- Rotor with duct but without brim (if brim is modular)
- Different brim height (swap ring)

Method:
- Same mounting location
- Same loads
- Similar wind conditions (log wind speed)

Success criteria:
- Ducted configuration yields higher electrical power for the same wind speed,
  or achieves comparable power at lower wind speeds.
- Any gain must justify added drag/weight/complexity.

---

## Safety requirements (non-negotiable)
- Never test near people or animals.
- Never stand in rotor plane.
- Use duct containment and conservative RPM limits.
- Use overspeed control before long tests:
  - dump load triggered at a chosen DC voltage.

---

## Data logging template (minimum)
Record:
- Date/time
- Location/mount height
- Wind speed (avg + gust)
- Load value (ohms or electronic load setting)
- Vdc
- Idc
- RPM
- Notes: noise, vibration, rubbing, fastener loosening

---

## Tools (suggested)
- Handheld anemometer
- Optical tachometer or hall sensor
- Multimeter(s) or INA219/INA226 logger
- Resistor bank / electronic load
- Phone for video/noise reference

---

## Current status
- Phase 0 in progress (duct segment geometry + seam features).
- Known blocker: flange/join geometry needs redesign (see `docs/06_issue_log.md`).
