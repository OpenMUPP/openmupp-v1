# OpenMUPP v1 probe board

OpenMUPP v1 is a multi-protocol programming and debug probe.
The design is open hardware.
The board name is `OpenMUPP v1`.
The KiCad 10 project is in this repository.

## What the board does

- It runs **USB CDC, CMSIS-DAP v2 and EDBG (AVR) at the same time** in one firmware image.
- It transfers data **faster than the original Versaloon Mini**. The core runs at 144 MHz, and USB runs at high speed (480 Mbit/s).
- It connects to targets from **1.2 V to 5 V** through level shifters. A 1.2 V target is limited to about 5 MHz.
- It supplies the target with **3.3 V or 5 V (up to about 300 mA)**.
- It makes an adjustable **VPP of 5 V to 14 V** for high-voltage programming of AVR and PIC parts.
- It has **one target connector (J4)**. An adapter board plugs onto J4 and maps it to each target pinout.

## Hardware overview

```mermaid
flowchart LR
    usb["USB-C (J1)"] --> fuse["Polyfuse F1<br/>1.1 A<br/>+5V"]
    fuse --> ldo["3.3 V LDO"]
    fuse --> boost["Boost (U13)<br/>5 V to 14 V"]
    ldo --> mcu["CH32V307RCT6 (U2)<br/>3.3 V"]
    mcu <--> ls["Level shifters<br/>U3 to U6"]
    ls --> esd["33 Ω series resistors<br/>and ESD diodes"]
    esd --> j4["Target connector J4<br/>2 × 10, 2.54 mm"]

    ldo --> tps33["3.3 V target switch<br/>TPS2553 (U12)"]
    fuse --> tps5["5 V target switch<br/>TPS2553 (U14)"]
    tps33 --> vtref(("VTREF"))
    tps5 --> vtref
    vtref --> j4

    boost --> vpp["VPP switch<br/>P-FET (Q2)"]
    vpp --> j4
    pd["Pin 19 pull-down<br/>N-FET (Q6), pull-up to VTREF"] --> j4

    mcu -- "TARGET_PWR_EN" --> tps33
    mcu -- "TARGET_5V_EN" --> tps5
    mcu -- "VPP_12V_ADJ<br/>(DAC: 5 V to 14 V)" --> boost
    mcu -- "VPP_EN, VPP_ON" --> vpp
    mcu -- "VPP_PD" --> pd
    boost -- "VPP_SENSE" --> mcu
```

