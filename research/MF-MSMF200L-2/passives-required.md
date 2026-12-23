# MF-MSMF200L-2 — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review.

This part has no required external passives. The bulk and high-frequency caps at each satellite connector belong to the satellite blocks (`C_DISP_BULK` 47 µF, `C_LED_BULK` 100 µF, `C_PDN_BULK` 47 µF).

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| (none) | — | — | — | — | — | — |

## Calculated values

Satellite load against the hold current. Loads are from the block files; peak values rarely coincide, so this is a worst case.

```text
Display path:            3–5 W (blocks/display-power.yaml) → 5 W
NeoPixel fin, 11 LEDs:   3.3 W peak (blocks/lighting.yaml)
PDN ×2, 4 LEDs each:     2 × 1.2 W = 2.4 W (blocks/pdn-io.yaml)
Fans ×2:                 2 × 0.25 A × 5 V = 2.5 W (blocks/cooling.yaml)   [power-input.yaml lists 0.5 W; see open item]
NFC readers:             not given per PDN, TBD (power-input.yaml lumps NFC at 1 W)
Sum (without NFC):       5 + 3.3 + 2.4 + 2.5 = 13.2 W → 13.2 W / 5 V = 2.64 A
Sum (with 0.5 W fans and 1 W NFC): 5 + 3.3 + 2.4 + 0.5 + 1 = 12.2 W → 2.44 A

Hold current (tables/page-03-thermal-derating-chart…yaml):
  23 °C: 2.00 A   50 °C: 1.60 A   60 °C: 1.50 A   85 °C: 1.25 A
Peak 2.4–2.6 A is above 2.00 A even at 23 °C and well above the 1.5–1.6 A hold in a warm enclosure that also runs fans.
Trip current 4.0 A (23 °C) is above the load, so the PPTC would not necessarily trip; between hold and trip the behaviour depends on temperature and time. That is a nuisance-trip risk, not a certainty.
Voltage drop at 2 A: 2 A × 0.020…0.080 Ω = 0.04…0.16 V.
```

## Subcircuits

None.

## Not required

| Component | Why omitted |
|-----------|-------------|
| Parallel TVS or diode | The 5 V rail is protected upstream and the part is rated 8 V |
| Separate fuse for the host feed | By design the host feed does not go through this part |
