# OpenMUPP v1 hardware details

## Sheets

| File | Content |
|------|---------|
| `openmupp-v1.kicad_sch` | Root sheet: MCU (U2), USB-C (J1) and its ESD part (U1), VBUS fuse (F1), crystal (Y1), probe debug header (J3), debug UART (J2), board ID, LEDs, key. |
| `target_interface.kicad_sch` | Level shifters, ESD, series resistors, target connector J4, `ADAPTER_ID` clamp, `VTREF` sense divider. |
| `power.kicad_sch` | 3.3 V LDO, adjustable VPP boost, VPP switch, target power switches (U12, U14). |
| `openmupp-v1.kicad_sym` | Project symbols (TPS2553). |

The power sheet has six inputs from the MCU: `VPP_EN` (PC14), `VPP_ON` (PC15), `VPP_PD` (PC5), `VPP_12V_ADJ` (PA5, DAC), `TARGET_PWR_EN` (PB8) and `TARGET_5V_EN` (PB5). It has five outputs: `VPP_SENSE` (PA4), `VPP_SENSE2` (PC1), `V5_SENSE` (PC0), `3V3_OUT_FAULT` (PA11) and `5V_OUT_FAULT` (PA12). It makes the global nets `VPP` and `VTREF`.

## Level shifting

The probe MCU always runs at 3.3 V. The target side of each shifter runs from `VTREF`, the target voltage.

| Target signal | Direction | Shifter |
|---------------|-----------|---------|
| TCK, TDI, TRST, `AUX1`, `AUX2` | Out | U3, direction pin `DIR_OUT` |
| TDO, RTCK, UART RX, nRESET read-back | In | U4, fixed target to probe |
| TCK, TDI, `AUX1` read-back | In | U4, fixed target to probe |
| TMS / SWDIO | Both | U5, direction pin `DIR_SWDIO` |
| UART TX | Out (default) or in | U6, direction pin `UART_TX_DIR` |
| nRESET / debugWIRE, drive | Out, open-drain | FDV301N (Q1), low side |

- **Idle state.** `DIR_OUT` and `DIR_SWDIO` have external 100 kΩ pull-downs (R26, R27). A floating direction pin selects target to probe, so the target side is high-impedance. This also holds while the MCU is in reset.
- **nRESET path.** Q1 has its source on GND and its drain on nRESET. The MCU never drives nRESET high. A 100 kΩ pull-down (R28) keeps the gate low while the MCU is in reset. U4 channel 4 reads the real line level back. The USART sees its own transmit, so it can detect collisions.
- **Output read-back.** U4 channels 5 to 7 read `AUX1`, TDI and TCK back from the connector side of the 33 Ω series resistors (`xAUX1`, `xTDI`, `xTCK`). Thus the firmware sees the real line level at J4, also while U3 drives the line. It can find a short, a target that drives against the probe, or a wrong `VTREF`. A 470 Ω resistor in each tap (R61, R60, R59) isolates the trace to U4 from the target line. Place these resistors near J4. With about 4 pF at the U4 input, the RC time is about 2 ns. The outputs go to PC8 (`AUX1_RB`), PC7 (`TDI_RB`) and PC6 (`TCK_RB`). This reverse order keeps the PCB traces from U4 to the MCU parallel. Each of these pins has a TIM8 channel (default map) and a TIM3 channel (full remap). Thus the firmware can use a timer capture on any read-back, for example to measure the TCK frequency or the loop delay. `AUX2` has no read-back yet. Channel 8 is free for it.
- **Spare channels.** U4 channel 8 is unused. Its B input is tied to GND, and its A output is not connected. `DIR` and `~OE` are tied to GND, so U4 always works from target to probe. U3 channels 6 to 8 are also unused. Their A pins (A6 to A8) connect together, and R62 (10 kΩ) pulls them down to GND. Their B pins (B6 to B8) connect together, and R63 (10 kΩ) pulls them down to GND. `DIR_OUT` changes direction, so either side can be the input. The input is always low, so the output always drives low into its 10 kΩ pull-down and there is no contention. Do not leave these pins open: the internal pull-downs are dynamic and do not hold an input low.
- **Pull-ups.** 2.2 kΩ to `VTREF` on SWDIO (R22). The one-wire interface needs the fast rise time. 10 kΩ to `VTREF` on TDO, RTCK, UART RX and nRESET. The shifters have dynamic 100 kΩ pull-downs, so an external pull-up must be 15 kΩ or less.
- **UART TX has its own shifter.** U6 has its own direction pin, `UART_TX_DIR` (PC9). R56 (100 kΩ) pulls it up to 3.3 V, so U6 drives the target by default. The firmware can set `UART_TX_DIR` low to read the line, for example for a single-wire UART. U3 shares one direction pin (`DIR_OUT`). While `DIR_OUT` is low, the target side of U3 is high-impedance. The UART bridge must work when the JTAG outputs are released, so UART TX does not use the free channels of U3. R53 (100 kΩ) pulls `UART_TX` (PA6) up to 3.3 V. Thus U6 keeps `T_UART_TX` high when PA6 is high-impedance, for example while the MCU is in reset. R53 and R56 together give this idle state.
- **Series resistors.** 33 Ω (R11 to R21) on all J4 signals except pin 16 (`ADAPTER_ID`). The shifter edges are fast.
- **VTref sense.** A 100 kΩ / 100 kΩ divider (R5, R6) and a 100 nF capacitor (C4) go to PB0.
- **Isolation.** A shifter isolates the target when `VTREF` is below 100 mV.
- **Round-trip delay.** The two translators add about 26 ns at 3.3 V and 34 ns at 1.8 V (maximum values). The firmware uses a sample delay at high clock rates.

