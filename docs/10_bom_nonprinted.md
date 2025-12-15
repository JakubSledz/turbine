# BOM — Non-Printed Parts (Prototype Baseline)

This is a functional prototype BOM. Final quantities depend on generator choice, mounting, and whether you use hoop reinforcement.

Units: metric, unless specified.

---

## A) Fasteners & inserts
- M5 stainless bolts (assorted lengths: 12/16/20/25/30 mm) — bulk kit
- M5 nyloc nuts — bulk
- M5 washers — bulk
- Optional: M5 heat-set inserts (if you design for inserts)

---

## B) Rotor support hardware
- Bearings: 6001-2RS (12×28×8) — 2 pcs minimum (buy 4)
- Steel shaft: 12 mm (length depends on mounting, start with 500–1000 mm)
- Shaft collars for 12 mm shaft — 2–4 pcs
- Bearing housings (preferred metal) — 2 pcs
- Hub plates (aluminum) + blade root bolts (likely M6 for blade roots)

---

## C) Drivetrain (belt)
- HTD 5M belt, width 15 mm — 2–3 lengths (until center distance is locked)
- HTD 5M pulley 20T — 1 pc
- HTD 5M pulley 50T — 1 pc
- Pulley bore sizes must match shaft/generator shafts (define before purchase)

---

## D) Generator / alternator
Choose one path:

### Path D1 — PM generator (simple)
- 3-phase permanent magnet generator (rated 200–500W class) — 1 pc

### Path D2 — BLDC as generator (more tuning)
- Low-KV outrunner motor — 1 pc
- Strong mounting bracket + shaft coupling/belt drive

---

## E) Power electronics
- 3-phase bridge rectifier (overspec) — 1 pc
- DC fuse + fuse holder — 1 set
- DC voltmeter/ammeter (or sensor modules) — 1 set
- Optional data logger (ESP32/Arduino + SD or serial logging) — 1 set

---

## F) Dump load (overspeed protection)
- Power resistors to form dump load bank (total rating sized for your expected peak)
- MOSFET / SSR / contactor (depending on control method)
- Comparator or microcontroller for voltage threshold + hysteresis
- Heat sinking hardware / metal plate

---

## G) Enclosures & wiring
- IP65-ish enclosure for electronics — 1 pc
- Cable glands / strain reliefs — 4–8 pcs
- Silicone wire / outdoor-rated wire (appropriate gauge)
- Ring terminals / ferrules / crimp kit

---

## H) Reinforcement (highly recommended)
- Metal band/strap for hoop reinforcement:
  - width ~25 mm
  - thickness 1–2 mm
  - length: depends on hoop diameter (buy extra)
- Clamping hardware for band ends (or use printed clamp blocks + bolts)

---

## I) Mounting hardware (site-specific)
- Mast/pipe (galvanized steel) — 1
- U-bolts to fit mast diameter — multiple
- Guy wire kit (wire rope + thimbles + clips + turnbuckles) — 1
- Ground anchors (if guyed)

---

## Open parameters (must be fixed to finalize exact purchasing)
- Generator choice (PM generator vs BLDC)
- Shaft diameter and generator shaft diameter (to match pulley bores)
- Mo
