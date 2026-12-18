# Stardance Flight Computer

I designed Stardance so I could look back at a rocket flight and see how high it went, how fast it spun, and where it landed.

The board uses an ESP32-S3 to read the sensors and save the data to a microSD card. GPS tracks position, a pressure sensor helps estimate altitude, and two accelerometers and a gyroscope measure motion. The board also has a clock to timestamp readings and sensors for temperature, voltage, and current.

<p align="center">
  <img src="docs/images/Stardance-Rev-C.png" alt="Front of the Stardance Rev C board" width="42%">
  <img src="docs/images/Stardance-Rev-C-back.png" alt="Back of the board showing the antenna clearance and connector labels" width="42%">
</p>

## Where the project stands

Rev C is a four-layer board that can run on USB-C or battery power. I kept copper off all four layers under the ESP32 antenna. Some parts don’t show up in the renders because they’re missing 3D models.

The design passed KiCad’s electrical and layout checks. I still need to test power, sensor readings, data logging, and wireless range on a physical board.

## Project files

Open [StardancePCB.kicad_pro](pcb/StardancePCB.kicad_pro) in KiCad 10. Keep the [pcb folder](pcb/) together so the custom libraries load.

- [Board layout](pcb/StardancePCB.kicad_pcb) and [schematic](pcb/StardancePCB.kicad_sch) ([PDF](docs/Stardance-Rev-C.pdf))
- Parts list in [Excel](bom/Stardance%20BOM.xlsx) or [CSV](bom/BOM_Formatted.csv)
- [Design journal](docs/JOURNAL.md) and [Rev C notes](pcb/README.md)

The [STEP model](cad/StardancePCB.step) and [older guide](docs/README.md) show an earlier layout. The USB-C and microSD connectors have moved since then.
