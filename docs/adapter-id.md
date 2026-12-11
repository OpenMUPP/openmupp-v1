# Adapter ID

J4 is the target connector of the probe. See [Target connector J4](../README.md#target-connector-j4) for the pinout and [hardware.md](hardware.md) for the circuit. The adapter boards are in [adapters/](../adapters/README.md).

An adapter board has connectors, wires and one ID resistor. The resistor goes from J4 pin 16 to GND. R30 (10 kΩ) pulls pin 16 up to 3.3 V. The firmware reads the ratio x = R<sub>ID</sub> / (R<sub>ID</sub> + 10 kΩ) on PB1. The ADC reference and R30 share the 3.3 V rail, so supply drift cancels. R44 (10 kΩ) in series and D5 (BAT54 Schottky diode) to 3.3 V protect PB1 (net `ADAPTER_ID_MCU`). They work when a 5 V target supply is on pin 16 by mistake. C13 (100 nF) from `ADAPTER_ID_MCU` to GND filters the ADC input. The firmware must use a long ADC sample time and keep the internal pull resistors off.

The AVR 10-pin connector uses the Atmel-ICE pinout. Three passive variants route the data pin to SWDIO:

| Variant | Protocols | ID |
|---------|-----------|----|
| A | JTAG, ISP, debugWIRE | 1 |
| B | PDI | 3 |
| C | TPI, aWire | 5 |

UPDI does not use SWDIO. It uses J4 pin 12 (nRESET), because the 2.2 kΩ pull-up on SWDIO is too strong for the UPDI pin of the target. See [adapters/README.md](../adapters/README.md#updi-on-j4-pin-12). A UPDI adapter variant for the Atmel-ICE 10-pin connector has no ID yet.

The adapter ID table has 15 slots. The firmware decodes the slot with the nearest nominal x. The edge between two slots is the midpoint of their nominal x values. A value on the edge goes to the higher slot. The IDs 1 to 15 are in the order of x.

| ID | R<sub>ID</sub> (E24, 1 %) | x | Accept window | Use |
|----|------------------|-------|---------------|-----|
| — | 0 Ω (short) | 0.000 | below 0.050 | Fault: pin 16 shorted to GND |
| 1 | 1.1 kΩ | 0.099 | 0.050 to 0.126 | Variant A |
| 2 | 1.8 kΩ | 0.153 | 0.126 to 0.183 | Free |
| 3 | 2.7 kΩ | 0.213 | 0.183 to 0.239 | Variant B |
| 4 | 3.6 kΩ | 0.265 | 0.239 to 0.292 | Free |
| 5 | 4.7 kΩ | 0.320 | 0.292 to 0.362 | Variant C |
| 6 | 6.8 kΩ | 0.405 | 0.362 to 0.428 | Arm adapter |
| 7 | 8.2 kΩ | 0.451 | 0.428 to 0.475 | Free |
| 8 | 10 kΩ | 0.500 | 0.475 to 0.523 | Pin-header adapter |
| 9 | 12 kΩ | 0.545 | 0.523 to 0.573 | Free |
| 10 | 15 kΩ | 0.600 | 0.573 to 0.633 | Free |
| 11 | 20 kΩ | 0.667 | 0.633 to 0.698 | Free |
| 12 | 27 kΩ | 0.730 | 0.698 to 0.763 | Free. The shield of the factory test rig uses this ID. |
| 13 | 39 kΩ | 0.796 | 0.763 to 0.822 | AVR high-voltage adapter |
| 14 | 56 kΩ | 0.848 | 0.822 to 0.875 | Free |
| 15 | 91 kΩ | 0.901 | 0.875 to 0.950 | PIC high-voltage adapter |
| — | open | 1.000 | above 0.950 | No adapter |

The x values of two neighbors are 0.045 or more apart. Thus the margin from the nominal x to an edge is 0.0225 or more. The firmware does a compile-time check of this spacing. The firmware treats a free slot as "unknown adapter". The firmware enables VPP only for IDs 13 and 15.

**Earlier table.** An earlier table had 9 slots with even windows (slot n is 0.1 n ± 0.05). The 15-slot table gives new IDs to all adapters except variant A (ID 1). Variants B and C also changed their resistors, from 2.4 kΩ to 2.7 kΩ and from 4.3 kΩ to 4.7 kΩ. No firmware release and no built adapter use the earlier table.

**Error budget.** The worst-case error must stay well below the half spacing of 0.0225.

| Source | Error in x | Note |
|---|---|---|
| R30 and R<sub>ID</sub>, 1 % each | ±0.005 | x · (1 − x) · 2 %. The maximum is at x = 0.5. |
| Temperature, 100 ppm/K each, ±40 K | ±0.002 | Use parts with a TCR of 100 ppm/K or better. |
| ADC offset and INL | ±0.0016 | CH32V307 data sheet V3.9, table 4-44: offset ±4 LSB, INL ±2.5 LSB. These are typical values. The data sheet gives no maximum. |
| PB1 leakage, 1 µA maximum | ±0.0045 at x = 0.5, ±0.006 at ID 15 | The source impedance is R44 (10 kΩ) plus R30 ∥ R<sub>ID</sub>: 10 kΩ · (1 + x). This is 15 kΩ at x = 0.5 and 19 kΩ at ID 15. |
| D5 (BAT54) reverse leakage | not known | The data sheet gives the maximum at 25 V reverse. At 0 V to 3.3 V reverse, the leakage is much lower, but it increases with temperature. |
| Sum | about ±0.013 | The worst case over x is near x = 0.5. At high x, the leakage row increases, but the resistor row decreases more. |

The margin is then about 0.01 in x.

**Board ID.** The board ID (R3, see [hardware.md](hardware.md)) uses the same divider circuit on PC2, but the firmware decodes it with the 9 even windows (0.1 n ± 0.05). Board revision 2 uses 2.4 kΩ (x = 0.194). This value is too near an edge of the 15-slot table.