## Target power

Two TPS2553 switches output to `VTREF`. U12 switches the 3.3 V rail. U14 switches `+5V`.

- `TARGET_PWR_EN` (PB8) high: U12 supplies 3.3 V to the target. The limit is about 300 mA.
- `TARGET_5V_EN` (PB5) high: U14 supplies 5 V to the target. The limit is about 300 mA. R42 (10 kΩ) is in series with the enable pin of U14.
- Both low: `VTREF` senses the target voltage. The parts block reverse current.

Each switch has an open-drain `~FAULT` output, active low. `3V3_OUT_FAULT` (U12) goes to PA11 and `5V_OUT_FAULT` (U14) goes to PA12. The lines have no external pull-up resistors. The firmware must enable the internal pull-ups before it reads the lines or enables their EXTI interrupts. The TPS2553 does not latch off on overcurrent. It stays in current limit and does a thermal cycle. Thus the firmware must turn off the switch when its fault line goes low.

Q4 (FDV301N) pulls the enable pin of U14 low when `TARGET_PWR_EN` is high. Thus 3.3 V has priority if the firmware sets both pins by mistake.

The interlock does not remove the overlap in a change from 5 V to 3.3 V. The firmware must use this sequence for each change:

1. If both switches are off, measure `VTREF_SENSE`. If the target has its own supply, do not turn on a switch.
2. Turn off both switches.
3. Wait at least 10 ms.
4. For a change from 5 V to 3.3 V, wait until `VTREF` is less than 3.4 V. `VTREF_SENSE` shows half of `VTREF`, so wait for less than 1.7 V.
5. Turn on one switch.

The polyfuse F1 and the target switch U14 decrease the 5 V target supply. The worst-case values below use these assumptions:

- VBUS is 4.75 V, the USB minimum. The cable drop is not included.
- F1 has its maximum resistance after a trip, 270 mΩ.
- U14 has its maximum on-resistance up to 105 °C, 140 mΩ.
- The probe itself uses about 100 mA (MCU with USB high speed, LEDs, shifters). This is an estimate, not a measurement. The boost (VPP) is off.

| Target supply | Current through F1 | `+5V` | `VTREF` |
|---------------|--------------------|-------|---------|
| 5 V at 300 mA | about 400 mA | 4.64 V | 4.6 V |
| 3.3 V at 300 mA | about 400 mA | 4.64 V | 3.26 V (U12 drops 0.04 V from the LDO output) |

