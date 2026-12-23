# SN65DSI83ZXHR — pins

Source: `datasheets/extracted/SN65DSI83ZXHR/tables/page-04-zxh-package-64-pin-nfbga-top-view-table-5-1-pin-functions.yaml` and `tables/page-05-…pin-functions-c.yaml` (Table 5-1, **ZXH** package), checked against the top-view ball map `images/SN65DSI83ZXHR.pdf-0004-03.png`. Pin numbers are **ball IDs**. Rows are 1–9 and columns A–J; there is no column I. Ball count: 7 VCC + 8 GND + 1 VCORE + 10 DSI + 10 LVDS + 8 control/reserved + 20 NC = 64.

Top view (as in the datasheet; `·` = no ball):

```text
     A     B     C     D     E     F     G     H     J
9   VCC   GND   AY0N  AY1N  AY2N  ACLKN AY3N  GND   IRQ
8   GND   VCC   AY0P  AY1P  AY2P  ACLKP AY3P  RSVD1 VCORE
7   NC    NC    ·     ·     ·     ·     ·     DA3P  DA3N
6   NC    NC    ·     VCC   VCC   VCC   ·     DA2P  DA2N
5   NC    NC    ·     GND   VCC   GND   ·     DACP  DACN
4   NC    NC    ·     ·     GND   GND   ·     DA1P  DA1N
3   NC    NC    ·     ·     ·     ·     ·     DA0P  DA0N
2   GND   RSVD2 NC    NC    NC    NC    NC    REFCLK VCC
1   ADDR  EN    NC    NC    NC    NC    NC    SCL   SDA
```

## Pin table

| Ball | Name | Type | Function | External parts (by role) | Strapping / config |
|------|------|------|----------|--------------------------|--------------------|
| A9, B8, D6, E5, E6, F6, J2 | VCC | power in | 1.8 V supply (1.65–1.95 V) | 100 nF per ball + 2 × 10 nF + one 1–10 µF bulk (see Power pins) | Same `V1V8` net as ADDR-high would use |
| A2, A8, B9, D5, E4, F4, F5, H9 | GND | ground | Reference ground | one solid ground plane, vias per ball | No thermal pad on ZXH |
| J8 | VCORE | power out | 1.1 V internal regulator output | **1 µF to GND (mandatory)** + 100 nF close | Capacitor only. Never connect to a rail or load |
| B1 | EN | digital in, 200 kΩ internal pull-up, failsafe | Chip enable / reset; low = shutdown, outputs Hi-Z | 220 nF to GND (cold-start delay) + open-drain pull-down controlled by the host (see Control pins) | **Must reach VIH only after VCC ≥ 1.65 V. Never drive from 3.3 V** |
| A1 | ADDR | digital in (CMOS I/O) | I²C address LSB | tie to GND | **Must not float.** GND → 0x2C (chosen); high → 0x2D, and must then be the same V1V8 rail as VCC |
| H1 | SCL | digital in, failsafe | I²C clock (≤ 400 kHz) | pull-up to **V1V8** on the bridge side of a level translator | Abs max 2.175 V: never pull up to 3.3 V |
| J1 | SDA | open drain, failsafe | I²C data | pull-up to **V1V8** on the bridge side of a level translator | Same |
| J9 | IRQ | digital out (push-pull, Hi-Z until IRQ_EN) | DSI error interrupt, active high | none | **Leave NC** (unused; firmware polls CSR 0xE5) |
| H2 | REFCLK | digital in, failsafe | Optional external LVDS reference clock | **10 kΩ to GND** | Must be pulled to GND when unused (pin table) |
| H8 | RSVD1 | digital I/O, internal pull-down | Reserved | none | **Leave unconnected** |
| B2 | RSVD2 | digital in, internal pull-down | Reserved | none | **Leave unconnected** |
| H3 / J3 | DA0P / DA0N | DSI in (HS LVDS / LP CMOS), failsafe | DSI data lane 0 | none (internal HS termination) | ← DSI_D0_P/N |
| H4 / J4 | DA1P / DA1N | same | DSI data lane 1 | none | ← DSI_D1_P/N |
| H5 / J5 | DACP / DACN | same | DSI clock lane (≤ 500 MHz) | none | ← DSI_CLK_P/N |
| H6 / J6 | DA2P / DA2N | same | DSI data lane 2 | none | **Unused: leave unconnected** (CSR 0x10 note) |
| H7 / J7 | DA3P / DA3N | same | DSI data lane 3 | none | **Unused: leave unconnected** |
| C8 / C9 | A_Y0P / A_Y0N | LVDS out | LVDS data 0 | none on board (100 Ω is in the panel receiver) | → panel RXIN0± |
| D8 / D9 | A_Y1P / A_Y1N | LVDS out | LVDS data 1 | none | → panel RXIN1± |
| E8 / E9 | A_Y2P / A_Y2N | LVDS out | LVDS data 2 | none | → panel RXIN2± |
| G8 / G9 | A_Y3P / A_Y3N | LVDS out | LVDS data 3 (24 bpp only) | none | → panel RXIN3± (8-bit panel: used) |
| F8 / F9 | A_CLKP / A_CLKN | LVDS out | LVDS clock | none | → panel RXCLKIN± |
| A3–A7, B3–B7, C1, C2, D1, D2, E1, E2, F1, F2, G1, G2 | NC | NC | No connect (20 balls) | none | **Must not be connected to any signal, power or ground** (pin table). Keep them out of GND pours |

