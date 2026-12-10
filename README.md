# Makera Z1 Open Lab

A public build log and reference library for work done on the [Makera Z1](https://makera.com/) desktop CNC mill and its optional 5W diode laser module.

This repository tracks real machine work: projects, CAM settings, material tests, tooling, and maintenance notes. It is intended as a practical operating notebook, including mistakes, adjustments, and repeatable settings.

## What You Will Find Here

- Project folders with source files, exports, and job notes
- Material test data with settings that worked (and did not)
- Tool library definitions for common CAM workflows
- Maintenance and calibration records
- Quick-reference resources for setup and troubleshooting

## Repository Layout

| Path | Purpose |
|---|---|
| [projects/](./projects/) | Self-contained project folders with assets, outputs, and documentation |
| [materials-and-settings/](./materials-and-settings/) | Material test logs, parameter notes, and [materials-log.csv](./materials-and-settings/materials-log.csv) |
| [tool-library/](./tool-library/) | Reusable tool definitions and presets for CAM and engraving software |
| [maintenance/](./maintenance/) | Calibration notes, firmware history, machine upkeep logs, and modifications |
| [resources/](./resources/) | Cheat sheets, fixtures, wiring references, and external links |

## Quick Start

1. Open [projects/README.md](./projects/README.md) to choose a project structure.
2. Review [materials-and-settings/README.md](./materials-and-settings/README.md) for known-safe starting parameters.
3. Confirm your tooling against [tool-library/README.md](./tool-library/README.md).
4. Run the pre-flight checklist below before cutting or engraving.
5. Log your results in [materials-log.csv](./materials-and-settings/materials-log.csv).

## Machine Snapshot

| Attribute | Value |
|---|---|
| Machine | Makera Z1 |
| Work area (X x Y x Z) | 200 x 200 x 100 mm |
| 4th axis work area (optional module) | Diameter 80 mm x 150 mm length |
| Spindle | 150 W, 0 to 13,000 RPM, closed-loop speed control |
| Collet | 1/8" (3.175 mm) standard; 1/4", 6 mm, 4 mm and 3 mm optional |
| Max travel speed | 1200 mm/min (Z1), 2000 mm/min (Z1 Pro) |
| Laser module | Optional, 5W diode, 445 nm |
| Controller | Smoothieware-based motion firmware, plus Makera firmware on the ESP32 (Wi-Fi/Bluetooth) |
| Software | Makera Studio, Makera App, LightBurn, Fusion 360, VCarve |
| Connectivity | USB, Wi-Fi, Bluetooth (Wi-Fi setup) |

## Pre-Flight Safety Checklist

Use this checklist before every job.

| # | Check | Done |
|---|---|---|
| 1 | Ventilation and fume extraction are running | ☐ |
| 2 | Proper laser safety eyewear is worn for laser jobs | ☐ |
| 3 | Workpiece is securely clamped or vacuum-held | ☐ |
| 4 | Tool is fully seated in the quick-change collet (bit collar against the collet) | ☐ |
| 5 | Work zero and Z zero are set and verified | ☐ |
| 6 | CAM preview and machine origin match | ☐ |
| 7 | Feed-hold and emergency stop are immediately accessible | ☐ |
| 8 | First 30 seconds are monitored at the machine | ☐ |

## Standard Workflow

1. Design in CAD or vector tools.
2. Generate toolpaths in CAM.
3. Verify setup and run pre-flight checks.
4. Start job, monitor, and adjust as needed.
5. Record final settings and outcomes for future runs.

## Contributing Notes

Small, practical updates are welcome, especially:

- Material settings validated on real jobs
- Tooling changes with measurable outcomes
- Setup or maintenance notes that improve repeatability

## License

This repository is licensed under the [Apache License 2.0](./LICENSE), unless a subfolder explicitly states otherwise.
