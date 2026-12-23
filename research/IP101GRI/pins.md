# IP101GRI — pins

Source: `datasheets/extracted/IP101GRI/tables/page-16-3-2-ip101gr-gri-pin-description.yaml`, `page-17-ip101gdata-sheet.yaml`, `page-18-ip101gdata-sheet.yaml` (§3.2, IP101GR/GRI pin description). The pin order inside the TXD[3:0]/RXD[3:0] groups comes from the dev kit schematic (`datasheets/extracted/ESP32-P4-Module-DEV-KIT-Schematic/pages/page-01.md`: pin 9 = TXD0 on GPIO34, pin 8 = TXD1 on GPIO35, pin 18 = RXD0 on GPIO29, pin 17 = RXD1 on GPIO30). Module GPIOs come from `research/ESP32-P4-Module/pins.md` (Assignment v3).

"LI" = latched input: the pin's level is sampled as a strap on the rising edge of RESET_N, then it becomes an output. Internal PU/PD are given as "(PU)/(PD)" in the datasheet without a resistance value.

## Pin table

| Pin | Name | Type | Function in this design | External parts (by role) | Strapping / config |
|-----|------|------|-------------------------|--------------------------|--------------------|
| 1 | TXER/FXSD | digital in (PD) | TXER unused in RMII | 5.1 kΩ pull-down (dev kit) or direct GND | "must be either floating or connecting to GND in RMII mode" |
| 2 | X1 | analog in | 25 MHz crystal | crystal + 33 pF load cap to GND | — |
| 3 | X2 | analog out | 25 MHz crystal | crystal + 33 pF load cap to GND | — |
| 4 | COL/RMII | out / LI (PD) | strap only (COL unused in RMII) | **5.1 kΩ pull-up to PHY_3V3** | **1 = RMII.** The internal PD gives MII if left floating |
| 5 | TXEN | digital in (PD) | RMII TX_EN ← GPIO49 | — | — |
| 6 | TXD3 | digital in, Hi-Z | unused (MII only) | tie to GND (recommended, `q-eth-unused-txd`) | — |
| 7 | TXD2 | digital in, Hi-Z | unused (MII only) | tie to GND (recommended) | — |
| 8 | TXD1 | digital in, Hi-Z | RMII TXD1 ← GPIO35 (P4 BOOT strap) | — | PHY input with no pull: does not disturb the P4 strap |
| 9 | TXD0 | digital in, Hi-Z | RMII TXD0 ← GPIO34 (P4 strap-class pin) | — | as pin 8 |
| 10 | TXCLK/50M_CLKI | clock in | 50 MHz RMII reference **in**, from pin 14 | trace to pin 14 / GPIO50 | must be fed in RMII |
| 11 | LED0/PHY_AD0 | out / LI | Link/ACT LED (mode 2) → green LED | **5.1 kΩ pull-up** + green LED from PHY_3V3 (anode) via 1 kΩ to pin | **PHY_AD0 = 1** → PHY address 1 |
| 12 | LED3/PHY_AD3 | out / LI (PD) | 100M LED (mode 2) → yellow LED | **5.1 kΩ pull-down** + 1 kΩ to yellow LED anode, cathode to GND | **PHY_AD3 = 0** |
| 13 | VDDIO | power in | 3.3 V I/O supply | 10 µF + 100 nF | must be 3.3 V, the same as the P4 RMII pins |
| 14 | RXCLK/50M_CLKO | clock out | 50 MHz RMII reference **out** → GPIO50 and pin 10 | — (see layout) | only active once RMII is latched |
| 15 | RXD3 | digital out | unused | leave open | — |
| 16 | RXD2 | digital out | unused | leave open | — |
| 17 | RXD1 | digital out | RMII RXD1 → GPIO30 | — | — |
| 18 | RXD0 | digital out | RMII RXD0 → GPIO29 | — | — |
| 19 | RXDV/CRS_DV/FX_HEN | out / LI (PD) | RMII CRS_DV → GPIO28 | none | **FX_HEN must latch 0 (copper).** No pull-up on this net; firmware must not enable a P4 pull-up on GPIO28 before the PHY leaves reset |
| 20 | CRS/LEDMOD | out / LI (PD) | strap only (CRS unused in RMII) | **5.1 kΩ pull-up** (dev kit; the datasheet text says 4.7 kΩ, Table 13 says 5.1 kΩ) | **1 = LED mode 2** (LED0 Link/ACT, LED3 100M) |
| 21 | RXER/INTR_32 | out / OD | not connected to the module | 5.1 kΩ pull-up (dev kit, optional; it is needed only if INTR_32 is ever enabled) | default RXER (P16R29[2] = 0) |
| 22 | MDC | digital in | ← GPIO31 | — | period ≥ 300 ns |
| 23 | MDIO | bidir (PU) | ↔ GPIO52 | **1.5 kΩ pull-up to PHY_3V3** (dev kit R100) | — |
| 24 | TEST_ON | digital in (PD) | test mode, off | leave open (optional NC pull-up footprint as on the dev kit) | must **not** be pulled high |
| 25 | ISET | analog | bandgap/TX DAC bias | **6.19 kΩ 1 % to GND** | sets the TX amplitude |
| 26 | MDI_RN | analog I/O | receive pair − → HR911105A RD− (P6) | SRV05-4 channel | — |
| 27 | MDI_RP | analog I/O | receive pair + → HR911105A RD+ (P3) | SRV05-4 channel | — |
| 28 | REGOUT | power out | internal ~1.1 V core regulator | **10 µF + 100 nF to GND, nothing else** | do not load |
| 29 | MDI_TN | analog I/O | transmit pair − → HR911105A TD− (P2) | SRV05-4 channel | — |
| 30 | MDI_TP | analog I/O | transmit pair + → HR911105A TD+ (P1) | SRV05-4 channel | — |
| 31 | AVDD33 | power in | 3.3 V analog supply | 10 µF + 100 nF ("decoupled carefully") | — |
| 32 | RESET_N | digital in (PU) | ← GPIO51 (PHY_RST) | none on the dev kit (NC 10 kΩ PU/PD footprints); see `q-eth-reset` | low ≥ 10 ms resets; straps latch on the rising edge |
| EP | GND | ground | ground | thermal vias to the GND plane | — |