| Block | Part | Notes |
|-------|------|-------|
| MCU | CH32V307RCT6, LQFP64 (U2) | QingKe V4F RISC-V, 144 MHz, 256 KB flash, 64 KB SRAM. 8 MHz crystal (Y1). |
| USB | USB-C receptacle (J1), USBLC6-2SC6 (U1) | USB 2.0 high speed (USBHS on PB6, PB7). 5.1 kΩ CC resistors. |
| 3.3 V rail | XC6220B331MR-G LDO | Supplies the MCU and the target power switch. |
| VBUS protection | 1.1 A polyfuse (F1), 2.2 A trip, 16 V | At 4.75 V VBUS, expect `+5V` at about 4.6 V or more at full load. See [Target power](docs/hardware.md#target-power). |
| Target power (3.3 V or 5 V) | TPS2553 (U12, 3.3 V), TPS2553 (U14, 5 V), FDV301N interlock (Q4) | Current limit about 300 mA (ILIM 91 kΩ) on each rail. Both outputs join `VTREF`. See [Target power](docs/hardware.md#target-power). |
| VPP (5 V to 14 V) | MT3608 boost (U13), AO3401A P-FET (Q2), FDV301N driver (Q3), MMBT3906 current limit (Q5), FDV301N pull-down (Q6) | The firmware sets the level with the DAC on PA5 (`VPP_12V_ADJ`). Current limit about 17 mA. Pin 19 has three states: 0 V, `VTREF` and VPP. See [High voltage (VPP)](docs/hardware.md#high-voltage-vpp). |
| Level shifters | SN74LXC8T245 (U3, U4), SN74LXC1T45 (U5, U6) | All parts work from 1.1 V to 5.5 V. |
| Reset path | FDV301N (Q1), U4 channel 4 | Q1 pulls nRESET low. U4 reads the line back. |
| ESD | TPD4E05U06 (U8 to U10) | On all J4 signals except the supplies. |
| Probe debug | J3 (5-pin SWD), J2 (4-pin UART) | J3 debugs the probe MCU only. J2 is the log port of the probe firmware. **They are not target connectors.** |
| User I/O | SW1 (key and BOOT0), LEDs D1 (blue) and D4 (red) for state, D2 (green) for USB | |

### Target connector J4

J4 is a 2 × 10 IDC header, 2.54 mm. The footprint in the schematic is `Connector_IDC:IDC-Header_2x10_P2.54mm_Horizontal`. Use a shrouded and keyed header. VPP is on pin 19, so a shifted plug must not fit.

| Pin | Signal | Pin | Signal |
|-----|--------|-----|--------|
| 1 | `VTREF`: target voltage sense, and target supply when the probe powers the target | 2 | Reserved (no connect) |
| 3 | GND | 4 | TMS / SWDIO / data (`DIR_SWDIO`) |
| 5 | GND | 6 | TCK / SWCLK / SCK |
| 7 | GND | 8 | TDO / SWO / MISO |
| 9 | GND | 10 | TDI / MOSI |
| 11 | RTCK | 12 | nRESET / debugWIRE, open-drain |
| 13 | UART TX (probe output) | 14 | UART RX (probe input) |
| 15 | TRST | 16 | Adapter ID (ADC, 3.3 V domain) |
| 17 | `AUX1` | 18 | `AUX2` |
| 19 | VPP (0 V, `VTREF`, or 5 V to 14 V) | 20 | GND |

- **Target power is on pin 1.** One pin carries the sense and the supply. The limit is about 300 mA at 3.3 V and at 5 V.
- **Pin 2 is reserved.** A later adapter that needs a second supply pin can use it, with its own switch.
- **Pin 16 goes to the adapter only.** It never goes to the target.

### Adapter boards and adapter ID

An adapter board has connectors, wires and one ID resistor. The resistor goes from J4 pin 16 to GND. R30 (10 kΩ) pulls pin 16 up to 3.3 V. The firmware reads the ratio x = R<sub>ID</sub> / (R<sub>ID</sub> + 10 kΩ) on PB1. The ADC reference and R30 share the 3.3 V rail, so supply drift cancels. R44 (10 kΩ) in series and D5 (BAT54 Schottky diode) to 3.3 V protect PB1 (net `ADAPTER_ID_MCU`). They work when a 5 V target supply is on pin 16 by mistake. C13 (100 nF) from `ADAPTER_ID_MCU` to GND filters the ADC input. The firmware must use a long ADC sample time and keep the internal pull resistors off.

The AVR 10-pin connector uses the Atmel-ICE pinout. Three passive variants route the data pin to SWDIO:

| Variant | Protocols | ID |
|---------|-----------|----|
| A | JTAG, ISP, debugWIRE | 1 |
| B | PDI | 2 |
| C | TPI, aWire | 3 |

UPDI does not use SWDIO. It uses J4 pin 12 (nRESET), because the 2.2 kΩ pull-up on SWDIO is too strong for the UPDI pin of the target. See [adapters/README.md](adapters/README.md#updi-on-j4-pin-12). A UPDI adapter variant for the Atmel-ICE 10-pin connector has no ID yet.

The adapter ID table has 15 slots. The firmware decodes the slot with the nearest nominal x. The edge between two slots is the midpoint of their nominal x values. A value on the edge goes to the higher slot. The table is in the order of x, not in the order of the ID.

| ID | R<sub>ID</sub> (E24, 1 %) | x | Accept window | Use |
|----|------------------|-------|---------------|-----|
| — | 0 Ω (short) | 0.000 | below 0.050 | Fault: pin 16 shorted to GND |
| 1 | 1.1 kΩ | 0.099 | 0.050 to 0.126 | Variant A |
| 10 | 1.8 kΩ | 0.153 | 0.126 to 0.183 | Free |
| 2 | 2.7 kΩ | 0.213 | 0.183 to 0.239 | Variant B |
| 11 | 3.6 kΩ | 0.265 | 0.239 to 0.292 | Free |
| 3 | 4.7 kΩ | 0.320 | 0.292 to 0.362 | Variant C |
| 4 | 6.8 kΩ | 0.405 | 0.362 to 0.428 | Arm adapter |
| 12 | 8.2 kΩ | 0.451 | 0.428 to 0.475 | Free |
| 5 | 10 kΩ | 0.500 | 0.475 to 0.523 | Pin-header adapter |
| 13 | 12 kΩ | 0.545 | 0.523 to 0.573 | Free |
| 6 | 15 kΩ | 0.600 | 0.573 to 0.633 | Free |
| 14 | 20 kΩ | 0.667 | 0.633 to 0.698 | Free |
| 7 | 27 kΩ | 0.730 | 0.698 to 0.763 | Free |
| 8 | 39 kΩ | 0.796 | 0.763 to 0.822 | AVR high-voltage adapter |
| 15 | 56 kΩ | 0.848 | 0.822 to 0.875 | Reserved for a high-voltage adapter (see below) |
| 9 | 91 kΩ | 0.901 | 0.875 to 0.950 | PIC high-voltage adapter |
| — | open | 1.000 | above 0.950 | No adapter |

The x values of two neighbors are 0.045 or more apart. Thus the margin from the nominal x to an edge is 0.0225 or more. The firmware does a compile-time check of this spacing. The firmware treats a free slot as "unknown adapter". The firmware enables VPP only for IDs 8 and 9.

**ID rule.** Earlier firmware decodes 9 even windows: slot n is 0.1 n ± 0.05. A new value gets the ID of an old slot when two conditions are true. The earlier firmware decodes the value into that slot with a margin. The old slot has no built adapter. This rule gives IDs 2, 3 and 7. ID 6 keeps 15 kΩ. The other new values get IDs 10 to 15. Thus the earlier firmware and the current firmware show the same ID for IDs 1 to 9. The planned variants B and C changed from 2.4 kΩ to 2.7 kΩ and from 4.3 kΩ to 4.7 kΩ. ID 7 changed from 24 kΩ to 27 kΩ. No built adapter uses the old values.

**ID 15 and VPP.** The earlier firmware enables VPP on slots 8 and 9 (x from 0.75 to 0.95), up to 12.5 V or 13.5 V. It reads ID 15 (x = 0.848) as slot 8 or 9. Thus use ID 15 only for a high-voltage adapter that accepts 13.5 V on J4 pin 19. No other new value is in this range. An adapter with an ID of 10 or more needs firmware with the 15-slot table. With earlier firmware, it shows the name of a neighbor slot, and it also allows the protocols of that slot.

**Error budget.** The worst-case error must stay well below the half spacing of 0.0225.

| Source | Error in x | Note |
|---|---|---|
| R30 and R<sub>ID</sub>, 1 % each | ±0.005 | x · (1 − x) · 2 %. The maximum is at x = 0.5. |
| Temperature, 100 ppm/K each, ±40 K | ±0.002 | Use parts with a TCR of 100 ppm/K or better. |
| ADC offset and INL | ±0.0016 | CH32V307 data sheet V3.9, table 4-44: offset ±4 LSB, INL ±2.5 LSB. These are typical values. The data sheet gives no maximum. |
| PB1 leakage, 1 µA maximum | ±0.0045 at x = 0.5, ±0.006 at ID 9 | The source impedance is R44 (10 kΩ) plus R30 ∥ R<sub>ID</sub>: 10 kΩ · (1 + x). This is 15 kΩ at x = 0.5 and 19 kΩ at ID 9. |
| D5 (BAT54) reverse leakage | not known | The data sheet gives the maximum at 25 V reverse. At 0 V to 3.3 V reverse, the leakage is much lower, but it increases with temperature. |
| Sum | about ±0.013 | The worst case over x is near x = 0.5. At high x, the leakage row increases, but the resistor row decreases more. |

The margin is then about 0.01 in x.

**Board ID.** The board ID (R3, see [docs/hardware.md](docs/hardware.md)) uses the same divider circuit on PC2, but the firmware decodes it with the 9 even windows (0.1 n ± 0.05). Board revision 2 uses 2.4 kΩ (x = 0.194). This value is too near an edge of the 15-slot table.

The adapter schematics are in [adapters/](adapters/README.md). Each adapter has a female 2 × 10 header that plugs directly onto J4. No ribbon cable is necessary.

See [docs/hardware.md](docs/hardware.md) for the sheets, level shifting, target power, VPP and the MCU pin map.

## Firmware

The firmware is the `openmupp` project. The CH32V307 has a ROM bootloader. It can program the flash through USB (WCH ISP protocol). The bootloader can also use USART1 (PA9, PA10), but on this board these pins drive LEDs and have no connector. Hold SW1 (BOOT0) during reset to start it. The firmware port to the CH32V307 is in progress. A firmware jump to the bootloader is not available yet.

Related repositories:

- Firmware: <https://github.com/OpenMUPP/openmupp>
- Drivers: <https://github.com/armint/ch32v00x-system> and <https://github.com/armint/ch32v00x-art>

## Getting started

### Requirements

- KiCad 10.0.6 or newer.
- The shared footprint libraries. They are not public. The PCB file has a copy of each footprint, so you can open and edit the board without them. The project uses the nicknames `resistors`, `capacitors`, `headers`, `connectors`, `inductors` and `sot`. The stock KiCad libraries (`Package_*`, `Connector_IDC`, `Diode_SMD`, `LED_SMD`, `Crystal`, `Fuse`, `Button_Switch_SMD`) must also be present.

### Open the project

1. Clone this repository.
2. Open `openmupp-v1.kicad_pro`.

The board and the schematic open without the shared footprint libraries. To change a footprint, edit the copy in the PCB file.

The project symbol library `openmupp-v1` is in the repository. `sym-lib-table` links it with `${KIPRJMOD}`.

### Conventions

- **Reference designators are unique across all sheets.** Check before you add a part.
- **Every part has an `LCSC` field** for JLCPCB assembly. Prefer parts from the JLCPCB basic library. Each extended part costs a setup fee.
- **Small N-FETs:** use the FDV301N (LCSC C15310). V<sub>GS(th)</sub> is 1.06 V maximum, so a gate drive of 1.8 V turns it on. The limits are 25 V V<sub>DS</sub> and 8 V V<sub>GS</sub>.
- **Footprints:** check the pads against the datasheet land pattern.
- **Checks:** run ERC after each change. Look for shorted nets and for unconnected pins.

## License

Copyright Armin van der Togt 2026.

This design is licensed under the CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S-2.0). See [LICENSE](LICENSE).
The design has no warranty. Refer to the licence for the applicable conditions.
