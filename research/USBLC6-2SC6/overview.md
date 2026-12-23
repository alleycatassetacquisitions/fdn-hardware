# USBLC6-2SC6 — overview

- **Role in this design:** `central` / `central.mcu-support` — ESD protection of D+/D− between the USB-C receptacle (TYPEC-304-ACP16) and the ESP32-P4 module's USB Serial/JTAG pins (GPIO25 = D+, GPIO24 = D−, module pads 51/50). Qty 1. No other board uses it.
- **Package:** SOT23-6L, 6 pins (`tables/page-12-table-3-sot23-6l-package-mechanical-data.yaml`). Footprint `global:SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BL` (`bom-targets.yaml`).
- **Part:** TECH PUBLIC USBLC6-2SC6, LCSC C2827654, the exact PDN core part (D1 on `pdn-core-hardware`). It is a second source of ST's USBLC6-2.
- **Datasheet:** `datasheets/USBLC6-2SC6.pdf` → `datasheets/extracted/USBLC6-2SC6/`. This file is **ST's** USBLC6-2 datasheet, not the TECH PUBLIC one. Pinout and ratings class match, but the TECH PUBLIC numbers are unconfirmed (open item).
- **Locked in:** `bom-targets.yaml` (`status: ic-locked`), consultant session 6, 2026-12-20.

## What it does

A monolithic rail-to-rail ESD array for two data lines. Each line has a low-side diode to GND and a high-side diode to the VBUS pin. A 6 V Zener (the datasheet calls it the "transil") sits between VBUS and GND. A positive strike on a data line goes through the high-side diode into the VBUS node and is clamped by the Zener and whatever capacitance hangs on that node. A negative strike goes through the low-side diode to GND (`pages/page-04.md` §2.1, PSpice model `pages/page-10.md` Fig. 15). Each line passes straight through the package: pins 1 and 6 are the same line (I/O1), pins 3 and 4 are the same line (I/O2). Line capacitance is a few pF, so it suits USB 2.0 up to 480 Mbit/s. Here it only sees 12 Mbit/s full speed.

## Key specs

| Spec | Value | Source |
|------|-------|--------|
| ESD rating | IEC 61000-4-2 level 4: 15 kV air, 15 kV contact (table cell); MIL-STD-883G 25 kV. Features list says 8 kV contact | `tables/page-02-table-1-absolute-ratings-t-25-c-amb.yaml`, `pages/page-01.md` |
| Leakage IRM | 10 nA typ, 150 nA max at VRM = 5.25 V | `tables/page-02-table-2-electrical-characteristics-t-25-c-amb.yaml` |
| Breakdown VBR (VBUS–GND) | 6 V min at IR = 1 mA | same |
| Forward voltage VF | 1.1 V max at 10 mA | same |
| Clamping VCL (I/O to GND, 8/20 µs) | 12 V max at 1 A, 17 V max at 5 A | same |
| C I/O–GND | 2.5 pF typ, 3.5 pF max at VR = 1.65 V; matching ΔC 0.015 pF | same |
| C I/O–I/O | 1.2 pF typ, 1.7 pF max at VR = 1.65 V; ΔC 0.04 pF | same |
| Zener junction cap (PSpice) | 40 pF; high-side diode 2.0 pF; low-side 0.9 pF | `tables/page-11-table-1.yaml` |
| Operating Tj | −40 to +150 °C | `tables/page-02-table-1-…yaml` |
| Bandwidth | "well suitable for data line transmission up to 480 Mbit/s" | `pages/page-08.md`, Fig. 4 |
| Datasheet's VBUS-pin assumption | Clamping example uses VBUS = +5 V. The layout text calls the far end of the VBUS track "VCC". Measurement board (Fig. 7) puts +5 V on pin 5. Layout figure shows CBUS = 100 nF on pin 5 | `pages/page-04.md`, `pages/page-06.md`, `pages/page-11.md` Fig. 17 |

## Where it sits

```text
USB-C receptacle J (TYPEC-304-ACP16)            USBLC6-2SC6                ESP32-P4-Module (U_MOD)
 A6 + B6  D+ ──── USB_CONN_DP ────────────── 6  I/O1  1 ──── USB_DP ──────── pad 51  GPIO25 (USB1P1_P0, D+)
 A7 + B7  D− ──── USB_CONN_DM ────────────── 4  I/O2  3 ──── USB_DM ──────── pad 50  GPIO24 (USB1P1_N0, D−)
 A5 CC1 ─ 5.1 kΩ ─ GND                       2  GND ─── GND plane
 B5 CC2 ─ 5.1 kΩ ─ GND                       5  VBUS ── V3V3 + 100 nF (recommended, see pins.md)
 A4/A9/B4/B9 VBUS ── USB_VBUS (isolated, not on any rail)
 A1/A12/B1/B12 + shell ── GND
```

- **Rails in:** V3V3 (bias for pin 5 under the recommended option; the TPS62933 3.3 V buck in `central.power-3v3`). GND.
- **Rails out:** none. The connector's VBUS never joins a rail (`design.yaml` `central.mcu-support`).
- **Control signals:** none. Passive part.

## Reference design

- **Figure:** Fig. 13, "USB 2.0 port application diagram" (`pages/page-09.md`) for the topology. Fig. 17, "PCB layout considerations" (`pages/page-11.md`) for pin use and the 100 nF on VBUS.
- **Deviations:**
  - Fig. 13 ties pin 5 to the connector VBUS of a bus-powered port. This board is self-powered from 12 V and never uses connector VBUS. We recommend pin 5 on **V3V3** instead (the datasheet's "VCC" wording in §2.2/§2.3 supports a supply rail on that pin). Reason: on connector VBUS, the P4's D+ pull-up would back-feed about 3 V onto the cable's VBUS through the high-side diode whenever no host is attached. See `pins.md` → "VBUS pin 5: the decision". This needs user confirmation (`q-usblc6-vbus`).
  - Fig. 13 shows series resistors RS and switchable pull-ups for a discrete transceiver. The P4's USB PHY integrates both (D+ pull-up on GPIO25, `research/ESP32-P4-Module/pins.md`). None are drawn.

## Open items

- [x] `q-usblc6-vbus` [central]: **decided 2026-12-20 by the user: pin 5 on V3V3 with 100 nF** (option A). See `design-log/decisions.md`.
- [ ] [central] The TECH PUBLIC datasheet for C2827654 is not on file. `bom-targets.yaml` quotes 0.35 pF, but ST's table gives 2.5 / 3.5 pF typ/max. Fetch and extract the TECH PUBLIC PDF (LCSC link in the PDN as-built: `lcsc_datasheet_2108132230_TECH-PUBLIC-USBLC6-2SC6_C2827654.pdf`) to confirm VBR, IRM, capacitance and pinout.
- [ ] [central] USB_VBUS termination and USB 2.0 self-powered back-drive (D+ pull-up active with no VBUS). See `pins.md`.
- [ ] [central] The Espressif ESP32-P4 hardware design guidelines are not in the project. Check them for any recommended series R or RC on GPIO24/25.