## Groups

### Power pins

- **PHY_3V3** feeds AVDD33 (31) and VDDIO (13). On the dev kit it comes from ESP_3V3 through a 0 Ω (R45). The block intent says "0 Ω/ferrite from V3V3". Draw a 0603 0 Ω position that can take a ferrite later.
- Each supply pin gets **10 µF + 100 nF** next to the pin. The dev kit has three 10 µF + 100 nF pairs: C5/C7 and C18/C19 at the top of U7, C21/C25 at the bottom. That matches AVDD33, REGOUT and VDDIO.
- **REGOUT (28)** is the output of the internal core regulator (1.07–1.18 V, Table 11). It takes **10 µF + 0.1 µF only** (pin 28 row). It must never supply another device (Table 1 note 1). The GR package has no REGIN/DVDD pin: the core is fed internally.
- **No 1.8 V or 2.5 V rail.** The IP101GRI needs no external core regulator.
- EP is the only GND connection. Use a via array to the GND plane (θJA 49 °C/W on 2 layers × 0.15 W ≈ +7 °C rise).

### Control / strapping pins (latched on the RESET_N rising edge)

Latch resistor value: **5.1 kΩ** (`tables/page-58-table-13pin-latched-in-configuration-resistor.yaml`). Setup ≥ 10 µs before and hold ≥ 2.63 ms after the RESET_N rising edge (`tables/page-59-…`, Tlat_s/Tlat_h).