The two target switches cannot be on at the same time, so F1 never carries both target currents.

## High voltage (VPP)

The MT3608 boost makes the VPP voltage. The boost passes its input through when it is off. Thus a P-FET switch (Q2) gates VPP. Q3 (MMBT3904, NPN) with emitter resistor R65 (470 Ω) forms a switched current sink for the gate of Q2.

R66 and R38 (5.1 kΩ each) divide `VPP_ON` (3.3 V) to about 1.65 V at the base of Q3. That divider keeps the PC15 current below 0.7 mA even in a fault state.

When Q3 turns on, it sinks about 2 mA through R36 (2.2 kΩ). That current sets the gate-source voltage of Q2 to about −4.5 V (−3.7 V to −5.3 V over tolerances). This is inside the ±12 V limit of the AO3401A. The 2 mA drive moves Q2 across its Miller plateau in about 1 µs to 2 µs. While Q3 is off, its collector is at the boost output, 14.7 V maximum, under the 40 V limit of the MMBT3904.

**Output capacitors.** C29 and C35 (10 µF, 25 V, X5R, 0805 each) are in parallel on `VPP_BOOST`. The DC bias decreases each one to about 2.4 µF at 14 V, so the total is about 5 µF. The MT3608 datasheet recommends 22 µF. The VPP load is small, so the ripple stays low. Do a check of the boost stability on the first board.

**Current limit.** R52 (33 Ω) is in series between `VPP_BOOST` and the source of Q2. Q5 (MMBT3906, PNP) senses the voltage across R52. The emitter of Q5 connects to `VPP_BOOST`, and the collector connects to the gate of Q2. The base connects to the source of Q2 through R4 (1 kΩ). R4 limits the base current of Q5 in a sudden short. When the voltage across R52 gets to about 0.55 V, Q5 turns on and pulls the gate of Q2 up. Q2 then holds the current at the limit. The limit is about 17 mA at 25 °C. It decreases to about 14 mA at 85 °C, because the base-emitter voltage of Q5 decreases by about 2 mV/°C.

Thus a short from pin 19 to GND, or to a clamped target pin, does not damage a part. In a short, Q2 dissipates VPP × 17 mA, about 0.25 W at 14.7 V. With a thermal resistance of about 125 °C/W, the junction temperature of Q2 increases by about 31 °C. The firmware must still switch off VPP when it finds a short (see `VPP_SENSE2` below).

The limit is for flash PIC and AVR parts. Their MCLR or RESET pin takes less than 1 mA, and at 1 mA R52 drops only 33 mV. The probe does not support EPROMs and EPROM-based PIC parts (for example PIC16C5x). These parts need 30 mA to 100 mA on VPP.

The DAC output on PA5 (DAC channel 2, net `VPP_12V_ADJ`) sets the VPP voltage. R34 (180 kΩ) and R35 (10 kΩ) are the feedback divider of the boost. R58 and R57 (20 kΩ each) inject the DAC voltage into the feedback node `VPP_FB`. C34 (100 nF) at the middle of R57 and R58 filters DAC noise. Place R57 near the FB pin of U13.

A higher DAC voltage gives a lower VPP. The values below use the typical 0.6 V feedback reference of the MT3608. The datasheet range is 0.588 V to 0.612 V:

| PA5 state | VPP |
|-----------|-----|
| 0 V (DAC at 0, or GPIO output low) | 14.1 V, the hardware maximum (13.6 V to 14.7 V with the FB and 1 % resistor tolerances) |
| High-impedance (reset, DAC off) | 11.4 V (11.0 V to 11.9 V) |
| About 2.02 V | 5 V |
| Higher | The boost passes its input through (about VBUS) |

VPP = 0.6 V + R34 × (0.6 V / R35 + (0.6 V − V<sub>DAC</sub>) / (R57 + R58)).

