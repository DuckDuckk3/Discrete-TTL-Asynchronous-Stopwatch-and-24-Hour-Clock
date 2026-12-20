# Schematic designator map — v1.0 Proteus prototype (00 to 59 s)

Every designator and pin number below was verified directly from the full-resolution (`1352x730`) Proteus 8 schematic frames (`assets/proteus-prototype-00-59s.png` and `assets/proteus-counting-16.png`).

## Component inventory (9 physical ICs)

| Designator | Part | Physical IC # | Role in circuit |
| :--- | :--- | :---: | :--- |
| **`U1`** | `NE555` | IC 1 | Astable ~1.053 Hz clock generator |
| **`U2:A`** | `74LS76` | IC 2 (half A) | Seconds units bit 0 (`S_U0`, weight 1) |
| **`U2:B`** | `74LS76` | IC 2 (half B) | Seconds units bit 1 (`S_U1`, weight 2) |
| **`U3:A`** | `74LS76` | IC 3 (half A) | Seconds units bit 2 (`S_U2`, weight 4) |
| **`U3:B`** | `74LS76` | IC 3 (half B) | Seconds units bit 3 (`S_U3`, weight 8) |
| **`U4:A`** | `74LS00` | IC 4 (gate A) | Mod-10 NAND: `NAND(S_U1, S_U3)` |
| **`U4:B`** | `74LS00` | IC 4 (gate B) | Mod-6 NAND: `NAND(S_T1, S_T2)` |
| **`U5`** | `74LS47` | IC 5 | Seconds units BCD decoder (top 7-seg LED) |
| **`U6:A`** | `74LS76` | IC 6 (half A) | Seconds tens bit 0 (`S_T0`, weight 1) |
| **`U6:B`** | `74LS76` | IC 6 (half B) | Seconds tens bit 1 (`S_T1`, weight 2) |
| **`U7:A`** | `74LS76` | IC 7 (half A) | Seconds tens bit 2 (`S_T2`, weight 4) |
| **`U7:B`** | `74LS76` | IC 7 (half B) | **Start and pause control toggle T-FF** |
| **`U8`** | `74LS47` | IC 8 | Seconds tens BCD decoder (bottom 7-seg LED, `D` tied to `GND`) |
| **`U9:A`** | `74LS08` | IC 9 (gate A) | Units clear merge: `U4:A · RST'` |
| **`U9:B`** | `74LS08` | IC 9 (gate B) | Tens clear merge: `U4:B · RST'` |
| **`U9:C`** | `74LS08` | IC 9 (gate C) | Clock gate: `U7:B Q · U1 OUT` |
| `R1` | `1 kΩ` | — | `NE555` charging resistor (`+5 V` to pin 7) |
| `R2` | `68 kΩ` | — | `NE555` charge and discharge resistor (pin 7 to pins 2 and 6) |
| `R3` | `10 kΩ` | — | Pull-up resistor for `Reset` button (active-LOW) |
| `R4` | `10 kΩ` | — | Pull-up resistor for `Start/Pause` button (falling edge) |
| `C1` | `10 µF` | — | `NE555` timing electrolytic capacitor |
| `C2` | `10 nF` | — | `NE555` pin 5 (`CV`) bypass capacitor in Proteus |

## Pin-by-pin netlist

| Net name | Source pin | Destination pin(s) |
| :--- | :--- | :--- |
| `CLK_RAW` | `U1` pin 3 (`Q` / `OUT`) | `U9:C` pin 10 |
| `BTN_RUN` | Top button and `R4` pull-up | `U7:B` pin 6 (`CLK`) |
| `RUN_EN` | `U7:B` pin 11 (`Q`) | `U9:C` pin 9 |
| `CLK_GATED` | `U9:C` pin 8 (out) | `U2:A` pin 1 (`CLK`) |
| `S_U0` | `U2:A` pin 15 (`Q`) | `U2:B` pin 6 (`CLK`), `U5` pin 7 (`A`) |
| `S_U1` | `U2:B` pin 11 (`Q`) | `U3:A` pin 1 (`CLK`), `U5` pin 1 (`B`), `U4:A` pin 1 |
| `S_U2` | `U3:A` pin 15 (`Q`) | `U3:B` pin 6 (`CLK`), `U5` pin 2 (`C`) |
| `S_U3` | `U3:B` pin 11 (`Q`) | `U5` pin 6 (`D`), `U4:A` pin 2, **`U6:A` pin 1 (`CLK`)** |
| `NAND_10` | `U4:A` pin 3 (out) | `U9:A` pin 1 |
| `RST_BTN'` | Bottom button and `R3` pull-up | `U9:A` pin 2, `U9:B` pin 5 |
| `CLR_U'` | `U9:A` pin 3 (out) | `U2:A` pin 3, `U2:B` pin 8, `U3:A` pin 3, `U3:B` pin 8 |
| `S_T0` | `U6:A` pin 15 (`Q`) | `U6:B` pin 6 (`CLK`), `U8` pin 7 (`A`) |
| `S_T1` | `U6:B` pin 11 (`Q`) | `U7:A` pin 1 (`CLK`), `U8` pin 1 (`B`), `U4:B` pin 4 |
| `S_T2` | `U7:A` pin 15 (`Q`) | `U8` pin 2 (`C`), `U4:B` pin 5 (and `M_U0 CLK` in v2.0) |
| `NAND_6` | `U4:B` pin 6 (out) | `U9:B` pin 4 |
| `CLR_T'` | `U9:B` pin 6 (out) | `U6:A` pin 3, `U6:B` pin 8, `U7:A` pin 3 |

> **Proteus note:** Pins `3 (LT')`, `4 (BI'/RBO')`, and `5 (RBI')` of `U5` and `U8` are left unconnected in Proteus (which simulates them HIGH), and LED anodes tie directly to `+5 V` with no series resistors drawn. On a physical breadboard, **always tie pins 3, 4, and 5 to `+5 V` and add `220 Ω` resistors per segment**.
