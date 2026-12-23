# USBLC6-2SC6 — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review.

Scope: the USB-C data-only port in `central.mcu-support`, meaning the USBLC6 and the receptacle passives it depends on. Pin 5 option A (V3V3), decided by the user 2026-12-20 (`q-usblc6-vbus`).

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| CC1 sink pull-down (Rd) | receptacle A5 (CC1) – GND | 5.1 kΩ | ≤ 10 % (1 % recommended) | 0402, any | **yes** (sets sink/UFP identification) | USB Type-C Rd value. PDN core R1 5.1k; dev kit R2/R5 5.1K (`datasheets/extracted/ESP32-P4-Module-DEV-KIT-Schematic/pages/page-01.md`) |
| CC2 sink pull-down (Rd) | receptacle B5 (CC2) – GND | 5.1 kΩ | ≤ 10 % (1 % recommended) | 0402, any | **yes** | same; PDN core R2 5.1k |
| Clamp-rail decoupling (CBUS) | USBLC6 pin 5 – GND | 100 nF | 10 % | ≥ 6.3 V (10 V typical), X5R/X7R, 0402 | no (fit it; placement right at pin 5) | ST Fig. 17 "CBUS = 100nF" (`pages/page-11.md`) |
| Receptacle VBUS cap (option A) | `USB_VBUS` (A4/A9/B4/B9) – GND | 1 µF | 20 % | ≥ 10 V (host VBUS up to 5.5 V) | no | Gives the otherwise bare VBUS contacts a low-impedance path for ESD and keeps the net defined. The PDN has 1 µF + 100 nF on its VBUS |

**Critical = yes** for anything that sets a voltage, current limit, timing, or strapping state. Review blocks on a missing or `TBD` critical value; non-critical `TBD` is only a warning.

## Calculated values

```text
CC pull-down: fixed value, no calculation. Rd = 5.1 kΩ to GND on each CC pin separately.
  A sink presents Rd on CC1 and on CC2; the source finds whichever CC the cable connects and that sets attach and orientation.
  ±10 % or better keeps the source's Rd detection inside the spec window; a 1 % 0402 costs the same.

Back-feed check (why option B needs extra work):
  P4 D+ pull-up ≈ 1.5 kΩ to 3.3 V (USB FS device pull-up, internal; nominal, not in the extracted P4 tables)
  USB_VBUS with no host = 100 nF + Zener leakage (≤ 150 nA at 5.25 V, tables/page-02-table-2-…yaml)
  → USB_VBUS rises to ≈ 3.3 V − VF(µA) ≈ 2.8–3.0 V
  vSafe0V limit 0.8 V → a bleed would need R ≤ 1.5 kΩ × 0.8 / (3.3 − 0.5 − 0.8) ≈ 600 Ω
  With a host attached, 5 V / 600 Ω ≈ 8.3 mA wasted → not worth it; option A avoids the problem.

USBLC6 standoff vs the pin 5 rail:
  Option A: 3.3 V on pin 5, VBR ≥ 6 V → Zener never conducts; IRM ≤ 150 nA (spec'd at 5.25 V, lower at 3.3 V).
  Option B: host VBUS ≤ 5.5 V on pin 5 < VBR 6 V min → OK, IRM still ≤ 150 nA up to 5.25 V.
```

## Subcircuits

### USB-C sink identification

| Role | Value | Note |
|------|-------|------|
| Rd on CC1 | 5.1 kΩ to GND | Separate resistor |
| Rd on CC2 | 5.1 kΩ to GND | Separate resistor. Never tie CC1 and CC2 to one resistor |

## Not required

| Component | Why omitted |
|-----------|-------------|
| Series resistors on D+/D− (ST Fig. 13 "RS") | Fig. 13 shows a discrete transceiver. The P4's integrated FS PHY has on-chip termination. Neither the PDN (direct to ESP32-S3) nor the dev kit (direct to the module, from the extracted text) fits any. Open: the Espressif P4 hardware design guidelines are not on file |
| External 1.5 kΩ D+ pull-up (Fig. 13 "RPU") | P4 USB Serial/JTAG has an internal D+ pull-up on GPIO25 (`research/ESP32-P4-Module/pins.md`) |
| Common-mode choke / ferrite on D+/D− | Not in the ST figures, PDN or dev kit. Not needed at 12 Mbit/s |
| VBUS TVS on the receptacle (dev kit LTVS16H5.0ET5G) | The dev kit takes power from VBUS. Ours does not, and under option A `USB_VBUS` feeds nothing |
| Bulk on V3V3 for pin 5 | Provided by the V3V3 rail (`central.power-3v3`). Only the local 100 nF is listed here |
| CC ESD (PDN D3 PRTR5V0U2X on CC1/CC2) | The PDN protects its CC lines with a second array because its charger reads them. Ours only sees two resistors to GND. Project rule: no new BOM part without need (`decisions.md`, q-protection-scope) |