| Pin | Required state | Set by | Consequence if wrong |
|-----|----------------|--------|----------------------|
| 4 COL/RMII | **1** | 5.1 kΩ pull-up | Floats low through the internal PD → MII mode: no 50 MHz on pin 14, so the P4 has no REF_CLK and the link is dead |
| 11 LED0/PHY_AD0 | **1** | 5.1 kΩ pull-up (+ LED wired anode-to-3V3) | AD0 = 0 → PHY address 0 instead of 1. Firmware would need `phy_addr = 0` or auto-scan. The datasheet says these pins must not float (Table 4 note) |
| 12 LED3/PHY_AD3 | **0** | 5.1 kΩ pull-down (+ LED wired cathode-to-GND) | AD3 = 1 → "multi" mode: the PHY answers one address in 2–31 (Table 4), not the expected 1 |
| 19 RXDV/CRS_DV/FX_HEN | **0** | internal PD; no external pull | 1 → fiber (100BASE-FX) mode, so copper never links |
| 20 CRS/LEDMOD | 1 (mode 2, chosen) | 5.1 kΩ pull-up | 0 → mode 1: LED0 = link only, LED3 = 100M/ACT. Cosmetic only |
| 1 TXER | 0 | 5.1 kΩ pull-down or GND | Floating is allowed. High during TX would signal errors (RMII_WITH_ER = 1 by default, P16R29[7]) |
| 24 TEST_ON | 0 | internal PD, leave open | High → test mode, the PHY does not work |
| 32 RESET_N | high in operation, low ≥ 10 ms to reset | GPIO51 + internal PU | See `interfaces.md` for the power-on timing |

PHY address result: AD3 = 0, AD0 = 1 → **address 1** (32-pin rows of `tables/page-47-data-sheettable-4phy-address-configuration.yaml`). This matches the dev kit, so the dev kit's firmware settings carry over.

**Must not float:** COL/RMII (4), LED0/PHY_AD0 (11), LED3/PHY_AD3 (12). AD3 and COL have internal PDs, but the datasheet still asks for defined latch levels (Table 4 note). Also: ISET (25) must have its resistor, REGOUT (28) its caps, and RESET_N (32) must be driven or pulled up, never left open toward an undefined GPIO state.

### RMII group (to the module)

TXD0/TXD1/TXEN are PHY inputs sampled on REF_CLK (setup ≥ 4 ns, hold ≥ 2 ns, `tables/page-61-…-table-18rmii-transmit-timing-requirements.yaml`). RXD0/RXD1/CRS_DV are PHY outputs. All run at VDDIO = 3.3 V (VIH 0.8 × VDDIO, VIL 0.2 × VDDIO, `tables/page-57-table-12i-o-electrical-characteristics.yaml`). There are no series resistors on the dev kit. Route the group short and length-matched to REF_CLK.

The P4 strap pins GPIO34 (TXD0) and GPIO35 (TXD1, BOOT button) only drive PHY **inputs** that are Hi-Z with no pull (pin table: "I", reset state Hi-Z). So the PHY cannot pull either strap; the `design.yaml` need "keep the PHY TXD1 pin high-Z at reset" is met by the part itself. A BOOT press shorting GPIO35 to GND just puts 0 on an idle TXD1, which does nothing while TXEN is low.

### Reference clock (who sources the 50 MHz)

**The PHY sources it.** COL/RMII = 1 with a 25 MHz crystal on X1/X2 is the "RMII / Crystal 25 MHz" row of Table 3 (`tables/page-45-table-3flexible-clock-source-setting.yaml`). §5.1.4: "While set COL/RMII pin to logic 1, 50MHz reference clock will be provided by IP101G in RMII mode … output … from RXCLK/50M_CLKO." Pin 10 (50M_CLKI) is still the PHY's own timing input (pin 10 row: "In RMII mode, a 50Mhz clock should input to this pin"), so **pin 14 must be wired to pin 10 and to P4 GPIO50** (Figure 8; the dev kit puts pins 10 and 14 both on net GPIO50). The P4 EMAC is set to "external REF_CLK input on GPIO50".

Layout: §6.1 says "the clock trace length to IP101G must be equal the clock trace length to MAC". Branch at a tee near pin 14 with equal legs to pin 10 and to GPIO50. Two loads are the limit without a buffer (Figure 10, `pages/page-45.md`). Keep MDC and X1 away from parallel runs with REF_CLK.

