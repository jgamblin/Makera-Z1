# A-Axis (4th Axis) Connector Pinout

Pinout of the 4th axis (A axis) connector on the Makera Z1 / Z1 Pro. This is the port at the rear-left inside the machine that the 4th Axis Module cable plugs into.

Makera does not publish this pinout. It was measured on a Makera Z1 Pro.

## Connector

**Molex Micro-Fit 3.0**, dual row, 2 x 4 (8 circuits), 3.0 mm pitch.

## Pinout

View: from the bed, looking toward the back of the machine.

![A-axis connector pinout diagram](a-axis-connector-pinout.svg)

| Row | Left | Right |
|---|---|---|
| 1 | A-coil | B-coil |
| 2 | A-coil | B-coil |
| 3 | GND | 24V |
| 4 | A-sig | 5V |

## Signals

| Signal | Description |
|---|---|
| A-coil (x2) | Stepper motor coil A (left column, rows 1 and 2) |
| B-coil (x2) | Stepper motor coil B (right column, rows 1 and 2) |
| GND | Ground |
| 24V | 24 V supply |
| 5V | 5 V supply |
| A-sig | A-axis limit switch signal. Pulled up to 3.3 V by default; pulling it to 0 V turns the sensor off. |

## Notes

- The A-axis motor is an open-loop NEMA17 stepper. Each coil pair should measure a few ohms between its two pins. Swapping the two wires of one coil reverses the direction of rotation.
- The 24V and 5V pins sit next to the signal and ground pins. Take care when probing a live connector: shorting 24V or 5V to A-sig can damage the controller.
- Do not plug or unplug the 4th axis cable while the machine is powered on.
