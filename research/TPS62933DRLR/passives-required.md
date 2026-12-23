# TPS62933DRLR — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review.

Operating point for every calculation: VIN 12 V nominal (10.8–13.2 V assumed for a ±10 % brick, `q-barrel-spec` still open), TVS clamp 24.4 V as the worst-case input, VOUT 5.0 V, 3 A max, fSW 500 kHz.

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| VIN bulk (×2) | VIN–GND | 10 µF | 20 % | ≥ 35 V, X7R/X5R, 1206 (ref. design uses 50 V) | no | §10.2.2.9 |
| VIN HF decoupling | VIN–GND | 100 nF | 10 % | ≥ 35 V | no (but placement matters) | §10.2.2.9, §10.3 |
| Bootstrap cap | BST–SW | 100 nF | 10 % | ≥ 16 V, X5R or better | **yes** (part does not run without it) | §10.2.2.5, pin table |
| Bootstrap series R | BST → CBST | 0 Ω (adjustable ≤ 10 Ω) | — | — | no | §10.2.2.5 |
| Output inductor | SW → V5V | 6.8 µH | 20 % | Isat ≥ 5.8 A (HS limit max), Irms ≥ 3.1 A, shielded | **yes** | Table 10-2, §10.2.2.7 |
| Output bulk (×2) | V5V–GND | 22 µF | 20 % | ≥ 16 V, 25–35 V preferred for DC-bias, X5R, 1206 | **yes** (stability) | Table 10-2, §10.2.2.8 |
| Output HF cap | V5V–GND | 100 nF | 10 % | ≥ 16 V | no | §10.2.2.8 |
| FB top | V5V → FB | 53.6 kΩ | **1 %** | — | **yes** | Eq. 14 / §10.2.2.2 |
| FB bottom | FB–GND | 10.2 kΩ | **1 %** | — | **yes** | §10.2.2.2 |
| Soft-start cap | SS–GND | 33 nF | 10 % | ≥ 10 V | **yes** (≥ 6.8 nF mandatory) | §10.2.2.4 |
| UVLO top (optional) | VIN → EN | 511 kΩ | 1 % | — | **yes if fitted** | §10.2.2.6 |
| UVLO bottom (optional) | EN–GND | 88.7 kΩ | 1 % | — | **yes if fitted** | Fig. 10-1 |

**Critical = yes** for anything that sets a voltage, current limit, timing, or strapping state. Review blocks on a missing or `TBD` critical value.

## Calculated values

Show the equation and inputs so a reviewer can re-derive the number.

