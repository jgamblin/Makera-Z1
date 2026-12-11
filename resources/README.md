# Resources

Quick-access reference material: cheat sheets, fixture layouts, wiring diagrams, and links to the best community resources for the Makera Z1.

---

## 📐 Feeds & Speeds Cheat Sheet

A condensed pocket reference. Full tested values are in [`/materials-and-settings/`](../materials-and-settings/).

### CNC — 3.175 mm (1/8″) 2-Flute Carbide End Mill

| Material | Feed (mm/min) | Speed (RPM) | DOC (mm) | WOC (mm) |
|---|---|---|---|---|
| Aluminium 6061 | 200–250 | 12 000–13 000 | 0.3–0.5 | 1–1.5 |
| Brass C360 | 150–200 | 12 000–13 000 | 0.2–0.4 | 0.8–1.2 |
| Hardwood | 440–810 | 10 000–13 000 | 1–3 | 1.5–3 |
| MDF | 550–980 | 11 000–13 000 | 2–4 | 2–4 |
| Acrylic (cast) | 380–600 | 10 000–12 000 | 0.5–0.8 | 1–2 |

The Z1 spindle tops out at 13 000 RPM. Aluminium and brass values are from published Z1 test cuts; the others are scaled from the original values to keep the same chip load at these speeds. Makera recommends less than 1 mm depth per pass in aluminium and acrylic. Max travel speed is 1200 mm/min on the Z1 and 2000 mm/min on the Z1 Pro.

### Laser: 5 W Diode, 445 nm (optional module)

Engraving speeds are not yet verified on the Z1 and look far too high: published Z1 laser tests engrave wood at about 1500 to 3000 mm/min (25 to 50 mm/s). Re-test before relying on them. Makera's FAQ says the laser cannot cut acrylic; cut acrylic with an end mill.

| Material | Power (%) | Speed (mm/s) | Passes |
|---|---|---|---|
| Anodized aluminium | 70–85 | 80–120 | 1 |
| Plywood 3 mm (cut) | 100 | 8–12 | 3–4 |
| Acrylic 3 mm, opaque or dark (engrave) | 35–45 | 350–450 | 1 |
| Leather 2 mm (cut) | 75–85 | 12–18 | 2 |

---

## 🔌 Wiring & Pinout Reference

*(Add wiring diagrams, connector pinouts, and custom harness documentation here.)*

- [A-axis (4th axis) connector pinout](a-axis-connector-pinout.md): Molex Micro-Fit 3.0, 2 x 4

Suggested files to add:
- `z1-controller-pinout.svg` — controller board connector diagram
- `laser-module-wiring.svg` — laser module harness
- `rotary-axis-wiring.svg` — rotary attachment wiring

---

## 📏 Fixturing Diagrams

*(Sketch or photograph your common fixture setups and drop images / DXF files here.)*

Suggested diagrams:
- Vise stop positions for repeated stock loading
- Vacuum plate zone layout
- Hold-down clamp standard positions for 100 × 100 mm stock

---

## 🧲 G-code Quick Reference

| Command | Description |
|---|---|
| `G28` | Return to home |
| `G90` | Absolute positioning |
| `G91` | Incremental / relative positioning |
| `G92 X0 Y0 Z0` | Set current position as Work Zero |
| `M3 S___` | Spindle on clockwise at given RPM |
| `M5` | Spindle off |
| `F___` | Set feed rate (mm/min) |
| `$H` | Homing cycle |
| `?` | Status query |

---

## 🔗 Community & Official Links

| Resource | URL |
|---|---|
| Makera official site | https://makera.com/ |
| Makera Z1 manual (Makera Wiki) | https://wiki.makera.com/en/Z1/Manual |
| Makera software (Makera Studio, Makera App) | https://www.makera.com/software |
| Makera community forum | *(link when available)* |
| LightBurn documentation | https://docs.lightburnsoftware.com/ |
| Fusion 360 CAM tutorials | https://www.autodesk.com/products/fusion-360/blog |
| CNC Cookbook feeds & speeds | https://www.cnccookbook.com/ |
| r/hobbycnc (Reddit) | https://www.reddit.com/r/hobbycnc/ |
| r/lasercutting (Reddit) | https://www.reddit.com/r/lasercutting/ |

---

## 📚 Recommended Reading / Watching

- *Machinery's Handbook* — authoritative machining reference
- CNC Cookbook's "G-Wizard" feeds & speeds methodology (free articles)
- LightBurn YouTube channel — official tutorials
- NYC CNC YouTube channel — practical Fusion 360 CAM walkthroughs
