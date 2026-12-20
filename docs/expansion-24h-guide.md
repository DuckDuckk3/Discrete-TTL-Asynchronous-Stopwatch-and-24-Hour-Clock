# Expansion guide: upgrading 00–59 s to 00:00:00–23:59:59

## Step 1 — Add `MINUTES` block (Mod-60)
Duplicate the exact `SECONDS` Mod-60 stage:
- `7×` T-FF (`4` for `M_Units`, `3` for `M_Tens`)
- `2×` `74LS47` (`D = GND` on `M_Tens`)
- `2×` Common Anode 7-seg displays plus `14× 220 Ω` resistors
- `2×` NAND (`74LS00`) for `Mod-10` and `Mod-6`
- `2×` AND (`74LS08`) to merge auto-reset with global `RST'`
- **Cascade:** connect **`S_Tens Q2`** (`U7:A` pin 15) to **`M_Units CLK`**.

## Step 2 — Add `HOURS` block (Mod-24)
Requires **`6×` T-FF** (`3× 74LS76A`):
- `H_Units` (`0` to `9`): 4× T-FF (`H_U3..H_U0`)
- `H_Tens` (`0` to `2`): 2× T-FF (`H_T1, H_T0`), tying **`C = D = GND`** on the `H_Tens` `74LS47`
- **Cascade:** connect **`M_Tens Q2`** to **`H_Units CLK`**, and **`H_Units Q3`** to **`H_Tens CLK`**.

### Mod-24 reset wiring (uses 2 NAND and 3 AND gates)
1. `NAND_10` = `NAND(H_U3, H_U1)` (clears `H_Units` at `10`, generating falling edge `H_U3↓` to clock `H_Tens`)
2. `NAND_24` = `NAND(H_T1, H_U2)` (first state where `24 = 10 0100₂`; `H_U3 = 0` so no false clock hits `H_Tens`)
3. `CLR'_H_Tens` = `AND(NAND_24, RST')` -> `CLR'` of `H_T0, H_T1`
4. `CLR'_H_Units` = `AND(NAND_10, CLR'_H_Tens)` -> `CLR'` of `H_U0..H_U3`

## Step 3 — Physical IC packing budget

| IC type | Gates or FFs used | Packages needed | Spare capacity |
| :--- | :---: | :---: | :--- |
| `74LS76A` (2 FF/IC) | `7 + 7 + 6 + 1 = 21` | **11** | **1 spare FF** (2 Hz to 1 Hz quartz divider) |
| `74LS00` (4 NAND/IC) | `2 + 2 + 2 = 6` | **2** | **2 spare NAND** (`Start/Pause` SR debounce latch) |
| `74LS08` (4 AND/IC) | `1 + 2 + 2 + 3 = 8` | **2** | **0 spare** (100% utilized) |
| `74LS47` | `6` | **6** | — |
| 7-seg Common Anode | `6` | **6** | — |
