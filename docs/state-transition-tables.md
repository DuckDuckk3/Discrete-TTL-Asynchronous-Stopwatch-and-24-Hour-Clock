# State transition tables

## 1. Mod-10 units counter (`U2:A`, `U2:B`, `U3:A`, `U3:B`)

| Decimal | `Q3` | `Q2` | `Q1` | `Q0` | `U4:A` `NAND(Q1,Q3)` | `U3:B` `Q3` edge (carry to tens) | Action |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 0 | 0 | 0 | 0 | 0 | 1 | — | Display `0` |
| 1 | 0 | 0 | 0 | 1 | 1 | — | Display `1` |
| 2 | 0 | 0 | 1 | 0 | 1 | — | Display `2` |
| 3 | 0 | 0 | 1 | 1 | 1 | — | Display `3` |
| 4 | 0 | 1 | 0 | 0 | 1 | — | Display `4` |
| 5 | 0 | 1 | 0 | 1 | 1 | — | Display `5` |
| 6 | 0 | 1 | 1 | 0 | 1 | — | Display `6` |
| 7 | 0 | 1 | 1 | 1 | 1 | — | Display `7` |
| 8 | 1 | 0 | 0 | 0 | 1 | Rising `0 -> 1` | Display `8` (no trigger) |
| 9 | 1 | 0 | 0 | 1 | 1 | Holds `1` | Display `9` |
| **10 (transient)** | **1** | 0 | **1** | 0 | **0** | **Falling `1 -> 0` after clear** | **Async clear to `0000`, tens +1** |

## 2. Mod-6 tens counter (`U6:A`, `U6:B`, `U7:A`)

| Decimal | `Q2` | `Q1` | `Q0` | `U4:B` `NAND(Q1,Q2)` | `U7:A` `Q2` edge (carry to `MM` in v2.0) | Action |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 0 | 0 | 0 | 0 | 1 | — | Display `0` |
| 1 | 0 | 0 | 1 | 1 | — | Display `1` |
| 2 | 0 | 1 | 0 | 1 | — | Display `2` |
| 3 | 0 | 1 | 1 | 1 | — | Display `3` |
| 4 | 1 | 0 | 0 | 1 | Rising `0 -> 1` | Display `4` (no trigger) |
| 5 | 1 | 0 | 1 | 1 | Holds `1` | Display `5` |
| **6 (transient)** | **1** | **1** | 0 | **0** | **Falling `1 -> 0` after clear** | **Async clear to `000`, `MM` +1** |

## 3. Mod-24 hours counter (v2.0: `H_T1`, `H_T0`, `H_U3..H_U0`)

| Hour | `H_T1` | `H_T0` | `H_U3` | `H_U2` | `H_U1` | `H_U0` | `NAND_10` | `NAND_24` | Action |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `00` to `09` | 0 | 0 | 0..1 | 0..1 | 0..1 | 0..1 | 1 | 1 | Normal count |
| **`09 -> 10`** | 0 | 0 | **1** | 0 | **1** | 0 | **0** | 1 | Clear `H_Units` only; `H_U3↓` clocks `H_T -> 01` |
| `10` to `19` | 0 | 1 | 0..1 | 0..1 | 0..1 | 0..1 | 1 | 1 | Normal count |
| **`19 -> 20`** | 0 | 1 | **1** | 0 | **1** | 0 | **0** | 1 | Clear `H_Units` only; `H_U3↓` clocks `H_T -> 10` |
| `20` | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | Valid |
| `21` | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | Valid |
| `22` | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | Valid |
| `23` | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | Valid (last hour before midnight) |
| **`24` (transient)** | **1** | 0 | 0 | **1** | 0 | 0 | 1 | **0** | **Clear both `H_Units` and `H_Tens` to `00`** |

## 4. User control button truth table

| `U7:B Q` (prior) | `Start/Pause` press | `Reset` press (`RST'`) | `U7:B Q` (next) | Counter digits | Behavior |
| :---: | :---: | :---: | :---: | :---: | :--- |
| `0` (paused) | No | No (`1`) | `0` | Hold | Halted |
| `0` (paused) | Falling edge | No (`1`) | `1` | Count | Starts counting |
| `1` (running) | Falling edge | No (`1`) | `0` | Hold | Pauses counting |
| `0` (paused) | No | Yes (`0`) | `0` | `00` (`00:00:00`) | Clears and stays paused |
| `1` (running) | No | Yes (`0`) | `1` | `00` (`00:00:00`) | Clears and resumes immediately |
