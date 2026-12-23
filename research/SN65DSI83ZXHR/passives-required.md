# SN65DSI83ZXHR — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review.

This file is what `/schematic-review` diffs the as-built schematic against, so mark criticality honestly.

Operating point: VCC = V1V8 from AP2112K-1.8TRG1 (1.8 V ±1.5 % = 1.773–1.827 V, `datasheets/extracted/AP2112K-1.8TRG1/pages/page-01.md`). Datasheet limits: VCC 1.65–1.95 V, VIL ≤ 0.3 × VCC, VIH ≥ 0.7 × VCC, input leakage ±30 µA, R_EN = 200 kΩ (`tables/page-07-6-5-…yaml`).

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| VCC decoupling, one per VCC ball (×7) | A9, B8, D6, E5, E6, F6, J2 – GND | 100 nF | 10 % | ≥ 6.3 V, X7R/X5R, 0402 | no (required; placement under the BGA matters) | §9.1 (`pages/page-37.md`) |
| VCC HF decoupling (×2) | VCC centre cluster – GND | 10 nF | 10 % | ≥ 6.3 V, X7R, 0402 | no | §10.1.1 ZXH (`pages/page-38.md`) |
| VCC bulk | V1V8 – GND near the bridge | 10 µF | 20 % | ≥ 6.3 V, X5R | no | §9.1 "1 µF to 10 µF" |
| **VCORE regulator cap** | VCORE (J8) – GND | **1 µF** | 10 % | ≥ 6.3 V, X7R/X5R | **yes** (internal 1.1 V regulator; "must have") | pin table (`tables/page-05-…yaml`), §9.2 |
| VCORE HF decoupling | VCORE (J8) – GND | 100 nF | 10 % | ≥ 6.3 V | no | §9.2 |
| **EN delay cap** | EN (B1) – GND | **220 nF** | 10 % | ≥ 6.3 V, X7R | **yes** (sets EN-after-VCC timing) | §7.4.1 "approximately 200-nF … first estimate", Fig. 7-2 |
| **EN reset FET gate pull-down** | FET gate (`DSI83_RST`) – GND | **100 kΩ** | 5 % | — | **yes** (sets the power-up state of EN control) | design (VO4 "pull-down at the load", `constraints.md`) |
| **ADDR strap** | ADDR (A1) – GND | **direct tie (0 Ω / copper)** | — | — | **yes** (I²C address 0x2C) | Table 7-3 (`tables/page-23-…yaml`) |
| **REFCLK pull-down** | REFCLK (H2) – GND | **10 kΩ** | 5 % | — | **yes** (strapped state, must not float) | pin table "must be pulled to GND with an external resistor" |
| I²C pull-up, bridge side (×2) | SCL (H1), SDA (J1) → **V1V8** | 4.7 kΩ | 5 % | — | **yes** for the rail (must be V1V8, never V3V3); value no | §7.5.1, abs max 2.175 V |

**Critical = yes** for anything that sets a voltage, current limit, timing, or strapping state. Review blocks on a missing or `TBD` critical value; non-critical `TBD` is only a warning.

## Calculated values

