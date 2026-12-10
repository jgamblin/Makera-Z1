# Materials & Settings

A central reference database for every material tested on the Makera Z1. The tables below are quick references; the full logged history lives in [`materials-log.csv`](./materials-log.csv).

> **Note:** All settings are starting points. Your results will vary based on tool sharpness, material batch, fixturing rigidity, and ambient temperature. Always run a test cut before a production job.

---

## ⚡ Laser Quick-Reference (5 W Diode, 445 nm, optional module)

> **Note:** The engraving speeds below are not yet verified on the Z1 and look far too high: published Z1 laser tests engrave wood at about 1500 to 3000 mm/min (25 to 50 mm/s). Re-test before relying on them. Clear acrylic is transparent at 445 nm, so the acrylic engraving rows apply to opaque or dark acrylic only.

### Engraving

| Material | Power (%) | Speed (mm/s) | Passes | Air Assist | Notes |
|---|---|---|---|---|---|
| Anodized aluminium (black) | 80 | 100 | 1 | Off | Removes anodizing cleanly |
| Anodized aluminium (coloured) | 70 | 120 | 1 | Off | Lighter colour = lower power |
| Bare brass | 100 | 50 | 3 | On | Use Cermark/Dry-moly for marking |
| Plywood (3 mm) | 60 | 300 | 1 | On | Grain direction affects depth |
| MDF (3 mm) | 55 | 250 | 1 | On | Very dusty — strong extraction |
| Acrylic (cast, 3 mm, opaque) | 40 | 400 | 1 | Off | Frosted finish |
| Acrylic (extruded, 3 mm, opaque) | 35 | 350 | 1 | Off | Extruded engraves less crisply |
| Leather | 50 | 200 | 1 | On | Test scrap first — varies widely |
| Cardstock / paper | 20 | 500 | 1 | Off | |

### Cutting

Makera's FAQ says the laser cannot cut acrylic. Cut acrylic with an end mill (see below).

| Material | Power (%) | Speed (mm/s) | Passes | Air Assist | Notes |
|---|---|---|---|---|---|
| Plywood (3 mm) | 100 | 10 | 3 | On | Elevate off bed for clean back |
| MDF (3 mm) | 100 | 8 | 4 | On | |
| Cardstock | 60 | 50 | 1 | Off | |
| Leather (2 mm) | 80 | 15 | 2 | On | |

---

## 🔧 CNC Mill Quick-Reference

> **Note:** The Z1 spindle runs 0 to 13 000 RPM. Aluminium and brass values are from published Z1 test cuts (12 000 to 13 000 RPM); the others are scaled from the original values to keep the same chip load at these speeds. Makera recommends less than 1 mm depth per pass in aluminium and acrylic.

### Anodized / Bare Aluminium (6061)

| Operation | Tool | Feed (mm/min) | Plunge (mm/min) | Speed (RPM) | WOC | DOC | Notes |
|---|---|---|---|---|---|---|---|
| Adaptive rough | 3.175 mm 2-fl | 250 | 60 | 12 000 | 1.5 mm | 0.5 mm | Use air blow; the Z1 has no coolant system |
| Contour finish | 3.175 mm 2-fl | 200 | 60 | 12 000 | 0.2 mm | 0.8 mm | |
| Engrave / V-carve | 60° V-bit | 200 | 60 | 12 000 | - | 0.3 mm | |

### Brass (C360 Free-Machining)

| Operation | Tool | Feed (mm/min) | Plunge (mm/min) | Speed (RPM) | WOC | DOC | Notes |
|---|---|---|---|---|---|---|---|
| Adaptive rough | 3.175 mm 2-fl | 200 | 50 | 12 000 | 1 mm | 0.3 mm | Lubricate with cutting oil |
| Contour finish | 3.175 mm 2-fl | 150 | 50 | 12 000 | 0.1 mm | 0.8 mm | |

### Hardwood (Oak, Maple)

| Operation | Tool | Feed (mm/min) | Plunge (mm/min) | Speed (RPM) | WOC | DOC | Notes |
|---|---|---|---|---|---|---|---|
| Pocket / 2D contour | 3.175 mm 2-fl | 710 | 240 | 13 000 | 2 mm | 1.5 mm | Climb milling preferred |
| V-carve | 60° V-bit | 520 | 200 | 13 000 | - | variable | |
| Profile cut | 3.175 mm 2-fl | 590 | 240 | 13 000 | full | 3 mm | Tabs recommended |

### Acrylic (Cast)

| Operation | Tool | Feed (mm/min) | Plunge (mm/min) | Speed (RPM) | WOC | DOC | Notes |
|---|---|---|---|---|---|---|---|
| Pocket | 3.175 mm 2-fl | 670 | 200 | 12 000 | 2 mm | 0.8 mm | Chip clearing critical |
| Profile cut | 3.175 mm 2-fl | 600 | 190 | 12 000 | full | 0.8 mm | Multi-pass; freeze bit if melting |

---

## 📋 Full Materials Log

See [`materials-log.csv`](./materials-log.csv) for a row-by-row record of every tested setting including date, notes, and pass/fail result.
