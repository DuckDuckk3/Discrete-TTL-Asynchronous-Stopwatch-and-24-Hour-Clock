# Theory of operation

## 1. Asynchronous (ripple) T flip-flop counters
A `74LS76A` JK flip-flop becomes a **T (toggle) flip-flop** when $J = K = 1$: on every negative (falling) edge of `CLK`, its output inverts ($Q_{n+1} = \overline{Q_n}$).

Connecting $Q_i$ directly to $\text{CLK}_{i+1}$ forms a ripple binary up-counter:
- $Q_0$ toggles at $f_{\text{in}}$
- $Q_1$ toggles at $f_{\text{in}} / 2$ (falling edge of $Q_0$)
- $Q_2$ toggles at $f_{\text{in}} / 4$ (falling edge of $Q_1$)
- $Q_3$ toggles at $f_{\text{in}} / 8$ (falling edge of $Q_2$)

## 2. NE555 astable clock equations (`U1`)
With $R_1 = 1\text{ k}\Omega$, $R_2 = 68\text{ k}\Omega$, and $C_1 = 10\ \mu\text{F}$:

$$t_H = \ln(2) \cdot (R_1 + R_2) \cdot C_1 = 0.69315 \times 69{,}000 \times 10^{-5} \approx 0.4783\text{ s}$$

$$t_L = \ln(2) \cdot R_2 \cdot C_1 = 0.69315 \times 68{,}000 \times 10^{-5} \approx 0.4713\text{ s}$$

$$T = t_H + t_L \approx 0.9496\text{ s}, \qquad f = \frac{1}{T} \approx 1.0531\text{ Hz}, \qquad \text{Duty cycle} = \frac{R_1 + R_2}{R_1 + 2R_2} \approx 50.36\%$$

## 3. Truncated-modulus reset equations
Because `CLR'` on `74LS76A` is **active-LOW** and asynchronous, combinational NAND gates detect the *first unwanted state* and immediately clear the stage to `0`:

- **Mod-10 (`0` to `9`):** First unwanted state is `10` (`1010₂`, where $Q_3 = 1$ and $Q_1 = 1$).
  $$\overline{\text{CLR}}_{\text{U}} = \overline{Q_3 \cdot Q_1} \cdot \overline{\text{RST}}$$
- **Mod-6 (`0` to `5`):** First unwanted state is `6` (`110₂`, where $Q_2 = 1$ and $Q_1 = 1$).
  $$\overline{\text{CLR}}_{\text{T}} = \overline{Q_2 \cdot Q_1} \cdot \overline{\text{RST}}$$
- **Mod-24 (`00` to `23`):** Hours units rolls over normally at `10` ($\text{NAND}_{10}$); both hours digits clear at `24` (`10` `0100₂`, where $H_{T1} = 1$ and $H_{U2} = 1$).
  $$\overline{\text{CLR}}_{H\_\text{Tens}} = \overline{H_{T1} \cdot H_{U2}} \cdot \overline{\text{RST}}, \qquad \overline{\text{CLR}}_{H\_\text{Units}} = \overline{H_{U3} \cdot H_{U1}} \cdot \overline{\text{CLR}}_{H\_\text{Tens}}$$

## 4. Two-button control logic
- **`U7:B` (`Start/Pause`):** Wired with $J = K = \overline{\text{PRE}} = \overline{\text{CLR}} = +5\text{ V}$. Pressing the top button pulls `CLK` LOW via `R4` (10 kΩ pull-up), toggling `Q` between `0` (paused) and `1` (running).
- **Clock gate (`U9:C`):** $\text{CLK}_{\text{GATED}} = \text{CLK}_{\text{RAW}} \cdot Q_{U7B}$.
- **Manual reset (`R3` = 10 kΩ pull-up):** Pressing the bottom button pulls `RST'` LOW, forcing `U9:A` and `U9:B` outputs LOW to clear all 7 counting flip-flops without altering `U7:B`.

## 5. Propagation delay analysis
At typical `74LS76A` delays (~15 to 20 ns per flip-flop at 5 V):
- **v1.0 (7 FFs):** ~140 ns FF ripple (plus ~25 ns reset decode path).
- **v2.0 (20 FFs):** ~400 ns FF ripple (plus ~25 ns reset decode path).
- Over a 1 s period (`1,000,000,000 ns`), worst-case ripple consumes **< 0.00005%** of a cycle.
