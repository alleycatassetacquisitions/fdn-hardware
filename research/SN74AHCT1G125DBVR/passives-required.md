# SN74AHCT1G125DBVR — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review. Per instance: three instances (lighting ×1, pdn-io ×2).

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| VCC decoupling | VCC(5)–GND | 100 nF | 10 % | ≥ 10 V | no | `constraints.md` schematic rules |
| DIN series damping | Y(4) → connector | 33 Ω | 5 % | 0.1 W | no | `blocks/lighting.yaml` (33–100 Ω acceptable) |
| A pulldown | A(2)–GND | 10 kΩ–100 kΩ, **TBD** | 5 % | — | **yes** — sets the idle level of the data line | design choice, `q-din-idle` |

**Critical = yes** for anything that sets a voltage, current limit, timing, or strapping state. The A pulldown is critical because it sets the input state while the host is not driving. The review should block on `TBD`.

## Calculated values

```text
Series damping R: no datasheet equation. Output drive limit IOH/IOL = ±8 mA (tables/page-02-recommended-…yaml).
  Worst-case short on the cable: 5.5 V / 33 Ω = 167 mA, far above the 8 mA rating, but the short is outside what the part is rated for in any case.
  With 33 Ω and a normal 10 pF–100 pF cable/LED load the output edge is not slowed: tau = 33 Ω × 100 pF = 3.3 ns, comparable to tpd.
Pulldown: with a host GPIO high at 3.3 V, the divider current is 3.3 V / R. 10 kΩ → 0.33 mA, 100 kΩ → 33 µA. Either is harmless for the GPIO.
  Input is TTL-compatible: VIL max 0.8 V, so a 100 kΩ pulldown with the input leakage ≤ ±0.1 µA (page-02-electrical-characteristics) gives 10 mV, far below 0.8 V.
```

## Subcircuits

None.

## Not required

| Component | Why omitted |
|-----------|-------------|
| Pull-up on OE | The datasheet suggests one for power-up high-Z. Our design ties OE low and uses the A pulldown instead (see `pins.md`) |
| Input series R on A | Not needed at 3.3 V logic into a TTL input |
| Per-buffer bulk cap | The 47–100 µF bulk sits on the V5V connector, not on this chip |
