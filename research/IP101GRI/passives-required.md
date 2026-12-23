# IP101GRI — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review.

Operating point: PHY_3V3 = 3.3 V from V3V3. Every pin decoupled locally. RMII with the PHY sourcing REF_CLK. Paths: `tables/…` and `pages/…` = `datasheets/extracted/IP101GRI/`. "Dev kit" = `datasheets/extracted/ESP32-P4-Module-DEV-KIT-Schematic/pages/page-01.md` (U7 block).

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| PHY supply link | V3V3 → PHY_3V3 | 0 Ω (ferrite footprint-compatible) | — | ≥ 0.2 A | no | dev kit R45 0R; block intent |
| AVDD33 bulk | 31 – GND | 10 µF | 20 % | ≥ 6.3 V X5R | no | pin 31 row "decoupled carefully" (`tables/page-18-…`); dev kit 10 µF + 100 nF pair |
| AVDD33 HF | 31 – GND | 100 nF | 10 % | ≥ 10 V X7R | no | as above; §6.1 "as close as possible" |
| VDDIO bulk | 13 – GND | 10 µF | 20 % | ≥ 6.3 V X5R | no | dev kit pair at VDDIO |
| VDDIO HF | 13 – GND | 100 nF | 10 % | ≥ 10 V X7R | no | dev kit; §6.1 |
| REGOUT core-regulator bulk | 28 – GND | 10 µF | 20 % | ≥ 6.3 V X5R | **yes** (regulator output cap; core supply) | pin 28 row: "A 10uF and 0.1uF should be connected" (`tables/page-18-ip101gdata-sheet.yaml`) |
| REGOUT HF | 28 – GND | 100 nF | 10 % | ≥ 6.3 V X7R | **yes** | same |
| ISET bias | 25 – GND | **6.19 kΩ** | **1 %** | — | **yes** (sets TX DAC current/amplitude) | pin 25 row; §5.8 (`pages/page-53.md`). Dev kit 6.2 kΩ 1 % is also acceptable |
| Crystal load cap X1 | 2 – GND | **33 pF** | 5 % | C0G/NP0, ≥ 25 V | **yes** (sets oscillation frequency) | calculation below; Table 14 |
| Crystal load cap X2 | 3 – GND | **33 pF** | 5 % | C0G/NP0, ≥ 25 V | **yes** | calculation below |
| RMII strap pull-up | 4 COL/RMII → PHY_3V3 | **5.1 kΩ** | 5 % | — | **yes** (strap: RMII) | pin 4 row; Table 13 5.1 kΩ (`tables/page-58-table-13…`); dev kit R8 |
| PHY_AD0 strap pull-up | 11 → PHY_3V3 | **5.1 kΩ** | 5 % | — | **yes** (strap: address bit 0 = 1) | Table 4; Figure 12 (5.1 kΩ); dev kit R40 |
| PHY_AD3 strap pull-down | 12 → GND | **5.1 kΩ** | 5 % | — | **yes** (strap: address bit 3 = 0) | Table 4; Figure 12; dev kit R34 |
| LEDMOD strap pull-up | 20 CRS/LEDMOD → PHY_3V3 | **5.1 kΩ** | 5 % | — | **yes** (strap: LED mode 2) | §5.4 says 4.7 kΩ, Table 13 says 5.1 kΩ, dev kit R28 5.1 kΩ. Either works |
| TXER pull-down | 1 → GND | 5.1 kΩ (or direct GND) | 5 % | — | no (internal PD; floating allowed) | pin 1 row "floating or connecting to GND in RMII"; dev kit R33 |
| RXER/INTR idle pull-up | 21 → PHY_3V3 | 5.1 kΩ | 5 % | — | no (optional) | pin 21 row (INTR is open-drain, "external pulled-up resistor is needed"); dev kit R27 |
| MDIO pull-up | 23 → PHY_3V3 | **1.5 kΩ** | 5 % | — | no (SMI works with the internal PU at low speed; 1.5 kΩ is the IEEE 802.3 clause 22 value) | dev kit R100 1.5 kΩ |
| Link/ACT LED resistor | PHY_3V3 → green LED (HR911105A 9→10) → R → pin 11 | 1 kΩ | 5 % | — | no | dev kit R95 1 kΩ (Figure 12 shows 510 Ω) |
| 100M LED resistor | pin 12 → R → yellow LED (HR911105A 12→11) → GND | 1 kΩ | 5 % | — | no | dev kit R93 1 kΩ |
| Magjack TX centre tap | HR911105A P4 → GND | 22 nF | 10 % | ≥ 16 V X7R | no | §6.2 "Center tap … must be connected to decoupling capacitors respectively"; value from dev kit C121 0.022 µF |
| Magjack RX centre tap | HR911105A P5 → GND | 22 nF | 10 % | ≥ 16 V X7R | no | same |

