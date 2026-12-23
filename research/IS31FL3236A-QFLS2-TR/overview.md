# IS31FL3236A-QFLS2-TR — overview

- **Role in this design:** RGB LED driver on two boards, one IC per board instance:
  - `pdn-interface` / `pdn-interface.leds` (qty 2 boards): 12 of 36 channels, 4 RGB common-anode LEDs (NH-Z1921RGBA-SG), panel backlight
  - `fin-leds` / `fin-leds.leds` (qty 1): 33 of 36 channels, 11 RGB common-anode LEDs (NH-Z1921RGBA-SG) on the fins
- **Package:** QFN-44, 5 × 5 mm, 0.4 mm pitch, exposed thermal pad (connect to GND). The -QFLS2 grade is −40 to +85 °C (`pages/page-01.md`, `pages/page-04.md`)
- **Datasheet:** `datasheets/IS31FL3236A-QFLS2-TR.pdf` → `datasheets/extracted/IS31FL3236A-QFLS2-TR/` (Lumissil Rev. I, 10/14/2024)
- **Locked in:** `design-log/ic-selection.md` 2026-12-20 (C246443, the exact PDN part)
- **Lift source:** `~/Development/alleycat/hardware/pdn-interface-hardware/` U5/U7 (netlist exported read-only from `pdn-interface-hardware.kicad_sch`, `bom-targets.yaml`, `constraints.md`)

## What it does

36 constant-current low-side sinks (OUT1–OUT36), each with its own 8-bit PWM (256 steps) and its own 1, 1/2, 1/3 or 1/4 current scale. One resistor on R_EXT sets the full-scale current IMAX for all channels. The host writes it over I²C (write-only, 400 kHz max). The LED anodes go to a supply rail and each cathode (R, G or B die) goes to one OUT pin. Brightness = IMAX × scale × PWM/256. All channels switch in sync at 3 kHz (default) or 22 kHz. The chip powers up blank (software shutdown, every channel off, PWM 0), so the LEDs stay dark until firmware enables them. SDB low puts it in hardware shutdown (3 µA).

## Key specs

| Spec | Value | Source |
|------|-------|--------|
| VCC operating | 2.7–5.5 V | `tables/page-05-electrical-characteristics-…yaml` |
| VCC abs max | −0.3 to +6.0 V | `tables/page-05-is31fl3236a-absolute-maximum-ratings.yaml` |
| **OUT1–36, SDA, SCL, SDB, AD abs max** | **−0.3 V to VCC + 0.3 V** | same table. LED anodes must not sit on a rail above VCC (see pins.md) |
| IMAX equation | IMAX = x · VEXT / REXT, x = 58.5, VEXT = 1.3 V (Formula 2) | `pages/page-11.md` (formula image `images/…-0011-08.png`) |
| IMAX at REXT 3.3 kΩ | 23 mA typ (VOUT 0.6 V, SL = 00) | `page-05-electrical-…yaml` (IOUT row), `pages/page-01.md` Note 1 |
| IMAX at REXT 2 kΩ | 38 mA typ (VCC 4.2 V, VOUT 0.8 V). **REXT min 2 kΩ** | `page-05-electrical-…yaml`, `pages/page-11.md` |
| IMAX tolerance | **not given** (typ only, no min/max) | `page-05-electrical-…yaml` |
| Headroom VHR | 0.4 V typ / 0.6 V max at REXT 3.3 kΩ, IOUT 20 mA | `page-05-electrical-…yaml` |
| Quiescent ICC | 9 mA typ (REXT 3.3 kΩ) | `page-05-electrical-…yaml` |
| Shutdown ISD | 3 µA typ / 5 µA max (SDB = 0 V or software shutdown) | `page-05-electrical-…yaml` |
| Output leakage (off) | 0.2 µA max | `page-05-electrical-…yaml` |
| PWM frequency | 2.9 kHz (4Bh = 0x00, default) / 21.6 kHz (4Bh = 0x01) typ | `page-05-electrical-…yaml`, `tables/page-09-table-7-…yaml` |
| Logic thresholds (SDA, SCL, SDB, AD) | VIL ≤ 0.4 V, VIH ≥ 1.4 V (VCC 2.7–5.5 V); input current 5 nA | `page-05-electrical-…yaml` |
| I²C | write-only, 7-bit 0111 1[AD][AD], 400 kHz max, auto-increment | `tables/page-07-…slave-address…yaml`, `pages/page-07.md`, `tables/page-06-…switching…yaml` |
| Thermal shutdown | 160 °C, 20 °C hysteresis | `page-05-electrical-…yaml` |
| TJ max | 150 °C | `page-05-…absolute-maximum-ratings.yaml` |
| θJA | 32.65 °C/W (QFN, JEDEC 4-layer test board) | `page-05-…absolute-maximum-ratings.yaml` |
| ESD | HBM ±8 kV, CDM ±1 kV | `page-05-…absolute-maximum-ratings.yaml` |