Types: `power in`, `power out`, `digital in/out`, `open drain`, `NC`; DSI/LVDS are differential.

## Groups

### Power pins

- **VCC (7 balls), one net `V1V8`** from the AP2112K-1.8TRG1. §9.1: "Each VCC power supply pin must have a 100-nF capacitor to ground connected as close as possible", plus one 1–10 µF bulk and a solid power plane (`pages/page-37.md`). §10.1.1 (ZXH-specific): 2 × 0.1 µF + 2 × 0.01 µF "provides good performance"; minimum one 0.1 µF + one 0.01 µF, placed on the bottom side under the BGA (`pages/page-38.md`). This pack takes the union of the two: **7 × 100 nF + 2 × 10 nF + 1 × 10 µF**.
  - The VCC balls fall into three groups: A9/B8 (corner, beside GND A8/B9), the D6/E6/F6/E5 centre cluster (beside GND D5/E4/F4/F5), and J2 (beside REFCLK). If layout cannot fit seven 0402s, the fallback is one 100 nF at A9/B8, two 100 nF + two 10 nF at the centre cluster, and one 100 nF at J2. That still meets §10.1.1 but is a **documented deviation** from §9.1 that review must accept.
  - Noise budget: ≤ 50 mV for f > 1 MHz (`page-06-6-3-…yaml`). The LDO off a buck rail is the right topology for that.
- **VCORE (J8):** output of the internal 1.1 V regulator. The pin table says it "must have a 1-µF external capacitor to GND". §9.2 adds a 100 nF close to the pin (it also asks for a 1–10 µF bulk, which the 1 µF covers). No other connection.
- **GND (8 balls):** one ground plane (§10.1.3). Put a via at each GND ball. The centre GND cluster sits beside the centre VCC cluster, which suits the 10 nF / 100 nF caps placed underneath.
- **Load:** ≤ 112 mA from V1V8 (`page-07`). AP2112K-1.8 is rated 600 mA. LDO dissipation (3.3 − 1.8) × 0.112 = 0.17 W.

### Control / strapping pins

