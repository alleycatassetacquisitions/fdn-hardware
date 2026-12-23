# SN65DSI83ZXHR — overview

- **Role in this design:** `display-board` / `display-board.bridge`: MIPI DSI (2 lanes from the ESP32-P4 over `ic-dsi`) → single-link LVDS to the Innolux HD101IA-01U (1280×800, LVDS 1-ch 8-bit). Only board and block that uses it.
- **Package:** ZXH, 64-ball nFBGA, 5 × 5 mm, 0.5 mm pitch, 9 × 9 grid with 17 balls depopulated (C3–G3, C4/D4/G4, C5/G5, C6/G6, C7–G7) (`pages/page-01.md`, `images/SN65DSI83ZXHR.pdf-0004-03.png`). **No thermal pad.** §10.1.3 talks about connecting "the thermal pad", but that text covers every package option; ZXH has none.
- **Ball map checked for ZXH:** the pin table on page 4/5 is headed "ZXH Package 64-Pin nFBGA" (`tables/page-04-zxh-package-…yaml`, `tables/page-05-…pin-functions-c.yaml`). The imported symbol (`global:SN65DSI83ZXHR`) matches it ball for ball, and the footprint `global:BGA-64_L5.0-W5.0-P0.50-BL_SN65DSI84ZQER` has the same 9 × 9 / 0.5 mm grid with the same 17 empty sites. The "DSI84ZQER" in the footprint name is only a label (checked 2026-12-20).
- **Datasheet:** `datasheets/SN65DSI83ZXHR.pdf` (SLLSEC1I, rev. Oct 2020) → `datasheets/extracted/SN65DSI83ZXHR/`
- **Locked in:** `design-log/ic-selection.md` 2026-12-20 (ZQER → ZXHR, C2871688)

## What it does

It takes one MIPI D-PHY/DSI channel (1–4 data lanes, up to 1 Gbps/lane, clock lane up to 500 MHz) from the ESP32-P4, unpacks RGB666 or RGB888 video packets and re-serializes them as FlatLink (OpenLDI-style) LVDS: 4 data pairs + 1 clock pair, pixel clock 25–154 MHz. It does nothing until firmware sets it up over I²C (local CSRs at 0x2C/0x2D). The LVDS pixel clock is made by an internal PLL, either from the **DSI clock lane** (it must then be continuous HS) divided by an integer, or from an external **REFCLK** multiplied by 1–4. It runs from one 1.8 V supply and makes its own 1.1 V core rail on VCORE, which needs only an external capacitor.

## Key specs

| Spec | Value | Source |
|------|-------|--------|
| VCC | 1.65 / 1.8 / 1.95 V (min/nom/max) | `tables/page-06-6-3-recommended-operating-conditions…yaml` |
| VCC supply noise | ≤ 0.05 V for f > 1 MHz | same |
| VCC abs max | −0.3…2.175 V | `tables/page-06-6-1-absolute-maximum-ratings…yaml` |
| **CMOS input abs max** (EN, ADDR, SCL, SDA, REFCLK) | **−0.5…2.175 V: 3.3 V logic must never reach these pins** | same |
| DSI input abs max | −0.4…1.4 V | same |
| ICC active | 77 typ / 112 max mA (1280×800, 4-lane DSI 500 MHz, LVDS 83 MHz, max at 1.95 V / 85 °C) | `tables/page-07-6-5-electrical-characteristics…yaml`, `pages/page-08.md` note 2 |
| ICC ULPS / shutdown (EN = 0) | 7.7 typ / 10 max mA; 0.04 / 0.06 mA | same |
| EN internal pull-up R_EN | 200 kΩ (only one value given, no tolerance) | same |
| CMOS VIL / VIH | ≤ 0.3 × VCC / ≥ 0.7 × VCC | same |
| CMOS VOH / VOL | ≥ 1.25 V at −4 mA / ≤ 0.4 V at 4 mA | same |
| Input leakage (any input) | ±30 µA | same |
| DSI | 1–4 lanes, ≤ 1 Gbps/lane; HS clock 40–500 MHz; D-PHY 1.00, DSI 1.02; HS RX termination 80–125 Ω internal | `pages/page-01.md`, `tables/page-08-3-…timing.yaml`, `page-07-…yaml` |
| DSI video | burst and non-burst (sync events or sync pulses); one LP transition per frame minimum, per line recommended; **no virtual channels, no reverse (BTA/read) traffic** | `pages/page-21.md`, `pages/page-22.md` |
| LVDS out | single link, 4 data + clock, 25–154 MHz; load Z 90–132 Ω diff; near-end termination internal 100/200 Ω (CSR 0x1A.1) | `pages/page-01.md`, `page-06-6-3-…yaml`, `page-26-…yaml` |
| LVDS VOD (data, 100 Ω far end) | 180–488 mV across the four CSR 0x19.3:2 settings (table mangled; read as min/typ/max per setting) | `tables/page-08-sll…yaml` |
| LVDS VOC | 1.25 V typ (0x19.6 = 0), 0.9 V typ (0x19.6 = 1) | same |
| I²C | target, ≤ 400 kHz, 7-bit address 0101 10x (x = ADDR): 0x2C / 0x2D | `tables/page-08-3-…timing.yaml`, `tables/page-23-…yaml`, `pages/page-23.md` |
| Enable / reset timing | t_en 1 ms (from EN or ULPS), t_dis 0.1 ms, **t_reset ≥ 10 ms EN low** | `tables/page-10-6-7-switching-characteristics…yaml` |
| REFCLK (if used) | 25–154 MHz, 40–60 % duty, ≤ 50 ps p-p jitter, 100 ps–1 ns edges | same |
| ESD | ±2 kV HBM | `pages/page-01.md` |
| Temperature | −40…85 °C ambient | same |

