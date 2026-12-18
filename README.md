# Stardance Flight Computer

Stardance is an ESP32-S3 telemetry board that records position, motion, altitude and power use.

**Rev C · Four layers · Hardware review pending**  
[Read the design changes and outstanding checks](pcb/README.md) · [View the schematic](docs/Stardance-Rev-C.pdf) · [Design journal](docs/JOURNAL.md)

<p align="center">
  <img src="docs/images/Stardance-Rev-C.png" alt="Stardance revision C board layout with USB at the bottom and the antenna at the top" height="480">
  <img src="docs/images/Stardance-Rev-C-back.png" alt="Rear silkscreen and ESP32 antenna clearance" height="480">
</p>

The marked antenna strip is clear of copper on all four layers. Some parts lack 3D models. All 94 board references remain in the KiCad project.

## Project files

| Design | Files |
| --- | --- |
| KiCad 10 | [Project](pcb/StardancePCB.kicad_pro) · [Board layout](pcb/StardancePCB.kicad_pcb) · [Schematic](pcb/StardancePCB.kicad_sch) |
| Bill of materials | [Spreadsheet](bom/Stardance%20BOM.xlsx) · [CSV](bom/BOM_Formatted.csv) |
| Earlier revision | [Technical guide](docs/README.md) · [STEP](cad/StardancePCB.step) · [Board](docs/images/board.png) · [PCB](docs/images/PCB.png) · [Schematic](docs/images/Schematic.png) |

Keep the full [pcb folder](pcb/) together so KiCad can load the custom libraries. The earlier STEP file and images predate the Rev C connector moves.
