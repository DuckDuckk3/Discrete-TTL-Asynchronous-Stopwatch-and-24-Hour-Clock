# IC pinout reference (`NE555` and `74LS` TTL family)

> **Critical warning:** `VCC` and `GND` pins differ across `74LS76A`, `74LS73A`, and `74LS107A`. Always inspect the IC marking before applying `+5 V`.

## 1. Dual JK flip-flop comparison

| Part | Package | `VCC (+5 V)` | `GND` | Has `PRE'` (`S'`)? | Trigger |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`74LS76A`** (recommended) | DIP-16 | **Pin 5** | **Pin 13** | Yes (active-LOW) | Negative-edge |
| **`74LS73A`** | DIP-14 | **Pin 4** | **Pin 11** | No (`CLR'` only) | Negative-edge |
| **`74LS107A`** | DIP-14 | **Pin 14** | **Pin 7** | No (`CLR'` only) | Negative-edge |

### `74LS76A` (DIP-16) pin table
| Pin | Signal | Project connection | Pin | Signal | Project connection |
| :---: | :---: | :--- | :---: | :---: | :--- |
| 1 | `1CLK` | Incoming clock | 16 | `1K` | `+5 V` |
| 2 | `1PRE'` (`S`) | `+5 V` | 15 | `1Q` | BCD output and next `CLK` |
| 3 | `1CLR'` (`R`) | Clear bus | 14 | `1Q'` | Unconnected (NC) |
| 4 | `1J` | `+5 V` | 13 | **`GND`** | `0 V` |
| 5 | **`VCC`** | `+5 V` | 12 | `2K` | `+5 V` |
| 6 | `2CLK` | Previous `1Q` (or `R4` on `U7:B`) | 11 | `2Q` | BCD output and next `CLK` |
| 7 | `2PRE'` (`S`) | `+5 V` | 10 | `2Q'` | Unconnected (NC) |
| 8 | `2CLR'` (`R`) | Clear bus (`+5 V` on `U7:B`) | 9 | `2J` | `+5 V` |

## 2. `74LS47` — BCD-to-7-segment decoder and driver (DIP-16)

| Pin | Signal | Connection | Pin | Signal | Connection |
| :---: | :---: | :--- | :---: | :---: | :--- |
| 1 | `B` (weight 2) | Counter `Q1` | 16 | **`VCC`** | `+5 V` |
| 2 | `C` (weight 4) | Counter `Q2` (`GND` on `HH` tens) | 15 | `f` | Segment `f` via `220 Ω` |
| 3 | **`LT'`** | **`+5 V`** (real hardware) | 14 | `g` | Segment `g` via `220 Ω` |
| 4 | **`BI'/RBO'`** | **`+5 V`** (real hardware) | 13 | `a` | Segment `a` via `220 Ω` |
| 5 | **`RBI'`** | **`+5 V`** (real hardware) | 12 | `b` | Segment `b` via `220 Ω` |
| 6 | `D` (weight 8) | Counter `Q3` (`GND` on `SS`/`MM`/`HH` tens) | 11 | `c` | Segment `c` via `220 Ω` |
| 7 | `A` (weight 1) | Counter `Q0` | 10 | `d` | Segment `d` via `220 Ω` |
| 8 | **`GND`** | `0 V` | 9 | `e` | Segment `e` via `220 Ω` |

## 3. `74LS00` (quad 2-input NAND) and `74LS08` (quad 2-input AND) — DIP-14

| Pin | Signal | Pin | Signal |
| :---: | :---: | :---: | :---: |
| 1 | `1A` | 14 | **`VCC` (`+5 V`)** |
| 2 | `1B` | 13 | `4B` |
| 3 | `1Y` (out) | 12 | `4A` |
| 4 | `2A` | 11 | `4Y` (out) |
| 5 | `2B` | 10 | `3B` |
| 6 | `2Y` (out) | 9 | `3A` |
| 7 | **`GND` (`0 V`)** | 8 | `3Y` (out) |

Tie all unused gate inputs to `GND` or `+5 V` on physical boards.

## 4. `NE555` timer (DIP-8)

| Pin | Name | Connection (astable ~1.053 Hz) |
| :---: | :---: | :--- |
| 1 | `GND` | `0 V` |
| 2 | `TRIG` (`TR`) | Tied to pin 6 and `C1` (`+`) |
| 3 | `OUT` (`Q`) | To `U9:C` pin 10 |
| 4 | `RESET` (`R`) | `+5 V` |
| 5 | `CTRL` (`CV`) | `C2 = 10 nF` (or `100 nF`) ceramic cap to `GND` |
| 6 | `THRES` (`TH`) | Tied to pin 2 and `R2` (`68 kΩ`) |
| 7 | `DISCH` (`DC`) | Junction of `R1` (`1 kΩ` to `+5 V`) and `R2` (`68 kΩ`) |
| 8 | `VCC` | `+5 V` |
