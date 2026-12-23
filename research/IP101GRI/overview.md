# IP101GRI — overview

- **Role in this design:** central / central.ethernet — 10/100 Ethernet PHY between the ESP32-P4-Module's RMII MAC and the HR911105A magjack (only board and block that uses it)
- **Package:** 32-pin QFN with exposed GND pad (IP101GR is the 0–70 °C version; GRI is −40–85 °C)
- **Datasheet:** `datasheets/IP101GRI.pdf` (IC Plus IP101G family) → `datasheets/extracted/IP101GRI/`
- **Locked in:** `design-log/ic-selection.md` 2026-12-20 (C703537)
- **Lift source:** dev kit schematic page 1, Ethernet block (`datasheets/extracted/ESP32-P4-Module-DEV-KIT-Schematic/`, `design-log/lift-sources.md`). The dev kit uses the same IP101GRI, so the circuit lifts almost as-is. This pack lists every point where we differ.

All `tables/…` and `pages/…` paths below are relative to `datasheets/extracted/IP101GRI/`.

## What it does

A single-port IEEE 802.3/802.3u 10/100 transceiver. On the MAC side it talks RMII (2-bit TX/RX at 50 MHz) plus MDC/MDIO management. On the line side it drives one 100BASE-TX/10BASE-T transmit pair and one receive pair through the magjack's transformers, with auto-negotiation and auto-MDI/MDIX. It runs from one 3.3 V supply: an internal regulator makes the ~1.1 V core (pin REGOUT, cap only, no load), and the 49.9 Ω line terminations are built in. Here it makes its own 50 MHz RMII reference clock from a 25 MHz crystal and sends it to both its own TXCLK/50M_CLKI pin and the P4 (GPIO50).

## Key specs

| Spec | Value | Source |
|------|-------|--------|
| Supply AVDD33 (analog) | 3.135–3.465 V (3.3 V typ) | `tables/page-57-7-2-dc-characteristics-table-11dc-characteristics.yaml` |
| Supply VDDIO (MII/RMII, LED, RESET pads) | 3.3 V ±5 % or 2.5 V ±5 %; must equal the MAC's I/O voltage | same table; pin 13 row in `tables/page-18-ip101gdata-sheet.yaml` |
| Core regulator REGOUT (pin 28) | 1.07 / 1.10 / 1.18 V min/typ/max, internal use only, needs 10 µF + 0.1 µF | Table 11; pin 28 row `tables/page-18-…`; Table 1 note 1 (`pages/page-07.md`) |
| Absolute max (supply and I/O) | −0.3 to 3.63 V | `pages/page-57.md` §7.1 |
| ESD (device) | IEC 61000-4-2 ±12 kV contact / ±15 kV air | `pages/page-57.md` §7.1 |
| Operating temperature | −40 to 85 °C (GRI) | `pages/page-57.md` §7.1; `pages/page-01.md` |
| Power | ~150 mW at 100M full duplex (≈45 mA at 3.3 V) | `tables/page-07-…-table-1features-comparison.yaml`; `pages/page-01.md` |
| Clock source | 25 MHz crystal/oscillator on X1/X2, or 50 MHz into TXCLK/50M_CLKI with X1 grounded | `tables/page-45-table-3flexible-clock-source-setting.yaml` |
| Crystal | 25.000 MHz fundamental, ±50 ppm, ESR ≤ 40 Ω, CL 20 pF (or specify), C0 ≤ 7 pF | `tables/page-58-7-3-crystal-specifications-table-14crystal-specifications.yaml` |
| Clock jitter | < 500 ps p-p (83 ps RMS) | `pages/page-56.md` §6.1 |
| MAC interface | MII or RMII, picked by the COL/RMII strap at reset | pin 4 row `tables/page-17-ip101gdata-sheet.yaml` |
| Management | MDC/MDIO, MDC period ≥ 300 ns (≤ 3.3 MHz) | pin 22 row `tables/page-16-3-2-ip101gr-gri-pin-description.yaml`; `pages/page-54.md` §5.9 |
| PHY address (32-pin) | 0 or 1 by strap, or one address in 2–31 by register | `tables/page-47-data-sheettable-4phy-address-configuration.yaml` |
| Line termination | 49.9 Ω built in; transformer centre tap **must not** connect to any power | Table 1 (`tables/page-07-…`) |
| Thermal | θJA 49.1 °C/W (2-layer), 35.2 °C/W (4-layer) | `tables/page-63-7-5-thermal-data-table-22thermal-data.yaml` |

## Where it sits