```text
EN cold-start delay (Fig. 7-2: internal R_EN pull-up to VCC, external C to GND)
  V_EN(t) = VCC × (1 − e^(−t / (R_EN × C)))
  EN reads high at V_EN = VIH = 0.7 × VCC  →  t_EN = R_EN × C × ln(1 / (1 − 0.7)) = 1.204 × R_EN × C
  R_EN = 200 kΩ (single value in `page-07`; no tolerance given), C = 220 nF
  τ = 200 kΩ × 220 nF = 44 ms;  t_EN = 1.204 × 44 ms = 53 ms
  Spread, assuming ±30 % on R_EN (not specified) and ±10 % on C: 33 ms … 76 ms
  Requirement: EN must cross VIH after VCC ≥ 1.65 V (Fig. 7-1). The cap starts at 0 V,
  so t_EN is counted from when VCC rises. V1V8 rises behind the TPS62933 soft-start plus the
  AP2112K start-up, a few ms (see those packs). 53 ms ≫ that, so the margin is > 10×.
  Datasheet: "a slower ramp-up results in a larger value external capacitor … approximately 200 nF".
  220 nF is the nearest E12 value above 200 nF.

EN after a host-driven reset (open-drain FET, GPIO high = EN low)
  Hold EN low ≥ t_reset = 10 ms (`page-10`, §7.4.1), and discharge 220 nF through the FET.
  Discharge: AO3400A RDS(on) ≤ 48 mΩ → τ_dis ≈ 10 ns, negligible.
  On release EN rises with the same t_EN ≈ 53 ms (≤ 76 ms worst case).
  Table 7-2 then needs ≥ 10 ms after EN high before the CSR writes.
  → firmware waits ≥ 90 ms after releasing the FET, or polls the ID registers until 0x00…0x08
    read 0x35,0x38,0x49,0x53,0x44,0x20,0x20,0x20,0x01, and then waits 10 ms more.
    (I²C runs only while EN is high, §7.5.1.)

REFCLK pull-down: R ≤ VIL_max / I_leak
  VIL_max = 0.3 × VCC_min = 0.3 × 1.65 V = 0.495 V;  I_leak = 30 µA (worst-case input current)
  R_max = 0.495 V / 30 µA = 16.5 kΩ  → 10 kΩ gives ≤ 0.30 V worst case (0.2 V margin)

ADDR strap: direct to GND. If a resistor is wanted instead, the same leakage bound applies (≤ 16.5 kΩ).
  ADDR = 0 → 7-bit 0x2C (0x58 write / 0x59 read). Bus check: 0x48 TMP102, 0x53 LTR-390,
  0x3C/0x3D/0x3F IS31FL3236A → no collision. ADDR = 1 (0x2D) would also be free.

I²C pull-ups on the 1.8 V side (I²C fast mode ≤ 400 kHz, `page-08` timing)
  R_min = (VCC − VOL) / IOL = (1.8 − 0.4) V / 3 mA = 467 Ω   (I²C 3 mA sink; part spec 4 mA at 0.4 V)
  R_max = t_r / (0.8473 × C_b) = 300 ns / (0.8473 × 20 pF) = 17.7 kΩ   (C_b ≈ 20 pF: two pins + a short local trace + translator)
  → 4.7 kΩ. The 3.3 V side keeps the existing central-board pull-ups (q-i2c-pullups).
  If the chosen translator has built-in pull-ups or other rules, its datasheet wins.
```

## Subcircuits

### EN control (open-drain reset)

| Role | Value | Note |
|------|-------|------|
| N-FET, drain → EN, source → GND | AO3400A (already locked; no new MPN) | Inverted logic: host GPIO high = bridge in reset |
| Gate pull-down | 100 kΩ | Keeps the FET off while the host GPIO is unconfigured or the cable is unplugged |
| EN cap | 220 nF | Cold-start delay with the internal 200 kΩ |

If the user prefers a non-inverting buffer supplied from V1V8 instead (new part via `/component-select`), the gate pull-down moves to the buffer input and the 220 nF stays.

### I²C level translation (display-board side)

| Role | Value | Note |
|------|-------|------|
| 3.3 V ↔ 1.8 V bidirectional I²C translator | part TBD (`/component-select`) | Needed because SCL/SDA abs max is 2.175 V and the shared bus is pulled to V3V3 |
| Pull-ups, 1.8 V side (×2) | 4.7 kΩ to V1V8 | See calculation |
| Translator supply decoupling | per that part's datasheet | — |

## Not required

| Component | Why omitted |
|-----------|-------------|
| DSI termination / AC-coupling / series R | HS termination is internal (80–125 Ω, `page-07`). D-PHY is DC-coupled. Figure 8-1 shows none |
| LVDS far-end 100 Ω resistors on the board | They are in the panel's receiver (Figure 8-1 draws them at the TCON) |
| LVDS near-end termination | Internal, CSR 0x1A.1 (200 Ω default / 100 Ω) |
| LVDS / DSI ESD arrays | Internal connections only. The device is ±2 kV HBM and the datasheet asks for none. Added capacitance degrades ≤ 1 Gbps pairs. In line with `q-protection-scope` |
| REFCLK oscillator and its series resistor | REFCLK unused (DSI-clock-derived pixel clock). The fallback is in `q-dsi83-clock` |
| IRQ pull-up / pull-down | IRQ left NC. The pin is push-pull when enabled and Hi-Z by default |
| Pull-ups / downs on RSVD1, RSVD2 | Internal pull-downs; the datasheet says leave unconnected |
| Separate VCC filter (ferrite) | Not called for in §9. One solid 1.8 V plane plus the caps above |
