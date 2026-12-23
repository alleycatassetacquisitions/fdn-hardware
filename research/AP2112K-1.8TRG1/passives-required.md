# AP2112K-1.8TRG1 — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review.

Operating point for every calculation: VIN = display-board `V3V3` from the third TPS62933, 3.3 V nominal, assumed 3.2–3.4 V worst case (VFB 0.784–0.816 V ±2 % plus 1 % divider resistors, as in `research/TPS62933DRLR/passives-required.md`). VOUT 1.8 V (1.773–1.827 V). Load = SN65DSI83ZXHR, 77 mA typ / 112 mA max. TA up to 85 °C (part rating; no enclosure ambient is set in `constraints.md`).

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| VIN cap | VIN (1) – GND (2) | 1 µF | 20 % (10 % fine) | ≥ 10 V, X5R or X7R, 0402/0603 | no | Typical app circuit + Note 4, `pages/page-02.md` |
| VOUT cap | VOUT (5) – GND (2) | 1 µF (≥ 1 µF effective at 1.8 V bias) | 20 % (10 % fine) | ≥ 6.3 V (10 V preferred), X5R or X7R, 0402/0603 | **yes** (loop stability) | Typical app circuit + Note 4, `pages/page-02.md`; "stable with 1.0 µF", `pages/page-01.md` |
| EN tie | EN (3) → VIN (1) | direct wire (0 Ω) | — | — | **yes** (strapping: sets on/off state) | `page-05-…yaml` (VIH 1.5–6.0 V, RPD 3 MΩ) |

No resistors set the output: this is a fixed-voltage part. There is no feedback divider, no current-limit resistor, no soft-start cap.

**Critical = yes** for anything that sets a voltage, current limit, timing, or strapping state. Review blocks on a missing or `TBD` critical value.

## Calculated values

Show the equation and inputs so a reviewer can re-derive the number.

```text
Dropout / headroom  (page-05 table: VDROP 500 typ / 700 max mV; page-03: VIN min 2.5 V)
  VIN_required = max(VIN_min_recommended, VOUT_max + VDROP_max)
               = max(2.5 V, 1.827 V + 0.700 V)
               = 2.527 V
  VIN_worst_low = 3.2 V (3.3 V buck, −3 %)
  Margin = 3.2 − 2.527 = 0.67 V   (nominal: 3.3 − 2.527 = 0.77 V)
  The 1.8 V variant's dropout figure is the same at 10, 300 and 600 mA, which means it is
  really the VIN floor, not a pass-FET limit. The part is tested at VIN 2.8 V for IOUT(MAX),
  so 3.2 V is above every test condition.  → OK

Output voltage vs. SN65DSI83 window (bridge VCC 1.65–1.95 V, abs max 2.175 V)
  Initial:          1.8 V ±1.5 %  = 1.773 … 1.827 V
  Load regulation:  ±1 %/A × 0.112 A = ±0.11 %  → ±2 mV
  Line regulation:  ±0.1 %/V × (3.4 − 2.8) V = ±0.06 %  → ±1 mV
  Temp coefficient: ±100 ppm/°C typ (not guaranteed) × 60 °C = ±0.6 % → ±11 mV
  Worst ≈ 1.76 … 1.84 V  → inside 1.65–1.95 V with > 100 mV each side.  → OK

Power dissipation
  PD = (VIN − VOUT) × IOUT + VIN × IQ
  Typical:  (3.3 − 1.8)   × 0.077 A + 3.3 V × 55 µA = 0.1155 + 0.0002 = 0.116 W
  Worst:    (3.4 − 1.773) × 0.112 A + 3.4 V × 80 µA = 0.1822 + 0.0003 = 0.183 W

Junction temperature  (θJA = 184 °C/W, SOT25, no heatsink, page-03 abs-max table)
  TJ = TA + PD × θJA
  Typical, TA 25 °C:  25 + 0.116 × 184 = 46 °C
  Worst,   TA 85 °C:  85 + 0.183 × 184 = 118.7 °C
  Limits: TJ abs max 150 °C, OTSD 160 °C typ.  Margin to 125 °C design target: ≈ 6 °C at 85 °C ambient.  → OK

Thermal current limit (what this footprint can actually supply)
  IOUT_max_thermal = (TJ_target − TA) / (θJA × (VIN − VOUT))
  TA 85 °C, TJ 125 °C, VIN 3.4 V, VOUT 1.773 V:  40 / (184 × 1.627) = 0.134 A
  TA 40 °C, same:                                85 / (184 × 1.627) = 0.284 A
  → The 600 mA rating is not available from 3.3 V in SOT25. The bridge (112 mA max) fits;
    any additional 1.8 V load must be re-checked with these equations.
```

## Subcircuits

### Enable

| Role | Value | Note |
|------|-------|------|
| EN tie | wire, EN (3) → VIN (1) | Always on with `V3V3`. Do not leave EN open: the internal 3 MΩ pull-down turns the LDO off |

### Capacitor type and ESR

| Role | Value | Note |
|------|-------|------|
| CIN | 1 µF X5R/X7R | The datasheet says X5R or X7R when a 1 µF ceramic is used (Note 4). No Y5V/Z5U: they lose most of their capacitance with bias and temperature |
| COUT | 1 µF X5R/X7R | Stable with ceramic, tantalum or aluminium per `pages/page-01.md`. The datasheet gives **no ESR range** (min or max) and **no maximum COUT**. All characterization uses 1 µF ceramic. A low-ESR ceramic is therefore the tested case; do not add a series resistor |

The bridge-side decoupling on the same net (7 × 100 nF, 0.01 µF, 1–10 µF bulk per the SN65DSI83 pack) adds ~10–12 µF of ceramic downstream. See the open item in `overview.md`.

## Not required

| Component | Why omitted |
|-----------|-------------|
| Feedback divider | Fixed 1.8 V version; no ADJ pin |
| EN pull-up resistor / RC delay | EN is tied directly to VIN. The bridge enforces its own VCC → EN delay at its EN pin, so the LDO needs no delay |
| Noise-bypass / soft-start cap | The part has no NR or SS pin |
| Output TVS / reverse diode | VOUT never exceeds VIN in this design (no other source on the 1.8 V rail) |
| Extra bulk on VIN | The TPS62933 output caps already sit on `V3V3`; the local 1 µF is the only one the datasheet asks for |