```text
V3V3 ─(0 Ω / ferrite)─ PHY_3V3 ──► AVDD33 (31), VDDIO (13)
                                    REGOUT (28) ─► 10 µF + 100 nF only

25 MHz crystal (7U25000E20UCG, CL 20 pF) ─► X1/X2 (2/3)

ESP32-P4-Module (RMII)                 IP101GRI                    HR911105A magjack
 GPIO34 TXD0 ─────────────────► TXD0  (9)
 GPIO35 TXD1 ─────────────────► TXD1  (8)          MDI_TP/TN (30/29) ─► TD+ P1 / TD− P2
 GPIO49 TX_EN ────────────────► TXEN  (5)          MDI_RP/RN (27/26) ─► RD+ P3 / RD− P6
 GPIO29 RXD0 ◄───────────────── RXD0  (18)         (SRV05-4-P-T7 on the 4 lines)
 GPIO30 RXD1 ◄───────────────── RXD1  (17)                              CT P4, P5 ─► cap to GND
 GPIO28 CRS_DV ◄─────────────── RXDV/CRS_DV (19)   LED0 (11) ─► green LED (9/10)
 GPIO50 REF_CLK ◄──────┬─────── RXCLK/50M_CLKO (14) LED3 (12) ─► yellow LED (12/11)
                       └──────► TXCLK/50M_CLKI (10)
 GPIO31 MDC ──────────────────► MDC   (22)
 GPIO52 MDIO ◄────────────────► MDIO  (23)  (1.5 kΩ pull-up)
 GPIO51 PHY_RST ──────────────► RESET_N (32)
```

- **Rails in:** V3V3 (TPS62933 3.3 V buck, `design.yaml` rails). The PHY's share of the budget is 0.07 A including RJ45 LEDs (`design-log/architecture.md`), consistent with ~150 mW.
- **Rails out:** none. REGOUT is internal and must not feed anything (Table 1 note 1).
- **Control signals:** PHY_RST from GPIO51, MDC/MDIO from GPIO31/52. RXER/INTR_32 is not wired to the module (no clean GPIO left).
- **RMII pin map:** from the dev kit schematic, already recorded in `research/ESP32-P4-Module/pins.md` (Assignment v3, "Ethernet RMII" row) and `blocks/central.ethernet.yaml`. It sits in the P4 RMII groups 1 and 3 (Espressif cross-check in the same file). None of these pins is in the GPIO39–48 VO4 domain, so they run at 3.3 V, matching VDDIO = 3.3 V.

## Reference design

- **Figure:** Figure 8 "IP101G RMII Mode with internal clock" (`pages/page-44.md`, `images/IP101GRI.pdf-0044-04.png`): 25 MHz crystal on X1/X2, RXCLK/50M_CLKO looped to TXCLK/50M_CLKI and to the MAC's REFCLK. The concrete reference is the dev kit's Ethernet block, which builds exactly this.
- **Deviations from the dev kit:**
  1. **Crystal load caps 33 pF, not 20 pF.** Our crystal is specified at CL = 20 pF. 20 pF caps give only ≈14 pF of load, so the crystal would run fast (calculation in `passives-required.md`).
  2. **Magjack HR911105A, not the dev kit's PoE magjack (HBJ-6117ANL).** The LED and centre-tap pins differ, and the PoE parts on the dev kit's cable side (RJ12/RJ36/RJ45/RJ78, H4) are dropped.
  3. **ESD array SRV05-4-P-T7, not RClamp0524PATCT** (PDN part reuse). Same place: PHY side of the magnetics.
  4. ISET is 6.19 kΩ 1 % per the datasheet. The dev kit's 6.2 kΩ 1 % is within tolerance and also acceptable.

## Open items

- [ ] **q-eth-reset** — power-on reset. The internal pull-up releases RESET_N as soon as 3.3 V comes up, but Table 15 wants ≥ 11 ms of stable power and ≥ 10 ms of running crystal before release. Options are firmware reset only (dev kit), or adding a pull-down/RC. See `interfaces.md`.
- [ ] **q-eth-xtal-caps** — 33 pF assumes 4 pF of stray capacitance. Check the 25 MHz frequency on the first board (±50 ppm budget).
- [ ] **q-eth-unused-txd** — TXD2/TXD3 (pins 7/6) are Hi-Z inputs with no pull and are unused in RMII. The dev kit leaves them open; the recommendation is to tie them to GND.
- [ ] **q-eth-esd-ref** — SRV05-4 REF pin 5: tie to PHY_3V3 (recommended) or leave open.
- [x] **q-eth-temp** — closed 2026-12-20: the user expects the in-box ambient far below 70 °C (not measured). HR911105A 0–70 °C accepted.