**Critical = yes** for anything that sets a voltage, current limit, timing, or strapping state. Review blocks on a missing or `TBD` critical value. There are **9 critical passives** (list in "Summary for review" at the end). RESET_N being driven by GPIO51 is also required, but that is a net, not a passive.

## Calculated values

### Crystal load capacitors (CL = 20 pF)

Crystal 7U25000E20UCG: CL = 20.0 pF, C0 ≤ 3.0 pF, ESR ≤ 40 Ω, ±10 ppm at 25 °C, ±30 ppm over −40…85 °C (`datasheets/extracted/7U25000E20UCG/tables/page-02-2-electrical-specifications.yaml`). The PHY asks for CL 20 pF, ±50 ppm, ESR ≤ 40 Ω (`tables/page-58-7-3-crystal-specifications-table-14crystal-specifications.yaml`).

```text
Load seen by the crystal (Pierce, two caps to GND):
  CL = (C1 × C2) / (C1 + C2) + Cstray
  with C1 = C2 = C:  CL = C/2 + Cstray   →   C = 2 × (CL − Cstray)

Stray assumption: Cstray = 4 pF (X1/X2 pin capacitance + ~5 mm of trace each side + pads, 2-layer board).
  The datasheet gives no X1/X2 pin capacitance, so this is an assumption. Typical range is 3–5 pF.

  C = 2 × (20 − 4) = 32 pF  →  33 pF (E12), C0G
  Check: CL = 33/2 + 4 = 20.5 pF   (Cstray 3 pF → 19.5 pF; 5 pF → 21.5 pF)
  With 30 pF (E24) instead: CL = 15 + 4 = 19.0 pF. Also acceptable; 33 pF is the more common C0G value.

Dev kit values for comparison: C20 = C26 = 20 pF
  CL = 20/2 + 4 = 14 pF  → 6 pF below this crystal's specified 20 pF.
  Too little load pulls the crystal above its nominal frequency. The motional capacitance (C1m) is not in the
  7U25000E20UCG sheet, so the ppm offset cannot be computed. A 6 pF CL error typically costs tens of ppm,
  which uses up much of the ±50 ppm budget once the crystal's own ±10 ppm + ±30 ppm are added.
  Most likely the dev kit's crystal is a CL ≈ 12 pF part (12 = 20/2 + 2), so its 20 pF caps do not transfer to our CL 20 pF crystal.
```

Drive level: the crystal is rated 10 µW typ. The IP101G's crystal table says 100 µW typ (Table 14). There is no series resistor on the dev kit or in Figure 8, so none is fitted here. If the first-board check shows overdrive or a wrong frequency, a series R on X2 is the fix (`q-eth-xtal-caps`).

### ISET

No equation in the datasheet. The value is fixed: "connected to GND via a 6.19 kΩ (1 %) resistor to define the standard current of the internal circuit" (pin 25 row; §5.8 "to ensure a correct driving current for transmit DAC"). 6.19 kΩ is E96. The dev kit's 6.2 kΩ (E24) is +0.16 % off nominal, inside the 1 % band.