| Ball | Required state | Set by | Consequence if wrong |
|------|----------------|--------|----------------------|
| EN (B1) | Low until VCC ≥ 1.65 V and (for a compliant init) until the DSI clock is in HS and data lanes are in LP11; then high | 220 nF to GND + internal 200 kΩ pull-up (cold start); host-controlled open-drain pull-down for re-reset | EN rising before VCC is valid → device not properly reset (§7.4.1). Rising before the DSI clock runs → init sequence (Table 7-2) violated; the remedy is a host-driven EN low ≥ 10 ms, then release. A direct 3.3 V GPIO drive exceeds the 2.175 V abs max |
| ADDR (A1) | Tied to GND | direct tie to the adjacent GND (A2) | Floating → undefined I²C address. Tied to 3.3 V → over abs max. Tied high but to a rail other than the bridge's V1V8 → violates the pin-table rule |
| REFCLK (H2) | Pulled to GND | 10 kΩ to GND | Floating input picks up noise; the datasheet requires the pull-down when REFCLK is unused |
| RSVD1 (H8), RSVD2 (B2) | Unconnected | internal pull-downs | Driving them can put the part in a test mode |
| NC balls (20) | Unconnected | — | Tying to GND/power is explicitly forbidden |
| DA2±, DA3± | Unconnected | — | Allowed: "left unconnected or driven to LP11" (§7.4.4); CHA_DSI_LANES must be 10b (2 lanes) |
| IRQ (J9) | NC | — | Output; Hi-Z until IRQ_EN = 1. 1.8 V high is below a 3.3 V host's VIH, so routing it would need translation too |

**Must not float:** ADDR, REFCLK (unused), EN (has an internal pull-up, but the cold-start cap is required to delay it; do not leave the pin to the pull-up alone). **Must stay unconnected:** RSVD1, RSVD2, all 20 NC balls. **Unused, NC by design:** DA2±, DA3±, IRQ.

#### EN drive from the host (recommended)

The host's spare reserved GPIO (43/44, VO4 domain, "outputs only, pull-down at the load", `constraints.md`) cannot drive EN directly: it is 3.3 V once firmware sets LDO4, and EN's abs max is 2.175 V. Two compliant options:

1. **Open-drain N-FET (recommended; AO3400A is already in the BOM):** gate ← `DSI83_RST` (host GPIO, 100 kΩ gate pull-down on display-board, which is the VO4 "pull-down at the load"), drain → EN, source → GND. GPIO low/unset: FET off, and EN rises through the internal 200 kΩ into the 220 nF cap (cold-start delay). GPIO high: EN held low (reset). Firmware logic is **inverted** (high = reset). AO3400A VGS(th) is 0.65–1.45 V (`research/AO3400A/overview.md`), so it switches fully at 3.3 V gate drive and stays off with the pull-down.
2. **Non-inverting buffer supplied from V1V8 with 3.3 V-tolerant input** (an LVC-class single gate): a new part; it needs `/component-select`.

Either way the 220 nF stays for the cold-start case. The signal needs a cable pin (`q-bridge-i2c`).

### DSI input group (DA0, DA1, DAC used; DA2, DA3 unused)

Internal HS termination (80–125 Ω differential) and LP receivers, so **no external termination, AC-coupling caps or series resistors**. The inputs are failsafe, so DSI may toggle before the bridge is powered. Route each P/N pair straight from J3 to the balls as a 100 Ω differential pair, matched within 5 mil, ≤ 2 vias, no plane splits, no stubs (§10.1.2). The datasheet documents **no DSI lane or polarity swap register**: DATA0 must go to DA0, DATA1 to DA1, and every P to P.

### LVDS output group (channel A: Y0–Y3, CLK)

- 5 pairs to the panel connector, 100 Ω differential (±20 %), matched within 5 mil, same layer, ≤ 2 vias (§10.1.2).
- **Termination:** the 100 Ω far-end resistor is in the panel's LVDS receiver (Figure 8-1 draws it on the TCON side). A near-end termination is built in (CSR 0x1A.1: 200 Ω default, 100 Ω option), so **no external termination resistors**.
- **ESD:** the device is rated ±2 kV HBM. The LVDS pairs run only between the board and the panel inside the enclosure, and the datasheet asks for no external protection, so **none is drawn**. Adding TVS capacitance to 500+ Mbps pairs would hurt more than it helps. This is a design judgement in line with `q-protection-scope` ("ESD only where a line leaves the enclosure").
- **24 bpp:** A_Y3 is used for the 8-bit panel. For an 18 bpp panel it must be left NC (pin table).
- **Routing aid:** CHA_REVERSE_LVDS (CSR 0x1A.5) mirrors the pin order (Y0↔Y3, Y1↔CLK, Y2 stays). Use it if the panel connector's pin order is reversed relative to the BGA edge, rather than crossing pairs on a 2-layer board. Whichever order is drawn, record it in the firmware notes.
- The panel-side signal names and the VESA vs JEIDA bit order come from the HD101IA-01U datasheet (`q-panel-datasheet`).

