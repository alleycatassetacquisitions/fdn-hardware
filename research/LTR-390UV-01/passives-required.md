# LTR-390UV-01 — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review. The bypass caps live on the remote board with the sensor. The bus pull-ups and series resistors live on the shield, shared with the TMP102 connector.

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| VDD bypass (HF) | VDD(1)–GND(3) | 0.1 µF | 10 % | ≥ 10 V | no | `pages/page-04.md` C1 |
| VDD bulk | VDD(1)–GND(3) | 4.7 µF | 20 % | ≥ 10 V | no | `pages/page-04.md` C2 |
| SDA pull-up | SDA → V3V3 | 4.7 kΩ (range 1–10 kΩ), **TBD** pending host check | 1 % | — | **yes** if this is the only pull-up on the bus | `pages/page-04.md` Rp1, `q-i2c-pullups` |
| SCL pull-up | SCL → V3V3 | same | 1 % | — | **yes** (same condition) | `pages/page-04.md` Rp2 |
| SDA series | SDA at connector (shield) | ~100 Ω | 5 % | — | no | `design.yaml` uv-sensor-io |
| SCL series | SCL at connector (shield) | ~100 Ω | 5 % | — | no | same |
| Noise filter (optional) | SDA/SCL–GND | 10 pF | 5 % | — | no | `pages/page-04.md` table note. Not fitted by default |

**Critical = yes** for anything that sets a voltage, current limit, timing, or strapping state. The pull-up value sets the bus rise time, so it is critical unless the host already provides it. Nothing on this chip sets a voltage or strap, so the bypass caps are not critical.

## Calculated values

```text
Rise-time limit for 400 kHz fast mode (tR ≤ 300 ns; Fast column of the AC table, pages/page-08.md)
  tR = 0.8473 × R × C_bus  →  R_max = 300 ns / (0.8473 × C_bus)
  C_bus = 100 pF (estimate: short cable + 3 devices, not measured): R_max = 3.5 kΩ
  C_bus = 50 pF: R_max = 7.1 kΩ
  4.7 kΩ meets 400 kHz only if C_bus ≤ 75 pF. At 100 kHz it is comfortable. If the cable is long, use 2.2 kΩ–3.3 kΩ instead.
  (tR formula is the standard I²C relation, 30 %→70 % of V3V3. It is not printed in this datasheet.
   The AC table's column headers ("Standard (Min)" / "Fast (Min)") are garbled in the PDF; the 300 ns
   figure is read from the Fast column and matches the I²C specification.)
Minimum pull-up
  The datasheet gives no sensor IOL or VOL, so the minimum is TBD from this datasheet.
  Use the TMP102 limit as a floor for the shared bus: 3.3 V − 0.4 V = 2.9 V over 3 mA → 0.97 kΩ.
  The datasheet's own range is 1 kΩ–10 kΩ (pages/page-04.md).
Low level at the sensor with the 100 Ω series R (host pulls SDA low through the series R)
  I_sink = (3.3 V − 0.4 V) / 4.7 kΩ ≈ 0.62 mA
  Drop across series R = 0.62 mA × 100 Ω = 0.06 V
  Sensor VIL max = 0.4 V (pages/page-05.md §4.2). Host VOL (TBD, ESP32-P4 datasheet) + 0.06 V must stay below 0.4 V.
  Reverse direction (sensor drives low): sensor VOL is TBD, so the level at the host cannot be checked yet.
High level: VIH min 1.5 V against a 3.3 V bus. OK.
```

## Subcircuits

### Supply decoupling (remote board)

| Role | Value | Note |
|------|-------|------|
| HF bypass | 0.1 µF at pin 1 | Closest part to the pad |
| Bulk | 4.7 µF at pin 1 | Adds ride-through for cable inductance |

### Bus pull-up and protection (on the shield)

| Role | Value | Note |
|------|-------|------|
| Pull-ups | 4.7 kΩ to V3V3 on SDA and SCL | Only if the host board does not already have them. Never two full sets |
| Series | ~100 Ω | At the JST |
| ESD | at the connector | Part TBD, `q-protection-scope`. The chip is rated only 2 kV HBM |

## Not required

| Component | Why omitted |
|-----------|-------------|
| INT pull-up (Rp3) | INT is not routed to the connector |
| 10 pF noise caps | Datasheet says "for noisy environment". Add only if bring-up shows bus errors. Extra capacitance also eats rise-time margin |