### Line side (to the RJ45)

MDI_TP/TN (30/29) and MDI_RP/RN (27/26) go straight to the magjack's chip-side windings as 100 Ω differential pairs, as short as possible, vias only near the PHY, 3× spacing to other traces (§6.2, `pages/page-56.md`). Terminations (49.9 Ω) are internal: **no external termination resistors**. The centre taps **do not connect to any power** (Table 1, "Center-tap of transformer: Do not connect to any power"). They connect to decoupling caps only (§6.2). Auto-MDIX swaps the pairs if needed (§5.1.6), but keep +/− polarity as drawn.

### LEDs

Two LED pins (32-pin package, Table 1). In mode 2 (LEDMOD pulled up): LED0 = Link/ACT (blinks on traffic), LED3 = 100M link (`tables/page-53-led-mode-2-…yaml`). Blink 26 ms on / 78 ms off (Table 9). Wiring follows the strap (Figure 12, `images/IP101GRI.pdf-0047-05.png` / `-06.png`): for a pin strapped 1, the LED goes from VDD33 (anode) to the pin and the pin sinks. For a pin strapped 0, the LED goes from the pin to GND and the pin sources. The PHY drives the LED pin in the polarity that matches its latched strap.

## Application circuit decoded

Figure 8 (RMII, internal clock) plus Figure 12 (LED/strap) plus the pin table give the components below. The dev kit references in the last column are from `datasheets/extracted/ESP32-P4-Module-DEV-KIT-Schematic/pages/page-01.md` (U7 = IP101GRI).

| Component | Pin | Why | Dev kit |
|-----------|-----|-----|---------|
| 25 MHz crystal | 2, 3 | clock source (Table 3) | Y1 25 MHz (4-pad) |
| 2 × load cap | 2, 3 → GND | crystal load (CL) | C20, C26 20 pF (we use 33 pF, see passives) |
| 10 MΩ across crystal | 2–3 | optional feedback, not needed (internal) | R43 NC |
| 5.1 kΩ pull-up | 4 COL/RMII | RMII strap | R8 (R30 NC pull-down) |
| 5.1 kΩ pull-up | 11 LED0/PHY_AD0 | AD0 = 1 | R40 |
| 1 kΩ + LED (anode to 3V3) | 11 | Link/ACT LED | R95 + magjack yellow LED |
| 5.1 kΩ pull-down | 12 LED3/PHY_AD3 | AD3 = 0 | R34 |
| 1 kΩ + LED (cathode to GND) | 12 | 100M LED | R93 + magjack green LED |
| 5.1 kΩ pull-up | 20 CRS/LEDMOD | LED mode 2 | R28 (R32 NC) |
| 5.1 kΩ pull-down | 1 TXER | TXER low in RMII | R33 (R29 NC) |
| 5.1 kΩ pull-up | 21 RXER/INTR_32 | idle level / optional INTR | R27 (R31 NC) |
| NC pull-up footprint | 24 TEST_ON | optional | R41 NC |
| 6.19 kΩ 1 % | 25 ISET → GND | TX DAC bias (§5.8) | R35 6.2 kΩ 1 % |
| 1.5 kΩ pull-up | 23 MDIO | SMI idle-high | R100 (R101 NC) |
| NC 10 kΩ PU / PD | 32 RESET_N | optional reset bias | R36 NC, R59 NC |
| 10 µF + 100 nF ×3 | 31, 28, 13 | supply/regulator decoupling | C5/C7, C18/C19, C21/C25 |
| 0 Ω | V3V3 → PHY_3V3 | supply isolation point | R45 0R |
| ESD array, 4 lines | 26, 27, 29, 30 | line ESD (PHY side of magnetics) | D3 RClamp0524PATCT (we use SRV05-4-P-T7) |
| centre-tap cap | magjack CTs → GND | CT decoupling (§6.2) | C121 22 nF on the joined CT net |

