# Lab testing and verification checklist

**Version:** `[ ] v1.0 (00–59 s)   [ ] v2.0 (00:00:00–23:59:59)`
**Environment:** `[ ] Proteus 8   [ ] Breadboard   [ ] PCB`
**Date:** `____-__-__` | **Tester:** `________________`

## Pre-power checks (hardware)
- [ ] No short circuit between `+5 V` and `GND`
- [ ] Every IC notch / pin 1 orientation double-checked
- [ ] `VCC` and `GND` match exact FF variant (`74LS76A`: `5/13`)
- [ ] `220 Ω` current-limiting resistors installed per LED segment
- [ ] `74LS47` pins `LT'(3)`, `BI'/RBO'(4)`, and `RBI'(5)` tied to `+5 V`
- [ ] `100 nF` decoupling caps installed near IC groups

## Clock and rail checks
- [ ] Regulated rail reads `4.85 V` to `5.20 V`
- [ ] `NE555` pin 3 toggles cleanly (~`1.053 Hz` nominal, or `1.000 Hz` calibrated)

## v1.0 functional tests (`00–59 s`)
- [ ] Powers on halted at `00`
- [ ] `Start/Pause` starts counting `00 -> 01 -> 02 -> ...`
- [ ] `09 -> 10` carry operates cleanly
- [ ] `Start/Pause` freezes display mid-count
- [ ] `Start/Pause` resumes from frozen value
- [ ] `Reset` while paused clears to `00` and stays paused
- [ ] `Reset` while running clears to `00` and resumes counting
- [ ] `59 -> 00` Mod-60 rollover executes cleanly

## v2.0 functional tests (`00:00:00–23:59:59`)
- [ ] `00:00:59 -> 00:01:00`
- [ ] `00:09:59 -> 00:10:00`
- [ ] `00:59:59 -> 01:00:00`
- [ ] `09:59:59 -> 10:00:00`
- [ ] `19:59:59 -> 20:00:00`
- [ ] `23:59:59 -> 00:00:00`
- [ ] Global `Reset` clears all 6 digits simultaneously
