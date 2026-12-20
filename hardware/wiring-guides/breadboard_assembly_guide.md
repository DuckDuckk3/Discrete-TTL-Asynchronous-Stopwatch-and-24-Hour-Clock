# Breadboard assembly and staged bring-up guide

Never wire all 9 ICs (v1.0) or 22 ICs (v2.0) before testing! Build and verify one stage at a time.

## Stage 0 — Power rails
- Connect a regulated `+5 V DC` supply to the top and bottom breadboard rails.
- Bridge left-to-right split rails if using full-length breadboards.
- Measure rail voltage with a multimeter (`4.85 V` to `5.20 V`). Place one `47–100 µF` bulk cap across the input rails.

## Stage 1 — `NE555` clock generator (`U1`)
- Insert `U1` (`NE555`), `R1 = 1 kΩ`, `R2 = 68 kΩ`, `C1 = 10 µF` (mind polarity: `-` to `GND`), and `C2 = 10 nF` (or `100 nF`) on pin 5 to `GND`.
- Connect pin 4 (`RESET`) and pin 8 (`VCC`) to `+5 V`.
- **Checkpoint:** Attach a test LED plus `220 Ω` resistor from pin 3 to `GND`. Confirm steady ~1 Hz blinking (~0.48 s on, ~0.47 s off).

## Stage 2 — Start and pause control (`U7:B` and `U9:C`)
- Insert `U7` (`74LS76A`, **`VCC=5, GND=13`**) and `U9` (`74LS08`, `VCC=14, GND=7`).
- Add `100 nF` decoupling caps directly between `VCC` and `GND` pins near both ICs.
- Wire `U7:B` with `J(9)=K(12)=PRE'(7)=CLR'(8)=+5 V`, pull-up `R4 = 10 kΩ` and button to pin `6 (CLK)`.
- Wire `U9:C`: pin `9` from `U7:B Q(11)`, pin `10` from `U1 OUT(3)`.
- **Checkpoint:** Move the test LED to `U9:C` pin `8`. Confirm button presses toggle blinking on and off.

## Stage 3 — Seconds units (`Mod-10`, `0` to `9`)
- Insert `U2`, `U3` (`74LS76A`), `U4` (`74LS00`), `U5` (`74LS47`), and the units Common Anode 7-seg LED with **`7× 220 Ω`** resistors.
- Tie `U5` pins `3, 4, 5` to `+5 V`.
- Wire `U2:A -> U2:B -> U3:A -> U3:B`, `U4:A` (`Q1`, `Q3`), `U9:A` (`U4:A`, `RST'` from `R3`/button), and `U9:A` output to all four `CLR'` pins.
- **Checkpoint:** Confirm clean counting `0 -> 1 -> ... -> 9 -> 0`. Test `Reset` both while running and while paused.

## Stage 4 — Seconds tens (`Mod-6`, `0` to `5`)
- Insert `U6` (`74LS76A`), `U8` (`74LS47`), and the tens Common Anode 7-seg LED with **`7× 220 Ω`** resistors.
- Tie `U8` pin `6 (D)` to **`GND`** and pins `3, 4, 5` to **`+5 V`**.
- Connect `U3:B` pin `11 (Q3)` to `U6:A` pin `1 (CLK)`.
- Wire `U4:B` (`Q1_T`, `Q2_T`) and `U9:B` (`U4:B`, `RST'`) to `CLR'` of `U6:A`, `U6:B`, and `U7:A`.
- **Checkpoint:** Verify `09 -> 10` carry and `59 -> 00` rollover.

## Stage 5 — Expansion to `00:00:00` to `23:59:59`
- Duplicate Stages 3 and 4 for **minutes (`MM`)**, feeding `M_Units CLK` from `U7:A` pin `15 (Q2_T)`.
- Build **hours (`HH`, 6 T-FFs)** per [`docs/expansion-24h-guide.md`](../../docs/expansion-24h-guide.md).
- Upgrade power supply to **>= 1.0 A** regulated `+5 V DC`.
