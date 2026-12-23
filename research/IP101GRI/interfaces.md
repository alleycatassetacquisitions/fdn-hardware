# IP101GRI — interfaces

Paths: `tables/…` and `pages/…` = `datasheets/extracted/IP101GRI/`. Module side: `research/ESP32-P4-Module/pins.md`.

## RMII (data path to the ESP32-P4 EMAC)

| Property | Value | Source |
|----------|-------|--------|
| Mode | RMII, selected by COL/RMII (pin 4) latched high at reset | pin 4 row `tables/page-17-ip101gdata-sheet.yaml` |
| Signals used | TXD0/1, TXEN (in); RXD0/1, CRS_DV (out); REF_CLK | §5.1.3 (`pages/page-44.md`) |
| **REF_CLK source** | **PHY**: 25 MHz crystal → internal PLL → 50 MHz out on RXCLK/50M_CLKO (pin 14), looped to TXCLK/50M_CLKI (pin 10) and to P4 GPIO50 | Table 3 (`tables/page-45-table-3flexible-clock-source-setting.yaml`), §5.1.4, Figure 8 (`images/IP101GRI.pdf-0044-04.png`); dev kit puts pins 10 and 14 both on GPIO50 |
| REF_CLK period | 20 ns ±50 ppm | `tables/page-61-a-transmit-timing-requirementstable-18rmii-transmit-timing-requirements.yaml` |
| TX setup / hold to REF_CLK | ≥ 4 ns / ≥ 2 ns | same table |
| RX timing | Table 19 (image only, not extracted) | `pages/page-61.md` |
| Logic levels | VDDIO = 3.3 V: VIH ≥ 0.8 × VDDIO (2.64 V), VIL ≤ 0.2 × VDDIO (0.66 V), VOH ≥ 0.9 × VDDIO, VOL ≤ 0.1 × VDDIO | `tables/page-57-table-12i-o-electrical-characteristics.yaml` |
| MAC I/O voltage | must equal VDDIO ("Both MAC and IP101G sides use the same I/O supply voltage") | Table 11 |
| RMII flavour | register P16R16[13:12] default 00 = "RMII back to back mode"; v1.0/v1.2 CRS_DV behaviour selectable | `tables/page-25-mii-page16-register16.yaml` |
| Jumbo frames | up to 10 KB in RMII 100M | `pages/page-01.md` |

P4 pins: CRS_DV 28, RXD0 29, RXD1 30, MDC 31, TXD0 34, TXD1 35, TX_EN 49, REF_CLK 50, PHY_RST 51, MDIO 52. They sit in P4 RMII groups 1/3 and the VDD_IO_4/VDD_IO_6 domains, so they run at 3.3 V (not the VO4 group 39–48). Source: `research/ESP32-P4-Module/pins.md`, Espressif cross-check.

**P4 input level check:** the P4's VIH is 0.75 × VDD = 2.48 V (module pack) and the PHY's VOH is ≥ 0.9 × 3.3 V = 2.97 V. In the other direction, the PHY needs VIH 2.64 V and the P4 drives to near 3.3 V. Both directions are fine.

## Management (MDC/MDIO, IEEE 802.3 clause 22)

| Property | Value | Source |
|----------|-------|--------|
| Interface | SMI, 32-bit frame, ≥ 33 MDC clocks per access; MDIO Hi-Z when idle | §5.9 (`pages/page-54.md`), `tables/page-54-table-10smi-format.yaml` |
| **PHY address (strap)** | **1** (PHY_AD3 = 0, PHY_AD0 = 1) | `tables/page-47-data-sheettable-4phy-address-configuration.yaml` (32-pin rows) |
| Address options | 0, 1, or "any one in 2–31" (AD3 = 1). Can be changed later in P16R29[12:8] | Table 4, Table 5, `tables/page-28-mii-page16-register29.yaml` |
| Max MDC | period ≥ 300 ns → ≤ 3.33 MHz | pin 22 row `tables/page-16-…` |
| MDIO pull-up | internal PU + external 1.5 kΩ (dev kit R100) | pin 23 row; dev kit |
| Collisions on the bus | the only PHY on the P4's MDIO bus | `design-log/architecture.md` |

## Power sequencing and reset

Table 15 (`tables/page-59-7-4-1-reset-pin-latched-in-clock-and-power-source-table-15reset-pin-latched-in-c.yaml`):

