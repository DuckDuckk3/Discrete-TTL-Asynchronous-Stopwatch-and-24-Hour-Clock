# Bill of materials (BOM) 

| File | Scope |
| :--- | :--- |
| `bom_prototype_00_59s.csv` | Exact transcription of the original Excel BOM (`00–59 s`), preserving the `Check` column (`x` = already on hand) |
| `bom_full_24h.csv` | Complete scaled shopping list for `00:00:00` to `23:59:59` plus recommended stability upgrades |

## Stock status from the original Excel BOM (`assets/bom-reference.png`)
- **Checked (`x`):** `*7408` (1), `Trở 18` (2), `1K` (1), `Nút` (2), `Tụ 104` (4).
- **Unchecked (buy or verify stock):** `NE555` (1), `*7447` (2), `*7400` (1), `74LS76/74LS73/74LS107` (4), `7-Seg Common Anode` (2), `68K` (1), `4.7K-10K` (2), `10uF hóa` (1).

## Capacitor `C2` note (Proteus vs BOM)
The Proteus schematic uses **`C2 = 10 nF`** (`10n`) on `NE555` pin 5 (`CV`). The physical BOM lists **4× `Tụ 104` (`100 nF`)**. Using `100 nF` on pin 5 also works reliably to filter control-voltage noise; keep the remaining three `100 nF` capacitors close to the TTL `VCC–GND` rails.

## Critical safety warning: `Resistor 18`
Do **not** run Common Anode 7-segment LEDs directly from `+5 V` through bare **`18 Ω`** resistors:
- With a typical red LED forward drop $V_F \approx 2.0\text{{ V}}$, current through `18 Ω` tries to reach $(5 - 2)/18 \approx 167\text{{ mA}}$ (neglecting `74LS47` $V_{OL}$), exceeding the `74LS47` sink limit (**24 mA** per segment).
- **Safe replacement:** Install **`220 Ω`** (`180 Ω` to `330 Ω`) **one per segment** (`14` resistors for v1.0; `42` resistors for v2.0). At `220 Ω` with $V_{OL} \approx 0.3\text{{ V}}$, segment current is $(5.0 - 2.0 - 0.3)/220 \approx 12.3\text{{ mA}}$ — bright, safe, and uniform across digits `1` and `8`.