```text
Output divider (Eq. 14, §10.2.2.2): R_FBT = R_FBB × (VOUT − VREF) / VREF
  RFBB = 10.2 kΩ, VREF = 0.8 V, VOUT = 5 V
  R_FBT = 10.2 kΩ × 4.2 / 0.8 = 53.55 kΩ → 53.6 kΩ (E96)  [datasheet uses the same pair]
  VOUT nominal = 0.8 × (1 + 53.6/10.2) = 5.004 V
  Worst case (VFB 0.784…0.816 V, resistors ±1 % in the bad direction):
    low  = 0.784 × (1 + 53.6×0.99 / (10.2×1.01)) = 4.82 V
    high = 0.816 × (1 + 53.6×1.01 / (10.2×0.99)) = 5.19 V
  Host needs 5.0 V ±5 % (4.75–5.25 V, `research/ESP32-P4-Module-DEV-KIT/power.md`) → inside the window, 0.07 V margin at the low end.
  (Table 10-2 gives 52.5 kΩ / 10.0 kΩ for 5 V / 500 kHz. 53.6 kΩ / 10.2 kΩ is the E96 pair the reference design built.)

Inductor (Eq. 16, §10.2.2.7): L ≥ VOUT × (VIN_MAX − VOUT) / (VIN_MAX × K × IOUT_MAX × fSW)
  Datasheet example (VIN 30 V, K 0.4): 5 × 25 / (30 × 0.4 × 3 × 500 kHz) = 6.94 µH → 6.8 µH (K = 0.408)
  Our ripple with 6.8 µH, ΔIL = VOUT × (1 − VOUT/VIN) / (L × fSW):
    VIN 12 V:   ΔIL = 0.858 A (K 0.29), Ipk = 3.43 A, Irms = 3.01 A
    VIN 24.4 V: ΔIL = 1.169 A (K 0.39), Ipk = 3.58 A, Irms = 3.02 A
  K stays in the datasheet's 20–60 % band and above 10 % (sub-harmonic rule, §10.2.2.7).
  Isat must be ≥ 5.8 A (HS_LIMIT max) so a short circuit does not saturate it. Datasheet part: 10 A Isat / 6.5 A Irms.

Soft-start (Eq. 6, §9.3.7): tSS = VREF × CSS / ISS = 0.8 V × 33 nF / 5.5 µA = 4.8 ms
  CSS for 5 ms = 34.4 nF → 33 nF.   Minimum CSS 6.8 nF → 0.99 ms.
  Inrush into COUT + downstream bulk: I = C_total × 5 V / 4.8 ms. At 300 µF that is 0.31 A, harmless against the 3 A rating.

UVLO divider (optional, §9.3.6). Datasheet Eq. 3/4 are images that did not extract, so these are re-derived from the EN node:
  VSTART = VEN_RISE × (1 + R1/R2) − Ip × R1            (Ip = 0.7 µA, VEN_RISE = 1.21 V)
  VSTOP  = VEN_FALL × (1 + R1/R2) − (Ip + Ih) × R1     (Ih = 1.4 µA, VEN_FALL = 1.17 V)
  R1 = 511 kΩ, R2 = 88.7 kΩ: 1 + R1/R2 = 6.76
    VSTART = 1.21 × 6.76 − 0.358 = 7.82 V
    VSTOP  = 1.17 × 6.76 − 1.073 = 6.84 V   → hysteresis 0.98 V (datasheet wants > 0.5 V)
  EN voltage at the 24.4 V TVS clamp = 24.4 × 88.7/(511 + 88.7) = 3.6 V (limit 5.5 V, OK).
  Conflict in the datasheet: §10.2.2.6 text says R2 = 80.7 kΩ; Figure 10-1 shows 88.7 kΩ. With 80.7 kΩ the same formulas give 8.51 V / 7.51 V. The text claims 8 V / 7 V, and the figure value (7.8 / 6.8) is closer to that. Use 88.7 kΩ; confirm against Eq. 3/4 on the PDF if it matters.
  With a 12 V brick (≥ 10.8 V) the 7.8 V turn-on leaves ~3 V of margin.

Input capacitor current (§10.2.2.9, Eq. 22): ICIN_RMS = IOUT × √(D × (1 − D)), D = VOUT/VIN
  VIN 12 V:   D = 0.417 → 3 × 0.493 = 1.48 A RMS
  VIN 24.4 V: D = 0.205 → 1.21 A RMS  (datasheet example at 24 V: 1.22 A)
  Two 10 µF X7R 1206 caps carry this. Effective capacitance falls a lot with DC bias (datasheet: 3.45 µF each at 24 V), so do not shrink the case size or the voltage rating.

Output capacitance (Table 10-2, §10.2.2.8): 5 V / 500 kHz / 6.8 µH → typical effective 20 µF, minimum effective 10 µF.
  2 × 22 µF in 1206 X5R, 35 V rated, meets the typical target after DC bias. A 10 V-rated 22 µF part would lose far more capacitance at 5 V bias. Pick the voltage rating for the capacitance, not for 5 V.
```

## Subcircuits

### Feedback divider

| Role | Value | Note |
|------|-------|------|
| R_FBT | 53.6 kΩ 1 % | Top. Take its upper end from a dedicated trace at COUT, not from the V5V star |
| R_FBB | 10.2 kΩ 1 % | Bottom, to GND next to pin 4 |
| C_FF | not fitted | Only helps when R_FBT > 100 kΩ (§10.2.2.10) |

### UVLO divider (optional, recommended)

| Role | Value | Note |
|------|-------|------|
| R1 | 511 kΩ 1 % | VIN → EN |
| R2 | 88.7 kΩ 1 % | EN → GND |

If this is not drawn, leave EN unconnected. Do not tie EN to VIN.

### Bootstrap

| Role | Value | Note |
|------|-------|------|
| CBST | 100 nF X5R ≥ 16 V | BST → (RBST) → SW |
| RBST | 0 Ω footprint | Raise toward 10 Ω if SW-node overshoot needs damping. Datasheet limit is < 10 Ω |

## Not required

| Component | Why omitted |
|-----------|-------------|
| JP1 (EN jumper) | A test jumper on the EVM. Our EN is either floating or on the divider |
| JP2 + R3 (RT jumper to GND) | Selects 1.2 MHz. We stay at 500 kHz with RT floating |
| R5 49.9 Ω (series in the FB path) | Loop-gain injection point for Bode measurement. Not needed to run the part. If fitted, its effect on VOUT is under 0.1 % |
| C9 10 pF feedforward | Marked DNP in the datasheet. Only for RFBT > 100 kΩ or transient tuning |
| PG pull-up | This variant has no PG pin (pin 7 is SS). Do not add a PG net |
| Input ferrite / extra LC filter | Not in the datasheet design. Only add if conducted EMI testing needs it |