Each PA5 fault state gives a VPP between VBUS and the hardware maximum. Thus a firmware error cannot make more than 14.7 V. With worst-case tolerances, the hardware maximum is at least 13.6 V. Thus each board can make 13.5 V for parts that need it. The tolerances make the DAC setting for a given VPP inexact. Thus the firmware sets the DAC, reads `VPP_SENSE` and corrects the DAC until VPP is correct. The default of 11.4 V is more than VIHH of some PIC parts (8 V to 9 V). VIHH is the high voltage that the part needs on its MCLR pin to start programming. The hardware maximum is also more than the absolute maximum of some targets, for example 13 V on the AVR RESET pin. Thus the firmware must set the DAC before it sets `VPP_EN`, and it must check `VPP_SENSE` before it sets `VPP_ON`. Q2 keeps VPP off J4 until `VPP_ON` is high, so a wrong level never gets to the target if the firmware does this check. The firmware must also limit the DAC setting to the maximum VPP of each target family.

The boost cannot pull its output down. Thus the firmware must change the level in this order:

1. Set `VPP_ON` low.
2. Set the DAC to the new level.
3. Keep `VPP_EN` high. Wait until `VPP_SENSE` shows the new level, because C29 and C35 must discharge for a step down. Only the dividers discharge them, so a step from 14.1 V to 5 V takes about 0.7 s. If this takes more than 2 s, stop and report an error.
4. Set `VPP_ON` high.

`VPP_SENSE` measures the boost output through a divider (R47 100 kΩ, R48 27 kΩ). At 5 V, the ADC pin gets about 1.06 V. At 14.1 V, it gets about 3.0 V. The ADC reaches full scale at about 15.5 V, so the firmware can see an overshoot. The firmware reads it before it sets `VPP_ON`, and after a level change to see that C29 and C35 have discharged.

