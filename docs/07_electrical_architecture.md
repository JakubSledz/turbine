# Electrical Architecture — BDDR-700

Purpose: define a simple, test-first electrical system that is safe, measurable, and extensible.
This is NOT a grid-tie design. Start with resistive loads + logging.

---

## System goals
1) Convert turbine mechanical power → DC bus power reliably.
2) Prevent overspeed via dump load.
3) Measure power (V, I) and correlate with wind speed + RPM.
4) Provide a path to battery charging later (optional).

---

## Block diagram (v1 prototype)
Rotor → Generator (3-phase AC) → Rectifier → DC bus → (Load / Dump load / Instrumentation)

### Generator
- Preferred v1: 3-phase PM generator (or BLDC as generator).
- Key requirement: produce measurable DC voltage in expected RPM range.

### Rectifier
- 3-phase bridge rectifier (overspecified is fine).
- Mount to a metal plate / heatsink.

### DC bus
- Output of rectifier.
- A smoothing capacitor is optional; for resistive testing, not required.
- Add a fuse close to the rectifier output.

### Primary load (test loads)
- Fixed resistor bank(s) for repeatable load sweeps.
- Optionally an electronic load later.

### Dump load (mandatory for real testing)
- Dump load is a resistor bank switched in when DC bus exceeds a threshold.
- Purpose: keep RPM bounded during gusts and load disconnects.

### Instrumentation
- Measure:
  - wind speed (anemometer)
  - RPM (hall sensor or optical)
  - Vdc, Idc
- Optional: log temperature on rectifier and dump resistors.

---

## Control strategy (v1)
### Dump load trigger
- Trigger on DC bus voltage:
  - If Vbus > V_on: enable dump
  - If Vbus < V_off: disable dump (hysteresis to prevent chatter)

Implementation options:
1) Simple comparator + MOSFET (robust, minimal software)
2) Microcontroller (ESP32/Arduino) + MOSFET (adds logging & flexibility)

---

## Suggested v1 wiring protections
- Fuse on DC bus (sized above expected continuous current, below wire rating).
- TVS diode optional for transient suppression.
- Proper strain relief where cables leave enclosure.
- Grounding: bond metal enclosure components if used.

---

## Measurements to log (minimum viable dataset)
- Time
- Wind speed (avg + gust if available)
- RPM
- Vdc
- Idc
- Load state (which resistor bank / dump on/off)
- Notes: vibration/noise/observed behavior

---

## Upgrade paths (later)
1) Battery charging:
   - DC bus → charge controller (matched to battery chemistry)
2) MPPT:
   - turbine generator → MPPT controller → battery/load
3) Better dump control:
   - PWM dump load to regulate RPM or voltage more smoothly

---

## Non-goals (for safety and scope control)
- No grid-tie inverter in prototype phase.
- No unattended operation until overspeed and structural tests are complete.
