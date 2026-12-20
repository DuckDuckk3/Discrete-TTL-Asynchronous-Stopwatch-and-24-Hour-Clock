# Timing and clock accuracy analysis

## 1. Nominal `NE555` RC timing
With $R_1 = 1\text{ k}\Omega$, $R_2 = 68\text{ k}\Omega$, $C_1 = 10\ \mu\text{F}$:
- $t_H \approx 0.4783\text{ s}$, $t_L \approx 0.4713\text{ s}$, $T \approx 0.9496\text{ s}$
- Nominal frequency: **`1.0531 Hz`** (duty cycle **`50.36%`**)
- Nominal 24-hour error (ignoring tolerance): **+4585 s (`+1h 16m`)**

## 2. Sensitivity to electrolytic capacitor tolerance
Cheap aluminum electrolytic capacitors commonly vary by `±10%` to `±20%` (plus temperature drift):

| `C1` tolerance | Effective `C1` | Clock frequency | Cumulative 24-hour error |
| :---: | :---: | :---: | :---: |
| `-20%` | `8.0 µF` | `1.3163 Hz` | `+7h 35m` (`+27331 s`) |
| `-10%` | `9.0 µF` | `1.1701 Hz` | `+4h 04m` (`+14694 s`) |
| `+0%` | `10.0 µF` | `1.0531 Hz` | `+1h 16m` (`+4585 s`) |
| `+10%` | `11.0 µF` | `0.9573 Hz` | `-1h 01m` (`-3687 s`) |
| `+20%` | `12.0 µF` | `0.8776 Hz` | `-2h 56m` (`-10580 s`) |

## 3. Calibration option A — trimmer potentiometer (`NE555`)
Keep the `NE555`, replace `R2 = 68 kΩ` with **`R2_fixed = 62 kΩ` in series with a `10 kΩ` multi-turn trimmer** (or `68 kΩ` + `10 kΩ` if `C1` is slightly low). Solve for target `R2` at `f = 1.000 Hz`:

$$R_2 = \frac{\frac{1}{1.000 \cdot \ln(2) \cdot C_1} - R_1}{2} \approx \frac{144{,}270 - 1{,}000}{2} \approx 71.6\text{ k}\Omega$$

Use a film capacitor (better thermal stability than electrolytic) if long-term accuracy matters.

## 4. Calibration option B — 32.768 kHz quartz crystal upgrade (recommended for 24-hour clock)
For true watch accuracy (~±2 s per day):
```text
[32.768 kHz crystal] -> [CD4060 / 74HC4060 (divide by 16,384)] -> 2.000 Hz -> [Spare 74LS76A FF (divide by 2)] -> 1.0000 Hz
```
Because v2.0 uses `21` out of `22` flip-flops across `11× 74LS76A`, **you already have 1 spare flip-flop** available to perform the final `2 Hz -> 1 Hz` division! Note: if mixing `CD4060` at 5 V with TTL `74LS08`, check fan-out or choose `74HC4060` + `74HCT` compatibility.