### Strap resistors

Table 13 gives 5.1 kΩ for latch-in pull-up/pull-down at VDDIO. These pins carry LEDs too, so the LED branch must not override the strap during reset:

- PHY_AD0 = 1 (pull-up): the LED hangs from PHY_3V3, so it is reverse-biased or off while the pin is Hi-Z. The pin reads 3.3 V through 5.1 kΩ.
- PHY_AD3 = 0 (pull-down): the LED goes from the pin to GND and is off below its Vf. The pin reads 0 V through 5.1 kΩ.

Figure 12 shows these exact two arrangements.

LED current, for reference: (3.3 V − ~2 V Vf) / 1 kΩ ≈ 1.3 mA, the dev kit's choice. 510 Ω (Figure 12) gives ≈ 2.5 mA. The LED pin drive current is not in the extracted tables.

## Subcircuits

### 25 MHz crystal

| Role | Value | Note |
|------|-------|------|
| Crystal | 7U25000E20UCG, 25 MHz, CL 20 pF, 3225 4-pad | pads 2/4 to GND (case) as the dev kit's 4-pad Y1 |
| Load caps | 2 × 33 pF C0G | one per side, GND return short to the PHY EP |
| Parallel 10 MΩ | not fitted | dev kit R43 NC |

### RJ45 interface (HR911105A + SRV05-4-P-T7)

| Role | Value | Note |
|------|-------|------|
| MDI terminations | none | 49.9 Ω built in (Table 1) |
| CT decoupling | 22 nF per centre tap (P4, P5) to GND | never to a supply (Table 1). The dev kit joins both CTs on one net with one 22 nF; either is fine |
| Bob Smith network | none external | inside the HR911105A (4 × 75 Ω + 1000 pF 2 kV to P8) |
| CHS GND P8 | to PCB GND | HR911105A note |
| ESD | SRV05-4-P-T7 on the 4 MDI lines, REF to PHY_3V3 | PHY side, near the jack |

## Not required

| Component | Why omitted |
|-----------|-------------|
| 49.9 Ω MDI termination resistors (×4) and their CT bias | built in (Table 1 "Built-in 49.9ohm resistors: Yes") |
| Centre-tap pull-up / ferrite to 3.3 V | Table 1: "Center-tap of transformer: Do not connect to any power" |
| External 1.0/1.1 V core regulator or REGIN supply | GR package has no REGIN; core is fed by the internal regulator (Table 1 note 2) |
| 50 MHz oscillator | the PHY makes REF_CLK from the 25 MHz crystal (Table 3) |
| Clock buffer on REF_CLK | only two loads (PHY pin 10 + P4 GPIO50); Figure 10 needs a buffer above two |
| Series resistors on RMII lines | none on the dev kit; lines are short on one board |
| RESET_N RC / pull-up | internal PU; reset is driven by GPIO51. See `q-eth-reset` for whether to add a pull-down or RC |
| TEST_ON resistor | internal PD; leave open (optional NC footprint) |
| FX_HEN (pin 19) resistor | internal PD selects copper; an external pull would only add risk |
| RXD2/RXD3 handling | outputs, unused in RMII, leave open |

## Summary for review

- Critical passives (9): REGOUT 10 µF, REGOUT 100 nF, ISET 6.19 kΩ 1 %, X1 load 33 pF, X2 load 33 pF, COL/RMII 5.1 kΩ pull-up, PHY_AD0 5.1 kΩ pull-up, PHY_AD3 5.1 kΩ pull-down, LEDMOD 5.1 kΩ pull-up.
- Non-critical (12): 0 Ω supply link, AVDD33 10 µF + 100 nF, VDDIO 10 µF + 100 nF, TXER 5.1 kΩ, RXER 5.1 kΩ, MDIO 1.5 kΩ, 2 × LED 1 kΩ, 2 × CT 22 nF.
