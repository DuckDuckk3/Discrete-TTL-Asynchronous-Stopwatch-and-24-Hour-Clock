# Architecture and design decisions (ADRs)

Short records explaining key engineering trade-offs in this project.

## ADR-01: Asynchronous (ripple) counter vs synchronous counter
- **Decision:** Asynchronous ripple counter using `74LS76A` configured as T-FFs.
- **Why:** Dramatically simpler wiring across 20 counting bits and zero next-state K-map logic across cascaded digits. At ~1 Hz, total 20-stage ripple delay (~400 ns) is `< 0.00005%` of one clock cycle.
- **Trade-off:** Unsuitable for high-frequency (> 1 MHz) decoding without synchronous sampling; acceptable for human-read digital clocks.

## ADR-02: Carry clock from `Q3` / `Q2` instead of the `NAND` reset output
- **Decision:** Drive tens `CLK` from `Q3` (`U3:B` pin 11), `MM` from `Q2` (`U7:A` pin 15), and `HH` from `M_Tens Q2`.
- **Why:** `Q3` and `Q2` produce full-swing falling edges at `9 -> 0` and `5 -> 0`. By contrast, `NAND` outputs produce nanosecond-wide reset pulses vulnerable to capacitive runt-pulse errors on breadboards.

## ADR-03: Reusing the 8th flip-flop (`U7:B`) for `Start/Pause`
- **Decision:** Use the unused second half of the 4th `74LS76A` (`U7:B`) as the toggle control latch instead of adding another IC or a latching push switch.
- **Why:** Achieves a clean momentary 2-button UI (`Start/Pause` and `Reset`) with zero extra silicon inside v1.0.

## ADR-04: Active-LOW `CLR'` AND-merging with `74LS08`
- **Decision:** Combine active-LOW auto-reset (`NAND_10` / `NAND_6`) with active-LOW manual reset (`RST'`) using `74LS08` AND gates (`U9:A`, `U9:B`).
- **Why:** By active-LOW logic, `0 AND x = 0`, so *either* automatic rollover *or* manual reset clears the counter immediately. Leaving `U7:B` `CLR'` tied HIGH preserves running/paused state across resets.

## ADR-05: Replacing `18 Ω` common resistors with `220 Ω` per segment
- **Decision:** Keep `Trở 18` documented faithfully in `bom_prototype_00_59s.csv` as received, while recommending `220 Ω` per segment (`14` in v1.0, `42` in v2.0) for real builds.
- **Why:** `18 Ω` at 5 V attempts to drive far beyond the `24 mA` `74LS47` sink limit, risking burned LEDs or damaged decoder outputs, and causes brightness mismatch between digit `1` (2 LEDs) and digit `8` (7 LEDs).

## ADR-06: Known clock-gating edge case on `Pause`
- **Decision:** Accept simple AND gating (`U9:C = CLK_RAW · RUN_EN`) for educational clarity.
- **Trade-off:** If `Start/Pause` toggles `RUN_EN` from `1 -> 0` while `CLK_RAW = 1`, `U9:C` creates a falling edge that can advance the display by 1 tick right as it pauses. Documented honestly rather than hidden.
