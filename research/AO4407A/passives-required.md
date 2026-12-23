# AO4407A — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review. The datasheet has no application circuit, so every value below is a design choice with its reasoning shown.

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| Gate-to-GND resistor | G(4)–GND | 10 kΩ–100 kΩ, **TBD** | 5 % | 0.1 W | **yes** (sets VGS and turn-on speed) | design choice |
| Gate zener (optional) | G–S | 15 V, **TBD** | 5 % | ≥ 0.3 W | **yes if fitted** (sets VGS clamp) | `q-pfet-vgs` |

**Critical = yes** for anything that sets a voltage, current limit, timing, or strapping state. Review blocks on `TBD`.

## Calculated values

```text
Steady-state VGS: normal operation, gate at 0 V, source ≈ VIN − (I × RDS(on)) ≈ VIN
  VIN 10.8–13.2 V → VGS = −10.8 … −13.2 V. That sits in the "−10 V" RDS(on) row (13 mΩ max) and is inside ±25 V.
  VGS(th) max −3 V: fully enhanced.

Conduction loss: I ≈ 15 W / (12 V × 0.9) = 1.4 A (assumed buck efficiency, not measured)
  P = 1.4² × 0.013 Ω = 26 mW; temperature rise = 26 mW × 75 °C/W = 2 °C. Negligible.

Turn-on time with a gate resistor R to GND (tables/page-02-electrical…yaml, Ciss 2060 pF, Crss 295 pF):
  tau ≈ R × (Ciss + Crss) ≈ R × 2.4 nF. R = 100 kΩ → 0.24 ms; R = 10 kΩ → 24 µs.
  Longer is gentler on the hot-plug surge but keeps the FET in its body diode longer. The body diode is rated −3 A continuous (same table), so keep tau well below ~1 ms.

VGS under a TVS clamp surge: source held at 24.4 V (SMBJ15A VC), gate 0 V → VGS = −24.4 V vs the ±25 V rating. Margin 0.6 V.
  With a 15 V zener from gate to source: VGS is clamped at −15 V, and the gate resistor carries the difference.
  Zener current at 24.4 V source: (24.4 − 15 V) / R. R = 10 kΩ → 0.94 mA; R = 100 kΩ → 94 µA. The zener also needs ≥ 0.3 W only if the surge lasts long; with R this large it is far below that.
```

## Subcircuits

### Gate network

| Role | Value | Note |
|------|-------|------|
| R_GATE | TBD (10 kΩ–100 kΩ) | Gate to GND |
| D_Z (optional) | 15 V zener, G–S | Anode on the gate, cathode on the source |

## Not required

| Component | Why omitted |
|-----------|-------------|
| Gate series resistor | The gate is not driven by a logic signal |
| Parallel Schottky | The body diode only carries the turn-on surge; ratings above cover it |
| Separate TVS at the jack | The TVS must be after the FET (see `pins.md`) |