**LED colours on the dev kit:** its PHY_AD3 LED is green and its PHY_AD0 LED is yellow (PoE magjack HBJ-6117ANL). For the HR911105A we put Link/ACT (LED0) on **green** (pins 9/10) and 100M (LED3) on **yellow** (pins 12/11), which is the usual convention. Either mapping works electrically, as long as each LED's polarity follows its pin's strap.

## Path to the next IC

**To the module (RMII):** ten nets (map in `research/ESP32-P4-Module/pins.md`):

| PHY pin | Net | Module GPIO | Direction |
|---------|-----|-------------|-----------|
| 9 TXD0 | ETH_TXD0 | 34 | P4 → PHY |
| 8 TXD1 | ETH_TXD1 | 35 (also BOOT) | P4 → PHY |
| 5 TXEN | ETH_TX_EN | 49 | P4 → PHY |
| 18 RXD0 | ETH_RXD0 | 29 | PHY → P4 |
| 17 RXD1 | ETH_RXD1 | 30 | PHY → P4 |
| 19 CRS_DV | ETH_CRS_DV | 28 | PHY → P4 |
| 14 + 10 | ETH_REF_CLK | 50 | PHY → P4 (and back into PHY pin 10) |
| 22 MDC | ETH_MDC | 31 | P4 → PHY |
| 23 MDIO | ETH_MDIO | 52 | bidirectional |
| 32 RESET_N | ETH_PHY_RST | 51 | P4 → PHY |

**To the RJ45 (HR911105A, `datasheets/extracted/HR911105A/images/HR911105A.pdf-0001-08.png`):**

| PHY | HR911105A pin | Note |
|-----|---------------|------|
| 30 MDI_TP | P1 TD+ | SRV05-4 I/O channel |
| 29 MDI_TN | P2 TD− | SRV05-4 I/O channel |
| 27 MDI_RP | P3 RD+ | SRV05-4 I/O channel |
| 26 MDI_RN | P6 RD− | SRV05-4 I/O channel |
| — | P4 (TX centre tap), P5 (RX centre tap) | cap to GND each, **no supply** |
| — | P7 | NC |
| — | P8 CHS GND | "Connect CHS GND to PCB Ground" (HR911105A note). Bob Smith 4 × 75 Ω + 1000 pF/2 kV are inside the jack |
| 11 LED0 via 1 kΩ | 9 green anode ← PHY_3V3, 10 green cathode → 1 kΩ → pin 11 | Link/ACT |
| 12 LED3 via 1 kΩ | 12 yellow anode ← 1 kΩ ← pin 12, 11 yellow cathode → GND | 100M |
| — | 2 × shield tabs (Ø1.63 mm) | GND, or chassis if the enclosure has one |

SRV05-4-P-T7 pinout (`datasheets/extracted/SRV05-4-P-T7/pages/page-01.md`): I/O1 = 1, GND = 2, I/O2 = 3, I/O3 = 4, REF = 5, I/O4 = 6. Put one I/O channel on each MDI line, as close to the magjack as possible, GND (2) to the GND plane, REF (5) to PHY_3V3 (`q-eth-esd-ref`). Capacitance is 3.5 pF typ / 5 pF max to GND and 2.5/4 pF line-to-line (`tables/page-02-srv05-4s55-0.yaml`), low enough for 100BASE-TX.

**Is the ESD array needed at all (block `needs:`)?** The PHY itself is rated IEC 61000-4-2 ±12 kV contact / ±15 kV air (§7.1), and the magjack isolates 1500 Vrms (HR911105A page 1). So the array is belt-and-braces. Keep it: the dev kit has one, it is a part already in the BOM, and its capacitance is acceptable. It goes on the PHY side, because nothing can go between the jack and its internal magnetics.

## Do not

- Connect the magjack centre taps (P4/P5) to 3.3 V. This is a voltage-mode PHY: Table 1 says "Do not connect to any power". LAN8720-style CT bias circuits do not apply.
- Add 49.9 Ω terminations on the MDI lines (built in).
- Use REGOUT as a supply for anything.
- Put a pull-up on CRS_DV/GPIO28 (it would select fiber mode).
- Assign LCSC numbers here (`/component-select`).