| Parameter | Min | Max | Meaning |
|-----------|-----|-----|---------|
| Tpwr_lead | 11 ms | — | all supplies ready before RESET_N rises |
| Tclk_lead | 10 ms | — | X1 clock running before RESET_N rises (the pin row says ≥ 10 cycles; Table 15 says 10 ms) |
| Trst | 10 ms | — | reset pulse width (1 µs if power and clock are already stable, note under Table 15; §5.8 repeats "at least 10 ms") |
| Tdiff | — | 30 ms | skew between AVDD33 and VDDIO (both on PHY_3V3 here, so ≈ 0) |
| Tlat_s / Tlat_h | 10 µs / 2.63 ms | — | strap setup / hold around the RESET_N rising edge |
| Tclk_MII_rdy | — | 10 ms | 50 MHz REF_CLK valid after RESET_N rises |
| Pin 32 row | — | — | "Chip will be able to operate after 2.5 ms delay of the rising edge of RESET_N" |

```text
1. V3V3 (TPS62933 soft start ~5 ms) → PHY_3V3 on AVDD33 + VDDIO together (Tdiff ≈ 0)
2. 25 MHz crystal starts (needs ≥ 10 ms before reset release)
3. RESET_N rises ≥ 11 ms after supply-good: straps on pins 4/11/12/19/20 latch here, hold ≥ 2.63 ms
4. ≤ 10 ms later: 50 MHz REF_CLK on pin 14 → P4 GPIO50
5. P4 EMAC init (needs REF_CLK running), then MDIO access to address 1
```

**What enforces it on this board:** at power-up, GPIO51 is an input and the PHY's internal pull-up lets RESET_N rise together with 3.3 V. That breaks Tpwr_lead and Tclk_lead, so the PHY may latch straps and start in an undefined state. The dev kit does the same: R36 (pull-up) and R59 (pull-down) are both NC. It relies on firmware pulsing PHY_RST low (≥ 10 ms) before the EMAC starts, which also re-latches the straps cleanly. Because the pull-up resistances are not published, a pull-down that holds the PHY in reset cannot be sized from the datasheet → **`q-eth-reset`**. Recommendation: copy the dev kit (GPIO51 direct). Keep NC 10 kΩ pull-up/pull-down footprints on PHY_RST, as on the dev kit. Firmware must pulse reset ≥ 10 ms and wait ≥ 10 ms afterwards before EMAC init.

## Interrupts and status pins

| Pin | Direction | Idle state | Needs pull-up? | Consumer |
|-----|-----------|-----------|----------------|----------|
| 21 RXER/INTR_32 | out (RXER push-pull by default; INTR_32 is open-drain, active-low, when P16R29[2] = 1) | low (RXER) | only for INTR use: 5.1 kΩ (dev kit fits it) | none: not wired to the P4. Link changes are polled over MDIO |
| 11 LED0, 12 LED3 | out | polarity follows the strap | strap resistors | RJ45 LEDs |

## Line side

| Property | Value | Source |
|----------|-------|--------|
| Media | 100BASE-TX / 10BASE-Te over Cat5, auto-neg (clause 28), auto-MDIX | §5.1.5, §5.1.6 (`pages/page-45.md`, `page-46.md`) |
| Termination | internal 49.9 Ω | Table 1 |
| Centre tap | decoupling cap only, **no power** | Table 1; §6.2 (`pages/page-56.md`) |
| Routing | 100 Ω differential, shortest path to the magnetics, 3× spacing, vias only near the PHY, chassis-ground area between transformer and RJ45 | §6.2 |
| 10BASE-Te amplitude | ~1.75 V | Table 1 |

## Firmware notes

- ESP-IDF: IP101 PHY driver, `phy_addr = 1` (or auto-detect), `reset_gpio_num = 51`, MDC 31 / MDIO 52. EMAC clock mode is **external REF_CLK input on GPIO50**: the P4 does not output the clock. Confirm the driver's reset pulse is ≥ 10 ms (Table 15) and that it waits for REF_CLK before EMAC init (`q-eth-reset`).
- Do not enable an internal pull-up on GPIO28 (CRS_DV) before the PHY reset is released: a high there latches FX_HEN = 1 (fiber mode).
- GPIO34/35 (TXD0/TXD1) are P4 strapping pins. The PHY's TXD inputs are Hi-Z with no pull, so they do not affect boot. The BOOT button on GPIO35 is harmless to Ethernet while TX_EN is low.
- Optional power saving: APS (auto power saving on link-down) and 802.3az EEE. The RMII TX path cannot enter LPI (§5.1.3).
- Layout note for the 2-layer central board (`q-central-layers`): §6.1 prefers 4 layers with a solid GND plane. On 2 layers, keep an unbroken GND pour under the PHY, the RMII group and the MDI pairs, and do not route REF_CLK across a gap.