## Where it sits

```text
central V3V3 (TPS62933 12→3.3 V) ──cable──> [pdn-interface J1 pin 2]  ─┬─> IS31 VCC (pin 38)
                                            [fin-leds    J1 pins 1,2] └─> RGB LED anodes (pin 1 of each NH-Z1921)
central I2C_SDA/SCL (GPIO12/13, pull-ups on central only) ──cable──> SDA (41) / SCL (42)
IS31 OUTn ──> LED cathodes (R, G, B dies), low side
```

- **Rails in:** `V3V3` only, for VCC **and** LED anodes on both boards (`design.yaml` pdn-interface.leds, fin-leds.leds, decided 2026-12-20)
- **Rails out:** none
- **Control signals:** I²C only (shared bus, six cables, `q-i2c-bus-load`). No GPIO: SDB is tied high on both boards (`q-led-sdb`), AD is a strap.
- **Addresses on the shared bus:** pdn-interface #1 0x3C (AD = GND), pdn-interface #2 0x3F (AD = VCC), fin-leds 0x3D (AD = SCL). Distinct, and clear of TMP102 0x48 and LTR-390 0x53 (`design-log/architecture.md` I²C row). Derivation in `interfaces.md`.

## Reference design

- **Figure:** Figure 1 "Typical Application Circuit" (`pages/page-01.md`): VCC and LED anodes on VBattery, 1 µF + 0.1 µF on VCC, 4.7 kΩ SDA/SCL pull-ups at the MCU, 100 kΩ on SDB, REXT 3.3 kΩ, AD strap.
- **PDN as built (lift source):** U5 (AD = GND, 0x3C) and U7 (AD = VCC, 0x3F) on one board, REXT 3.3 kΩ each (R24, R26), VCC decoupling shared by both drivers: 2 × 10 µF (C18, C20), 2 × 100 nF (C19, C21), 1 µF (C26). SDB of both on net `LED_OFF` with 100 kΩ pull-down (R3) and a test point (TP21). No I²C pull-ups on that board. LED anodes and driver VCC on the same net `VCC`. Unused channels (U7 OUT22–36) left unconnected.
- **Deviations in FDN:**
  1. **Supply rail.** PDN net `VCC` is the **battery system rail** (BQ25619 SYS, `pdn-core-hardware/constraints.md`: "BQ25619 SYS feeds net VCC directly"; `+3V3` is a separate TPS63802 rail), so it sits above 3.3 V most of the time. FDN runs VCC and anodes from a regulated **3.3 V**. That costs green/blue headroom: see `pins.md` "LED headroom". The 2026-12-20 note "the PDN proves the headroom at 3.3 V" does not hold.
  2. **SDB.** PDN: 100 kΩ pull-down, host drives it high when ready. FDN: no spare cable pin, so SDB has a 10 kΩ pull-up to V3V3 and the power-up register defaults keep the outputs dark (verified below, `interfaces.md`).
  3. **Decoupling.** pdn-interface copies the PDN's two-driver set (2 × 10 µF, 2 × 100 nF, 1 µF) onto one driver: more than enough. fin-leds: bulk at the input connector + 100 nF + 1 µF at VCC (see `passives-required.md`).
  4. The PDN interface schematic is **unfinished**: CN1 has no nets, so I²C, `VCC` and `LED_OFF` do not reach a connector yet. "No I²C pull-ups" on the PDN interface board is consistent with the FDN rule (one set on central) but it is not a finished reference.

## Open items

- [ ] **q-led-headroom** [pdn-interface, fin-leds] (rail stays V3V3 per user 2026-12-20; bench-check G/B on first boards): G/B headroom at a 3.3 V anode rail is marginal (typ) to negative (max-Vf bin). Bench test or change rail/REXT, see `pins.md`.
- [x] **q-led-rext** [pdn-interface, fin-leds]: **decided 2026-12-20: REXT 3.3 kΩ, as on the PDN** (user: copy the PDN LED circuit).
- [ ] **q-led-ad-jumper** [pdn-interface]: a 3-pad jumper with neither side bridged leaves AD floating.
- [x] **q-led-channel-map** [pdn-interface, fin-leds]: **decided 2026-12-20: PDN convention**, LED k R/G/B = OUT(3k−2)/OUT(3k−1)/OUT(3k).
- [ ] IMAX tolerance, VHR at 10 mA and LED Vf at 10 mA are not given in the extracted text (datasheet typ only; LED curves are images). TBD.