## Instance 2: 12 → 3.3 V buck (`central.power-3v3`, V3V3)

Same part, same pins, same VIN/BST/SS/UVLO parts as the 5 V instance above. Only the items below change. Source: `datasheets/extracted/TPS62933/tables/page-32-table-10-2-…yaml` (3.3 V / 500 kHz row: 31.3 kΩ / 10.0 kΩ, 4.7 µH, 40 µF typical effective, 15 µF minimum effective).

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| FB top | V3V3 → FB | 31.6 kΩ | **1 %** | — | **yes** | Eq. 14, Table 10-2 |
| FB bottom | FB–GND | 10.0 kΩ | **1 %** | — | **yes** | Table 10-2 |
| Output inductor | SW → V3V3 | 4.7 µH | 20 % | Isat ≥ 5.8 A, Irms ≥ 3.1 A, shielded | **yes** | Table 10-2, Eq. 16 |
| Output bulk (×3) | V3V3–GND | 22 µF | 20 % | ≥ 10 V (16–25 V preferred for DC bias), X5R, 1206 | **yes** (stability) | Table 10-2 |
| Output HF cap | V3V3–GND | 100 nF | 10 % | ≥ 10 V | no | §10.2.2.8 |

```text
Output divider (Eq. 14): R_FBT = R_FBB × (VOUT − VREF) / VREF = 10.0 kΩ × 2.5 / 0.8 = 31.25 kΩ
  Table 10-2 lists 31.3 kΩ; nearest E96 is 31.6 kΩ.
  VOUT nominal = 0.8 × (1 + 31.6/10.0) = 3.328 V
  Worst case (VFB 0.784…0.816 V, ±1 % resistors):
    low  = 0.784 × (1 + 31.6×0.99/(10.0×1.01)) = 3.21 V
    high = 0.816 × (1 + 31.6×1.01/(10.0×0.99)) = 3.45 V
  Inside 3.3 V ±5 % (3.135–3.465 V), with 0.015 V margin at the top. 31.6 kΩ is chosen over 31.2 kΩ (not E96) / 30.9 kΩ (3.26 V nominal).
  Using the 5 V instance's 10.2 kΩ bottom would give 3.278 V nominal (3.165–3.395 V). Also in window, and it shares a BOM line, but is further from Table 10-2.

Inductor (Eq. 16, VIN_MAX 30 V, K 0.4): L ≥ 3.3 × (30 − 3.3) / (30 × 0.4 × 3 × 500 kHz) = 4.9 µH → 4.7 µH (K ≈ 0.42)
  ΔIL = VOUT × (1 − VOUT/VIN) / (L × fSW):
    VIN 12 V:   1.02 A (K 0.34 at 3 A), Ipk = 3.51 A
    VIN 24.4 V: 1.21 A (K 0.40),        Ipk = 3.61 A
  Planned load is 1.5 A (3 A part), so real ripple ratio is higher, still above the 10 % sub-harmonic floor. Isat ≥ 5.8 A as for 5 V.

Output capacitance (Table 10-2): typical effective 40 µF, minimum effective 15 µF.
  3 × 22 µF 1206 X5R at 3.3 V bias keeps roughly 14–16 µF each effective → about 40–48 µF, meets typical. 2 × 22 µF meets the 15 µF minimum but not the typical.
  Effective-C after bias is not checked against a vendor curve yet. Re-check at passive finalize.

Input: D = 3.3/12 = 0.275 → ICIN_RMS = 3 × √(0.275 × 0.725) = 1.34 A at 3 A. Planned 1.5 A load gives 0.67 A. One shared V12V bulk or per-buck 2 × 10 µF; place 100 nF at each VIN pin.
Soft-start: 33 nF → 4.8 ms, same as 5 V (Eq. 6).
```

Open items for this instance:
- Minimum on-time at 24.4 V in (D ≈ 0.135, ≈ 270 ns at 500 kHz): minimum on-time is not in the electrical-ratings table that extracted, so TBD. Check the PDF if the TVS-clamp case matters.
- Each buck has its own SS cap, CBST, FB divider and (if drawn) UVLO divider. Do not share them between the two instances.