## Application circuit decoded

Figure 8-1 (`images/SN65DSI83ZXHR.pdf-0031-04.png`) walked against the pin table:

| Component in figure | Pin | Why | This design |
|---------------------|-----|-----|-------------|
| Application processor DA0–DA3 ±, DAC ± | H3–H7 / J3–J7 | 4-lane DSI in | Only DA0, DA1, DAC wired; DA2/DA3 NC |
| SCL, SDA to processor | H1, J1 | CSR configuration | Through a 3.3 V ↔ 1.8 V translator, pull-ups to V1V8 on the bridge side |
| IRQ to processor | J9 | Error interrupt | NC (no cable pin, level mismatch) |
| EN to processor | B1 | Reset / enable | Open-drain FET from host GPIO + 220 nF |
| ADDR (to a level) | A1 | Address select | GND → 0x2C |
| REFCLK | H2 | Optional clock | 10 kΩ to GND (DSI-clock source) |
| C1 on 1.8 V VCC | VCC | Decoupling | Expanded per §9.1 / §10.1.1 |
| GND | GND balls | Return | Plane |
| 100 Ω across each LVDS pair, "To column driver / row driver" (TCON) | A_Y0–A_Y2, A_CLK | Far-end termination inside the panel | Same: inside the HD101IA-01U; A_Y3 also used (24 bpp) |
| (not drawn) VCORE cap | J8 | Internal regulator | 1 µF + 100 nF |

## Path to the next IC

- **Upstream (DSI):** ESP32-P4 module pads 38/39 (DATA0 P/N), 34/35 (DATA1 P/N), 37/36 (CLK P/N) (`blocks/central.display-dsi.yaml`) → central J_DSI → 15P 1.0 mm Type-B FFC ≤ 100 mm → display-board J3 (AFA07-S15FCC-00) pins 2/3 (DSI_D0_N/P), 5/6 (DSI_D1_N/P), 8/9 (DSI_CLK_N/P), GND on 1/4/7/10 (`design.yaml` `ic-dsi`) → H3/J3, H4/J4, H5/J5. Keep the J3 → BGA run short; the pins are on column H/J, so place J3 on the BGA's H/J side.
- **Control (I²C, EN):** host shared bus `I2C_SDA/I2C_SCL` (GPIO12/13, pulled to V3V3 on central) and a host GPIO for reset → **no cable pin exists yet**. Candidates: `ic-dsi` pins 11–15 (RPi layout: 11 SCL, 12 SDA, 13 GND, 14/15 3V3; display-board makes its own 3V3, so 14/15 would be free for `DSI83_RST` and the backlight control) (`q-bridge-i2c`). On display-board: cable → 3.3 V ↔ 1.8 V I²C translator → H1/J1; `DSI83_RST` → FET gate → B1.
- **Power:** J1 (V5V) → TPS62933 (V3V3) → AP2112K-1.8TRG1 (`V1V8`) → VCC balls (`research/AP2112K-1.8TRG1/` once written).
- **Downstream (LVDS):** C8/C9, D8/D9, E8/E9, G8/G9, F8/F9 → 40-pin panel connector (MPN TBD, `q-panel-datasheet`) → HD101IA-01U LVDS receiver. Panel VCC (3.3 V) and backlight are separate nets on `display-board.power`, and their sequencing relative to LVDS activity depends on the panel datasheet.

## Do not

- Assign LCSC numbers here (`/component-select`)
- Recommend placement coordinates or wiring order (`/schematic-draw` gives the user a brief)
