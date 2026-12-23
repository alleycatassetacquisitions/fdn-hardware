# MFRC522B — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review.

This file is what `/schematic-review` diffs the as-built schematic against, so mark criticality honestly.

Operating point for every calculation: all supplies V3V3 = 3.3 V, crystal 27.12 MHz SJK 7U27120E10UCG (CL 10 pF, C0 ≤ 3 pF, ESR ≤ 40 Ω, `datasheets/extracted/7U27120E10UCG/tables/page-02-2-electrical-specifications.yaml`), carrier fc = 13.56 MHz (ω = 2π × 13.56 MHz = 8.520 × 10⁷ rad/s), symmetric (complementary) antenna drive as NXP Figure 27.

Sources: "NXP" = `datasheets/extracted/MFRC522_NXP/`. NXP Figure 27 has **no values**. Where a value is not in any extracted source it says so, and loop-dependent values are `TBD` until the loop is measured (`q-nfc-antenna-tune`).

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| **Interface strap, I2C pin** | pin 1 → GND | 0 Ω (or direct tie / solder jumper, alt. position to V3V3) | — | — | **yes** (strap) | NXP Table 5 (`tables/page-09-…`): I2C = 0 for SPI |
| **Interface strap, EA pin** | pin 32 → V3V3 | 0 Ω (or direct tie / solder jumper, alt. position to GND) | — | — | **yes** (strap) | NXP Table 5: EA = 1 for SPI |
| **NRSTPD pull-up** | pin 6 → V3V3 | 10 kΩ | 5 % | — | **yes** (must not float) | NXP §8.6.1 (`pages/page-33.md`), §8.8.1; value is practice (input leakage ±1 µA) |
| **NRSTPD reset delay cap** | pin 6 → GND | 100 nF | 10 % | ≥ 6.3 V | **yes** (reset timing) | NXP §8.8.1: LOW ≥ 100 ns resets; value is practice, see calc |
| **NSS idle pull-up** | pin 24 (`NFC_CS`) → V3V3 | 10 kΩ | 5 % | — | **yes** (bus idle state) | design practice, not NXP: keeps the chip deselected when the host is off or booting |
| MISO series R | pin 31 → cable `SPI_MISO` | 100 Ω | 5 % | — | no | `design.yaml` `pdn-interface.nfc` |
| **Crystal load cap (×2)** | OSCIN (21) → GND, OSCOUT (22) → GND | 15 pF | 5 %, C0G | ≥ 25 V | **yes** (timing) | NXP Table 153 CL 10 pF (`tables/page-78-table-153-…yaml`); calc below |
| Crystal drive series R (optional) | OSCOUT (22) → crystal | 0 Ω placeholder | — | — | no | `q-nfc-xtal-drive` |
| **EMC filter inductor (×2)** | TX1 (11) → node A1, TX2 (13) → node A2 | 1.0 µH starting point (`TBD` confirm against AN1445) | 5 % | Isat/Irms ≥ 150 mA, SRF ≫ 13.56 MHz, Q ≥ 30 at 13.56 MHz | **yes** | NXP Fig. 27 (no value). 1 µH is the common starting value, **not in extracted sources** |
| **EMC filter cap (×2)** | node A1/A2 → TVSS | 120 pF (for L0 = 1.0 µH) | 2 %, C0G | ≥ 50 V | **yes** | calc below |
| **Series matching cap (×2)** | node A1/A2 → node B1/B2 | **TBD by measurement** (worked example 15–68 pF) | 2 %, C0G | ≥ 50 V | **yes** | calc below, `q-nfc-antenna-tune` |
| **Parallel matching cap (×2)** | node B1/B2 → TVSS | **TBD by measurement** (worked example 100–260 pF) | 2 %, C0G | ≥ 50 V | **yes** | calc below |
| **Q damping resistor Rq / Ra (×2)** | node B1/B2 → loop | **TBD by measurement** (0–few Ω) | 1 % | ≥ 1/8 W | **yes** | calc below |
| **RX divider top R2** | node A1 → CRx → RX (17) | **TBD by measurement** | 1 % | — | **yes** (sets RX amplitude) | NXP Fig. 27; RX limits in Table 153 |
| **RX divider bottom R1** | RX (17) → VMID (16) | **TBD by measurement** (start 1 kΩ) | 1 % | — | **yes** | as above |
| RX DC block CRx | in series with R2 | 1 nF (practice, not in extracted sources) | 10 %, C0G/X7R | ≥ 25 V | no | NXP Fig. 27 (no value) |
| VMID decoupling Cvmid | VMID (16) → GND | 100 nF (practice, not in extracted sources) | 10 % | ≥ 6.3 V | no | NXP Fig. 27 (no value) |
| TVDD decoupling | pin 12 → TVSS | 100 nF | 10 % | ≥ 6.3 V | no | practice; NXP gives none |
| TVDD bulk | pin 12 → GND | 10 µF | 20 % | ≥ 6.3 V, X5R | no | practice: 60–100 mA transmitter load with 100 % ASK steps |
| AVDD decoupling | pin 15 → AVSS | 100 nF | 10 % | ≥ 6.3 V | no | practice |
| DVDD decoupling | pin 3 → DVSS | 100 nF | 10 % | ≥ 6.3 V | no | practice |
| PVDD decoupling | pin 2 → PVSS | 100 nF | 10 % | ≥ 6.3 V | no | practice |
| SVDD decoupling | pin 9 → GND | 100 nF | 10 % | ≥ 6.3 V | no | practice |
| Board V3V3 entry bulk | cable V3V3 → GND | 10 µF | 20 % | ≥ 6.3 V | no | practice (25 cm cable, shared with IS31FL3236A, whose pack may already cover it) |
| MFIN tie | pin 7 → GND | direct tie | — | — | no | recommendation; NXP silent |