## Will 2 DSI lanes drive 1280 × 800? (`q-dsi-lanes`)

**Yes, provided the panel's pixel clock is ≤ 83.3 MHz at 24 bpp.** The bridge's 1 Gbps/lane limit is the bottleneck. The ESP32-P4 can do 2 lanes × 1.5 Gbps (`datasheets/extracted/Esp32-p4_datasheet_en/pages/page-59.md`).

```text
DSI payload needed   = pclk × bpp
2-lane capacity      = 2 × 1 Gbps = 2 Gbps          (SN65DSI83 lane limit, page-01)
→ pclk_max (RGB888)  = 2e9 / 24 = 83.3 MHz
→ pclk_max (RGB666 packed) = 2e9 / 18 = 111 MHz

LVDS clock from the DSI clock (HS_CLK_SRC = 1): pclk = f_DSI / N, N integer (CSR 0x0B.7:3)
  DSI bits/s = lanes × 2 × f_DSI = 4 × f_DSI   (DDR, 2 lanes)
  need 4 × f_DSI ≥ 24 × pclk → N = f_DSI / pclk ≥ 6
  f_DSI ≤ 500 MHz → pclk ≤ 500 / 6 = 83.3 MHz            (same ceiling)

Frame budget at 60 Hz: H_total × V_total ≤ 83.3e6 / 60 = 1.389 M pixel-clocks
  1280 × 800 active = 1.024 M → up to 36 % blanking overhead fits.
  Example A (CVT reduced blanking arithmetic, NOT the panel's spec): 1440 × 823 × 60 = 71.1 MHz
     → N = 6, f_DSI = 426.7 MHz, 853 Mbps/lane, CHA_DSI_CLK_RANGE = 0x55, LVDS_CLK_RANGE = 010
  Example B (datasheet Table 8-1 timing): 1664 × 830 × 60 = 82.9 MHz
     → N = 6, f_DSI = 497 MHz, 994 Mbps/lane: inside the limit but with almost no margin
```

The panel's own timing table (HD101IA-01U) is still missing (`q-panel-datasheet`), so the final pclk, N and register values stay **TBD**. Note also: the datasheet's characterization point (`page-08` note 2) and its worked example (§8.2) both use 4 lanes. Nothing in the datasheet says 2-lane operation at this rate is excluded, but TI shows no 2-lane example.

## Where it sits

```text
central: ESP32-P4 DSI pads 34–39 ─ J_DSI ═ 15P 1.0 mm FFC ≤100 mm (ic-dsi) ═ J3 ─┐
                                                                                   ▼
display-board: V5V (J1, ic-display-power) → TPS62933 → V3V3 → AP2112K-1.8 → V1V8 → SN65DSI83ZXHR
                                                                                   │ LVDS A: Y0..Y3 + CLK (5 pairs)
                                                                                   ▼
                                                     40-pin panel connector (TBD) → HD101IA-01U
```

- **Rails in:** `V1V8` (new net name, from AP2112K-1.8TRG1 on `display-board.power`, off `V3V3`). `design.yaml` lists the board rails as `[V5V, V3V3, GND]`; the 1.8 V rail is not named yet.
- **Rails out:** VCORE 1.1 V (internal regulator output; capacitor only, **never a load**).
- **Control signals:** I²C (SCL/SDA at **1.8 V**), EN (1.8 V level), IRQ (1.8 V push-pull, unused). None of them reaches display-board yet: `ic-dsi` pins 11–15 are unassigned and the 2P/7P cables carry no I²C (`q-bridge-i2c`).

## Reference design

- **Figure:** Figure 8-1 "Typical WXGA 18-bpp Panel Application" (`images/SN65DSI83ZXHR.pdf-0031-04.png`, page 31). Processor DSI → DA0–DA3/DAC; LVDS A_Y0–A_Y2 + A_CLK → 18 bpp TCON with 100 Ω at the receiver; SCL/SDA/IRQ/EN/ADDR/REFCLK to the processor; one cap C1 on 1.8 V VCC.
- **Deviations:**
  - **2 DSI lanes**, not 4: DA2/DA3 pairs left unconnected, CHA_DSI_LANES = 10b.
  - **24 bpp panel (8-bit):** A_Y3P/N is used (in the figure it is NC for 18 bpp). CHA_24BPP_MODE = 1, and the VESA/JEIDA choice (CHA_24BPP_FORMAT1) follows the panel.
  - **Level translation needed:** the figure assumes a 1.8 V processor. Our host I/O is 3.3 V and sits over a cable, so I²C and EN need translation (see `interfaces.md`).
  - Decoupling follows §9 and §10.1.1, not the figure's single C1.
  - REFCLK unused (DSI-clock-derived pixel clock), so it gets a pull-down to GND.

## Open items

- [ ] **Panel timing, LVDS data mapping (VESA/JEIDA), sync polarities and the 40-pin pinout** are unknown until the HD101IA-01U spec sheet arrives (`q-panel-datasheet`). Those values set the CSR values and the connector wiring.
- [ ] **I²C and EN have no path to display-board yet** and must reach the bridge at 1.8 V (`q-bridge-i2c`, `q-dsi83-levels`).
- [ ] **ESP32-P4 continuous HS clock:** the DSI-derived pixel clock needs the P4 DSI clock lane in continuous HS mode, and the clock lane must already be in HS with the data lanes in LP11 *before* EN rises. The P4 datasheet does not say whether this is supported (`q-dsi83-clock`).
- [ ] **0.5 mm BGA escape on a 2-layer board:** the inner-ring balls (LVDS P-side in row 8, DSI P-side in column H, VCC/GND cluster D–F/4–6) cannot escape on the top layer alone (`q-display-board-layers`).
