# TMP102AIDRLR — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review. The bus pull-ups and series resistors live on the shield (shared with the UV-sensor connector). Only the supply bypass is on the remote board with the sensor.

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| V+ bypass | V+(5)–GND(2) | 100 nF | 10 % | ≥ 10 V | no | `pages/page-22.md` (0.01 µF typ), project rule |
| ADD0 tie | ADD0(4)–GND | 0 Ω / direct trace | — | — | **yes** (sets the address) | `tables/page-10-…address…yaml` |
| SDA pull-up | SDA → V3V3 | 4.7 kΩ–5 kΩ, **TBD** pending host check | 1 % | — | **yes** if this is the only pull-up on the bus | §8.2.1, `q-i2c-pullups` |
| SCL pull-up | SCL → V3V3 | same | 1 % | — | **yes** (same condition) | same |
| SDA series | SDA at connector | ~100 Ω | 5 % | — | no | `design.yaml` uv-sensor-io |
| SCL series | SCL at connector | ~100 Ω | 5 % | — | no | same |

**Critical = yes** for anything that sets a voltage, current limit, timing, or strapping state. The pull-up value sets the bus rise time, so it is critical unless the host already provides it.

## Calculated values

```text
Minimum pull-up (datasheet limit: sink current ≤ 3 mA, VOL ≤ 0.4 V at 3 mA; tables/page-04-6-5…yaml)
  R_min = (V3V3 − VOL) / IOL = (3.3 V − 0.4 V) / 3 mA = 0.97 kΩ
Maximum pull-up for 400 kHz fast mode (tR ≤ 300 ns; tables/page-05-6-6…yaml)
  tR = 0.8473 × R × C_bus  →  R_max = 300 ns / (0.8473 × C_bus)
  For C_bus = 100 pF (short cable + 3 devices, estimate, not measured): R_max = 3.5 kΩ
  For C_bus = 50 pF: R_max = 7.1 kΩ
  Datasheet's 5 kΩ is therefore fine at 100 kHz, marginal at 400 kHz with a cable. 4.7 kΩ is a sound starting point if no pull-up is on the host.
  (tR formula is the standard I²C rise-time relation, 30 %→70 % of V3V3; it is not printed in this datasheet.)
Low level with the 100 Ω series R (sensor pulls SDA low through the series R):
  I_sink = (3.3 V − 0.4 V) / 4.7 kΩ ≈ 0.62 mA (pull-up only; the series R adds < 2 %)
  Level at the host pin ≈ VOL + I_sink × 100 Ω ≤ 0.4 V + 0.06 V = 0.46 V, below VIL max 0.3 × 3.3 V = 0.99 V (page-04 electrical). OK.
  A pull-up well below 1 kΩ would push this toward the limit, which is why the minimum is 0.97 kΩ above.
```

## Subcircuits

### Bus pull-up and protection (on the shield)

| Role | Value | Note |
|------|-------|------|
| Pull-ups | 4.7 kΩ to V3V3 on SDA and SCL | Only if the host board does not already have them. Never two full sets |
| Series | ~100 Ω | At the JST |
| ESD | at the connector | Part TBD, `q-protection-scope` |

## Not required

| Component | Why omitted |
|-----------|-------------|
| ALERT pull-up | ALERT is not routed to the connector |
| V+ RC filter (Fig. 15) | Optional noise reduction; not needed at 4 Hz conversion |
