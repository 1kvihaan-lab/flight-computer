# Stardance Flight Computer

I designed Stardance so I could look back at a rocket flight and see how high it went, how fast it spun, and where it landed.

Stardance is a four-layer board built around an ESP32-S3. It’s designed to save sensor readings to a microSD card so I can graph them after the flight. I kept the top 6.45 mm of all four layers free of copper to leave room for the ESP32 antenna.

<p align="center">
  <img src="docs/images/Stardance-Rev-C.png" alt="Front of the Stardance Rev C board" width="42%">
  <img src="docs/images/Stardance-Rev-C-back.png" alt="Back of the board showing the antenna clearance and connector labels" width="42%">
</p>

## What’s on the board

The IDs in the tables match the labels in the [schematic](docs/Stardance-Rev-C.pdf). Some parts don’t appear in the renders because they’re missing 3D models.

### Sensors and data logging

| Parts | What they do |
| --- | --- |
| U1 · ESP32-S3-WROOM-1 | Reads the sensors and handles data logging, Wi-Fi and Bluetooth. |
| U3 · LSM6DSOX and U11 · ADXL372 | The LSM6DSOX measures acceleration and rotation. The ADXL372 picks up stronger bursts of acceleration. |
| U5 · BMP388 and U10 · TMP102 | The BMP388 measures air pressure to estimate altitude. The TMP102 measures temperature. |
| U6 · MAX-M10S, J2, C14 | The satellite receiver tracks position. J2 connects an external antenna through C14. |
| FB1, C12–C13, R5 | The ferrite bead and capacitors filter the receiver’s power. R5 keeps its reset pin high. |
| U9 · PCF8563T, Y1, C27–C28 | The clock keeps time for each reading. The crystal and two capacitors set its timing. |
| J3, R6–R10, C16–C17 | The microSD socket holds the card. The resistors keep idle signal lines high, and the capacitors smooth the power supply. |
| R16–R17 | Pull up the two I²C lines shared by the clock, temperature sensor and power monitor. |

### Power and controls

| Parts | What they do |
| --- | --- |
| J1, R3–R4 | USB-C carries power and data. The two resistors tell the power source that the board draws power. |
| J4, F1, D1, Q1, R11 | The battery input uses a fuse, a surge protection diode and a MOSFET with a gate resistor for reverse polarity protection. |
| U7 · INA228 and R13 | The monitor measures battery voltage and reads the voltage drop across a 10 mΩ resistor to calculate current. |
| U8 · TPS54331, L2, D3, C19–C22 | The switching regulator, inductor, diode and capacitors step battery voltage down to 5 V. |
| R12, R14–R15, C24–C26, C31 | These parts set the regulator’s output voltage and help it start up and stay stable. |
| D2, D4, U2 · AP2112K-3.3, C4–C5 | The diodes let either power source feed the 3.3 V regulator. C4 and C5 smooth its input and output. USB-C doesn’t charge the battery. |
| C1–C2, C6–C11, C15, C18, C29–C30 | These capacitors help keep the supply voltage steady near the chips. |
| SW1–SW2, R1–R2, C3 | The BOOT and RESET buttons control startup. The resistors and capacitor set the default pin states and reset timing. |
| D5, R26 | The LED shows when the 3.3 V supply is on. R26 limits its current. |
| J5, R18–R25, J6 | J5 has eight PWM outputs, each with a series resistor. J6 carries serial data, power and ground. |
| TP1–TP6, H1–H4 | Six probe pads expose power, ground and debug signals. Four mounting holes fit M3 screws. |

## Project files

Open [StardancePCB.kicad_pro](pcb/StardancePCB.kicad_pro) in KiCad 10. Keep the [pcb folder](pcb/) together so the custom libraries load.

- [Board layout](pcb/StardancePCB.kicad_pcb) and [schematic](pcb/StardancePCB.kicad_sch) ([PDF](docs/Stardance-Rev-C.pdf))
- Parts list in [Excel](bom/Stardance%20BOM.xlsx) or [CSV](bom/BOM_Formatted.csv)
- [Design journal](docs/JOURNAL.md) and [Rev C notes](pcb/README.md)

The [STEP model](cad/StardancePCB.step) and [older guide](docs/README.md) show an earlier layout. The USB-C and microSD connectors have moved since then.
