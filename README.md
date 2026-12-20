# Discrete TTL asynchronous stopwatch and 24-hour clock (00:00:00 to 23:59:59)

![Logic family](https://img.shields.io/badge/Logic-74LS%20TTL-0F766E)
![Clock](https://img.shields.io/badge/Clock-NE555%20~1.05Hz-EA580C)
![Simulation](https://img.shields.io/badge/Simulated-Proteus%208-1D4ED8)
![License](https://img.shields.io/badge/License-MIT-green)

A pure hardware **asynchronous (ripple) digital stopwatch and 24-hour clock** built entirely with discrete **74LS TTL integrated circuits**, with zero microcontrollers and zero firmware.
This repository documents:
- **v1.0 (verified prototype):** A working **00 to 59 second (Mod-60)** asynchronous stopwatch using **7 counting T-FF stages** (plus 1 toggle control flip-flop inside 4× `74LS76` ICs), **2 push buttons** (`Start/Pause` and `Reset`), an **NE555** ~1.053 Hz clock (`U1`), and **2-digit Common Anode 7-segment LED** displays.
- **v2.0 (scalable architecture):** Verified Boolean logic, cascading rules, SVG block diagram, timing analysis, and full bill of materials (BOM) to expand the prototype into a complete **`00:00:00` to `23:59:59` (`HH:MM:SS`)** stopwatch and clock.

![Proteus simulation demo](assets/demo-simulation.gif)

---

## Table of contents

- [Features](#features)
- [System architecture](#system-architecture)
- [Theory of operation](#theory-of-operation)
- [Scaling to 00:00:00 to 23:59:59 (Mod-24)](#scaling-to-000000-to-235959-mod-24)
- [Bill of materials (BOM)](#bill-of-materials-bom)
- [Propagation delay and timing analysis](#propagation-delay-and-timing-analysis)
- [Simulation and verification](#simulation-and-verification)
- [Hardware assembly and troubleshooting](#hardware-assembly-and-troubleshooting)
- [Repository structure](#repository-structure)
- [Documentation index](#documentation-index)
- [License](#license)

---

## Features

- **100% discrete TTL logic:** Built with `NE555`, `74LS76`, `74LS00`, `74LS08`, and `74LS47` ICs.
- **True asynchronous ripple design:** Each flip-flop output (`Q`) directly drives the `CLK` input of the next stage.
- **Two-button user interface:**
  - **Start and pause button (`R4` = 10 kΩ pull-up):** Toggles counting state via `U7:B` (dedicated JK/T flip-flop latch). Powers up halted at `00`.
  - **Reset button (`R3` = 10 kΩ pull-up, active-LOW):** Asynchronously clears all counting flip-flops to `00` (`00:00:00`) without clearing `U7:B`.
    - Pressing `Reset` while **paused** clears to `00` and stays paused.
    - Pressing `Reset` while **running** clears to `00` and immediately resumes counting.
- **Modular cascading:** Identical Mod-60 blocks chain directly into `SS`, `MM`, and a Mod-24 `HH` block.

---

## System architecture

![System block diagram for 24-hour expansion](assets/block-diagram-24h.svg)

### v1.0 verified prototype (`00` to `59` seconds, Proteus designators `U1` to `U9`)

```text
  [Button 1: Start/Pause] (R4=10k pull-up)
             │
             ▼
      ┌─────────────┐
      │ U7:B 74LS76 │ (T-FF latch: J=K=PRE'=CLR'=1)
      │  (control)  │
      └──────┬──────┘
             │ Q (pin 11 -> U9:C pin 9)
             ▼
┌────────┐  ┌──────────┐    ┌──────────────────────┐    ┌───────────┐    ┌───────┐
│ U1     ├──► U9:C     ├───►│  Mod-10 units (0–9)  ├───►│  74LS47   ├───►│ 7-seg │
│ NE555  │  │ (74LS08) │    │ U2:A,U2:B,U3:A,U3:B  │BCD │   (U5)    │    │  LED  │
│~1.05Hz │  └──────────┘    └──────────┬───────────┘    └───────────┘    └───────┘
└────────┘                             │ Q3 (U3:B pin 11, falling edge 9 -> 0)
                                       ▼
                            ┌──────────────────────┐    ┌───────────┐    ┌───────┐
                            │   Mod-6 tens (0–5)   ├───►│  74LS47   ├───►│ 7-seg │
                            │   U6:A, U6:B, U7:A   │BCD │   (U8)    │    │  LED  │
                            └──────────────────────┘    └───────────┘    └───────┘

  [Button 2: Reset] (R3=10k pull-up, active-LOW) -> U9:A (pin 2) and U9:B (pin 5) -> CLR' of 7 T-FFs
```

See [`hardware/wiring-guides/schematic_designator_map.md`](hardware/wiring-guides/schematic_designator_map.md) for the exact pin-by-pin netlist verified against the Proteus 8 schematic.

---

## Theory of operation

### 1. NE555 astable clock generator (`U1`)

Configured with $R_1 = 1\text{ k}\Omega$, $R_2 = 68\text{ k}\Omega$, $C_1 = 10\ \mu\text{F}$, and pin 5 (`CV`) bypassed by $C_2 = 10\text{ nF}$ (Proteus schematic):

$$t_H = \ln(2)\cdot(R_1 + R_2)\cdot C_1 \approx 0.4783\text{ s}, \qquad t_L = \ln(2)\cdot R_2\cdot C_1 \approx 0.4713\text{ s}$$

$$T = t_H + t_L \approx 0.9496\text{ s} \implies f \approx \mathbf{1.053\text{ Hz}}, \qquad \text{Duty cycle} \approx \mathbf{50.36\%}$$

> **Accuracy note:** At nominal RC values, the clock runs **+5.31% fast** (~+4585 s or ~1 h 16 m over 24 hours). See [`docs/timing-and-accuracy.md`](docs/timing-and-accuracy.md) for trimmer calibration and a 32.768 kHz quartz crystal upgrade.

### 2. Asynchronous Mod-60 counter (7 counting T-FF stages)

Each `74LS76` operates as a **negative-edge-triggered T-FF** (`J = K = PRE' = +5V`):

| Stage | Proteus flip-flops | Range | Clock source | Auto-reset state | Active-LOW clear equation |
| :--- | :--- | :---: | :--- | :---: | :--- |
| **Seconds units** | `U2:A, U2:B, U3:A, U3:B` (4) | `0–9` | `U9:C` pin 8 | `10` (`1010₂`) | $\overline{\text{CLR}}_{\text{U}} = \overline{(Q_3 \cdot Q_1)} \cdot \overline{\text{RST}}$ (`U4:A` to `U9:A`) |
| **Seconds tens** | `U6:A, U6:B, U7:A` (3) | `0–5` | `U3:B` pin 11 (`Q3`) | `6` (`110₂`) | $\overline{\text{CLR}}_{\text{T}} = \overline{(Q_2 \cdot Q_1)} \cdot \overline{\text{RST}}$ (`U4:B` to `U9:B`) |

Full derivations, truth tables, and design rationale are in [`docs/theory-of-operation.md`](docs/theory-of-operation.md), [`docs/state-transition-tables.md`](docs/state-transition-tables.md), and [`docs/design-decisions.md`](docs/design-decisions.md).

---

## Scaling to `00:00:00` to `23:59:59` (Mod-24)

1. **Minutes (`MM`, Mod-60):** Duplicate the seconds Mod-60 block (7 T-FFs). Drive `M_Units CLK` from `S_Tens Q2` (`U7:A` pin 15, falling edge on `59 -> 00`).
2. **Hours (`HH`, Mod-24):** Use **6 T-FFs** (4 for units `0–9`, 2 for tens `0–2`). Drive `H_Units CLK` from `M_Tens Q2` and `H_Tens CLK` from `H_Units Q3`:
   - $\text{NAND}_{10} = \overline{H_{U3} \cdot H_{U1}}$ (normal `09 -> 10` and `19 -> 20` rollover)
   - $\text{NAND}_{24} = \overline{H_{T1} \cdot H_{U2}}$ (resets both hours digits at `24 -> 00:00`)
   - $\overline{\text{CLR}}_{H\_\text{Tens}} = \text{NAND}_{24} \cdot \overline{\text{RST}}$
   - $\overline{\text{CLR}}_{H\_\text{Units}} = \text{NAND}_{10} \cdot \overline{\text{CLR}}_{H\_\text{Tens}}$

### IC utilization summary (`00:00:00` to `23:59:59`)
- **Flip-flops (`74LS76A`):** `7 (SS) + 7 (MM) + 6 (HH) + 1 (Start/Pause) = 21` -> **11× `74LS76A`** (1 spare FF).
- **NAND (`74LS00`):** `2 + 2 + 2 = 6 gates` -> **2× `74LS00`** (2 spare gates usable as an SR debounce latch).
- **AND (`74LS08`):** `1 (CLK) + 2 (SS) + 2 (MM) + 3 (HH) = 8 gates` -> **2× `74LS08`** (100% utilized).

Step-by-step wiring guide: [`docs/expansion-24h-guide.md`](docs/expansion-24h-guide.md).

---

## Bill of materials (BOM)

CSV sheets live in [`hardware/bom/`](hardware/bom/):
- [`bom_prototype_00_59s.csv`](hardware/bom/bom_prototype_00_59s.csv) — exact v1.0 bench list (preserving check marks from `assets/bom-reference.png`).
- [`bom_full_24h.csv`](hardware/bom/bom_full_24h.csv) — scaled v2.0 shopping list for `00:00:00` to `23:59:59`.

| Part | v1.0 (`00–59 s`) | v2.0 (`23:59:59`) | Notes |
| :--- | :---: | :---: | :--- |
| `NE555` (or 32.768 kHz crystal) | 1 | 1 | ~1.053 Hz astable clock |
| `74LS76A` (dual JK-FF) | 4 | **11** | Avoid mixing pinouts with `74LS73` or `74LS107` |
| `74LS47` (BCD decoder) | 2 | **6** | Open-collector, Common Anode |
| `74LS00` (quad NAND) | 1 | **2** | Mod-10, Mod-6, and Mod-24 decoding |
| `74LS08` (quad AND) | 1 | **2** | Clock gate and reset merge |
| 7-segment Common Anode LED | 2 | **6** | `SS`, `MM`, and `HH` |
| Resistors `220 Ω` (safe replacement) | 14 (BOM lists `Trở 18` ×2) | **42** | See LED current safety warning in `hardware/bom/README.md` |
| `10 kΩ` pull-up and push buttons | 2 / 2 | **2 / 2** | `Start/Pause` and `Reset` |
| Ceramic caps (`104` / `100 nF`, plus `C2 = 10 nF` option) | 4 | **12+** | `NE555` pin 5 bypass and IC decoupling |
| Regulated `+5 V DC` supply | >= 0.3 A | **>= 1.0 A** | Clean rail for 21 ICs and 6 LED digits |

---

## Propagation delay and timing analysis

At typical `74LS76A` switching delays (~15 to 20 ns per flip-flop at 5 V):
- **v1.0 (7 cascaded FFs):** ~140 ns worst-case FF ripple (plus ~25 ns reset decode path).
- **v2.0 (20 cascaded FFs):** ~400 ns worst-case FF ripple (plus ~25 ns reset decode path).
- Compared to a **1,000,000,000 ns (1 s)** period, ripple delay occupies **< 0.00005%** of one cycle.

---

## Simulation and verification

Verified in **Proteus 8 Professional** (recorded 47.5 s run). Full observed timeline and test matrix: [`simulation/v1_mod60_prototype/simulation_notes.md`](simulation/v1_mod60_prototype/simulation_notes.md).

![Proteus counting state 16](assets/proteus-counting-16.png)

---

## Hardware assembly and troubleshooting

1. **Resistor safety:** Replace bare `18 Ω` (`Trở 18`) with **180 Ω to 330 Ω per segment** to protect LEDs and `74LS47` outputs (max 24 mA sink per segment).
2. **Flip-flop pinout trap:** `74LS76A` uses **DIP-16 (`VCC=5, GND=13`)**, `74LS73A` uses **DIP-14 (`VCC=4, GND=11`)**, and `74LS107A` uses **DIP-14 (`VCC=14, GND=7`)**.
3. **74LS47 control pins:** On real boards, tie `LT'` (pin 3), `BI'/RBO'` (pin 4), and `RBI'` (pin 5) to **`+5 V`** (Proteus defaults them high even when left open).
4. **Button debouncing:** Use the 2 spare NAND gates on `74LS00` (in v2.0) or an RC filter plus `74LS14` Schmitt trigger on `Start/Pause`.

Full bring-up order and fault table: [`hardware/wiring-guides/breadboard_assembly_guide.md`](hardware/wiring-guides/breadboard_assembly_guide.md) and [`docs/troubleshooting.md`](docs/troubleshooting.md).

---

## Repository structure

```text
ttl-tff-stopwatch-24h/
├── README.md
├── LICENSE
├── .gitignore
├── CONTRIBUTING.md
├── CHANGELOG.md
├── .github/
│   ├── GITHUB_METADATA.md
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md
│       └── feature_request.md
├── assets/
│   ├── README.md
│   ├── block-diagram-24h.svg
│   ├── bom-reference.png
│   ├── demo-simulation.gif
│   ├── proteus-counting-16.png
│   └── proteus-prototype-00-59s.png
├── simulation/
│   ├── v1_mod60_prototype/
│   │   ├── README.md
│   │   └── simulation_notes.md
│   └── v2_24h_expansion/
│       ├── README.md
│       └── expansion_verification_matrix.md
├── hardware/
│   ├── bom/
│   │   ├── README.md
│   │   ├── bom_prototype_00_59s.csv
│   │   └── bom_full_24h.csv
│   ├── wiring-guides/
│   │   ├── breadboard_assembly_guide.md
│   │   ├── pinout_74ls_reference.md
│   │   └── schematic_designator_map.md
│   └── kicad/
│       └── README.md
├── docs/
│   ├── design-decisions.md
│   ├── expansion-24h-guide.md
│   ├── state-transition-tables.md
│   ├── testing-checklist.md
│   ├── theory-of-operation.md
│   ├── timing-and-accuracy.md
│   └── troubleshooting.md
└── slides/
    ├── README.md
    └── presentation-script-vi.md
```

---

## Documentation index

| Document | Description |
| :--- | :--- |
| [`docs/theory-of-operation.md`](docs/theory-of-operation.md) | Core operating principles, NE555 equations, and ripple counter logic |
| [`docs/state-transition-tables.md`](docs/state-transition-tables.md) | Complete bit-by-bit truth tables for Mod-10, Mod-6, Mod-24, and control buttons |
| [`docs/timing-and-accuracy.md`](docs/timing-and-accuracy.md) | RC tolerance drift table, trimmer calibration, and 32.768 kHz quartz upgrade |
| [`docs/design-decisions.md`](docs/design-decisions.md) | Engineering trade-offs (ADRs) explaining every architectural choice |
| [`docs/expansion-24h-guide.md`](docs/expansion-24h-guide.md) | Step-by-step cascading guide from `00–59 s` to `00:00:00–23:59:59` |
| [`docs/troubleshooting.md`](docs/troubleshooting.md) | Breadboard debugging matrix for common TTL and LED faults |
| [`docs/testing-checklist.md`](docs/testing-checklist.md) | Printable lab verification sign-off sheet |
| [`hardware/wiring-guides/schematic_designator_map.md`](hardware/wiring-guides/schematic_designator_map.md) | Exact Proteus pin-by-pin netlist for `U1` to `U9` |
| [`hardware/wiring-guides/pinout_74ls_reference.md`](hardware/wiring-guides/pinout_74ls_reference.md) | Complete DIP pinouts and `74LS76/73/107` warning table |
| [`hardware/wiring-guides/breadboard_assembly_guide.md`](hardware/wiring-guides/breadboard_assembly_guide.md) | Staged physical assembly and multimeter verification steps |

---

## License

Released under the [MIT License](LICENSE). Replace `<your-name>` in `LICENSE` before publishing.
