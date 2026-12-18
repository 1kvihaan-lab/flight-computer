# Stardance · Revision C

**Hardware review candidate** · KiCad 10 · 54.5 × 86.225 mm · Four copper layers

Open [StardancePCB.kicad_pro](StardancePCB.kicad_pro) with the whole folder present. The [schematic](StardancePCB.kicad_sch) and [layout](StardancePCB.kicad_pcb) use KiCad's standard libraries plus the local symbol and footprint tables in this folder. Keep `Stardance.kicad_sym` and `Stardance.pretty` with the project.

The original STEP assembly, screenshots and technical guide in the repository describe a previous layout. **Do not use those files for Rev C mechanical fit or fabrication.** The original parts list identifies components by reference but leaves several device ratings and ordering codes open.

## Design changes

- Kept the 94 board references, values and pad numbers, board outline and mounting-hole positions. Restored C9 to the schematic using its existing footprint identifier. The USB footprint has a shorter silkscreen outline and unchanged pads.
- Redrew the schematic as 12 labeled sections on a single A2 sheet. Signal labels join sections. U3's auxiliary pins are modeled as inputs for mode 1 only. Keep the auxiliary interface disabled. The accelerometer supply returns are power inputs. Stacked auxiliary ground pins share visible ground connections.
- Connected R16 and R17 to 3.3 V as I²C pull-ups and C13 across the filtered GNSS supply. U6 has no independent backup supply. U3 pins 2 and 3 are grounded for mode 1. See the [ST pin table](https://www.st.com/resource/en/datasheet/lsm6dsox.pdf#page=9) and [u-blox integration manual](https://content.u-blox.com/sites/default/files/MAX-M10S_IntegrationManual_UBX-20053088.pdf#page=85).
- Fed U2 and its input capacitor from the common rail after D2 and D4. The rail called +5V is subject to diode drop. U8 EN uses the internal pull-up described in the [TPS54331 datasheet](https://www.ti.com/lit/ds/symlink/tps54331.pdf). The board has no battery charger.
- Moved J1 toward the lower edge and J3 toward the left edge. Grouped the buck components, shunt, bypass capacitors and clock parts. Routed USB data on the front with no layer changes. The antenna feed runs directly through C14 to J2. Added connector, switch, test-point and revision markings.

## Layout assumptions

| Layer | Role | Nominal copper |
| --- | --- | --- |
| F.Cu | Components, signals, power and ground fill | 35 µm |
| In1.Cu | Ground plane | 18 µm |
| In2.Cu | 3.3 V plane | 18 µm |
| B.Cu | Signals, power and ground fill | 35 µm |

The provisional 1.6 mm stack uses 0.16 mm outer dielectrics and a 1.154 mm core. The first 6.45 mm from the top edge is copper-free across the entire board. A named rule area blocks traces, vias, pads and pours on F.Cu, In1.Cu, In2.Cu and B.Cu, in addition to U1’s footprint keepout. All four fills stop at Y = 101.95 mm, 0.20 mm beyond the footprint keepout. The substrate remains in place. Keep metal hardware and wiring away from the marked antenna area on both sides. Verify wireless performance in the final enclosure per [Espressif’s module placement guidance](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/pcb-layout-design.html). This is a four-layer design. Switching the layer count back to two would disconnect the internal power distribution.

## Verification and limits

KiCad 10.0.9 electrical checks, design rules with refilled zones and schematic parity passed. The board's 94 reference/value pairs and pad identifiers were compared with the original. All 97 net groups from the electrically corrected schematic were compared by reference and pin after the redraw. The project uses the original rule severities and no new exclusions.

To repeat the checks from this directory with KiCad's standard libraries configured, run

```sh
kicad-cli sch erc --exit-code-violations -o ERC.rpt StardancePCB.kicad_sch
kicad-cli pcb drc --refill-zones --all-track-errors --schematic-parity --exit-code-violations -o DRC.rpt StardancePCB.kicad_pcb
```

**Open items before fabrication**

1. Confirm the input voltage range, source limits, operating load and peaks. Verify Q1's actual gate/drain/source order against pads 1/2/3. Check the exact fuse, TVS, Schottky, shunt, capacitor and inductor ratings against the selected parts. Generic values alone cannot establish safe operating limits.
2. Check converter compensation and the U2 current and thermal budget under the intended loads. Confirm supply sequencing, startup, ripple and temperature on a current-limited bench prototype.
3. Have the fabricator verify the stackup and impedance for USB and the GNSS feed. Review USB signal quality and return paths with the [ESP32-S3 layout guidance](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/pcb-layout-design.html). Check antenna clearance, connector fit and custom land patterns against the exact parts. Some footprints lack 3D models.
4. Confirm firmware pin assignments, boot straps, clock operation, sensor communication and storage on hardware. No prototype, EMC, RF, environmental or flight qualification has been performed.
