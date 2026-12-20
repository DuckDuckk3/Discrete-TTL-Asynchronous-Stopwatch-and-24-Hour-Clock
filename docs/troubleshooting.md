# Hardware assembly and troubleshooting guide

| Symptom | Likely cause | Fix |
| :--- | :--- | :--- |
| One `Start/Pause` press toggles twice | Mechanical button bounce (5 to 20 ms) | Add RC filter (`10 kΩ + 100 nF`) plus `74LS14`, or SR latch using the 2 spare NAND gates in v2.0 |
| LED dims unevenly, flickers, or burns out | Bare `18 Ω` (`Trở 18`) at `+5 V` | Use `220 Ω` (`180–330 Ω`) per segment (`14` pcs v1.0, `42` pcs v2.0) |
| Blank or garbage digits on real board | Floating `74LS47` pins `3, 4, 5` or unused TTL inputs | Tie `LT'`, `BI'/RBO'`, and `RBI'` to **`+5 V`** |
| Counter resets randomly at `03` or `07` | Supply rail glitches or missing decoupling | Add `100 nF` ceramic caps near every IC pair and shorten `CLR'` wires |
| IC heats up immediately at power-on | Wrong `VCC`/`GND` pinout (`74LS76` vs `73` vs `107`) | Power off immediately; verify `74LS76`=`5/13`, `74LS73`=`4/11`, `74LS107`=`14/7` |
| Runs ~5 to 20% fast or slow | Nominal `NE555` RC is `1.053 Hz` plus electrolytic drift | Swap `R2` for `62 kΩ + 10 kΩ` trimmer, or upgrade to `32.768 kHz` quartz |
| Resets fail only on real breadboard | Narrow runt `CLR'` pulse from mixed IC batches | Use matching `74LS76A` chips and short feedback paths |
| Tens digit shows wrong glyphs | Missing `D=GND` (pin 6) on `74LS47` tens decoder | Tie `D` to `GND` (`C` and `D` to `GND` on `HH` tens) |
| Rail sags below `4.75 V` in v2.0 | Weak USB supply or breadboard contact drop | Use regulated `+5 V DC / >= 1.0 A` supply |
| Occasional +1 tick when clicking `Pause` | AND-gated `CLK_RAW` drops `1 -> 0` mid-pulse | Expected with simple AND gating; documented in ADR-06 |