**Critical = yes** for anything that sets a voltage, current limit, timing, or strapping state. Review blocks on a missing or `TBD` critical value; non-critical `TBD` is only a warning. **The five loop-dependent rows (C1, C2, Rq, R1, R2) block review until `q-nfc-antenna-tune` gives values.** The schematic can still be drawn with the footprints in place and the values `TBD`.

## Calculated values

Show the equation and inputs so a reviewer can re-derive the number.

```text
Crystal load caps (NXP Table 153: CL = 10 pF; NXP pin capacitance OSCIN 2 pF, OSCOUT 2 pF)
  CL = (Ca × Cb) / (Ca + Cb) + Cstray,  Ca = Cb = C  →  C = 2 × (CL − Cstray)
  Cstray assumption = 3 pF (1 pF from the two 2 pF pin capacitances in series across the crystal + ~2 pF PCB)
  C = 2 × (10 − 3) = 14 pF  →  15 pF (E12)   → effective CL = 15/2 + 3 = 10.5 pF
  (12 pF gives CL = 9.0 pF. 15 pF is closer. If the board stray measures 4 pF, 12 pF is exact.)
  The error is a few ppm of pull at most, far below what a 13.56 MHz ISO 14443 reader needs.
  Use C0G/NP0 only.

EMC low-pass filter (NXP Fig. 27: L0 + C0 per side, a 2nd-order low pass)
  fcut = 1 / (2π × √(L0 × C0))
  The filter must pass the carrier and the card's subcarrier sidebands:
  fsub = 13.56 MHz / 16 = 847.5 kHz (NXP Table 4)  →  upper sideband 13.56 + 0.85 = 14.41 MHz
  so pick fcut ≈ 14.5 MHz (just above the upper sideband) and below the 27.12 MHz 2nd harmonic.
  C0 = 1 / ((2π × fcut)² × L0) = 1 / ((2π × 14.5 MHz)² × 1.0 µH) = 120.5 pF  →  120 pF
  check: fcut = 1 / (2π √(1.0 µH × 120 pF)) = 14.53 MHz
  If a different L0 is used, recompute C0 the same way (e.g. 560 nH → 215 pF ≈ 220 pF).

Target impedance (NXP Table 153 note [6]: IDD(TVDD) 60 typ / 100 max mA is quoted "using a complementary
driver configuration and an antenna matched to 40 Ω between pins TX1 and TX2").
  Use Zdiff(TX1–TX2) = 40 Ω as the matching target. Lower impedance draws more than the 100 mA max on TVDD.
  Looking back through the filter (differential: series 2·L0, shunt C0/2), the matching network must present
  at nodes A1–A2:
    Ym = 1 / (40 − jω·2L0) − jω·C0/2
  With L0 = 1.0 µH, C0 = 120 pF:  ω·2L0 = 170.4 Ω,  ω·C0/2 = 5.11 mS
    Zm = 1/Ym = 685 − j236 Ω   (Rm = 685 Ω, Xm = −236 Ω)

Antenna quality factor and damping (Rq = Ra in NXP Fig. 27, one per side)
  Measure the loop at 13.56 MHz: La (µH) and Rcoil (Ω), e.g. with a VNA or an LCR meter at 13.56 MHz.
  Q = ω·La / (Rcoil + 2·Rq)      →     Rq = (ω·La / Qtarget − Rcoil) / 2     (Rq = 0 if negative)
  Qtarget = TBD from AN1445 (Ref. 1, not in datasheets/). Q ≈ 35 is the usual value for 106 kBd-only
  readers; higher bit rates need lower Q. Not in the extracted sources: confirm.

Matching network (series C1, parallel C2 per side; differential Cs = C1/2, Cp = C2/2)
  Antenna series → parallel:  Rs = Rcoil + 2·Rq,   Rp = Rs × (1 + Q²),   Lp = La × (1 + 1/Q²)
  G = 1/Rp.  With Cp across the antenna, the load admittance is G + jB, B = ω·Cp − 1/(ω·Lp)
  Real part must equal Rm:     B = −√(G/Rm − G²)
  Imaginary part must equal Xm: 1/(ω·Cs) = −B/(G² + B²) − Xm
  Then  Cp = (B + 1/(ω·Lp)) / ω,   C2 = 2·Cp,   C1 = 2·Cs   (each per side, to TVSS / in series)

  Worked example, ILLUSTRATION ONLY (La = 1.0 µH, Rcoil = 1.0 Ω, Qtarget = 35 are assumptions):
    ω·La = 85.2 Ω,  Rs = 85.2/35 = 2.43 Ω  →  Rq = (2.43 − 1.0)/2 = 0.72 Ω per side
    Rp = 2.43 × 1226 = 2984 Ω,  G = 0.335 mS
    Through the EMC filter (Rm = 685 Ω, Xm = −236 Ω):  Cs = 7.9 pF, Cp = 130 pF  →  C1 ≈ 15.7 pF, C2 ≈ 261 pF
    Ignoring the filter (Rm = 40 Ω, Xm = 0):          Cs = 34 pF,  Cp = 104 pF  →  C1 ≈ 68 pF,   C2 ≈ 208 pF
  The two lines show how strongly the EMC filter changes the answer, so the filter values must be fixed
  BEFORE C1/C2 are computed. Real values come from the measured loop (q-nfc-antenna-tune).

RX divider (NXP Fig. 27: R2 + CRx from node A1, R1 to VMID; NXP Table 153 "Pin RX")
  V_RX(p-p) ≈ V_A1(p-p) × (R1 ∥ Ri) / ((R1 ∥ Ri) + R2)       (X_CRx = 11.7 Ω at 1 nF, negligible)
  Limits: Vi(p-p) 100 mV min … 4 V max (Manchester, VDDA 3 V); NXP's own test condition is 1 V p-p on a
  1.5 V DC offset; RX is clamped by diodes to AVSS/AVDD (note [1]).
  Ri = 350 Ω typ as extracted (receiver active), so Ri dominates any R1 above a few hundred ohms. Check this
  number against the PDF table if it matters: it is unusually low.
  Target: V_RX ≈ 1–2 V p-p with the field on and no card, so there is room both ways.
  V_A1 is set by the filter and matching and must be measured on the first build (scope, ×10 probe at node A1).
  R1 = 1 kΩ is a starting point; R2 = TBD from the measured V_A1. Both TBD until measured.

NRSTPD power-up RC (NXP §8.8.1: reset needs LOW ≥ 100 ns, spike filter rejects < 10 ns, hysteresis input;
NXP §8.6.1: LOW = hard power-down)
  τ = 10 kΩ × 100 nF = 1 ms; the pin crosses VIH = 0.7 × PVDD at t = τ × ln(1/(1 − 0.7)) = 1.2 ms
  after V3V3 is up. That gives a clean rising (reset) edge after the supply and the crystal have started.
  The internal power-on detect (NXP Fig. 2) also resets the chip, so the cap is insurance, not a hard need.
  Without it, a plain 10 kΩ pull-up works. With no host control, firmware resets with the SoftReset command.

Oscillator start-up (NXP §8.8.2, Eq. 8)
  td = 1024 / 27 µs = 37.74 µs after the clock is stable; tosc = tstartup(crystal) + td.
  Firmware: after power-up or SoftReset, poll a register until it answers before configuring (NXP §8.6.2 remark).
```

