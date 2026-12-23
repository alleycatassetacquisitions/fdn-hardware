# AO3400A — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review. Per channel; the fan pair is one channel since 2026-12-20 (one FET, one `FAN_PWM`, one diode across both fans, so size the flyback for both fans' stall current, ≥ 1 A), plus the three noodle channels.

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| Gate series | GPIO → G | 100 Ω | 5 % | 0.1 W | no | `blocks/cooling.yaml` |
| Gate pulldown | G–GND | 10 kΩ | 5 % | 0.1 W | **yes** (fan off at reset) | `blocks/cooling.yaml` |
| Flyback diode | fan(−)/D → V5V | Schottky, **TBD** | — | VR ≥ 20 V, IF ≥ fan stall current, **TBD** until `q-fan-mpn` | **yes** | `blocks/cooling.yaml`, `constraints.md` |

**Critical = yes** for anything that sets a voltage, current limit, timing, or strapping state. The pulldown sets the gate's reset state. The diode protects the MOSFET from over-voltage.

## Calculated values

```text
Conduction loss per fan: P = I² × RDS(on) = 0.25² × 0.048 Ω = 3.0 mW  (RDS(on) bound: 48 mΩ max at 2.5 V; 3.3 V drive is better)
Gate turn-on with the series R: tau = R_gate × Ciss = (100 Ω + 3 Ω internal) × 630 pF = 65 ns
  A 25 kHz PWM has a 40 µs period, so the edges are ~0.2 % of the period. Fine.
Gate pulldown loading the GPIO: 3.3 V / 10 kΩ = 0.33 mA while the GPIO is high. Fine.
Gate threshold margin: VGS = 3.3 V against VGS(th) max 1.45 V (tables/page-02-electrical…yaml).
Diode: reverse voltage ≥ 20 V is a design margin (VDS limit 30 V, rail 5 V); IF must cover the fan's stall or inrush current, unknown until the fan MPN is picked (`q-fan-mpn`).
```

## Subcircuits

### Fan switch (per channel)

| Role | Value | Note |
|------|-------|------|
| Gate series | 100 Ω | Next to the MOSFET gate |
| Gate pulldown | 10 kΩ | On the gate side of the series R |
| Flyback Schottky | TBD | Cathode to V5V, anode to the drain |

## Not required

| Component | Why omitted |
|-----------|-------------|
| Tach pull-up | No tach (`blocks/cooling.yaml`) |
| Gate zener | VGS max ±12 V, GPIO is 3.3 V, nothing can exceed it |
| Snubber | The Schottky does the clamping |