`VPP_SENSE2` (PC1) measures VPP after R52 and Q2, on the J4 side. The divider is R50 (100 kΩ) and R51 (27 kΩ), with C33 (100 nF). It has the same ratio as the `VPP_SENSE` divider. While VPP is on, the difference between the two readings is the voltage across R52 and Q2. Below the current limit, this is 33 mV per mA in R52. In the current limit, Q2 takes the remaining voltage, so the difference becomes large. Thus the firmware can see that Q2 switched, measure the VPP current, and find a short on pin 19. The 1 % divider tolerances can give an offset of up to about 0.3 V at 14 V. The firmware can measure this offset while pin 19 has no load, and subtract it. The divider loads pin 19 with 127 kΩ to GND. While VPP is off, `VPP_SENSE2` shows the run level or the reset level of pin 19 (see [Pin 19 states](#pin-19-states)).

The firmware must set **both** `VPP_EN` (PC14) and `VPP_ON` (PC15) high to apply VPP on J4 pin 19 (through R52 and Q2). Both pins have pull-downs. The firmware applies VPP only when the adapter ID shows a high-voltage adapter and the protocol needs VPP.

### Pin 19 states

A PIC MCLR pin and an AVR RESET pin need three levels: 0 V (reset), the target voltage (run) and VPP (program). Q6, R39 and D6 give these levels on J4 pin 19. Thus the high-voltage adapters need no reset circuit.

- Q6 (FDV301N) connects pin 19 to GND. `VPP_PD` (PC5) drives the gate. R64 (100 kΩ) holds the gate low while the MCU is in reset.
- R39 (10 kΩ) and D6 (BAT54) pull pin 19 up to `VTREF`. D6 has its anode on `VTREF`. While VPP is on, D6 blocks, so VPP does not feed current into `VTREF`. The leakage of D6 is 2 µA maximum at 25 V.

| State | `VPP_ON` | `VPP_PD` | Pin 19 |
|-------|----------|----------|--------|
| Reset | Low | High | 0 V. Q6 sinks `VTREF` / 10 kΩ, 0.55 mA maximum. |
| Run | Low | Low | `VTREF` minus the D6 drop (about 0.2 V at 0.1 mA) |
| Program | High | Low | VPP |
| Overlap | High | High | Q5 limits the current to about 17 mA. Q2 dissipates about 0.25 W. |

The overlap is a permitted state. The current limit is designed for a short on pin 19 for an unlimited time. Thus the board has no interlock between `VPP_ON` and `VPP_PD`. The firmware uses the overlap to make clean edges:

1. Program entry: set `VPP_PD` high, then `VPP_ON` high. Wait until Q2 is on (estimate: 5 µs, measure on the first board). Then set `VPP_PD` low. Pin 19 goes from 0 V to VPP directly, with no step at `VTREF`.
2. Program exit: set `VPP_PD` high, then `VPP_ON` low. Q6 pulls pin 19 to 0 V in less than 1 µs.

While `VPP_ON` is high and `VPP_PD` is high, `VPP_SENSE2` reads near 0 V. Thus the firmware can see an overlap that is too long.

**Reverse current through Q2.** In the run state, pin 19 can be higher than `VPP_BOOST`. When the boost is off, `VPP_BOOST` is `+5V` minus the drop of D3, about 4.35 V to 4.85 V. The body diode of Q2 conducts from pin 19 to `VPP_BOOST` when pin 19 is more than about 0.5 V higher. This occurs only with a target supply above about 5.3 V, or when the probe has no USB power and the target has its own supply. R39 limits the current to some tens of µA. D3 blocks the path into `+5V`. In this case the run level is about `VPP_BOOST` + 0.5 V. For a 5.5 V target this is about 4.9 V, more than 0.8 × VDD.

The VPP circuitry and the reset levels are on the main board. See [adapters/](../adapters/README.md) for the adapters.

## MCU support parts

The MCU (U2) is a CH32V307RCT6 in LQFP64. It has a QingKe V4F RISC-V core at 144 MHz, 256 KB flash and 64 KB SRAM.

- **No VCAP.** The CH32V307 has no `VCAP` pins. The supply pins `VBAT`, `VDDA`, `VDD_x` and `VIO_x` connect to 3.3 V.
- **Crystal.** Y1 is an 8 MHz crystal (YXC X50328MSB2GI, 5.0 × 3.2 mm, 2 pads) on PD0 (`OSC_IN`) and PD1 (`OSC_OUT`). The PLL multiplies 8 MHz by 18 to get 144 MHz. The USBHS PHY reference also comes from HSE. The datasheet recommends a crystal ESR of 80 Ω or less, and this crystal has 80 Ω maximum. Smaller 3.2 × 2.5 mm crystals at 8 MHz have a higher ESR, so do not use them here.
- **Load capacitors.** The crystal load capacitance (CL) is 20 pF. C2 and C3 are 30 pF C0G: 2 × (20 pF − 5 pF stray) = 30 pF. If the measured frequency is high, increase C2 and C3. If it is low, decrease them.
- **NRST.** C22 (100 nF) connects `NRST` (U2 pin 7) to GND. `NRST` also goes to J3 pin 5.
- **BOOT0 and key.** SW1 connects `BOOT0` (U2 pin 60) to 3.3 V. R7 (10 kΩ) pulls it down. Hold SW1 during reset to start the ROM bootloader. PB3 also reads the `BOOT0` net, so the firmware can use SW1 as a key. The key is active high.
- **BOOT1.** R54 (10 kΩ) pulls PB2 (`BOOT1`) down. With `BOOT0` high, `BOOT1` selects the boot source, so it must not float.
- **USB.** USB uses the high-speed port USBHS on PB6 (D−) and PB7 (D+). These pins connect to U1 directly, with no series resistors. The USB PHY of the MCU has the matching impedance. Route `USB_D-` and `USB_D+` as a 90 Ω differential pair. USBFS is not used. Its pins, PA11 and PA12, are the target power fault inputs, so the firmware must keep USBFS off.

- **Debug UART.** J2 (4 pins: 1 GND, 2 RX, 3 TX, 4 3.3 V) connects to UART5 on PD2 (RX) and PC12 (TX). It is a log port for the probe firmware. **It is not a target connector.**
- **USB supply sense.** R45 and R46 (100 kΩ each) and C8 (100 nF) divide `+5V` (after F1) by 2 to PC0 (`V5_SENSE`, ADC channel 10). The firmware reads it to see a weak USB supply or a hot F1, before it turns on the 5 V target supply or the boost.
- **Board ID.** R49 (10 kΩ) to 3.3 V and R3 (1 kΩ) to GND make a divider on PC2 (`BOARD_ID`, ADC channel 12). The firmware reads the ratio x = R3 / (R3 + R49) to identify the board revision. This revision has x = 0.091 (slot 1). The firmware decodes the board ID with 9 even windows: slot n is x = 0.1 n ± 0.05. Later revisions use an E24 value for R3 near the center of a window, for example 2.4 kΩ (x = 0.194, slot 2). The board ID does not use the 15-slot table of the adapter ID (see the [README](../README.md#adapter-boards-and-adapter-id)).

- **LEDs.** The LED resistors give each colour a similar brightness, about 20 mcd. The currents are about 1.4 mA (red), 0.55 mA (blue) and 0.2 mA (green). The blue and green LEDs have a forward voltage near 3 V, so their current changes much with the LED forward voltage. Expect about ±30 % brightness spread between boards. If necessary, adjust R8 (blue) or R9 (green).

## MCU pin map

Each probe signal uses a pin that exists on LQFP64 (`CH32V307RCT6`) and on QFN68 (`CH32V307WCU6`). No signal needs a remap that only the LQFP100 has.

| Function | Pin | Notes |
|----------|-----|-------|
| TCK / SWCLK / ISP SCK | PB13 | SPI2_SCK, master |
| TCK link | PC10 | SPI3_SCK (SPI3 remap), slave. R10 (0 Ω, fitted) connects PC10 to the TCK net. |
| TDI / ISP MOSI | PB15 | SPI2_MOSI |
| TDO / ISP MISO | PB14 | SPI2_MISO. Same net as PA3 (USART2_RX, for SWO). |
| TMS / SWDIO | PC11 | SPI3_MISO (SPI3 remap) for the JTAG fast path. TIM10_CH4 (default map) for the one-wire engine. One pin for output and input. |
| SWIM input | PA1 | TIM2_CH2 (default map), TIM5_CH2 as an alternative. R55 (0 Ω, fitted) connects PA1 to the TMS / SWDIO net. Keep PA1 a floating input when SWIM does not run. |
| `DIR_SWDIO` | PC3 | GPIO, with external pull-down. TIM10_CH3 (default map), the same timer as TMS. |
| `DIR_OUT` | PB10 | GPIO, with external pull-down |
| TRST, RTCK | PB9, PA8 | GPIO |
| nRESET / debugWIRE / UPDI drive (`SRST`) | PB12 | GPIO, to the gate of Q1. The CH32V307 USART cannot invert TX, so the firmware drives debugWIRE and UPDI output in software. |
| nRESET / debugWIRE / UPDI read-back (`SRST_RX`) | PB11 | USART3_RX, from U4 |
| TCK, TDI, `AUX1` read-back (`TCK_RB`, `TDI_RB`, `AUX1_RB`) | PC6, PC7, PC8 | Inputs, from U4 channels 7, 6 and 5. TIM8_CH1 to CH3 (default map), TIM3_CH1 to CH3 (full remap). |
| UART TX, UART RX | PA6, PA7 | UART7 (remap). See the note on the UART bridge below. |
| `AUX1`, `AUX2` | PA2, PA0 | Outputs in the `DIR_OUT` group |
| USB | PB6, PB7 | USBHS D− and D+ |
| `VTREF_SENSE`, `ADAPTER_ID` | PB0, PB1 | ADC channels 8 and 9 |
| `TARGET_PWR_EN` | PB8 | 3.3 V target switch (U12) |
| `TARGET_5V_EN` | PB5 | 5 V target switch (U14), through R42 |
| `VPP_EN`, `VPP_ON` | PC14, PC15 | Backup-domain pins: 3 mA, 2 MHz and 30 pF maximum. Static levels only. |
| `VPP_12V_ADJ` | PA5 | DAC channel 2. Sets VPP from 5 V to 14 V. High-impedance gives 11.4 V. |
| `V5_SENSE` | PC0 | ADC channel 10. `+5V` divided by 2 (R45, R46, C8). |
| `VPP_SENSE` | PA4 | ADC channel 4. Divider R47, R48 and C32 on the boost output (before Q2). |
| `VPP_PD` | PC5 | GPIO, to the gate of Q6. R64 pull-down. High pulls J4 pin 19 to 0 V. |
| `VPP_SENSE2` | PC1 | ADC channel 11. Divider R50, R51 and C33 on VPP after Q2 (J4 pin 19). |
| `3V3_OUT_FAULT`, `5V_OUT_FAULT` | PA11, PA12 | `~FAULT` of U12 and U14. Open-drain, active low. Use the internal pull-ups. |
| `UART_TX_DIR` | PC9 | Direction of U6. R56 pull-up: high is probe to target. |
| `BOARD_ID` | PC2 | ADC channel 12. Divider R49, R3. |
| Debug UART (`DBG_TX`, `DBG_RX`) | PC12, PD2 | UART5 on J2 |
| LED state 1 (`LED_STATE1`) | PC4 | D1 (blue) through R8 (1 kΩ). Active high. |
| LED state 2 (`LED_STATE2`) | PA10 | D4 (red) through R40 (1 kΩ). Active high. |
| LED USB (`LED_USB`) | PA9 | D2 (green) through R9 (3.3 kΩ). Active high. |
| Key | PB3 | Reads the `BOOT0` net (SW1), active high |
| `BOOT1` | PB2 | R54 pull-down |
| Crystal | PD0, PD1 | Y1, 8 MHz |
| Probe debug | PA13, PA14 | SWDIO, SWCLK on J3 |

R10 is fitted on purpose. The JTAG fast path of the firmware uses two SPI peripherals. SPI2 is the master and makes TCK on PB13. SPI3 (remap) is a slave and shifts TMS out on its MISO pin, PC11. SPI3 gets its clock from TCK through R10 on PC10. Thus TMS stays in step with TCK. Do not remove R10, or the fast path cannot shift TMS.

The UART bridge uses UART7 on its remap pins (AFIO `USART7_RM` = 01). The bridge needs DMA for RX, because an RX interrupt per byte loses bytes at high baud rates ([OpenMUPP#20](https://github.com/OpenMUPP/OpenMUPP/issues/20)). USART1 is not a good choice for two reasons:

- The USART1 TX and RX requests are on DMA1 channels 4 and 5. The JTAG fast path uses these channels for SPI2.
- USART1 is on APB2. The firmware halves PCLK2 while the ADC runs, so the USART1 baud rate divider must change at each switch. UART7 is on APB1 and does not see this switch.

The UART7 TX and RX requests are on DMA2 channels 8 and 9. The one-wire engine uses TIM10_UP on DMA2 channel 11 and a TIM10 sample channel. TIM10_CH1 (channel 8) and TIM10_CH3 (channel 9) share their DMA channel with UART7. Thus, when UART7 uses DMA, the sample channel must be TIM10_CH2 (DMA2 channel 10). UART8 on PC4 and PC5 is not a good choice: its RX request is on DMA2 channel 11, together with TIM10_UP.

R55 is fitted for SWIM, the debug protocol of the STM8. The STM8 sends its bits with its own clock. Thus the probe measures the low time of each bit with a timer in PWM input mode. This timer runs at the same time as TIM10, which sends the probe bits on PC11. Thus the input needs a second pin and a second timer. The counter reset needs channel 1 or 2 of the timer, and PA1 is TIM2_CH2. TIM2 has DMA requests for CC1 and CC2. TIM3 does not work: PB4 and PC6 are TIM3_CH1 (partial and full remap). In PWM input mode on channel 1, CC2 captures the low time, and TIM3 has no DMA request for CC2. TIM8_CH1 and TIM8_CH2 on PC6 and PC7 both have DMA requests, but these pins carry the TCK and TDI read-back.

These pins are not connected: PA15, PB4 and PC13. PC13 is a backup-domain pin with the same limits as PC14. The CH32V307 has no JTAG port, so PB3 is a GPIO after reset. The GPIO pins are floating inputs at reset. Thus the direction pins need their external pull resistors.