## Subcircuits

### Interface straps (SPI mode)

| Role | Value | Note |
|------|-------|------|
| pin 1 (I2C) to GND | 0 Ω / jumper, default GND | Alternate pad to V3V3 in case the clone decodes pin 1 differently (`pins.md` → Clone vs NXP) |
| pin 32 (EA) to V3V3 | 0 Ω / jumper, default V3V3 | Alternate pad to GND |

### Antenna network (per side, two identical halves, common return TVSS)

| Role | Value | Note |
|------|-------|------|
| L0 | 1.0 µH (TBD confirm) | Same part both sides |
| C0 | 120 pF C0G 2 % | Recompute if L0 changes |
| C1 (series) | TBD | Fit two pads in parallel per position (main + trim) so tuning needs no new footprint |
| C2 (parallel) | TBD | Same: main + trim pads |
| Rq (Ra) | TBD (0 Ω placeholder) | Recompute from measured Rcoil |
| R2 / CRx / R1 / Cvmid | TBD / 1 nF / TBD (≈1 kΩ) / 100 nF | RX tap from the TX1 side only |

### Crystal

| Role | Value | Note |
|------|-------|------|
| Load cap OSCIN | 15 pF C0G | |
| Load cap OSCOUT | 15 pF C0G | |
| Series R on OSCOUT | 0 Ω (placeholder) | Raise only if `q-nfc-xtal-drive` shows over-drive |

## Not required

| Component | Why omitted |
|-----------|-------------|
| IRQ pull-up | IRQ is not routed (firmware polls). Open-drain output at reset, so an unconnected pin is fine |
| Pull-ups on SCK / MOSI / MISO | Push-pull SPI, driven by the host; MISO idle state is the open question, not a resistor problem |
| Pull resistors on D1–D4, AUX1/2, MFOUT | Outputs/test pins, unused in SPI mode (NXP Table 5 "–") |
| Strap resistors with real values (kΩ) on pins 1/32 | Plain CMOS inputs, ±1 µA leakage: a 0 Ω or direct tie is enough |
| External clock components | Crystal oscillator is used |
| Separate LDO for TVDD or AVDD | NXP requires AVDD = DVDD = TVDD, so all share V3V3 |
